# Bài 2 — Cache Locality & False Sharing

> Phase 13 · Performance Engineering · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích **CPU cache hierarchy** (L1/L2/L3) và cache line (~64 bytes).
2. Phân biệt **spatial** vs **temporal** locality.
3. Nhận **false sharing** multi-thread — two atomics same cache line.
4. Viết loop **cache-friendly** (sequential access, struct layout awareness).
5. Dùng **`alignas(64)`** padding khi cần — không lạm dụng.

## Điều kiện tiên quyết

- Phase 6: arrays, iteration.
- Phase 9: threads, atomics preview.
- Phase 13 bài 1: cost reasoning.
- VS Code + `-O2` Release builds.

## Khái niệm

CPU đọc memory theo **cache line** (thường 64 byte), không từng byte riêng lẻ.

```
RAM array[i..i+15 floats] → one line loaded to L1
Next access i+1 → L1 hit (spatial locality)
Reuse same line soon → temporal locality
```

**False sharing:** Thread A writes `counterA`, Thread B writes `counterB` — nếu cùng cache line, cores invalidate lẫn nhau dù logical independent.

```
Cache line 64B
[ counterA (4B) | counterB (4B) | ... padding ]
   core0 writes     core1 writes  → line ping-pong
```

Fix: **`alignas(64)`** separate counters per line or pad struct.

## Mental Model

```
AoS bad for scan one field:     SoA good:
┌pos,vel,sprite┐               pos[] pos[] pos[]
┌pos,vel,sprite┐  stride big     sequential read
┌pos,vel,sprite┐
```

Jump pointer `vector<GameObject*>` — each dereference **random heap** → miss.

## Syntax

### alignas padding

```cpp
struct alignas(64) PaddedCounter {
    std::atomic<int> value{0};
    // implicit pad to 64B
};
```

### SoA snippet

```cpp
struct Particles {
    std::vector<float> x, y, vx, vy;
    void update(float dt) {
        for (std::size_t i = 0; i < x.size(); ++i) {
            x[i] += vx[i] * dt;
            y[i] += vy[i] * dt;
        }
    }
};
```

## Ví dụ 1 — Beginner

Row-major vs column-major traverse 2D array — row-major C++ `a[i][j]` inner j fast.

```cpp
constexpr int N = 1024;
int a[N][N];
// fast: for i for j a[i][j]
// slow: for j for i a[i][j]
```

Measure difference Release — often 5–10×.

## Ví dụ 2 — Real World

Job system worker stats — per-thread counter padded:

```cpp
alignas(64) struct { std::atomic<std::uint64_t> jobsDone{0}; } threadStats[MAX_THREADS];
```

## Ví dụ 3 — Common Mistake

**Sai:** pad mọi struct 64 bytes — bloat cache, hurt.

**Sai:** `std::vector<bool>` specialization — bit packed, false sharing weird + not real container.

## Ví dụ 4 — Professional

Hardware prefetcher sequential — linked list chase pointer defeats prefetch.

ECS SoA (Phase 14) exists largely for this lesson's physics.

## Common Mistakes

1. **Pointer chasing** graphs in hot loop.
2. False sharing on **atomic flags** adjacent.
3. **AoS** scan one field many entities.
4. Ignore **alignment** `new` over-aligned types.
5. Optimize cache before **algorithm** O(n²) still.

## Deep Dive

### Cache associativity conflict (brief)

Power-of-two stride can conflict — advanced tuning rare in gameplay code.

### perf c2c (Linux)

Tool detect false sharing — Phase 13 bài 6 profiling tie-in.

## Practice

### Level 1 — Basic (~5)

**L1.1** Typical cache line size?

**L1.2** Spatial locality example?

**L1.3** False sharing definition?

**L1.4** SoA benefit one sentence?

**L1.5** Row-major C storage?

### Level 2 — Understanding (~5)

**L2.1** Temporal locality?

**L2.2** `vector<int>` vs `list<int>` scan?

**L2.3** When padding hurts?

**L2.4** Atomic on same line two threads?

**L2.5** DOD connection Phase 12 ECS?

### Level 3 — Application (~3)

**L3.1** Benchmark row vs column major 1024².

**L3.2** Two atomics false share demo + pad fix.

**L3.3** AoS vs SoA particle update 100k.

### Level 4 — Challenge (~2)

**L4.1** Struct layout reorder minimize padding (`sizeof` before/after).

**L4.2** Thread pool job counters per-core alignment.

### Level 5 — Expert Challenge

**L5.1** Read Intel optimization manual cache chapter summary — 5 bullets.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Commonly 64 bytes (verify platform).

### L3.3
SoA often 2–5×+ faster on large n — measure your CPU.

### L3.2
Place atomics on different cache lines via alignas(64) separate structs.

**Better version:** Measure with perf/VTune false sharing analysis.

</details>

## Debugging Challenge

8-thread counter increment slow — array `atomic<int> c[8]` no padding.

1. Cause? 2. Fix? 3. Verify?

<details>
<summary>SPOILER — Debugging</summary>

1. False sharing one or few lines.
2. alignas(64) per counter struct array.
3. Scale threads — throughput should improve.

</details>

## Quiz

1. Cache line typical size?
2. False sharing?
3. Spatial vs temporal?
4. SoA when?
5. alignas(64) purpose?

## Homework

1. Row/column benchmark + chart.
2. sizeof struct before/after member reorder.
3. Explain ECS SoA link in 5 sentences.

## What You Should Remember

- Memory access **sequential** wins.
- **False sharing** = invisible multithread killer.
- **SoA / DOD** for hot bulk iteration.
- Pad **hot atomics** per line — not every field.
- Measure — cache effects CPU-specific.

## Next Lesson

**Bài 3 — DOD: AoS vs SoA**
