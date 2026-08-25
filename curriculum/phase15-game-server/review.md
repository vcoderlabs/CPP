# Review Phase 15 — Game Server & High-Performance Server Architecture

> Review mode · **Không kèm lời giải** · Checkpoint phase trước Phase 16 / Capstone prep

## Mục tiêu review

Sau review này bạn phải:

1. Thiết kế được tick loop authoritative fixed timestep.
2. Mô hình hóa connection/session lifecycle và reconnect grace.
3. Thiết kế wire protocol có framing, versioning, delta snapshot.
4. Giải thích client prediction vs server reconciliation vs authoritative rules.
5. Nhận diện scalability bottleneck và persistence touchpoints đúng chỗ.
6. Sẵn sàng làm Project 13 hoặc Capstone networking milestones.

## Tóm tắt phase

Phase 15 chuyên sâu từ "TCP chat server" (Phase 10) lên **game server thật**:

| Bài | Trọng tâm |
|-----|-----------|
| 1 | Tick loop, authoritative simulate, fixed dt |
| 2 | Session ≠ connection, heartbeat, reconnect |
| 3 | Protocol, serialize, delta, không trust wire |
| 4 | Prediction/reconcile, input seq, không predict loot |
| 5 | Shard, workers, interest, horizontal scale conceptual |
| 6 | Persist async, durable vs ephemeral, atomic save |

Một câu nhớ:

> Server simulate — client display — wire validate — scale đo trước shard sau.

## Mental Models Recap

### 1. Authoritative Tick Pipeline

```text
inbound inputs → validate → simulate(fixed dt) → snapshot/delta → outbound
```

### 2. Session Layers

```text
Connection (socket) → Session (logical player) → World Entity (simulation)
```

### 3. Protocol Frame

```text
magic | version | type | length | payload
```

### 4. Prediction Loop

```text
local predict → server ack → reconcile snap → replay pending inputs
```

### 5. Scale & Persist

```text
Gateway → Zone shards; Tick ∦ DB; PersistQueue → worker
```

## Key Syntax Recap

```cpp
constexpr auto kTickDuration = std::chrono::milliseconds{50};

enum class SessionState { Connecting, Authenticated, InWorld, Disconnecting, Gone };
enum class MsgType : std::uint16_t { ClientMoveInput = 1, ServerSnapshot = 100 };

struct MoveInput { std::uint32_t tick_seq; std::int8_t dx, dy; };

void run_server_tick_loop(ServerWorld& world, MessageQueue& inbound);
void on_server_snapshot(std::uint32_t ack_seq, Transform authoritative);
void enqueue_save(PlayerPersistence snap);  // not on tick thread
```

## Common Mistakes Recap

1. Client gửi position thay vì input intent.
2. Variable timestep trên server authoritative.
3. Blocking `recv()` hoặc SQL trong tick path.
4. Cast recv buffer thành struct C++.
5. Full state broadcast mỗi tick.
6. Predict combat/loot outcome client-side.
7. 1000 threads thay vì job pool + merge.
8. Persist mỗi thay đổi nhỏ synchronously.
9. Nhầm connection ID với player ID.
10. Không cap catch-up ticks → spiral of death.

## 20 Concept Questions

1. Authoritative server nghĩa là gì? Cho ví dụ một quyết định chỉ server được phép.
2. 20 Hz tick tương đương bao nhiêu ms? 30 Hz?
3. Fixed timestep giúp determinism và debug replay thế nào?
4. Spiral of death là gì? Mitigation phổ biến?
5. Connection khác session ở lifecycle nào?
6. Heartbeat application-level giải quyết gì TCP half-open?
7. Grace period reconnect trade-off UX vs resource?
8. Wire protocol header nên có field gì tối thiểu?
9. Vì sao không `reinterpret_cast` buffer thành struct?
10. Delta snapshot cần state gì phía server/client?
11. `tick_seq` / `ack_seq` dùng trong prediction pipeline thế nào?
12. Movement có thể predict; loot có nên predict không? Vì sao?
13. Reconciliation snap + replay giải quyết gì?
14. Zone shard vs instance shard — use case?
15. Interest management giảm complexity broadcast thế nào?
16. Gateway role trong kiến trúc multi-server?
17. Durable vs ephemeral game state — ví dụ mỗi loại 3.
18. Vì sao tick thread không gọi DB blocking?
19. Atomic write (temp + rename) chống corrupt file thế nào?
20. RPO là gì trong context game server save?

## 10 Coding Exercises

1. Viết tick loop 20 Hz 200 tick, log avg/max tick duration và số catch-up.
2. Implement `SessionRegistry` với create, attach connection, purge expired.
3. Implement `ByteWriter`/`ByteReader` round-trip `MoveInput` + length cap.
4. Build delta list từ hai world snapshot 20 entity (mock data).
5. Client-side: pending input queue + reconcile khi nhận `ack_seq` + authoritative transform.
6. `ShardRouter`: map (x,y) → zone id → endpoint mock.
7. Spatial grid: cho mỗi entity, list neighbor ids trong cùng cell ± radius.
8. `PersistQueue` worker + in-memory storage; enqueue từ tick thread mock.
9. JSON `PlayerData` save với atomic write helper.
10. Integrate heartbeat: mark session seen; disconnect sau N missed ticks.

## 5 Debugging Exercises

1. Server dùng variable `dt` từ wall clock — tìm và sửa thành fixed timestep.
2. `on_close` `delete player` gắn connection — refactor session-owned lifecycle.
3. Decoder không check `length` — thêm validation, fuzz test oversized length.
4. Client replay dùng dt 1/60, server 20 Hz — desync tích lũy; fix shared dt.
5. `UPDATE gold` mỗi pickup trong tick — chuyển dirty batch async persist.

## 3 Challenge Exercises

1. **Mini authoritative server**: một process, tick 20 Hz, 1 world, nhận `MoveInput` TCP, broadcast `Snapshot` (position only) — không cần client GUI.
2. **Reconnect flow**: disconnect grace 5s, reconnect với token, restore session state.
3. **Scale doc + math**: 500 CCU, 100 entity visible, 20 Hz, 32 bytes/entity delta — ước lượng Mbps egress per client và total server.

## Timed Coding Challenge Set (90 phút)

| Thời gian | Nhiệm vụ |
|-----------|----------|
| 0–25 phút | Tick loop + input queue skeleton |
| 25–50 phút | Encode/decode MoveInput + Snapshot header |
| 50–70 phút | Session registry + heartbeat timeout |
| 70–90 phút | PersistQueue mock + save/load PlayerData JSON |

Tự chấm theo rubric ROADMAP §8 (không có đáp án trong file này).

## Final Test — Phase 15 Gate

### Phần A — Lý thuyết (40 điểm)

- 20 câu concept ở trên (2 điểm/câu).

### Phần B — Code reading (20 điểm)

Đọc snippet tick loop + session map + decode packet — trả lời 4 câu về bug, thread, ownership.

### Phần C — Thiết kế (25 điểm)

Thiết kế kiến trúc server cho game top-down 200 CCU, 2 maps, persist inventory — diagram + paragraph.

### Phần D — Debug (15 điểm)

Một báo cáo lag spike: tick time 45ms → 120ms khi 150 players — liệt kê 5 hướng điều tra có thứ tự.

**Ngưỡng qua phase** (theo ROADMAP §8):

```
90–100% → Phase 16
75–89%  → Ôn topic yếu, rồi Phase 16
60–74%  → Học lại Phase 15
<60%    → Lặp Phase 15
```

## Checkpoint Rubric Reminder

| Tiêu chí | Dấu hiệu pass |
|----------|----------------|
| Authoritative | Giải thích được ai mutate world state |
| Tick | Fixed dt, tách I/O, cap catch-up |
| Session | Connection/session/entity tách layer |
| Protocol | Framing, validate, delta concept |
| Prediction | Predict movement only; reconcile flow |
| Scale/Persist | Async persist; shard khi đo được bottleneck |

## Yêu cầu trước Phase 16

- Hoàn thành ít nhất **7/10** coding exercises (tự nhận).
- Final test ≥ **75%** (tự chấm theo rubric).
- Có skeleton tick + protocol (dù minimal) trong notebook/project riêng.

## Lời giải

> **Không có trong file review này** — đề tự đánh giá, đối chiếu lại các lesson Phase 15 để kiểm tra.

## Bước tiếp theo

- **Bài 1, Phase 16** — Professional C++: Coding Standards & API Design.
- Hoặc **Project 13** — Mini Game Server (tick + sessions), xem `projects/README.md`.
- Hoặc Capstone nếu đã pass Phase 16 Professional Checkpoint, xem `projects/capstone/README.md`.
