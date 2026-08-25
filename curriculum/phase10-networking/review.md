# Phase 10 Review — Networking

> Checkpoint · **Không có đáp án** — tự làm trước khi hỏi hoặc mở SPOILER trong bài học.

## Tóm tắt phase

Phase 10 đưa bạn từ **raw socket** đến **multi-client server** có protocol, lifecycle, và preview **async I/O**. Bạn học TCP/UDP, byte order, Winsock vs BSD, RAII socket, echo server, wire framing, poll/thread models, thread pool integration, heartbeat/timeout/reconnect, và mô hình proactor (Asio).

**Mental models cần giữ:**

```
Endpoint = (IP, port)
Socket handle = RAII move-only (fd / SOCKET)

TCP = byte stream → app framing (length-prefix + opcode)
Integers on wire = fixed width + network byte order

Server path:
  socket → bind → listen → accept → per-connection I/O

Partial send/recv → loop until done or error
recv == 0 → peer closed (EOF)

Multi-client:
  poll/select (one thread, O(n) scan)
  OR thread-per-client (simple, poor scale)
  OR acceptor + thread pool (bounded workers)
  OR async io_context (proactor, many idle conns)

Lifecycle:
  Active → idle → PING → PONG or disconnect
  Reconnect + exponential backoff
  Graceful DISCONNECT opcode + draining

Windows: WSAStartup/Cleanup, closesocket, WSAGetLastError
POSIX: close, errno, poll
```

**Syntax recap ngắn:**

| Chủ đề | Keywords / API |
|--------|----------------|
| Byte order | `htons`, `htonl`, `ntohs`, `ntohl`, manual BE write |
| TCP server | `socket`, `bind`, `listen`, `accept`, `send`, `recv` |
| RAII | move-only `Socket`, `WinsockGuard`, `~Socket` → close |
| Partial I/O | `send_all`, `recv_some`, EINTR retry |
| Framing | magic, opcode, len, payload; `MessageReader` buffer |
| Multiplex | `poll`, `pollfd`, `POLLIN`, `POLLHUP` |
| Thread pool | `BlockingQueue<Socket>`, acceptor push, workers pop |
| Timeout | `steady_clock`, `SO_RCVTIMEO`, poll timeout ms |
| Heartbeat | PING/PONG opcode, `last_activity`, `awaiting_pong` |
| Async (concept) | `io_context`, `async_read`, `strand`, `shared_ptr<Session>` |

**Common mistakes recap:**

- Port **không htons** — bind/connect sai port.
- **close vs closesocket** — Windows/POSIX mix.
- **Copy socket handle** — double-close UB.
- **Single send/recv** — partial I/O mất data.
- **Struct cast trên wire** — endian/padding UB.
- **Không cap payload length** — DoS OOM.
- **Một recv = một message** — TCP stream cần reassembly.
- **select FD_SETSIZE** — scale limit; prefer poll/epoll.
- **detach unbounded threads** — dùng pool.
- **recv trong mutex** — deadlock/latency.
- **TCP keepalive thay app heartbeat** — detect chậm.
- **system_clock timeout** — NTP jump.
- **Async handler capture [&]** — UB after return.
- **Blocking trong io_context handler** — stall all connections.

---

## 20 câu hỏi lý thuyết

1. Phân biệt **TCP** và **UDP** — reliability, connection, use case game.
2. **Network byte order** là gì? Hàm nào convert port?
3. Winsock cần **`WSAStartup`** vì sao? POSIX có tương đương không?
4. Invalid socket value: Windows vs Linux?
5. Vì sao **`Socket` RAII move-only**?
6. Thứ tự syscalls **TCP server** cơ bản?
7. **`recv` trả 0** nghĩa gì? **`< 0`**?
8. Partial **send** xử lý thế nào?
9. TCP có **message boundary** không? Ai định nghĩa message?
10. **Length-prefix framing** layout mô tả?
11. **`MessageReader`** giải quyết vấn đề gì?
12. Tại sao **không gửi struct** trực tiếp cross-platform?
13. **poll vs thread-per-client** — trade-off?
14. **`FD_SETSIZE`** issue với select?
15. **Acceptor + thread pool** architecture — ai làm gì?
16. Vì sao **không recv trong mutex** registry?
17. **Half-open connection** — detect bằng gì?
18. **steady_clock** vs **system_clock** cho timeout?
19. **Exponential backoff** reconnect tránh gì?
20. **Proactor vs reactor** — Asio thuộc loại nào (conceptually)?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Viết `write_u32_be` / `read_u32_be`; round-trip `0x12345678`.

**C2.** RAII `Socket` + `WinsockGuard` — test không leak fd (1000 create/destroy).

**C3.** Minimal echo client/server một file tách hàm — CLI host port message.

**C4.** `send_all` / `recv_some` với EINTR retry macro cross-platform.

### Cấp độ trung bình (5–7)

**C5.** Encode/decode packet: magic `0xDEADBEEF`, opcode u16, len u32, payload — PING/PONG.

**C6.** `MessageReader`: feed random chunks — assert exactly one message parsed.

**C7.** Poll server phục vụ ≥3 clients; broadcast message từ A tới B,C.

### Cấp độ nâng cao (8–10)

**C8.** Acceptor + `BlockingQueue` + 4 workers — cap queue 64 — reject khi full.

**C9.** Heartbeat: idle 30s → PING; no PONG 10s → disconnect; log RTT.

**C10.** Pseudocode hoặc (optional) Asio `Session` với `async_read` exact header 12 bytes + body.

---

## 5 bài debugging

**D1.** `addr.sin_port = 8080` — client connect fail lạ. Tìm/fix.

**D2.** Echo gửi luôn 4096 bytes thay `n` recv — leak stack garbage. Fix.

**D3.** Server Windows quên `WSAStartup` — error code? Fix RAII.

**D4.** Multi-client erase connection nhưng poll index lệch — symptom ghost wake. Fix strategy.

**D5.** Async handler `[&buf]` — crash intermittent. Explain + fix pattern.

---

## 3 bài challenge

**CH1.** Thiết kế wire spec cho mini game: LOGIN, MOVE, CHAT, DISCONNECT — table opcode + payload fields + max sizes. Implement encode/decode LOGIN.

**CH2.** Server: poll accept + thread pool session **hoặc** full poll với per-connection outbound queue và POLLOUT — justify design 1 trang.

**CH3.** Client reconnect với session token: server map token→state TTL 5 phút; client RESUME sau disconnect. Outline state machine + packet flow (code optional).

---

## Bài test cuối phase (90 phút gợi ý)

### Phần A — Lý thuyết (30 điểm)

Trả lời ngắn 10/20 câu lý thuyết phía trên (tự chọn hoặc random).

### Phần B — Coding (50 điểm)

Trong 60 phút:

1. (20đ) Framed echo: client gửi PING packet → server PONG.
2. (20đ) Poll server ≥2 clients đồng thời.
3. (10đ) `set_reuseaddr` + log peer IP on accept.

### Phần C — Debugging (20 điểm)

Cho snippet có 3 bug (endian, partial send, missing htons) — liệt kê, sửa, giải thích.

---

## Rubric checkpoint (ROADMAP §8)

| Tiêu chí | Pass (≥70%) |
|----------|-------------|
| Giải thích TCP stream vs message | Rõ framing responsibility |
| RAII socket cross-platform | Move-only, correct close API |
| Echo + partial I/O | Loop send/recv đúng |
| Wire encode/decode | BE integers, length cap |
| Multi-client | poll hoặc pool hoạt động |
| Lifecycle concept | PING/PONG + timeout rationale |
| Async concept | io_context + session lifetime |

**Deliverable phase:** project `phase10-echo` hoặc tương đương — multi-client framed protocol server chạy Windows/macOS/Linux từ VS Code terminal.

---

## Tài nguyên ôn tập

- Bài 10.1–10.7 trong `curriculum/phase10-networking/`
- Beej's Guide to Network Programming (TCP/IP, sockets)
- [cppreference: htonl](https://en.cppreference.com/w/cpp/numeric/net/htonl) (C++23) hoặc POSIX macros
- Boost.Asio overview (optional đọc)
- Phase 9 thread pool notes — queue + shutdown

## Sau Phase 10

**Phase 11 — Systems Programming:** CMake multi-file, link `ws2_32`, debug LLDB/GDB, sanitizers trên server code.

**Phase 15 preview:** game server tick, authority, scale — xây trên nền Phase 10 + 9.
