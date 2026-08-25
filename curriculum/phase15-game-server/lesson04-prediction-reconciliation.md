# Bài 4 — Client Prediction & Server Reconciliation

> Phase 15 · Game Server · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu **client-side prediction** giảm cảm giác latency thế nào.
2. Implement **server reconciliation** khi authoritative state lệch prediction.
3. Dùng **input sequence number** và snapshot history trên server.
4. Phân biệt prediction phù hợp (movement) vs không phù hợp (loot roll).
5. Tránh visual jitter và exploit rewind.

## Điều kiện tiên quyết

- Phase 15 Bài 1–3: tick loop, sessions, protocol với `tick_seq`.
- Phase 14: client game loop.
- Hiểu latency RTT cơ bản (Phase 10).

## Khái niệm

**Latency**: client thấy input ngay, server nhận sau ~RTT/2, phản hồi lại sau ~RTT. Không prediction → character "trễ" một nhịp.

**Client prediction**: client apply input locally ngay (dùng cùng simulate code hoặc xấp xỉ).

**Server reconciliation**: khi snapshot authoritative đến, so sánh vị trí predicted vs server; nếu lệch → **rewind** về server state, **replay** input chưa xác nhận.

```text
Client timeline:
  input₁ → predict → input₂ → predict → snapshot(server @ tick 10) arrives
                                              → snap to server pos
                                              → replay input₁₁, input₁₂...
```

Server **không** prediction client state — server luôn authoritative (Bài 1).

## Mental Model

```text
        CLIENT                              SERVER
Predicted pos ──(local sim)──▶         Authoritative pos
     │                                        │
     │  MoveInput(seq=5) ────────────────────▶│ apply @ tick 5
     │                                        │
     │◀──────── Snapshot tick 5, pos=(10,3) ──│
     │                                        │
Reconcile: if predicted (10.2,3.1) vs (10,3) │
  → set pos (10,3), replay inputs seq>5      │
```

Input buffer client: ring buffer `inputs[seq % N]`. Server history: last K snapshots hoặc input log cho anti-cheat audit.

## Syntax

Client-side (conceptual):

```cpp
struct PendingInput {
    std::uint32_t seq;
    MoveInput input;
};

std::deque<PendingInput> pending_inputs;
Transform predicted_transform;

void on_local_input(const MoveInput& in) {
    const auto seq = next_seq_++;
    pending_inputs.push_back({seq, in});
    apply_move(predicted_transform, in, kClientDt);
    send_to_server({seq, in});
}

void on_server_snapshot(std::uint32_t ack_seq, Transform authoritative) {
    predicted_transform = authoritative;
    while (!pending_inputs.empty() && pending_inputs.front().seq <= ack_seq) {
        pending_inputs.pop_front();
    }
    for (const auto& p : pending_inputs) {
        apply_move(predicted_transform, p.input, kClientDt);
    }
}
```

`ack_seq`: server xác nhận đã xử lý input tới seq nào.

## Ví dụ 1 — Beginner

Không prediction — chỉ render vị trí server gửi:

```cpp
Transform display = server_transform;  // cập nhật khi packet đến
```

Đơn giản, đúng, nhưng cảm giác lag với RTT 100ms+.

## Ví dụ 2 — Real World

Movement prediction + reconciliation cho top-down game:

- Client và server dùng **cùng** `apply_move()` (shared lib hoặc duplicate tested).
- Speed cap server-side validate mỗi input.
- Snapshot 20 Hz, client render 60 Hz interpolate giữa snapshots (interpolation ≠ prediction).

## Ví dụ 3 — Common Mistake

```cpp
// Client tự cộng HP khi đánh trúng
if (local_hit_detection(enemy)) {
    enemy.hp -= 10;
    send(DamageEvent{enemy.id, 10});
}
```

- Hit detection authoritative phải ở server.
- Client prediction cho **cosmetic** hoặc **movement** — không cho outcome combat/loot.
- Exploit: client gửi DamageEvent liên tục.

## Ví dụ 4 — Professional

Server lag compensation (conceptual — FPS): rewind hitbox theo latency shooter — **khác** client movement prediction; chỉ server có history buffer; vẫn authoritative.

Game server tick-based thường:
- Movement prediction client-side.
- Ability hit server-side tại tick nhận input, có thể tolerance position tại tick đó.

Document rõ cái gì predicted, cái gì không.

## Common Mistakes

1. Predict loot/inventory changes.
2. Replay input sau reconcile dùng sai `dt`.
3. Không giới hạn pending input queue → memory + desync lớn.
4. Shared simulate code diverge client/server build.
5. Smooth correction quá chậm → rubber banding; quá nhanh → jitter.

## Deep Dive

### 1. Correction blending

Thay vì snap cứng: `lerp(predicted, authoritative, alpha)` trong vài frame — chỉ visual, logic vẫn reconcile hard.

### 2. Input cap

Max pending inputs = RTT/tick + margin; drop hoặc merge input cũ.

### 3. Determinism

Replay cần simulate deterministic — tránh float khác biệt client/server; fixed-point hoặc same compiler flags cho shared lib.

## Practice

### Level 1 — Basic (~5)

1. Prediction giải quyết vấn đề UX gì?
2. Reconciliation trigger khi nào?
3. `ack_seq` nghĩa là gì?
4. Loot có nên predict không? Vì sao?
5. Authoritative ai — client hay server?

### Level 2 — Understanding (~5)

1. Vẽ timeline RTT 100ms, tick 50ms — bao nhiêu input chưa ack?
2. Vì sao cần replay sau snap?
3. Interpolation vs prediction?
4. Khi nào rubber banding xảy ra?
5. Shared simulation code deploy thế nào?

### Level 3 — Application (~3)

1. Implement client buffer + reconcile pseudo-code hoàn chỉnh.
2. Server gửi `Snapshot{ack_seq, transform}` — wire format.
3. Test: inject server pos lệch 2m — quan sát replay correction.

### Level 4 — Challenge (~2)

1. Thiết kế policy khi lệch > threshold (teleport cheat vs network glitch).
2. Merge duplicate move inputs cùng tick.

### Level 5 — Expert Challenge

1. So sánh GGPO rollback (fighting games) vs MMO movement prediction — khác fundamental thế nào?

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 2 — Bài 1
RTT 100ms, tick 50ms → ~2 tick one-way; pending thường 2–4 inputs tùy pipeline.

### Level 4 — Bài 1
Lệch nhỏ: reconcile. Lệch lớn đột ngột: flag cheat / rubber band hard snap + log.

</details>

## Debugging Challenge

Client replay dùng `kClientDt = 1/60` nhưng server tick 20 Hz (`0.05s`). Predicted luôn lệch dần. Giải thích và fix.

## Quiz

1. Server có chạy client prediction không?
2. Input seq monotonic — server reject out-of-order thế nào?
3. Hit detection nên ở đâu?
4. Cosmetic prediction example?
5. Determinism ảnh hưởng replay thế nào?

## Homework

1. Prototype console: client predict + server mock trả snapshot delayed.
2. Viết bảng: systems trong game bạn — cái nào predict/reconcile/interpolate.
3. Đọc "Source Multiplayer Networking" overview (conceptual).

## What You Should Remember

- Predict input feel; server decides truth.
- Reconcile = snap + replay unacked inputs.
- Never predict economic/combat outcomes client-side.
- Shared sim code + seq numbers + cap pending = professional baseline.

## Next Lesson

`lesson05-scalability-patterns.md` — sharding, worker pools, load distribution (conceptual).
