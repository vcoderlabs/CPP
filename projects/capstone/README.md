# Capstone — Mini MMORPG-style Server

> **Outline only** — không có full implementation dump.  
> Làm tuần tự từng milestone (M01 → M08) bên dưới, không nhảy cóc.

## Tổng quan

Capstone tích hợp toàn bộ curriculum: Modern C++, CMake, STL, DSA, memory, networking, multithreading, serialization, logging, persistence touchpoint, testing, profiling, architecture.

**Genre mục tiêu:** MMORPG-style **lite** — nhiều client TCP, world authoritative tick, player/NPC entity, save/load cơ bản, không yêu cầu client 3D (console/text client hoặc test harness đủ).

## Prerequisites (phases)

| Phase | Nội dung capstone dùng |
|-------|-------------------------|
| 0–1 | Toolchain, C++ core, build/run/debug |
| 2–3 | OOP, RAII, smart pointers |
| 4–5 | STL containers, move semantics |
| 6 | DSA — spatial/grid, queues |
| 7–8 | Templates, lambdas, modern syntax |
| 9 | Thread pool, concurrency |
| 10 | TCP, protocol, multi-client |
| 11 | CMake multi-module, Catch2, sanitizers |
| 12 | Layered architecture |
| 13 | Profiling, data-oriented fixes |
| 14 | Game loop, ECS-lite |
| 15 | Tick, session, protocol, scale/persist concepts |
| 16 | Standards, testing discipline, **Professional Checkpoint passed** |

**Gate:** Professional Checkpoint (Phase 16 review) ≥75% trước khi bắt đầu M01.

## Architecture sketch (conceptual)

```text
                    ┌─────────────────────┐
                    │   Client(s) / Bot   │
                    │  (TCP + protocol)   │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   Network Layer     │
                    │  accept/poll/enqueue│
                    └──────────┬──────────┘
                               │ InputEvents
                    ┌──────────▼──────────┐
                    │  Simulation Core    │
                    │  tick loop 20 Hz    │
                    │  ECS-lite world     │
                    └──────────┬──────────┘
                               │ Snapshots
                    ┌──────────▼──────────┐
                    │  Session / Player   │
                    │  registry, auth     │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
     ┌────────▼────────┐ ┌─────▼─────┐ ┌───────▼────────┐
     │  Protocol/Codec │ │ Thread    │ │ Persist Queue  │
     │  encode/decode  │ │ Pool/Jobs │ │ (async save)   │
     └─────────────────┘ └───────────┘ └────────────────┘

Cross-cutting: logging (spdlog/fmt), config, tests (Catch2)
```

### Module gợi ý (CMake targets)

| Module | Trách nhiệm |
|--------|-------------|
| `common` | Types, logging wrapper, config, errors |
| `net` | Connection, socket RAII, message framing |
| `protocol` | Message types, encode/decode |
| `sim` | World, ECS-lite, tick loop |
| `server` | Glue: session, main, threads |
| `persist` | Save/load interface + file/SQLite impl |
| `tests` | Unit + integration tests |

Không bắt buộc tên y hệt — giữ **dependency direction**: `server` → `sim`, `net`, `protocol`; không `sim` → `net`.

## Milestones M01–M08 (goals only)

### M01 — Project Skeleton

**Goal:** Repo build được trên Windows/macOS/Linux; logging; config file; Catch2 chạy `ctest`.

**Done when:**

- CMake multi-target layout
- `main` in `server` log "server starting"
- Config: tick rate, port, log level
- ≥1 smoke test pass
- Sanitizer build documented (optional CI script)

**Không làm:** gameplay, networking phức tạp.

---

### M02 — Core Data Model (ECS-lite)

**Goal:** Entity/component storage cho Player, NPC, Transform, Velocity (tối thiểu).

**Done when:**

- `registry` hoặc EnTT integration
- Spawn/despawn entity
- System `movement` deterministic fixed dt
- Unit test: entity count, component add/remove

**Không làm:** network sync.

---

### M03 — Networking Layer

**Goal:** TCP server accept nhiều connection; non-blocking hoặc thread pump; disconnect clean.

**Done when:**

- Listen configurable port
- ≥2 client (bot) connect đồng thời
- RAII socket; no leak on disconnect (Valgrind/ASan clean)
- Enqueue raw bytes hoặc framed packets tới sim queue

**Không làm:** full auth production.

---

### M04 — Protocol & Serialization

**Goal:** Wire protocol versioned; message types: Hello, MoveInput, Snapshot (minimal fields).

**Done when:**

- Header: magic, version, type, length
- Round-trip encode/decode tests
- Reject oversize/malformed packet
- Bot gửi MoveInput; server log parse OK

**Không làm:** delta compression full (M08 có thể tối ưu).

---

### M05 — Tick Loop & Authoritative Simulation

**Goal:** Fixed timestep (vd. 20 Hz); server apply input → simulate → không trust client position.

**Done when:**

- Accumulator loop + catch-up cap
- Input queue drained per tick
- Movement authoritative + speed cap
- Metric log: avg/max tick ms

**Không làm:** client prediction (extension ROADMAP M10).

---

### M06 — Session & World State Management

**Goal:** Login/join flow; map conn ↔ player entity; broadcast snapshot tới clients.

**Done when:**

- Session states: Connecting → InWorld → Disconnect
- Heartbeat / idle timeout
- Broadcast position (full snapshot OK cho capstone giai đoạn này)
- Grace disconnect optional

**Không làm:** cross-shard migration.

---

### M07 — Persistence Touchpoint

**Goal:** Save/load player durable state (inventory stub, level, position optional).

**Done when:**

- Async persist queue — **không block tick**
- JSON file hoặc SQLite — atomic write
- Login load before spawn; logout flush
- Test: save → restart server → load

**Không làm:** full DB schema design, migrations phức tạp.

---

### M08 — Performance Pass

**Goal:** Profile tick + network path; áp dụng fix **có số đo** (Phase 13 discipline).

**Done when:**

- Baseline benchmark: N bot clients, tick time, bytes/tick
- ≥1 improvement measured (delta snapshot, interest grid, pool buffer, SoA, v.v.)
- Document before/after table
- No regression correctness tests

**Không làm:** rewrite toàn bộ kiến trúc without metric.

---

## Extensions (ROADMAP M09–M10 — sau M08)

Không thuộc outline bắt buộc M01–M08; chọn một khi core ổn:

- Client prediction + reconciliation prototype
- Basic matchmaking queue
- Horizontal sharding prototype (2 zone processes)

## Testing strategy (cross-milestone)

| Layer | Tool |
|-------|------|
| Unit | Catch2 — codec, session, ECS |
| Integration | Bot client connects + move + receive snapshot |
| Stress | N simulated clients (script/bot) |
| Safety | ASan/TSan builds on macOS/Linux; MSVC ASan Windows |
| Perf | Manual timer / platform profiler — M08 |

## Suggested dependencies (optional)

- **fmt** — formatting
- **spdlog** — logging
- **Catch2** — tests
- **EnTT** — ECS (hoặc ECS-lite tự viết Phase 14)
- **asio** — networking (hoặc BSD sockets Phase 10)

Pin versions trong CMake `FetchContent`.

## Directory layout (khi implement — tạo dần theo milestone)

```text
projects/capstone/
├── README.md                 # file này
├── CMakeLists.txt            # M01
├── config/
│   └── server.example.toml
├── src/
│   ├── common/
│   ├── net/
│   ├── protocol/
│   ├── sim/
│   ├── persist/
│   └── server/
├── tests/
├── tools/                    # bot client — M03+
└── docs/
    ├── architecture.md       # cập nhật mỗi milestone
    └── protocol.md           # M04
```

Code **không** được dump sẵn — tự làm từng milestone theo trình tự: Goal → Architecture → Tasks → Implementation → Test → Review.

## Success criteria (capstone complete core M01–M08)

1. Server chạy 20 Hz authoritative với ≥10 bot clients 5 phút không crash.
2. Protocol có test round-trip; malformed packet rejected.
3. Session join/leave; snapshot broadcast.
4. Player save/load survive server restart.
5. M08 có metric before/after documented.
6. Sanitizer-clean trên ít nhất một platform.

## Cách bắt đầu

Đi qua từng milestone **M01 → M08** lần lượt, mỗi milestone theo trình tự:
Goal → Architecture → Tasks → Implementation → Test → Review.

## Related curriculum

- Phase 15 lessons — trực tiếp map M04–M07
- Phase 14 — ECS M02
- Phase 10 — TCP M03
- Phase 16 — quality gate trước M01
