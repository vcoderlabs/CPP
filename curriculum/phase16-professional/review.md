# Review Phase 16 — Professional C++ & Professional Checkpoint

> Review mode · **Không kèm lời giải** · **Professional Checkpoint** — cổng vào Capstone

## Mục tiêu review

Sau review và checkpoint này bạn phải:

1. Viết và review API C++ theo ownership/lifetime/thread discipline.
2. Nhận diện và refactor anti-pattern phổ biến.
3. Đọc được vertical slice thư viện OSS (fmt/spdlog/Catch2/EnTT/asio workflow).
4. Pass mock interview Core + Game/Server ở mức ≥75% rubric.
5. **Được phép** bắt đầu Capstone khi đạt ngưỡng checkpoint (xem `projects/capstone/README.md`).

## Tóm tắt phase

| Bài | Trọng tâm |
|-----|-----------|
| 1 | Coding standards, API design, headers lean |
| 2 | Anti-patterns catalogue BAD→GOOD |
| 3 | OSS workflow build→trace→modify→debug |
| 4 | Mock interview Core track |
| 5 | Mock interview Game/Server track |

Câu nhớ:

> Professional = correct C++ + readable teams + read others' code + communicate trade-offs under interview pressure.

## Mental Models Recap

### 1. API Contract

```text
ownership + lifetime + thread + errors documented at boundary
```

### 2. Anti-pattern → Idiom

```text
raw owning pointer → unique_ptr / Rule of 0
singleton → inject dependencies
god class → bounded modules
trust client → validate server-side
```

### 3. OSS Reading

```text
build → test → public API → one trace → small change
```

### 4. Interview Answer

```text
clarify → approach → implement → complexity → pitfalls → alternative
```

## Key Syntax Recap

```cpp
[[nodiscard]] std::unique_ptr<T> create();
void simulate(TickId t);  // @pre simulation thread only

// Anti-pattern fix
auto p = std::make_unique<Widget>();

// Catch2
TEST_CASE("name") { REQUIRE(f()); }

// fmt
auto s = fmt::format("tick={}", id);
```

## Common Mistakes Recap

1. Public API leak heavy includes.
2. Raw `new/delete` in gameplay code path.
3. Singleton thay DI — untestable.
4. Đọc OSS implementation trước khi build.
5. Interview: code trước clarify.
6. Game design interview: client authoritative.
7. Không pin dependency version CMake.
8. Catch-all swallow exceptions at wrong layer.
9. `return std::move(local)`.
10. Skip Professional Checkpoint → start capstone unprepared.

## 20 Concept Questions

1. Rule of 0 — when default special members OK?
2. `[[nodiscard]]` example use in server code?
3. Forward declaration reduces what cost?
4. PIMPL benefit and cost?
5. Interior mutability smell example?
6. AP raw pointer vs unique_ptr lifetime?
7. Why Singleton problematic for tests?
8. Send-under-lock anti-pattern fix?
9. fmt vs iostream for logging hot path?
10. Catch2 role in capstone CI?
11. EnTT sparse set vs vector of objects?
12. asio maps to which Phase 15 concern?
13. Vertical slice when reading spdlog?
14. Mock answer structure steps?
15. Amortized O(1) vector push_back explain?
16. Data race = UB — tool detection?
17. False sharing — one mitigation?
18. Authoritative vs prediction one-liner each?
19. Tick loop cap catch-up why?
20. Professional Checkpoint threshold in ROADMAP?

## 10 Coding Exercises

1. Refactor header: remove unnecessary includes via forward declare + pimpl.
2. Fix 5 BAD snippets from Bài 2 to GOOD.
3. Implement `scope_exit` or use RAII guard pattern.
4. Thread-safe queue + 2-thread test.
5. LRU cache O(1) get/put.
6. fmt custom type format + unit test.
7. FetchContent fmt + Catch2 minimal CMake project (3 OS doc).
8. EnTT: 5 entities, component view iterate.
9. Write 20-line tick loop 20 Hz with catch-up cap.
10. Session registry + heartbeat purge (from Phase 15 review).

## 5 Debugging Exercises

1. ASan heap-use-after-free disconnect path — hypothesize anti-pattern.
2. Incomplete Rule of 5 — identify missing special member.
3. Template error wall reading fmt — recovery strategy steps.
4. Deadlock two mutexes — fix lock order.
5. Client/server dt mismatch desync — locate and fix.

## 3 Challenge Exercises

1. **90-min Core mock**: 8 concept + LRU + thread queue.
2. **45-min Game design**: 100-player instance dungeon (written).
3. **Source-Reading Report draft**: one OSS library complete outline (Project 15).

## Professional Checkpoint — Final Gate

> Đây là checkpoint thứ tư trong ROADMAP §8 — **bắt buộc trước Capstone**.

### Phần A — Code Review (25 điểm)

Cho 2 đoạn code (server session + API header). Liệt kê findings theo severity: ownership, thread, API leak, anti-pattern.

### Phần B — Core Interview (25 điểm)

8 câu concept (Memory/STL/Move/Concurrency/Perf) — spoken or written bullets, chấm depth.

### Phần C — Game/Server Interview (25 điểm)

6 câu concept + mini design: tick authoritative server 50 CCU top-down.

### Phần D — OSS & Professional (25 điểm)

- Workflow 7 bước đọc OSS?
- Chọn 1 library: vai trò trong capstone + one trace file?
- Liệt kê 5 anti-patterns bạn sẽ tránh trong capstone?

**Tổng 100 điểm — ngưỡng ROADMAP §8:**

```
90–100% → Đủ điều kiện bắt đầu Capstone
75–89%  → Ôn weak areas, mock lại, rồi Capstone
60–74%  → Học lại Phase 16 (+ Phase yếu được flag)
<60%    → Lặp Phase 16 + targeted Phase review
```

### Checkpoint Rubric (chi tiết)

| Khu vực | Pass signal |
|---------|-------------|
| API/Standards | Ownership explicit; headers minimal |
| Anti-patterns | Identify ≥4/5 snippets |
| OSS | Build + trace articulation |
| Core interview | ≥6/8 concept pass |
| Game/Server | Authority + tick + session + no trust client |
| Communication | Trade-offs stated without buzzword |

## Timed Mock Schedule (gợi ý 1 tuần)

| Ngày | Hoạt động |
|------|-----------|
| 1 | Bài 1–2 review + refactor capstone headers |
| 2 | Bài 3 fmt vertical slice + notes |
| 3 | Bài 4 Mock Set A+B timed |
| 4 | Bài 3 EnTT or asio slice |
| 5 | Bài 5 Mock Set D+E |
| 6 | Full checkpoint practice test |
| 7 | Tự chấm full checkpoint → quyết định Capstone |

## Deliverables trước Capstone

- [ ] Capstone CMake skeleton thought through (M01 prep).
- [ ] Source-Reading Report outline ≥1 library.
- [ ] Anti-pattern personal checklist ≥10 items.
- [ ] Mock Core + Game average self-grade ≥3/4.
- [ ] Professional Checkpoint practice ≥75%.

## Yêu cầu Project 15 (optional parallel)

Source-Reading Report một OSS project — có thể nộp song song checkpoint; không thay checkpoint score.

## Lời giải

> **Không có trong file review này** — đề tự đánh giá theo checkpoint rubric ở trên.

## Bước tiếp theo

**Pass checkpoint →** đọc `projects/capstone/README.md`, làm milestones M01–M08.

**Chưa pass →** ôn lại bài yếu trong Phase 16 hoặc phase liên quan, làm lại mock set.
