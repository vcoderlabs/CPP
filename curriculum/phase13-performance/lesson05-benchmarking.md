# Bài 5 — Benchmarking Discipline

> Phase 13 · Performance Engineering · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Viết microbenchmark **đáng tin** — warmup, multiple iterations, statistics.
2. Tránh pitfalls: dead code elimination, clock resolution, noisy laptop, unfair compare.
3. Dùng **Google Benchmark** hoặc minimal harness tự viết có kỷ luật.
4. Báo cáo **median / percentiles**, không chỉ mean một lần chạy.
5. Tích hợp benchmark vào VS Code / CMake (Phase 11).

## Điều kiện tiên quyết

- Phase 11: CMake, Release/Debug configs.
- Phase 13 bài 1: cost reasoning.
- `<chrono>`, basic statistics.
- VS Code + C++17.

## Khái niệm

**Bad benchmark:**

```cpp
auto t0 = now();
foo();  // compiler deletes foo if result unused
auto t1 = now();
```

**Good benchmark habits:**

| Rule | Why |
|------|-----|
| Release `-O2`/`-O3` `-DNDEBUG` | matches ship |
| Warmup runs | cache, freq boost settle |
| Many iterations | reduce timer noise |
| Prevent DCE | `DoNotOptimize` / `volatile` / consume result |
| Same input/work | fair compare |
| Pin CPU freq (optional) | reduce turbo variance |
| Report distribution | mean misleading |

## Mental Model

```
Run 1 (cold cache) ── outlier high
Runs 2-50 ── cluster
Report: median, p95, stddev
Compare A vs B only if CI non-overlap rough
```

## Syntax

### Minimal harness pattern

```cpp
#include <chrono>
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>

template<typename Fn>
double benchMs(Fn fn, int warmup, int iters) {
    for (int i = 0; i < warmup; ++i) fn();
    std::vector<double> samples;
    samples.reserve(iters);
    for (int i = 0; i < iters; ++i) {
        auto t0 = std::chrono::steady_clock::now();
        fn();
        auto t1 = std::chrono::steady_clock::now();
        samples.push_back(std::chrono::duration<double, std::milli>(t1 - t0).count());
    }
    std::sort(samples.begin(), samples.end());
    return samples[samples.size() / 2]; // median
}

int main() {
    volatile std::size_t sink = 0;
    auto ms = benchMs([&] {
        for (int i = 0; i < 1'000'000; ++i) sink += i;
    }, 3, 30);
    std::cout << "median ms: " << ms << '\n';
}
```

### Google Benchmark sketch (CMake FetchContent)

```cpp
#include <benchmark/benchmark.h>
static void BM_Sort(benchmark::State& state) {
    std::vector<int> v(state.range(0));
    for (auto _ : state) {
        std::iota(v.begin(), v.end(), 0);
        std::sort(v.begin(), v.end());
        benchmark::DoNotOptimize(v.data());
    }
}
BENCHMARK(BM_Sort)->Range(8, 8<<10);
BENCHMARK_MAIN();
```

## Ví dụ 1 — Beginner

Compare `endl` vs `'\n'` — I/O benchmark useless for game sim — **benchmark what matters**.

## Ví dụ 2 — Real World

AoS vs SoA (bài 3) — same n, same dt, 30 median runs, tabulate.

## Ví dụ 3 — Common Mistake

**Sai:** benchmark Debug proves Release change.

**Sai:** one run 42ms vs 43ms declare victory.

**Sai:** change two variables at once (algorithm + layout).

## Ví dụ 4 — Professional

CI nightly benchmark regression — store history, alert >5% regression (advanced Phase 16).

Use `std::chrono` high_resolution not wall_clock (system time adjust).

## Common Mistakes

1. **DCE** eliminates "benchmarked" code.
2. **I/O** inside timed region.
3. **Allocation** outside loop counted unfair when comparing in-loop alloc.
4. Laptop on battery **turbo** variance.
5. **Small n** noise dominates — scale until measurable.

## Deep Dive

### Statistical significance brief

Two medians close — need more runs or larger workload.

### Benchmark vs profile

Benchmark answers "which faster isolated"; profile answers "where time goes whole app" (bài 6).

## Practice

### Level 1 — Basic (~5)

**L1.1** Why Release?

**L1.2** Warmup purpose?

**L1.3** DCE problem?

**L1.4** Median vs mean noisy data?

**L1.5** Change one variable rule?

### Level 2 — Understanding (~5)

**L2.1** steady_clock vs system_clock?

**L2.2** DoNotOptimize role?

**L2.3** Range benchmark parameter?

**L2.4** Micro vs macro benchmark?

**L2.5** When benchmark misleading?

### Level 3 — Application (~3)

**L3.1** Harness median 30 runs sort 100k.

**L3.2** AoS vs SoA fair benchmark report table.

**L3.3** CMake target `bench` Release separate.

### Level 4 — Challenge (~2)

**L4.1** Integrate Google Benchmark FetchContent.

**L4.2** Automate CSV output plot.

### Level 5 — Expert Challenge

**L5.1** Design regression threshold policy team doc.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.3
Compiler removes code with no observable side effect — timing empty loop.

### L3.2
Same n, warmup 5, iters 50, report median+p95 both layouts.

**Better version:** Google Benchmark + perf counters optional advanced.

</details>

## Debugging Challenge

Benchmark shows 0ms always — loop optimized away.

1. Fix? 2. Verify asm?

<details>
<summary>SPOILER — Debugging</summary>

1. Accumulate to volatile sink or benchmark::DoNotOptimize.
2. godbolt see loop body present Release.

</details>

## Quiz

1. Release flags why?
2. Warmup?
3. DCE?
4. Report median why?
5. Benchmark vs profile?

## Homework

1. Full AoS/SoA benchmark report median+p95.
2. Add Google Benchmark one target CMake.
3. Document laptop benchmark caveats 5 bullets.

## What You Should Remember

- **Release**, warmup, many runs, **median**.
- Prevent **DCE**; fair single-variable compare.
- Microbench **isolated**; validate in **profiler** context.
- Noise normal — statistics not one-shot.
- CMake **`bench`** target discipline.

## Next Lesson

**Bài 6 — Profiling Workflow (Win/macOS/Linux)**
