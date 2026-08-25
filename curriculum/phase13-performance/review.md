# Phase 13 Review — Performance Engineering

> Checkpoint · **Không có đáp án** — tự làm trước khi mở SPOILER bài học.
>
> **⚠ Advanced Checkpoint gate:** Pass phase này (rubric cuối) trước Phase 14 Game Engine specialization. Đây là cổng kỹ năng **đo và tối ưu có kỷ luật**, không phải thuộc lòng SIMD.

## Tóm tắt phase

Phase 13 chuyển từ "code đúng" sang **"code nhanh có bằng chứng"**: cost model thực tế, cache/DOD, branch prediction, benchmarking kỷ luật, profiling cross-platform (Windows/macOS/Linux), SIMD intro. **Không đoán — đo.**

**Mental models cần giữ:**

```
Frequency × cost = frame/tick budget
Big-O ≠ constant factors / cache / alloc
Cache line ~64B — sequential access wins
False sharing — atomics same line ping-pong
SoA for hot field scans; AoS for whole-object ops
Unpredictable branches hurt — split loops / archetypes
Benchmark: Release, warmup, median, anti-DCE
Profile: RelWithDebInfo, sampling, top inclusive
SIMD last — after layout + algorithm; auto-vec first
```

**Syntax / tools recap:**

| Chủ đề | Pattern / tool |
|--------|----------------|
| Timing | `std::chrono::steady_clock`, median of N |
| Release | `-O2`/`-O3` `-DNDEBUG` |
| Symbols | `-g` RelWithDebInfo |
| Padding | `alignas(64)` hot atomics |
| SoA | parallel `vector<float>` same size |
| Branch | split active/sleeping; `[[likely]]` hint |
| Win profile | VS Profiler, Very Sleepy |
| macOS | Instruments Time Profiler, `sample` |
| Linux | `perf record -g`, Hotspot, flamegraph |
| SIMD check | `-Rpass=loop-vectorize` (Clang) |

**Common mistakes recap:**

- Debug build perf conclusions.
- Optimize **cold** path.
- **`unordered_map` O(1)** worship small n.
- AoS scan one field 100k entities.
- False sharing **multi-thread counters**.
- Benchmark **DCE empty loop**.
- One-run timing **noise as truth**.
- Profile **without symbols** / Debug build.
- **SIMD/intrinsics** before SoA fix.
- Change **two variables** one benchmark.

---

## 20 câu hỏi lý thuyết

1. 60 FPS frame budget ms?
2. Big-O vs constant factor — ví dụ?
3. Frequency × cost — áp dụng tick server?
4. Cache line size thường gặp?
5. Spatial vs temporal locality?
6. False sharing là gì? Fix?
7. AoS vs SoA — access pattern nào chọn SoA?
8. Swap-remove dense array purpose?
9. Branch mispredict penalty order?
10. Split loop vs inner branch random data?
11. Benchmark vì sao Release?
12. Warmup runs purpose?
13. DCE trong microbenchmark?
14. Median vs mean noisy samples?
15. Sampling vs instrumentation profiler?
16. RelWithDebInfo là gì?
17. Inclusive vs exclusive profile time?
18. perf dùng trên OS nào?
19. Instruments Time Profiler macOS?
20. SIMD auto-vectorize friendly loop 3 điều kiện?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** chrono median 30 runs empty vs 1M add loop — harness template.

**C2.** Row vs column major 512² sum — table median ms Release.

**C3.** Two `atomic<int>` adjacent vs `alignas(64)` — thread scale demo.

**C4.** AoS vs SoA 100k `{x,y,vx,vy}` integrate — benchmark table.

### Cấp độ trung bình (5–7)

**C5.** Partition random threshold sum vs inner branch — plot speedup.

**C6.** CMake `RelWithDebInfo` + `bench` target separate Release.

**C7.** Profile intentional hot/cold — write findings inclusive % (OS tool).

### Cấp độ nâng cao (8–10)

**C8.** godbolt saxpy `-O3` — document vectorized asm indicators.

**C9.** Hot/cold struct split: SoA floats + side map metadata — one system each.

**C10.** End-to-end: profile Debug mistake doc → fix RelWithDebInfo → one opt → re-profile numbers.

---

## 5 bài debugging

**D1.** Benchmark always 0ms — loop optimized away. Fix anti-DC E.

**D2.** 8-thread counter slower than 1 — false sharing. Fix pad.

**D3.** SoA migration invisible entities — array desync. Find/fix.

**D4.** "Sort optimized" still slow — Debug build profile. Diagnose workflow.

**D5.** SIMD intrinsic slower than scalar — memory bound or overhead. Analyze.

---

## 3 bài challenge

**CH1.** Frame budget spreadsheet: 12 subsystems ms allocation must sum ≤ 16.67ms @ 60 FPS — justify.

**CH2.** Full AoS→SoA refactor mini particle sim + before/after profile + benchmark report (median p95).

**CH3.** Cross-platform profiling playbook 1 page: Win/macOS/Linux steps reproduce attach symbols.

---

## Bài test cuối phase — Advanced Checkpoint (120 phút gợi ý)

### Phần A — Lý thuyết (25 điểm)

10/20 câu lý thuyết trên.

### Phần B — Measurement (45 điểm)

C4 + C5 + harness median report written.

### Phần C — Profiling (30 điểm)

C7 written report: hot function, inclusive %, one evidence screenshot description.

### Phần D — Judgment (20 điểm)

Essay ngắn: given profile 35% malloc, 25% mutex, 20% unknown — prioritized next 3 actions **with reasoning**.

---

## Rubric Advanced Checkpoint

| Tiêu chí | Pass (≥70% overall) |
|----------|---------------------|
| Cost model + cache/SoA articulate | written clear |
| Benchmark discipline (median, Release) | C1–C4 done |
| AoS vs SoA measured not guessed | ≥2× doc or explain no diff |
| Profile workflow one OS | C7 complete |
| False sharing understood | D2 fix correct |
| **No** SIMD before layout mantra | essay/judgment |

**Pass Advanced Checkpoint** → **Phase 14 Game/Engine Programming** unlocked.

**Fail** → ôn bài 1–2 (cost, cache) + bài 5–6 (benchmark, profile); redo C4/C7.

---

## Tài liệu ôn

- Compiler Explorer (godbolt.org) — vectorization/asm.
- Brendan Gregg profiling blog — methodology.
- Phase 13 lesson SPOILER — after self-attempt.
- Intel/ARM optimization manuals — skim cache chapter.

## Next

**Phase 14 — Game/Engine Programming:** game loop, ECS hands-on, resources, job system ties.
