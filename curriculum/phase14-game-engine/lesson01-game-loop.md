# Bài 1 — Game Loop Architecture

> Phase 14 · Game/Engine Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **game loop** cổ điển: input → update → render → repeat.
2. Phân biệt **fixed timestep** vs **variable timestep** vs **semi-fixed**.
3. Implement accumulator pattern (Gaffer on Games) cho physics ổn định.
4. Đo **frame time**, cap FPS, spiral of death khi update chậm.
5. Tách **simulation time** vs **render interpolation** (alpha).

## Điều kiện tiên quyết

- Phase 1: loops, time.
- Phase 9: timing, optional threads preview.
- Phase 13: frame budget ms.
- VS Code + C++17, chrono.

## Khái niệc

```
while (running) {
    dt = clock.now() - last;
    processInput();
    update(dt);      // variable — simple, unstable physics
    render();
}
```

**Fixed timestep** (deterministic sim):

```
accumulator += frameDt;
while (accumulator >= fixedDt) {
    update(fixedDt);   // e.g. 1/60 s
    accumulator -= fixedDt;
}
alpha = accumulator / fixedDt;  // 0..1 for render interpolate
render(alpha);
```

| Mode | Pros | Cons |
|------|------|------|
| Variable dt | Simple | Physics unstable large dt |
| Fixed dt | Deterministic, replay | Spiral death if slow |
| Semi-fixed | Cap max substeps | Complexity |

## Mental Model

```
Timeline ─────────────────────────────────────▶

Render frames:     |----|----|----|----|  (variable wall clock)
Sim ticks (fixed):  |-|-|-|-|-|-|-|-|-|    (maybe 0, 1, or 2+ per frame)
```

**Spiral of death:** frame slow → many catch-up substeps → slower frame.

Fix: `maxSubsteps` clamp — drop time sacrificially.

## Syntax

### Fixed timestep skeleton

```cpp
#include <chrono>
#include <iostream>

int main() {
    using clock = std::chrono::steady_clock;
    constexpr double fixedDt = 1.0 / 60.0;
    constexpr int maxSubsteps = 5;
    double accumulator = 0.0;
    auto prev = clock::now();

    bool running = true;
    while (running) {
        auto now = clock::now();
        double frameDt = std::chrono::duration<double>(now - prev).count();
        prev = now;
        if (frameDt > 0.25) frameDt = 0.25; // avoid huge hitch

        accumulator += frameDt;
        int steps = 0;
        while (accumulator >= fixedDt && steps < maxSubsteps) {
            // simulate(fixedDt);
            accumulator -= fixedDt;
            ++steps;
        }
        const double alpha = accumulator / fixedDt;
        // render(alpha);
        (void)alpha;
    }
}
```

**Build:**

```bash
clang++ -std=c++17 -O2 -o loop_demo loop_demo.cpp && ./loop_demo
```

## Ví dụ 1 — Beginner

Variable loop print dt:

```cpp
// observe jitter — sleep random simulate load
```

## Ví dụ 2 — Real World

Client prediction (Phase 15 preview): fixed server tick 20Hz; client sim 60Hz substeps + render interpolate entity positions.

## Ví dụ 3 — Common Mistake

**Sai:** physics `force += dt` nhưng dt variable spike → tunneling collision.

**Sai:** unlimited catch-up substeps — death spiral.

**Sai:** mix wall clock và sim time cho gameplay timers.

## Ví dụ 4 — Professional

Separate threads: sim fixed on worker, render main — sync buffers double-buffered (Phase 9). Single-thread first until profile says split.

## Common Mistakes

1. **`sleep` fixed ms** ≠ fixed timestep sim.
2. No **max dt clamp** alt-tab hitch.
3. Update render **same dt** physics art.
4. Measure FPS only — ignore **worst frame** p99.
5. Input polled **after** sim wrong order.

## Deep Dive

### vsync and delta

Swap chain block — frameDt includes wait; sim should use measured dt carefully.

### Fixed tick server authoritative

Phase 15 server loop often strict fixed — no render.

## Practice

### Level 1 — Basic (~5)

**L1.1** Game loop 3 phases classic?

**L1.2** Fixed dt benefit physics?

**L1.3** Accumulator variable?

**L1.4** alpha interpolation purpose?

**L1.5** Spiral death cause?

### Level 2 — Understanding (~5)

**L2.1** maxSubsteps trade-off?

**L2.2** 60 render 20 sim — pattern?

**L2.3** steady_clock vs system_clock?

**L2.4** Deterministic replay need?

**L2.5** Input poll when loop order?

### Level 3 — Application (~3)

**L3.1** Implement fixed step + max 5 substeps moving point velocity.

**L3.2** Render interpolate pos between prev/current alpha.

**L3.3** Log when substeps hit max — detect spiral.

### Level 4 — Challenge (~2)

**L4.1** Separate sim Hz config file vs render uncapped.

**L4.2** Fixed loop + Tracy zone markers per phase.

### Level 5 — Expert Challenge

**L5.1** Compare semi-fixed Gaffer article implement notes.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.3
Sum leftover frame time not yet simulated.

### L3.2
`renderPos = prevPos * (1-alpha) + currPos * alpha`.

### L2.5
Typically poll input start of frame before sim.

**Better version:** Cap dt + maxSubsteps always in production loops.

</details>

## Debugging Challenge

Physics explodes after alt-tab — huge dt one frame.

1. Fix? 2. Test?

<details>
<summary>SPOILER — Debugging</summary>

1. Clamp frameDt max e.g. 0.25s before accumulator.
2. Alt-tab repeat stable.

</details>

## Quiz

1. Fixed timestep why?
2. Accumulator role?
3. alpha render?
4. Spiral death?
5. maxSubsteps?

## Homework

1. Complete moving circle fixed step console or minimal SDL optional.
2. Graph frameDt jitter variable vs fixed sim.
3. Read Gaffer fixed timestep — 5 bullets.

## What You Should Remember

- Loop = **input → sim → render**; order matters.
- **Fixed dt** for deterministic physics/replay.
- **Accumulator + alpha** separate sim/render.
- **Clamp dt + maxSubsteps** anti spiral.
- Measure **p99 frame** not average only.

## Next Lesson

**Bài 2 — ECS: Why OOP Inheritance Breaks Down**
