# Bài 9 — Layered Architecture vs ECS

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **layered architecture** (presentation / domain / data / infra).
2. Mô tả **ECS** (Entity-Component-System) — composition over deep inheritance.
3. So sánh trade-offs: testability, cache, coupling, team scaling, game vs server.
4. Chọn kiến trúc theo **problem shape** — không cargo-cult ECS mọi project.
5. Bridge sang **Phase 14** — minimal ECS implementation.

## Điều kiện tiên quyết

- Phase 2: inheritance limits, composition.
- Phase 3: ownership, handles/IDs.
- Phase 6: DSA — sparse sets preview.
- Phase 12 bài 1–8: patterns context.
- Phase 13 preview: cache locality (ECS benefit).
- VS Code + C++17.

## Khái niệm

### Layered (vertical slices by concern)

```
┌─────────────────────────────────────┐
│  UI / Presentation                  │
├─────────────────────────────────────┤
│  Game Logic / Domain                │
├─────────────────────────────────────┤
│  Services (Audio, Network, Save)    │
├─────────────────────────────────────┤
│  Platform / OS / Rendering API      │
└─────────────────────────────────────┘
     ▲ deps chỉ xuống (lý tưởng)
```

**Entity OOP classic:** `class Player : public Entity, public Renderable, public Collidable` — diamond, fat base.

### ECS (horizontal data + systems)

```
Entities:     id handles (uint32_t)
Components:   Position, Velocity, Sprite, HP  (POD arrays)
Systems:      MovementSystem, RenderSystem, CombatSystem
```

```
SoA (Structure of Arrays) — Phase 13 tie-in:

positions: [x0,x1,x2,...][y0,y1,y2,...]
velocities: [...]
MovementSystem iterates i — cache friendly
```

| Tiêu chí | Layered OOP | ECS |
|----------|-------------|-----|
| Feature = new subclass | Inheritance tree grows | Add components + system |
| Cache (10k objects) | Poor (pointer chase) | Good (SoA) |
| Mental model | Familiar | Data-first learning curve |
| Server authoritative sim | OK with clear layers | Popular (components = state) |
| UI/menu code | Layered natural | ECS overkill |

## Mental Model

### OOP GameObject graph (heap)

```
GameObject* ──▶ Transform ──▶ children vector<GameObject*>
     │                │
     └── Renderable* ─┘     (pointer hopping each frame)
```

### ECS frame (arrays)

```
for (size_t i = 0; i < n; ++i)
    pos[i] += vel[i] * dt;   // tight loop, predictable memory
```

**Entity** = ID + signature bitmask (which component types present).

## Syntax

### Layered module boundaries (CMake targets)

```cmake
add_library(domain ...)      # no SDL, no OpenGL
add_library(platform ...)
target_link_libraries(app PRIVATE domain platform)
```

### Minimal ECS sketch

```cpp
using Entity = std::uint32_t;

struct Position { float x, y, z; };
struct Velocity { float vx, vy, vz; };

class World {
public:
    Entity create();
    void add(Entity e, Position p);
    void add(Entity e, Velocity v);
    std::unordered_map<Entity, Position> positions;
    std::unordered_map<Entity, Velocity> velocities;
};

void movementSystem(World& w, float dt) {
    for (auto& [e, vel] : w.velocities) {
        if (auto it = w.positions.find(e); it != w.positions.end())
            it->second.x += vel.vx * dt;
    }
}
```

Production: sparse sets / EnTT — lesson Phase 14.

## Ví dụ 1 — Beginner

Layered dependency rule:

```cpp
// domain/player.h — NO #include "opengl.h"
struct PlayerStats { int hp; int score; };

// platform/render.h
void drawSprite(int texId, float x, float y);

// app/game.cpp — wires layers
void renderPlayer(const PlayerStats& p, float x, float y) {
    drawSprite(selectTexture(p), x, y);
}
```

## Ví dụ 2 — Real World

**Game server (Phase 15 preview):** layered

```
Network layer → parses packets
Session layer → player connection state
Simulation layer → ECS or struct-of-state authoritative tick
Persistence layer → DB async
```

ECS cho **simulation state**; không ECS cho HTTP admin panel.

## Ví dụ 3 — Common Mistake

**ECS everywhere:** menu UI, file loader, config — forced Entity ID — absurd.

**Layer violation:** domain `#include <vulkan/vulkan.h>` — untestable headless sim.

**Fake ECS:** `unordered_map` mọi component mọi entity — slow, not data-oriented.

## Ví dụ 4 — Professional

Hybrid engine:

- **ECS** — gameplay entities 10k+ (transform, physics, AI).
- **Layered subsystems** — render pipeline, asset pipeline, editor.
- **OOP** — small number of engine services (`ResourceManager`).

Rule: match architecture to **access pattern** và **team boundary**.

## Common Mistakes

1. Deep **`GameObject` inheritance** for all features.
2. ECS **before** profiling proves need.
3. Layer ** cyclic dependency** — link errors or hidden via Singleton.
4. Confuse **ECS** với **system architecture microservices**.
5. Ignore **serialization** — component layout versioning hard late.

## Deep Dive

### Clean Architecture / Hexagonal

Ports & adapters — aligns with layered + Adapter pattern (Phase 12 bài 7).

### DOTS / EnTT / flecs

Study one library after Phase 14 minimal ECS — don't skip hand-roll first.

## Practice

### Level 1 — Basic (~5)

**L1.1** ECS 3 chữ E,C,S nghĩa là gì?

**L1.2** Layer dependency rule?

**L1.3** Vì sao `Player : Enemy : Entity` scale poorly?

**L1.4** System trong ECS là gì?

**L1.5** SoA vs AoS one line?

### Level 2 — Understanding (~5)

**L2.1** Khi game 50 objects — ECS worth?

**L2.2** Component POD requirement?

**L2.3** Server tick sim — ECS benefit?

**L2.4** RenderSystem access Transform + Sprite — query pattern?

**L2.5** CMake enforce layers how?

### Level 3 — Application (~3)

**L3.1** Sketch 4 layers cho mini game — list modules.

**L3.2** 3 entities 2 components map-based ECS + movement system.

**L3.3** Refactor one God `GameObject` class → components list.

### Level 4 — Challenge (~2)

**L4.1** Component signature bitmask 64 types — query design.

**L4.2** Headless sim test domain layer no GPU.

### Level 5 — Expert Challenge

**L5.1** Migration plan OOP scene → ECS over 4 milestones.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.5
SoA: separate arrays per field type. AoS: array of structs each all fields.

### L2.1
Probably not — simple OOP/composition enough until perf/profile says otherwise.

### L3.1
Example: app, gameplay, services, platform — deps downward only.

### L5.1
(1) Extract POD components. (2) Systems read data. (3) Remove virtual update. (4) SoA pools.

**Better version:** Hybrid — ECS sim + layered engine shell (industry common).

</details>

## Debugging Challenge

Headless server link fails — pulls OpenGL from domain. Architecture smell?

1. Diagnose? 2. Refactor steps?

<details>
<summary>SPOILER — Debugging</summary>

1. Layer violation — domain includes render headers.
2. Extract IRenderer port in domain; OpenGL adapter in platform target; inject or null renderer server build.

</details>

## Quiz

1. Layered arch core rule?
2. ECS composition benefit?
3. System role?
4. When NOT ECS?
5. SoA cache benefit?

## Homework

1. Diagram current dream game — layers + which subsystems ECS.
2. Implement 20-line movement ECS map version.
3. Read EnTT README philosophy — 3 bullets vs OOP.

## What You Should Remember

- **Layered** = separation of concerns **by module**; deps down.
- **ECS** = **data in components**, logic in **systems**, composition not inheritance.
- Choose by **scale, perf, team** — not hype.
- Server: layered wire + **ECS/sim state** common.
- Phase 14 builds **minimal ECS** hands-on.

## Next Lesson

**Phase 12 Review** — checkpoint trước Performance Engineering (Phase 13).
