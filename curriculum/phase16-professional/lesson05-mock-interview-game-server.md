# Bài 5 — Mock Interview: Game / Server Track

> Phase 16 · Professional C++ · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Trả lời phỏng vấn chuyên **game loop, ECS, memory pools, job systems, networking, tick rate, prediction, authority, scalability**.
2. Thiết kế high-level **multiplayer server** trong 30–45 phút.
3. Liên kết câu trả lời với Phase 14–15 và capstone milestones.
4. Tránh buzzword rỗng — mỗi claim gắn trade-off hoặc metric.
5. Hoàn tất preparation cho **Professional Checkpoint**.

## Điều kiện tiên quyết

- Phase 14–15.
- Phase 16 Bài 1–4.
- Phase 9–10 (concurrency, networking).

## Khái niệm

Game/Server interview khác Core ở chỗ:

- **Time** (tick, latency, bandwidth).
- **Trust** (client untrusted).
- **State** (authoritative vs predicted vs cosmetic).
- **Scale** (sharding, interest, async persist).

Answer template mở rộng:

```text
Constraints (CCU, genre, tick rate)
→ Architecture diagram verbal
→ Data flow (input/snapshot/persist)
→ Failure modes (cheat, lag, crash)
→ Metric you'd measure
```

## Mental Model

```text
Client intent → Server validate → Simulate tick → Snapshot → Client reconcile
                     ↑
              Session / shard / persist queue
```

## Mock Set D — Concept (25 phút, 10 câu)

1. Fixed vs variable timestep — client vs server?
2. ECS vs deep OOP hierarchy game objects — why ECS?
3. Object pool / memory pool — problem solved?
4. Job system vs thread pool — difference?
5. TCP vs UDP for real-time game — trade-off?
6. Authoritative server one sentence?
7. Client prediction vs interpolation?
8. Interest management why?
9. Where DB in tick loop — yes/no?
10. Shard by zone vs instance?

## Mock Set E — Design (40 phút)

**"Design authoritative server 100 player co-op dungeon instance"**

Deliverables (written):

- Process diagram (gateway? instance server?)
- Tick rate rationale
- Message types list (minimal)
- Cheat prevention 3 bullets
- Persist what on exit?

## Mock Set F — Code (35 phút)

### F1. Fixed tick loop skeleton (20 Hz)

Pseudocode or C++ — accumulate time, cap catch-up.

### F2. Encode `MoveInput` with seq + validate length

Manual binary or struct discipline.

### F3. Session map: conn_id → player_id on login/logout

No leak on disconnect.

## Ví dụ — Walkthrough E (outline)

- **Instance server** per dungeon — shard instance not zone.
- **20 Hz** simulate — action co-op enough; lower bandwidth than 60.
- **Messages**: Login, MoveInput, Snapshot, EntityDelta, Leave.
- **Cheat**: server sim movement cap; no client damage; rate limit packets.
- **Persist**: inventory, quest flag on instance clear — async queue.

## Common Mistakes (interview)

1. "Use UDP" without reliability plan for critical state.
2. No mention tick budget / profiling.
3. Client authoritative "for simplicity" in production design.
4. Forget reconnect/session.
5. Scale buzzword (Kubernetes) without stateful problem ack.

## Deep Dive — Advanced follow-ups

Interviewer có thể hỏi sâu:

| Follow-up | Hướng trả lời |
|-----------|----------------|
| Lag compensation | Server rewind hitbox — server only |
| Cross-zone travel | Handoff session + migrate entity blob |
| 1000 CCU one map | interest + delta + possibly split sub-zone |
| Crash recovery | RPO periodic save; replay log optional |

## Practice

### Level 1 — Basic (~5)

1. Tick 50 ms = ? Hz?
2. Input vs state packet?
3. Heartbeat purpose?
4. Delta snapshot needs?
5. AFK disconnect policy one line?

### Level 2 — Understanding (~5)

1. Answer Mock Set D fully in bullets.
2. Draw ECS storage EnTT-style sparse set benefit.
3. Job system merge point in tick?
4. Reconcile algorithm steps?
5. Bandwidth estimate variable list?

### Level 3 — Application (~3)

1. Write Mock Set E design doc 1 page.
2. Code F1 + F2 timed 25 min.
3. Whiteboard session lifecycle Phase 15 Bài 2.

### Level 4 — Challenge (~2)

1. 45 min full verbal design: open world 500 CCU 2 zones.
2. Compare your capstone architecture to Mock E — gap list.

### Level 5 — Expert Challenge

1. 2-hour combined Core + Game mock (Bài 4 + Bài 5) — sim Professional Checkpoint.

## SPOILER — Solutions

<details>
<summary>Xem outline</summary>

### D1
Server fixed authoritative; client may fixed/variable render but predict on fixed step matching server.

### D5
UDP low latency state; TCP or reliable channel for inventory/login; hybrid common.

### F1
See Phase 15 lesson 01 accumulate loop + cap 3 ticks.

</details>

## Debugging Challenge

Interviewer presents design: client sends position, server trusts, no tick loop. List 5 production failures — prioritize fix order.

## Quiz

1. Simulation thread vs network thread?
2. ack_seq purpose?
3. Pool allocator fragment problem?
4. Gateway single point — mitigation?
5. Professional Checkpoint gate location roadmap?

## Homework

1. Complete Mock Set E written design.
2. Record 15 min "explain my capstone architecture".
3. Schedule Professional Checkpoint (làm `review.md` của Phase 16).

## What You Should Remember

- Server simulates; client predicts movement only; measure tick and bandwidth.
- Session, protocol, scale, persist — four pillars interviewers probe.
- Design answers need numbers (Hz, CCU, ms budget).
- Capstone milestones = proof of this track — link explicitly in interview story.

## Next Lesson

Phase 16 Review + **Professional Checkpoint** — `review.md` (final gate before Capstone).
