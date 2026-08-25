# Bài 1 — Reasoning About Cost

> Phase 13 · Performance Engineering · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **Big-O asymptotic** vs **constant factors** thực tế trên hardware.
2. Ước lượng **chi phí allocation**, cache miss, virtual call, branch — order of magnitude.
3. Dùng **mental arithmetic** trước khi optimize: hot path ở đâu, gọi bao lần/frame?
4. Tránh **premature optimization** và **paper algorithm** thua impl đơn giản cache-friendly.
5. Liên kết cost model với **game tick budget** (16.6ms @ 60 FPS).

## Điều kiện tiên quyết

- Phase 6: Big-O, basic complexity.
- Phase 3: heap allocation, stack.
- Phase 11: compiler flags, basic timing.
- VS Code + Compiler Explorer (godbolt.org) khuyến khích.

## Khái niệm

**Asymptotic complexity** mô tả tăng trưởng khi N→∞. **Không** mô tả:

- Hidden constant ( `std::sort` vs `pdqsort` )
- Memory bandwidth bound vs CPU bound
- Small N crossover (O(n²) n nhỏ có thể nhanh hơn O(n log n) overhead)

### Order-of-magnitude cost (rule of thumb — không gospel)

| Operation | Rough relative cost |
|-----------|---------------------|
| Integer add/compare | 1× |
| L1 cache hit | ~4× add |
| L2 miss | ~10–20× |
| RAM miss | ~100–300× |
| `malloc` small | ~100–1000× (depends) |
| Mutex lock uncontended | tens–hundreds |
| Disk/network | millions+ |

**Allocation:** `new`/`vector::push_back` reallocate — không chỉ O(1) amortized trên paper nếu trigger copy + cache cold.

### Frame budget

```
60 FPS → 16.67 ms/frame total
       → gameplay sim maybe 4–8 ms
       → render GPU mostly separate but CPU submit cost exists
```

## Mental Model

```
for each entity (10000)           ← frequency × cost = total
    virtual update()              ← 10000 indirect calls
        map lookup O(log n)       ← × constant big
        allocate string           ← heap storm
```

**Cost reasoning workflow:**

1. **Measure** (Phase 13 bài 5–6) — don't guess.
2. Identify **hot loop** — profiler top functions.
3. Estimate **calls × cost** — back-of-envelope.
4. Change **algorithm or data layout** — then re-measure.

## Syntax

### Rough timing (chrono — not benchmark yet)

```cpp
#include <chrono>
#include <iostream>

int main() {
    auto t0 = std::chrono::steady_clock::now();
    volatile std::size_t sum = 0;
    for (int i = 0; i < 10'000'000; ++i) sum += i;
    auto t1 = std::chrono::steady_clock::now();
    std::cout << std::chrono::duration<double, std::milli>(t1 - t0).count() << " ms\n";
}
```

**Build:**

```bash
# Release flags CRITICAL for perf reasoning
clang++ -std=c++17 -O2 -DNDEBUG -o cost_demo cost_demo.cpp && ./cost_demo
# Windows MSVC: cl /O2 /DNDEBUG ...
```

Debug `-O0` **không** dùng để kết luận production perf.

## Ví dụ 1 — Beginner

O(n) vs O(n²) crossover:

```cpp
// n=100: nested loop 10k iter — feels instant
// n=100000: 10^10 iter — unusable
```

Big-O warns; constant + hardware decides break-even.

## Ví dụ 2 — Real World

Game server tick: 2000 players × 50 μs logic = 100 ms → **cannot** 20 Hz authoritative.

Fix: spatial partition, sleep distant AI, batch — **frequency × cost**.

## Ví dụ 3 — Common Mistake

**Sai:** chọn `unordered_map` mọi nơi vì "O(1)" — hash + cache miss thua `vector` linear scan n=20.

**Sai:** optimize hash function khi 90% time trong GPU driver — wrong layer.

## Ví dụ 4 — Professional

**Roofline model** (conceptual): min(compute peak, bandwidth peak). Matrix multiply bandwidth-bound on large N.

Use Compiler Explorer: same loop `-O0` vs `-O2` vs `-O3 -march=native` — see vectorization preview (bài 7).

## Common Mistakes

1. **Debug build** perf conclusions.
2. Ignore **allocation** in inner loop.
3. Big-O only — **no measurement**.
4. Micro-opt cold path 0.01% CPU.
5. Compare algorithms **different input sizes** unfair.

## Deep Dive

### Amortized vs worst-case

`vector::push_back` amortized O(1); single push O(n) reallocate — spikes frame hitch.

### Little's law (server preview)

Concurrency understanding — Phase 15 ties queue depth to latency.

## Practice

### Level 1 — Basic (~5)

**L1.1** 60 FPS ms budget?

**L1.2** O(1) hash vs O(n) scan n=10 — guess winner?

**L1.3** `-O0` vs `-O2` — why differ?

**L1.4** Allocation trong loop 1M — concern?

**L1.5** Frequency × cost formula?

### Level 2 — Understanding (~5)

**L2.1** Asymptotic equal, constant differs — example?

**L2.2** Virtual call cost order vs L1 hit?

**L2.3** Amortized O(1) spike example?

**L2.4** CPU bound vs memory bound symptom?

**L2.5** Premature optimization quote — meaning?

### Level 3 — Application (~3)

**L3.1** Estimate 5000 entities × 200 ns update — within 8ms?

**L3.2** Profile sketch: top 3 hypotheses slow frame.

**L3.3** Replace `map` with sorted `vector` n=100 — when win?

### Level 4 — Challenge (~2)

**L4.1** Spreadsheet tick budget 20 systems — allocate ms.

**L4.2** godbolt: loop sum compiler asm `-O2`.

### Level 5 — Expert Challenge

**L5.1** Argue algorithm A vs B with measured crossover n.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
~16.67 ms total frame (all work) @ 60 FPS.

### L3.1
5000 × 200ns = 1e6 ns = 1 ms — OK within 8 ms sim slice.

### L2.5
Knuth: measure hot paths first; don't optimize blindly early.

**Better version:** Always Release + profiler before changing code.

</details>

## Debugging Challenge

Dev says "sort is slow" — tests in Debug, n=1e6, uses `std::endl` logging each compare.

1. Issues list? 2. Proper next step?

<details>
<summary>SPOILER — Debugging</summary>

1. Debug -O0, I/O flush, maybe wrong container copies.
2. Release build, benchmark harness (bài 5), profiler (bài 6).

</details>

## Quiz

1. Big-O vs constant factors?
2. Frame budget 60 FPS?
3. Why Release for perf?
4. Frequency × cost?
5. Premature optimization trap?

## Homework

1. chrono 3 loops different n — plot rough time (spreadsheet).
2. One godbolt screenshot `-O0` vs `-O2` same file.
3. Estimate your target game sim ms budget breakdown.

## What You Should Remember

- **Measure** on Release; Big-O is not whole story.
- **Frequency × cost** drives frame budget.
- **Allocation + cache** often beat algorithm trivia.
- Hot path first — profiler confirms.
- Phase 13 builds **discipline**, not tricks.

## Next Lesson

**Bài 2 — Cache Locality & False Sharing**
