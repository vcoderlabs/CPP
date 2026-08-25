# Phase 14 Review — Game/Engine Programming

> Checkpoint · **Không có đáp án** — tự làm trước khi mở SPOILER bài học.

## Tóm tắt phase

Phase 14 áp dụng Phases 1–13 vào **engine-shaped problems**: game loop timestep, ECS rationale + hand implementation, resource handles, scene/spatial concepts, render/physics **integration boundaries**, job parallelization. Không dạy OpenGL/PhysX internals — dạy **architecture integration**.

**Mental models cần giữ:**

```
Game loop: input → sim (fixed dt) → render; accumulator + alpha; clamp dt + maxSubsteps
ECS: Entity=id, Component=data POD, System=logic iteration
Inheritance combinatorics → composition/components
World destroy central; deferred destroy + generation handles
Resources: Handle in gameplay, Manager owns GPU/RAII cache by path
Scene: World instance + systems order + load/unload
Spatial: grid/brute broadphase — scale when n grows
Boundaries: IRenderer/IPhysics adapters — NO GL in gameplay CMake target
Sync: dynamic physics→Transform after step; kinematic opposite
Jobs: parallel read/chunk SoA; structural change main thread; barriers before GPU
```

**Syntax recap ngắn:**

| Chủ đề | Pattern |
|--------|---------|
| Fixed step | accumulator, fixedDt, alpha, maxSubsteps |
| ECS | World maps/pools, movementSystem(World&, dt) |
| Handle | TextureHandle uint32_t, Manager load/get |
| Grid | CellKey hash, queryNeighbors 3×3 |
| Ports | IPhysicsWorld, IRenderer domain headers clean |
| Jobs | parallelFor chunks, JobCounter barrier |
| CMake | domain / platform_render / platform_physics |

**Common mistakes recap:**

- Variable dt **physics unstable**.
- **Unlimited** catch-up substeps spiral death.
- Deep **GameObject** inheritance feature matrix pain.
- Logic inside **components** heavy OOP.
- Map ECS **scale** without knowing sparse/SoA upgrade path.
- **Stale entity** id reuse no generation.
- **Raw GPU** pointers in Sprite component.
- Sync **Transform/body** two truths diverge.
- `#include` GL/PhysX in **gameplay** systems.
- **Parallel** map mutation data races.
- GPU create on **worker thread**.
- Parallelize before **profile** proves need.

---

## 20 câu hỏi lý thuyết

1. Fixed timestep accumulator purpose?
2. alpha interpolation render?
3. Spiral of death cause + mitigation?
4. ECS E/C/S definitions?
5. Three OOP pains ECS addresses?
6. Component ideally data or logic?
7. World destroy() responsibility?
8. Entity id reuse stale handle fix?
9. TextureHandle vs raw GPU pointer?
10. Resource cache dedup key?
11. Hot reload resource idea?
12. Scene contains what?
13. Uniform grid broadphase when useful?
14. queryNeighbors 3×3 cells why?
15. IRenderer/IPhysics boundary purpose?
16. Dynamic body sync direction after step?
17. Collision callback direct Health mutate risk?
18. CMake headless server excludes?
19. parallelFor SoA requirement?
20. Job barrier before render why?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Fixed timestep loop moving point v=100, fixedDt=1/60, log x after 1s sim time.

**C2.** World create 5 entities Transform+Velocity movementSystem 100 steps.

**C3.** TextureManager load dedup 3 paths (2 duplicate) assert handles.

**C4.** UniformGrid 50 random entities print avg neighbors vs brute pairs.

### Cấp độ trung bình (5–7)

**C5.** Deferred destroy queue — mark dead mid-frame, destroy end.

**C6.** Mock IRenderer + RenderSystem log draw count from ECS Sprites.

**C7.** Stub IPhysicsWorld step + syncPhysicsToEcs one dynamic entity.

### Cấp độ nâng cao (8–10)

**C8.** CMake 4 targets: domain, platform_render, platform_physics, app headless variant.

**C9.** SoA 10k parallelFor movement vs serial benchmark median.

**C10.** Mini frame pipeline log: input → sim substeps → physics sync → render mock order.

---

## 5 bài debugging

**D1.** Physics explode after alt-tab — dt spike. Fix clamp.

**D2.** Entity moves after destroy — id reuse. Fix defer/generation.

**D3.** Textures black after reload — bind cache stale. Fix invalidate.

**D4.** Missed collision grid — entity not reinserted cell. Fix.

**D5.** TSAN race parallel movement map ECS. Fix SoA/disjoint chunks.

---

## 3 bài challenge

**CH1.** Complete mini ECS game loop: spawn, movement, damage, destroy, 60 iter console sim stats.

**CH2.** Scene file load 20 entities + grid broadphase + pair count compare brute.

**CH3.** Architecture doc 2 pages: boundaries, sync rules, job list parallel/main — your dream mini engine.

---

## Bài test cuối phase (120 phút gợi ý)

### Phần A — Lý thuyết (30 điểm)

10/20 câu trên.

### Phần B — ECS + Loop (40 điểm)

C2 + C5 + C10 working project VS Code cross-platform build.

### Phần C — Integration (30 điểm)

C6 + C7 + CMake layer sketch C8.

---

## Rubric checkpoint (Phase 14)

| Tiêu chí | Pass |
|----------|------|
| Fixed timestep + clamp explain | clear |
| ECS World + 2 systems compile | yes |
| Handle resource manager | no raw GPU in component |
| Boundary ports no GL in domain | CMake or include discipline |
| One measured benchmark/job or grid | documented |
| Articulate sync kinematic vs dynamic | written |

**Pass Phase 14** → **Phase 15 Game Server & High-Performance Server Architecture**.

---

## Tài liệu ôn

- *Game Engine Architecture* (Gregory) — loops, ECS chapters skim.
- *Game Programming Patterns* — Update Method, Component, Object Pool.
- Gaffer on Games — Fixed timestep.
- EnTT docs — after hand-roll bài 3.
- Phase 14 lesson SPOILER — after self-attempt.

## Next

**Phase 15 — Game Server:** authoritative tick, sessions, prediction, scalability.
