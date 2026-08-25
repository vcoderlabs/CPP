# Bài 3 — Protocol & Serialization cho Game State

> Phase 15 · Game Server · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Thiết kế **wire protocol** có version, message type, length framing.
2. So sánh binary manual vs schema-driven serialization.
3. Serialize/deserialize an toàn — không trust client buffer length.
4. Tối ưu bandwidth: delta snapshot, field quantization, variable-length encoding.
5. Map message types vào tick pipeline (input vs snapshot vs control).

## Điều kiện tiên quyết

- Phase 10 Bài 3: serialization strategies.
- Phase 7: templates, type traits (đọc code generic serializer).
- Phase 15 Bài 1–2: tick loop, sessions.

## Khái niệm

**Protocol** = hợp đồng byte giữa client và server: endianness, message header, payload layout, versioning.

Layout message tối thiểu:

```text
[ magic: u32 ][ version: u16 ][ type: u16 ][ length: u32 ][ payload... ]
```

Compiler pack struct `#pragma pack` ≠ wire format portable — **explicit encode/decode** an toàn hơn cast struct pointer.

**Serialization** chuyển object C++ → bytes. **Deserialization** ngược lại — phải validate mọi length/count từ network (untrusted).

## Mental Model

```text
Client                              Server
  │ encode(MoveInput)                   │
  ├────────────────────────────────────▶│ decode → validate → queue
  │                                     │ tick simulate
  │◀────────────────────────────────────┤ encode(WorldSnapshot/delta)
  │ decode → apply visual               │
```

Stack: buffer tạm encode (small). Heap: `std::vector<std::byte>` outbound per connection, pooled reuse (Phase 13).

## Syntax

Manual binary writer (little-endian explicit):

```cpp
struct ByteWriter {
    std::vector<std::byte>& out;

    void write_u16(std::uint16_t v) {
        out.push_back(static_cast<std::byte>(v & 0xFF));
        out.push_back(static_cast<std::byte>((v >> 8) & 0xFF));
    }

    void write_f32(float v) {
        static_assert(sizeof(float) == 4);
        std::uint32_t bits;
        std::memcpy(&bits, &v, 4);
        write_u32(bits);
    }
};
```

Message enum:

```cpp
enum class MsgType : std::uint16_t {
    ClientMoveInput = 1,
    ServerSnapshot = 100,
    ServerEntityDelta = 101,
    Ping = 200,
};
```

## Ví dụ 1 — Beginner

Encode/decode `MoveInput`:

```cpp
struct MoveInput {
    std::uint32_t tick_seq{};
    std::int8_t dx{};
    std::int8_t dy{};
};

void encode(const MoveInput& m, ByteWriter& w) {
    w.write_u32(m.tick_seq);
    w.write_i8(m.dx);
    w.write_i8(m.dy);
}
```

`tick_seq` giúp server reject input quá cũ hoặc replay.

## Ví dụ 2 — Real World

Delta snapshot — chỉ gửi entity thay đổi:

```cpp
struct EntityDelta {
    std::uint32_t entity_id;
    std::uint16_t component_mask;  // bit flags: Transform, Health, ...
    // fields present theo mask
};

void build_deltas(const World& prev, const World& curr,
                  std::vector<EntityDelta>& out) {
    for (const auto& e : curr.entities()) {
        if (!prev.same_as(e)) {
            out.push_back(make_delta(prev, e));
        }
    }
}
```

Bandwidth giảm mạnh khi world lớn, ít thay đổi/tick.

## Ví dụ 3 — Common Mistake

```cpp
struct Packet {
    int type;
    char data[1024];
};

void on_recv(const char* buf, int n) {
    auto* p = reinterpret_cast<const Packet*>(buf);  // UB alignment/endian
    process(p->data, n);  // không check n vs expected
}
```

- Cast buffer thành struct = UB trên nhiều platform.
- Không validate length → buffer overflow / crash.
- Compiler có thể không cảnh báo.

## Ví dụ 4 — Professional

Schema table-driven + compile-time message registry:

```cpp
template<MsgType T>
struct MessageTraits;

template<>
struct MessageTraits<MsgType::ClientMoveInput> {
    using type = MoveInput;
    static constexpr MsgType kType = MsgType::ClientMoveInput;
};

template<MsgType T>
std::vector<std::byte> encode_message(const typename MessageTraits<T>::type& msg) {
    std::vector<std::byte> buf;
    ByteWriter w{buf};
    write_header(w, T, payload_size(msg));
    encode_payload(msg, w);
    return buf;
}
```

Dễ mở rộng, test từng message type, versioning per message.

## Common Mistakes

1. Gửi full world state mỗi tick.
2. Float endian không chuẩn hóa (network = little-endian convention).
3. Tin `length` client gửi không cap max.
4. Không version protocol → không deploy client mới an toàn.
5. String không length-prefix → parser ambiguity.

## Deep Dive

### 1. Quantization

Vị trí world float → `int16` fixed point (0.01m/unit): 4 bytes thay 8, đủ cho nhiều game.

### 2. Compression

Snapshot lớn có thể zlib/lz4 — trade CPU vs bandwidth; đo trước (Phase 13).

### 3. Text vs binary

JSON cho debug/admin; gameplay path binary. Đừng JSON hóa 500 entity/tick.

## Practice

### Level 1 — Basic (~5)

1. Framing length-prefix giải quyết gì?
2. Vì sao không cast `recv buffer` thành struct?
3. `MsgType` enum class lợi ích gì?
4. Delta snapshot là gì?
5. `tick_seq` trong input dùng để gì?

### Level 2 — Understanding (~5)

1. Thiết kế header 16 byte cho protocol version 1.
2. Giải thích endian và cách portable encode u32.
3. Khi nào dùng protobuf/flatbuffers thay manual?
4. Component mask bitfield tiết kiệm gì?
5. Max message size nên đặt thế nào?

### Level 3 — Application (~3)

1. Implement `ByteReader`/`ByteWriter` + round-trip `MoveInput`.
2. Viết decoder reject packet nếu `length > kMaxPayload`.
3. Build delta list từ hai `World` mock 10 entity.

### Level 4 — Challenge (~2)

1. Thêm protocol version negotiation ở handshake.
2. Serialize `std::string` length-prefix UTF-8 an toàn.

### Level 5 — Expert Challenge

1. Thiết kế interest management: client chỉ nhận delta entity trong radius R.

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 2
```cpp
if (length > kMaxPayload) return DecodeError::TooLarge;
if (buf.size() < header_size + length) return DecodeError::Incomplete;
```

### Level 4 — Bài 1
Client gửi `Hello{client_version}`; server reply `HelloAck{server_version, min_client}` hoặc reject.

</details>

## Debugging Challenge

```cpp
void decode_snapshot(const std::byte* data, std::size_t n, World& w) {
    std::size_t count = *reinterpret_cast<const std::uint32_t*>(data);
    const Entity* entities = reinterpret_cast<const Entity*>(data + 4);
    for (std::size_t i = 0; i < count; ++i) {
        w.add(entities[i]);
    }
}
```

Liệt kê bug bảo mật/UB. Fix bằng explicit read + bounds check.

## Quiz

1. Magic number trong header để làm gì?
2. Deserialize untrusted data rule #1?
3. Delta cần state gì từ phía client?
4. Fixed-point vs float trên wire?
5. Message type control vs gameplay tách thế nào?

## Homework

1. Hoàn thiện mini protocol: Ping/Pong, MoveInput, Snapshot với tests round-trip.
2. Benchmark encode 1000 entity full vs delta (Google Benchmark / manual timer).
3. Document protocol v1 trong `protocol.md` (byte layout table).

## What You Should Remember

- Never trust the wire — validate length, version, ranges.
- Explicit encode/decode > struct puning.
- Delta + quantization + interest = bandwidth thực tế.
- Protocol versioning từ ngày đầu.

## Next Lesson

`lesson04-prediction-reconciliation.md` — client prediction và server reconciliation.
