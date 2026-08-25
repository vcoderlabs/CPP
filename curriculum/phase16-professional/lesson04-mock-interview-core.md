# Bài 4 — Mock Interview: Core C++ Track

> Phase 16 · Professional C++ · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Luyện trả lời **ngắn, có cấu trúc** câu hỏi phỏng vấn Core C++.
2. Viết code **whiteboard-friendly** trên VS Code/local — không phụ thuộc IDE magic.
3. Cover: Memory, STL, OOP, Templates, Move, Concurrency, Performance, Architecture.
4. Tự chấm theo rubric clarity / correctness / depth / trade-offs.
5. Xác định gap trước Professional Checkpoint.

## Điều kiện tiên quyết

- Phase 1–13 hoàn thành (hoặc review gần đủ).
- Phase 16 Bài 1–3.

## Khái niệm

Mock interview format curriculum:

```text
Question → Time box → Your answer (speak/write) → Self-rubric → Model answer outline (spoiler)
```

Mục tiêu không phải thuộc đáp án — là **thể hiện tư duy compiler + memory + trade-offs**.

## Mental Model — Answer structure

```text
1. Clarify constraints (size, C++ version, thread count)
2. High-level approach (1–2 câu)
3. Key implementation points
4. Complexity / memory / pitfalls
5. Alternative (nếu còn thời gian)
```

## Syntax — Topics map

| Domain | Sample topics |
|--------|----------------|
| Memory | RAII, Rule of 0/5, smart pointers, alignment |
| STL | vector growth, map vs unordered_map, iterator invalidation |
| OOP | composition vs inheritance, virtual cost |
| Templates | deduction, SFINAE vs concepts, specialization |
| Move | value categories, std::move misuse |
| Concurrency | mutex vs atomic, deadlock, thread pool |
| Performance | cache, AoS/SoA, benchmark discipline |
| Architecture | layered vs ECS, dependency direction |

## Mock Set A — Concept (20 phút, 8 câu)

1. Stack vs heap — lifetime và ai free?
2. `unique_ptr` vs `shared_ptr` — khi nào, cycle?
3. Iterator invalidation `vector::insert` giữa?
4. Virtual function cost — what compiler does?
5. `std::move` có move không?
6. Data race definition — UB?
7. False sharing là gì?
8. Big-O `unordered_map` average vs worst?

**Time box**: 2–3 phút/câu spoken hoặc bullet written.

## Mock Set B — Code (45 phút, 4 bài)

### B1. Implement `scope_exit` mini (RAII)

Yêu cầu: gọi lambda on destructor; không copy; move OK.

### B2. LRU cache skeleton

`get`, `put`, O(1) average — hint: list + unordered_map.

### B3. Thread-safe queue

`push`, `pop` blocking — mutex + condition_variable.

### B4. Move-only buffer type

Rule of 5 zero hoặc implement move; no copy.

## Mock Set C — System design lite (25 phút)

**"Design in-memory key-value store API C++"**

Cover: thread-safety option, persistence optional, error handling, public API signatures.

## Ví dụ — Sample question walkthrough

**Q: Vì sao `vector` push_back amortized O(1)?**

Answer outline:

- Hầu hết O(1) ghi cuối.
- Thỉnh thoảng reallocate geometric growth → copy/move elements.
- Aggregate n insert → O(n) total → amortized O(1) per push.
- Pitfall: invalidate iterators on reallocate.

## Common Mistakes (interview)

1. Không hỏi lại constraints.
2. Nhảy code không nói approach.
3. Nói "thread-safe" không nói cơ chế.
4. Quên edge case (empty, null, overflow).
5. Không mention trade-offs.

## Deep Dive — Rubric self-grade

| Score | Meaning |
|-------|---------|
| 4 | Correct + trade-offs + pitfalls unprompted |
| 3 | Correct, minor hint needed |
| 2 | Partial / wrong complexity |
| 1 | Stuck / wrong core concept |

Target mock average ≥ 3.0 trước checkpoint.

## Practice

### Level 1 — Basic (~5)

1. Rule of 0 one-liner?
2. `map` vs `unordered_map` ordered property?
3. lvalue vs rvalue intuitive?
4. `lock_guard` vs `unique_lock`?
5. Cache locality AoS vs SoA one sentence?

### Level 2 — Understanding (~5)

1. Trả lời Mock Set A câu 5–6 chi tiết.
2. Sketch LRU data structures.
3. Why delete copy on thread-safe type?
4. SFINAE vs concepts interview answer?
5. Virtual dispatch when not to use?

### Level 3 — Application (~3)

1. Code B1 scope_exit trong 15 phút.
2. Code B3 thread-safe queue + test 2 threads.
3. Record yourself 5 phút trả lời câu RAII.

### Level 4 — Challenge (~2)

1. LRU full implementation + complexity proof sketch.
2. Design KV store 10 phút written doc.

### Level 5 — Expert Challenge

1. Full 90 phút mock: Set A + B + C không notes.

## SPOILER — Solutions

<details>
<summary>Xem outline đáp án</summary>

### B1 scope_exit
```cpp
template<typename F>
class scope_exit {
    F f_;
    bool active_{true};
public:
    explicit scope_exit(F f) : f_(std::move(f)) {}
    scope_exit(scope_exit&& o) noexcept : f_(std::move(o.f_)), active_(o.active_) { o.active_ = false; }
    ~scope_exit() { if (active_) f_(); }
    scope_exit(const scope_exit&) = delete;
};
```

### B2 LRU
`list<pair<key,val>>` order + `unordered_map<key, list::iterator>`.

### Mock Set A — quick
5: move = cast rvalue ref, actual move at ctor assign.
6: concurrent write at least one non-atomic without sync = data race = UB.

</details>

## Debugging Challenge

Interviewer gives buggy move ctor self-assignment. Identify Rule of 5 gap — live fix.

## Quiz

1. Amortized meaning?
2. Iterator invalidation on `deque`?
3. `memory_order_acquire` one use?
4. Template deduction failure example?
5. When composition beats inheritance?

## Homework

1. Complete Mock Set B all four timed.
2. Flashcard 30 concepts Phase 1–13.
3. Tự làm lại Mock Set CORE round 2, timed, không xem lại đáp án trước.

## What You Should Remember

- Clarify → approach → code → complexity → pitfalls.
- Core interview = memory + STL + concurrency + measured performance.
- Timed practice beats passive re-read.
- Gap list drives final review before checkpoint.

## Next Lesson

`lesson05-mock-interview-game-server.md` — Game/Server track interview.
