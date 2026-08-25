# Bài 3 — Serialization & Wire Framing

> Phase 10 · Networking · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Thiết kế **wire format** tối thiểu: length-prefix + payload (binary framing).
2. So sánh **manual binary** vs **text protocol** (JSON line, key=value).
3. Serialize integer/string an toàn: **fixed width**, **network byte order**, **explicit length**.
4. Implement **MessageReader** buffer tích lũy bytes từ TCP stream → complete messages.
5. Tránh **endian/portability bugs** và **buffer overflow** khi parse.

## Điều kiện tiên quyết

- Bài 10.1–10.2: TCP stream, partial recv, RAII sockets.
- Phase 4: `std::vector<uint8_t>`, `std::string`.
- Phase 5 preview: move vào buffer.

## Khái niệm

TCP giao **byte stream** — ứng dụng phải định nghĩa **message boundary** (framing).

### Pattern phổ biến

| Style | Format | Ưu | Nhược |
|-------|--------|-----|--------|
| **Length-prefix** | `[u32 len][payload bytes...]` | Compact, binary-safe | Cần parse state machine |
| **Delimiter** | `"JSON\n"` | Dễ debug text | Escape/binary unsafe |
| **Fixed size** | `struct Packet { header; body; }` | Đơn giản | Lãng phí nếu variable |
| **Protobuf/FlatBuffers** | Schema-driven | Versioning tốt | Dependency nặng hơn |

Game server thường: **length-prefix + opcode header** cho gameplay; JSON cho admin/tooling.

### Wire layout ví dụ (curriculum)

```
 0                   4                   8
 |--- magic u32 ----|--- opcode u16 ---|--- len u32 ---|--- payload ---|
   0xDEADBEEF          network order       network order    len bytes
```

```cpp
#pragma pack(push, 1)
struct PacketHeader {
    uint32_t magic;
    uint16_t opcode;
    uint16_t _pad;      // align optional — document!
    uint32_t payload_len;
};
#pragma pack(pop)
```

**On wire:** mọi multi-byte integer = **big-endian** (`htonl`/`htons` hoặc manual write).

## Mental Model

### Stream reassembly

```
recv chunk1: [DE AD BE EF][00 01][00 00 00 05][hel]
recv chunk2: [lo world extra bytes...]

MessageReader buffer:
  append chunk1 → chưa đủ header+payload
  append chunk2 → đủ 1 message "hello" → dispatch → consume 5+header bytes khỏi buffer
  remainder " world..." giữ cho message sau
```

```
┌─────────────────────────────────────┐
│  std::vector<uint8_t> read_buffer_  │
│  [ consumed | pending parse ... ]   │
└─────────────────────────────────────┘
         ▲                    │
         │ append recv        │ try_parse() → optional<Message>
```

## Syntax

### Write uint32 BE (portable)

```cpp
void write_u32_be(std::vector<uint8_t>& out, uint32_t v) {
    out.push_back(static_cast<uint8_t>((v >> 24) & 0xFF));
    out.push_back(static_cast<uint8_t>((v >> 16) & 0xFF));
    out.push_back(static_cast<uint8_t>((v >> 8) & 0xFF));
    out.push_back(static_cast<uint8_t>(v & 0xFF));
}

uint32_t read_u32_be(const uint8_t* p) {
    return (uint32_t(p[0]) << 24) | (uint32_t(p[1]) << 16)
         | (uint32_t(p[2]) << 8)  |  uint32_t(p[3]);
}
```

### Serialize string field

```cpp
void write_string(std::vector<uint8_t>& out, std::string_view s) {
    if (s.size() > UINT32_MAX) throw std::overflow_error("string too long");
    write_u32_be(out, static_cast<uint32_t>(s.size()));
    out.insert(out.end(), s.begin(), s.end());
}
```

### MessageReader

```cpp
class MessageReader {
public:
    void append(const uint8_t* data, size_t n) {
        buffer_.insert(buffer_.end(), data, data + n);
    }

    std::optional<std::vector<uint8_t>> try_pop_message() {
        constexpr size_t kHeader = 12; // magic+opcode+len example
        if (buffer_.size() < kHeader) return std::nullopt;

        uint32_t len = read_u32_be(buffer_.data() + 8);
        if (len > kMaxPayload) return std::nullopt; // or error state

        size_t total = kHeader + len;
        if (buffer_.size() < total) return std::nullopt;

        std::vector<uint8_t> msg(buffer_.begin(), buffer_.begin() + total);
        buffer_.erase(buffer_.begin(), buffer_.begin() + total);
        return msg;
    }

private:
    static constexpr uint32_t kMaxPayload = 16 * 1024 * 1024;
    std::vector<uint8_t> buffer_;
};
```

### Text alternative — newline framed JSON

```cpp
// Send: json + '\n'
// Read line buffer until '\n' — đơn giản debug, không cho binary blob
```

## Ví dụ 1 — Beginner

Gửi message `"ping"` opcode PING:

```cpp
std::vector<uint8_t> encode_ping() {
    std::vector<uint8_t> out;
    write_u32_be(out, 0xDEADBEEF);
    write_u16_be(out, 1); // opcode PING
    write_u32_be(out, 4);
    out.insert(out.end(), {'p','i','n','g'});
    return out;
}
```

## Ví dụ 2 — Real World

Game packet: opcode `MOVE` + struct `(entity_id u32, x f32, y f32)`.

**Float on wire:** dùng **IEEE754 bit pattern** as `uint32` (`memcpy` / `std::bit_cast` C++20) — **document endian** (network BE cho integer bits).

```cpp
uint32_t float_to_wire(float f) {
    static_assert(sizeof(float) == 4);
    uint32_t u;
    std::memcpy(&u, &f, 4);
    return htonl(u); // if treating as uint32 BE
}
```

Không gửi `struct` raw `#pragma pack` cross-compiler nếu chưa kiểm soát alignment/endian — prefer explicit encode.

## Ví dụ 3 — Common Mistake

**Sai:** `send(struct Packet)` trực tiếp — padding, endian, ABI khác nhau.

**Sai:** `strlen` cho binary payload.

**Sai:** Không giới hạn `len` — attacker gửi `len=0xFFFFFFFF` → OOM.

**Fix:** max payload, validate magic, return error state.

## Ví dụ 4 — Professional

Version field trong header:

```cpp
struct HeaderV1 { uint32_t magic; uint8_t version; ... };
struct HeaderV2 { uint32_t magic; uint8_t version; uint32_t crc32; ... };

std::optional<Message> parse(std::span<const uint8_t> buf) {
    if (buf.size() < 5) return std::nullopt;
    uint8_t ver = buf[4];
    if (ver == 1) return parse_v1(buf);
    if (ver == 2) return parse_v2(buf);
    return std::unexpected(ProtocolError::BadVersion);
}
```

## Common Mistakes

1. **Struct casting** trên wire — UB cross-platform.
2. **Host endian** on wire — bug âm thầm ARM ↔ x86.
3. **Không cap length** — DoS memory.
4. **Assume one recv = one message**.
5. **Float endian** không document.
6. **Padding bytes** không zero — leak stack (security).

## Deep Dive

### Alignment & `#pragma pack`

Compiler thêm padding vào struct in-memory; wire format nên **byte-serialized explicit** hoặc packed + static_assert size.

### Variable-length integer (LEB128)

Protobuf style — tiết kiệm bandwidth; phức tạp parse hơn u32 BE.

### CRC / checksum

Optional header CRC cho unreliable UDP — TCP đã có checksum transport nhưng **app corruption** vẫn có thể (bug); gameplay critical dùng redundant checks.

## Practice

### Level 1 — Basic (~5)

**L1.1** Vì sao TCP cần framing?

**L1.2** Length-prefix ở đầu hay cuối payload?

**L1.3** `htons` dùng cho field nào trong header?

**L1.4** JSON line delimiter ký tự gì?

**L1.5** Max payload constant để chống gì?

### Level 2 — Understanding (~5)

**L2.1** MessageReader tại sao cần internal buffer?

**L2.2** Phân biệt serialization vs deserialization.

**L2.3** `std::bit_cast<float,uint32_t>` vs union — C++20 best practice?

**L2.4** Opcode vs message type — use case?

**L2.5** Version byte giúp migration thế nào?

### Level 3 — Application (~3)

**L3.1** Implement encode/decode PING/PONG cho echo protocol.

**L3.2** Tích hợp MessageReader vào echo server Bài 2.

**L3.3** Fuzz test: random chunks split encode buffer — vẫn parse đúng.

### Level 4 — Challenge (~2)

**L4.1** Thêm CRC32 payload (zlib `crc32` hoặc table-driven).

**L4.2** Text command `LOGIN user pass\n` parser song song binary path.

### Level 5 — Expert Challenge

**L5.1** Design schema registry: opcode → `std::function<void(span<uint8_t>)>` dispatch table.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Stream không có message boundary.

### L1.2
Đầu (sau fixed header) — biết đọc bao nhiêu byte tiếp.

### L1.3
Mọi multi-byte integer field trên wire.

### L1.4
Newline `\n`.

### L1.5
DoS — allocate quá lớn.

### L3.1

```cpp
enum Opcode : uint16_t { Ping = 1, Pong = 2 };

std::vector<uint8_t> encode(Opcode op, std::string_view body) {
    std::vector<uint8_t> out;
    write_u32_be(out, 0xDEADBEEF);
    write_u16_be(out, static_cast<uint16_t>(op));
    write_u32_be(out, static_cast<uint32_t>(body.size()));
    out.insert(out.end(), body.begin(), body.end());
    return out;
}
```

Decode: verify magic → opcode → len → slice payload.

### L3.2
Replace raw echo loop: recv → reader.append → while (auto m = reader.try_pop()) dispatch.

### L3.3
Split encoded at random index; feed chunks — assert round-trip.

**Complexity:** O(n) buffer append; parse O(1) per message + memcpy payload.

**Better version:** ring buffer thay vector erase front (Phase 13 perf).

### L4.1
Store `crc32(payload)` in header; recompute on receive.

### L5.1

```cpp
using Handler = std::function<void(std::span<const uint8_t>)>;
std::unordered_map<uint16_t, Handler> handlers_;
handlers_[Ping] = [](auto body) { /* ... */ };
```

</details>

## Debugging Challenge

```cpp
struct Msg { uint32_t len; char data[256]; };
Msg m{};
m.len = strlen(text);
memcpy(m.data, text, m.len);
send(s, &m, sizeof(Msg), 0);
```

Cross-platform + security issues?

<details>
<summary>SPOILER — Debugging</summary>

1. `len` host endian — peer khác endian đọc sai.
2. Gửi `sizeof(Msg)` — leak padding + unused data[256].
3. Không cap — overflow nếu text > 256.
Fix: encode BE length + chỉ gửi header+payload bytes; validate bounds.

</details>

## Quiz

1. TCP message boundary do ai định nghĩa?
2. Tại sao không `send(struct)` trực tiếp?
3. MessageReader giải quyết vấn đề gì?
4. Float trên wire nên encode thế nào?
5. Text protocol trade-off chính?

## Homework

1. Spec document 1 trang cho protocol Phase 10 (magic, opcodes, max size).
2. Implement ping/pong client/server với framing.
3. Viết 3 test case chunk split thủ công + expected parse count.

## What You Should Remember

- **Framing** = app responsibility trên TCP stream.
- Integers wire → **fixed width + BE**; strings → **length prefix**.
- **MessageReader** tích lũy partial recv.
- **Validate len + magic** — security & stability.
- Text OK cho debug; **binary cho game hot path**.

## Next Lesson

**Bài 4 — Multi-Client Server (select/poll & thread-per-client)**.
