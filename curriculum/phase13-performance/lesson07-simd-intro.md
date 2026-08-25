# Bài 7 — SIMD Intro (Conceptual)

> Phase 13 · Performance Engineering · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích **SIMD**: Single Instruction Multiple Data — vector lanes.
2. Nhận khi **compiler auto-vectorize** vs cần intrinsics/manual.
3. Viết loop **SIMD-friendly**: contiguous, aligned, minimal branches, SoA.
4. Dùng **`#pragma omp simd`** / `-Rpass=loop-vectorize` (Clang) để inspect.
5. Biết giới hạn — đừng SIMD hóa sớm trước algorithm/layout fix.

## Điều kiện tiên quyết

- Phase 13 bài 2–3: cache, SoA.
- Phase 13 bài 5–6: measure, profile.
- Basic IEEE float layout.
- VS Code + Clang/GCC/MSVC AVX support varies by CPU.

## Khái niệm

CPU SIMD registers (SSE/AVX/NEON) hold **multiple scalars**:

```
AVX256 float register: [ f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 ]
one add instruction → 8 floats parallel
```

**Auto-vectorization:** compiler transforms loop → SIMD instructions at `-O2`/`-O3`.

Requirements (ideal):

- Count known or large trip count
- No data-dependent branches in loop
- Contiguous memory (`float*`, SoA)
- Alignment helps not always required
- No pointer aliasing issues (`restrict`/`-fno-strict-aliasing` — know rule)

## Mental Model

```
Scalar loop 8M adds     → 8M add instructions
Vectorized width 8      → ~1M vector add instructions (+ overhead)
Memory bound before SIMD saturated — fix layout first
```

## Syntax

### Compiler vectorization report (Clang)

```bash
clang++ -std=c++17 -O3 -Rpass=loop-vectorize -Rpass-analysis=loop-vectorize -o simddemo simddemo.cpp
```

### Simple SIMD-friendly loop

```cpp
void saxpy(float a, const float* x, const float* y, float* out, std::size_t n) {
    for (std::size_t i = 0; i < n; ++i)
        out[i] = a * x[i] + y[i];
}
```

SoA positions — separate `x[]`, `y[]` arrays.

### Explicit intrinsics (awareness — optional)

```cpp
#if defined(__AVX__)
#include <immintrin.h>
// __m256 va = _mm256_loadu_ps(&x[i]);
#endif
```

Prefer maintain **scalar + auto-vec** until profile proves need intrinsics.

### OpenMP SIMD hint

```cpp
#pragma omp simd
for (std::size_t i = 0; i < n; ++i)
    out[i] = a * x[i] + y[i];
```

## Ví dụ 1 — Beginner

godbolt saxpy `-O3` — compare scalar asm vs `vmulps`/`vaddps` AVX.

## Ví dụ 2 — Real World

Particle SoA integrate — compiler vectorizes `x[i]+=vx[i]*dt` batch; AoS same math may not.

## Ví dụ 3 — Common Mistake

**SIMD** before SoA — still memory bound minimal gain.

**Branch** inside loop prevents vectorize.

**Aliasing** `float*` overlap — compiler conservative scalar.

## Ví dụ 4 — Professional

Engine math libs (glm with config), PhysX — hand SIMD kernels; gameplay code usually auto-vec enough.

**NEON** ARM macOS Apple Silicon — `-march=native` or default tuned.

## Common Mistakes

1. Intrinsics everywhere day one.
2. Unaligned load without need — use `loadu` OK.
3. Ignore **remainder** tail loop when n % width != 0 — compiler handles peel.
4. **`std::vector<bool>`** — no SIMD.
5. Cross-platform intrinsic **ifdef hell** without wrapper.

## Deep Dive

### Horizontal sum reduction

Vector partial sums need reduce step — extra instructions.

### std::execution::par_unseq (C++17)

Parallel + vectorization hint — know library overhead.

## Practice

### Level 1 — Basic (~5)

**L1.1** SIMD expands to?

**L1.2** AVX256 float lanes count?

**L1.3** Auto-vectorize requirements 3?

**L1.4** SoA SIMD link?

**L1.5** saxpy acronym?

### Level 2 — Understanding (~5)

**L2.1** When intrinsics justified?

**L2.2** Branch in loop effect?

**L2.3** `-Rpass=loop-vectorize` purpose?

**L2.4** Apple Silicon SIMD name?

**L2.5** Memory bound vs SIMD?

### Level 3 — Application (~3)

**L3.1** godbolt saxpy vectorization screenshot notes.

**L3.2** AoS vs SoA same saxpy benchmark.

**L3.3** Add branch `if (x[i]>0)` — recheck vectorize report.

### Level 4 — Challenge (~2)

**L4.1** Minimal AVX2 intrinsic saxpy 8-wide + scalar tail.

**L4.2** Wrapper `SimdFloat4` abstraction design.

### Level 5 — Expert Challenge

**L5.1** Roofline: when SIMD won't help bandwidth wall.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.2
8 floats per AVX256 register.

### L3.3
Branch often blocks vectorization — split loops pass.

### L4.1
Process i+=8 AVX block; remainder scalar loop i<n.

**Better version:** Profile first; auto-vec SoA loops before hand intrinsics.

</details>

## Debugging Challenge

`-O3` won't vectorize loop — aliasing `out` and `x` may overlap compiler assumes.

1. Fix hint? 2. Verify?

<details>
<summary>SPOILER — Debugging</summary>

1. `__restrict__` C++ `__restrict` or separate buffers proven disjoint.
2. `-Rpass-analysis` shows alias defeat cleared.

</details>

## Quiz

1. SIMD meaning?
2. Auto-vectorize friendly loop traits?
3. SoA why SIMD?
4. Intrinsics when?
5. Branch effect?

## Homework

1. saxpy godbolt asm compare `-O0` `-O3`.
2. SoA particle loop vectorization report paste notes.
3. Write decision tree: layout → algorithm → SIMD → intrinsics.

## What You Should Remember

- **Layout (SoA) + branch reduction** before intrinsics.
- Compiler **auto-vectorizes** many loops `-O3`.
- Use **reports** (`-Rpass`, perf) not guess.
- Intrinsics = **maintenance cost** — last resort measured.
- Phase 13 ends — **Advanced Checkpoint** next (review).

## Next Lesson

**Phase 13 Review + Advanced Checkpoint gate**
