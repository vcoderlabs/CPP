# Bài 3 — Data-Oriented Design: AoS vs SoA

> Phase 13 · Performance Engineering · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Định nghĩa **AoS** (Array of Structures) và **SoA** (Structure of Arrays).
2. Chọn layout theo **access pattern** — full object vs subset fields.
3. Liên kết DOD với **ECS** component storage (Phase 14).
4. Refactor hot loop AoS→SoA có **measurement before/after**.
5. Biết hybrid **hot/cold split** — hot fields SoA, cold metadata sparse.

## Điều kiện tiên quyết

- Phase 13 bài 2: cache locality.
- Phase 4: `vector`, algorithms.
- Phase 12 bài 9: ECS preview.
- VS Code + C++17, Release `-O2`.

## Khái niệm

**AoS:**

```cpp
struct Particle { float x, y, vx, vy; uint32_t color; };
std::vector<Particle> particles;
```

**SoA:**

```cpp
struct Particles {
    std::vector<float> x, y, vx, vy;
    std::vector<uint32_t> color;
};
```

| Access pattern | Prefer |
|----------------|--------|
| Update all fields all entities | AoS OK |
| Update position only 100k entities | SoA |
| Random delete one entity | Both need indirection / swap-remove |
| Serialize whole object | AoS convenient |

**DOD mantra:** optimize **transformations** on data, not object graph OOP.

## Mental Model

```
Movement system reads/writes x,y,vx,vy only

AoS: load color, etc. into cache unnecessarily — wasted line bandwidth
SoA: tight loop on x[i], vx[i] — minimal bytes per iteration
```

**Cold/hot split:**

```
Hot SoA: Transform (pos, rot, scale)
Cold map: EntityId → Name, ScriptRef, EditorMeta
```

## Syntax

### SoA update loop

```cpp
void integrate(Particles& p, float dt) {
    const auto n = p.x.size();
    for (std::size_t i = 0; i < n; ++i) {
        p.x[i] += p.vx[i] * dt;
        p.y[i] += p.vy[i] * dt;
    }
}
```

### Index parallel arrays invariant

```cpp
assert(p.x.size() == p.y.size() && p.y.size() == p.vx.size());
```

### Swap-remove delete (dense SoA)

```cpp
void remove(Particles& p, std::size_t i) {
    const auto last = p.x.size() - 1;
    p.x[i] = p.x[last]; p.y[i] = p.y[last]; /* ... */
    p.x.pop_back(); p.y.pop_back(); /* ... */
}
```

## Ví dụ 1 — Beginner

Compare sizeof access — print bandwidth story:

```cpp
struct Thing { float a, b, c, d; char name[64]; };
// loop a,b only — 80 bytes/step AoS
// SoA a[], b[] — 8 bytes/step
```

## Ví dụ 2 — Real World

Render culling chỉ cần `float x,y,z,radius` — SoA subset; không load mesh pointers.

Physics broadphase: SoA bounds; narrowphase truy cập pair indices.

## Ví dụ 3 — Common Mistake

**SoA everywhere** — editor pick entity needs 8 arrays synchronized — bug prone.

**Mismatch sizes** — silent corruption.

**Deep copy** SoA 6 vectors — forget one field.

## Ví dụ 4 — Professional

EnTT **sparse sets** — hybrid storage pro ECS libs; hand-roll Phase 14 first.

SIMD (bài 7) loves SoA contiguous floats.

## Common Mistakes

1. Convert SoA **without** profiling access pattern.
2. **Remove** entity O(n) scan all arrays desync.
3. AoS `vector<unique_ptr<Entity>>` — double indirection hell.
4. Ignore **alignment** for SIMD later.
5. Serial save game — SoA awkward — separate serialization path OK.

## Deep Dive

### Structure padding

AoS field order affects `sizeof(Particle)` — reorder (bài 2).

### Column databases analogy

SoA like column store — analytics parallel.

## Practice

### Level 1 — Basic (~5)

**L1.1** AoS vs SoA acronym expand?

**L1.2** Movement only — which layout?

**L1.3** Swap-remove why?

**L1.4** Parallel array invariant?

**L1.5** DOD one line?

### Level 2 — Understanding (~5)

**L2.1** When AoS better?

**L2.2** ECS component storage relation?

**L2.3** Hot/cold split example?

**L2.4** Delete entity SoA challenge?

**L2.5** OOP graph vs DOD trade-off team?

### Level 3 — Application (~3)

**L3.1** Benchmark AoS vs SoA 500k particles integrate.

**L3.2** Implement swap-remove one index.

**L3.3** Split Particle hot floats vs cold name string map.

### Level 4 — Challenge (~2)

**L4.1** SoA + SIMD 4-wide float (preview bài 7).

**L4.2** Archetype chunk 16KB ECS-style array slice.

### Level 5 — Expert Challenge

**L5.1** Design component storage API `ComponentPool<T>` template.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L3.1
Expect SoA 2–8× on large n CPU-bound integrate — document your numbers.

### L3.2
Move last to i, pop_back all arrays — O(1) per delete.

### L5.1
```cpp
template<typename T> class Pool {
    std::vector<T> dense;
    std::vector<Entity> entityOfIndex;
    // ...
};
```

**Better version:** Use measured hot paths to pick AoS/SoA per system not global.

</details>

## Debugging Challenge

After SoA migration some particles invisible — y updated, x stale one frame.

1. Bug class? 2. Fix?

<details>
<summary>SPOILER — Debugging</summary>

1. Array desync — removed from x not y or wrong index after swap-remove.
2. Single remove function touches all arrays; asserts sizes match.

</details>

## Quiz

1. SoA advantage access pattern?
2. Swap-remove purpose?
3. When AoS OK?
4. Hot/cold split?
5. ECS storage link?

## Homework

1. Full AoS vs SoA benchmark report 1 page.
2. swap-remove with entity id map stable handles.
3. List 3 engine subsystems SoA vs AoS choice.

## What You Should Remember

- Layout follows **access pattern**, not OOP diagram.
- **SoA** for bulk field iteration; **AoS** for whole-object ops.
- **Swap-remove** keeps dense arrays.
- ECS = DOD in production games.
- Always **before/after measure**.

## Next Lesson

**Bài 4 — Branch Prediction**
