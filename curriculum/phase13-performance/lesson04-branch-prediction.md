# Bài 4 — Branch Prediction

> Phase 13 · Performance Engineering · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích **CPU branch predictor** — speculative execution, mispredict penalty.
2. Viết code **branch-friendly**: sorted data, split loops, branchless where measured help.
3. Hiểu **`[[likely]]` / `[[unlikely]]`** (C++20) — hint only, not magic.
4. Tránh **data-dependent unpredictable branches** in inner loops.
5. Không branchless hóa mọi thứ — readability + measure.

## Điều kiện tiên quyết

- Phase 1: if/for, boolean.
- Phase 13 bài 1–2: inner loop cost.
- Compiler Explorer helpful.
- VS Code + C++20 compiler optional for attributes.

## Khái niệm

CPU pipeline **đoán** nhánh sẽ taken hay not trước khi evaluate xong.

```
Mispredict → flush pipeline → ~10–20 cycles penalty (CPU dependent)
```

**Predictable pattern:** loop `for i < n` almost always taken — easy.

**Unpredictable:** `if (data[i] % 7 == 0)` random — hard.

| Technique | Idea |
|-----------|------|
| Sort/preprocess | make branches skew one way |
| **Branchless** | `cmov`, min/max arithmetic — if cheaper than mispredict |
| Split loops | `for (active)` + `for (inactive)` vs one `if` inside |
| Tables | lookup instead of switch tree |

## Mental Model

```
Single loop 1M items, 50% random branch inside
→ ~500k mispredicts → dominates

Two passes: first collect indices where condition true
→ second dense loop no branch — can win
```

Trade memory + second pass vs mispredict — **measure**.

## Syntax

### likely/unlikely C++20

```cpp
if (ptr != nullptr) [[likely]] {
    use(*ptr);
} else [[unlikely]] {
    handleError();
}
```

### Branchless min (careful readability)

```cpp
int min(int a, int b) { return a < b ? a : b; } // compiler may cmov
```

### Sort then branch skewed

```cpp
std::sort(v.begin(), v.end()); // now v[i] < v[i+1] predictable compare
```

## Ví dụ 1 — Beginner

Summation with/without unpredictable branch:

```cpp
// slow inner: if (v[i] > threshold) sum += v[i]; // random v
// faster: partition active indices once, then sum active array
```

Benchmark Release — document CPU.

## Ví dụ 2 — Real World

AI update: separate `activeAgents` vector vs dormant — don't `if (sleeping)` every agent every frame in one giant loop if 90% sleeping.

ECS: **archetype/query** already splits entities — branch reduction by design.

## Ví dụ 3 — Common Mistake

**Branchless** bit hacks obscure — bug farm, no gain on predictable branch.

**[[likely]]** on wrong side — pessimizes if hint wrong.

**Manual cmov** inline asm — compiler better usually.

## Ví dụ 4 — Professional

godbolt: simple `if` in loop — see `jne` vs `cmov` at `-O2`. Compiler **auto vectorization** may peel branches.

Profile **branch-misses** (perf stat) Linux Phase 13 bài 6.

## Common Mistakes

1. Micro-branchless **cold** code.
2. Random branch **hot** loop unaddressed.
3. Trust attributes **without** profile.
4. `std::function` branch + indirect call double pain.
5. Switch on **sparse** enum — jump table vs binary search compiler chooses.

## Deep Dive

### Speculation security (Spectre brief)

Branch prediction side channels — awareness security eng; not gameplay daily.

### `__builtin_expect` GCC legacy

Same role as likely/unlikely.

## Practice

### Level 1 — Basic (~5)

**L1.1** Mispredict penalty order?

**L1.2** Predictable branch example?

**L1.3** Branchless when?

**L1.4** [[likely]] semantics?

**L1.5** Split loop vs inner if?

### Level 2 — Understanding (~5)

**L2.1** Data-dependent branch?

**L2.2** Sort before scan benefit?

**L2.3** ECS query branch reduction?

**L2.4** cmov vs branch trade?

**L2.5** Switch vs if-else chain perf?

### Level 3 — Application (~3)

**L3.1** Benchmark random threshold sum vs partitioned.

**L3.2** Separate active/sleeping agent update loops.

**L3.3** godbolt one loop if vs cmov version.

### Level 4 — Challenge (~2)

**L4.1** Branch miss perf stat interpret (Linux).

**L4.2** State machine enum dispatch table vs switch.

### Level 5 — Expert Challenge

**L5.1** Paper: when branchless hurts (instruction count + port contention).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Roughly tens of cycles pipeline flush — CPU specific.

### L3.1
Partition often wins random >30% branch — measure your data.

### L3.2
Maintain `vector<int> active`; sleeping skip main loop entirely.

**Better version:** Profile branch-misses before rewriting logic.

</details>

## Debugging Challenge

Optimized branchless clamp introduced overflow UB on edge int min.

1. Bug? 2. Fix? 3. Lesson?

<details>
<summary>SPOILER — Debugging</summary>

1. Signed overflow UB in clever arithmetic.
2. Use std::clamp C++17 or compare branches clear.
3. Branchless only when tested + clear spec.

</details>

## Quiz

1. Branch predictor role?
2. Mispredict cost?
3. Split loops why?
4. [[likely]] guarantee?
5. ECS relation?

## Homework

1. Random vs sorted branch benchmark plot.
2. Refactor one inner if to two-pass — measure.
3. perf stat branch-misses one run (Linux/mac similar).

## What You Should Remember

- **Unpredictable branches** expensive in hot loops.
- **Split by data** (active/sleeping, archetypes) > micro hacks.
- **Measure** branch-misses; hints secondary.
- Readable code default; branchless **when proven**.
- ECS/queries = structural branch reduction.

## Next Lesson

**Bài 5 — Benchmarking Discipline**
