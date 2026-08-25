# Bài 6 — Render & Physics Boundaries

> Phase 14 · Game/Engine Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Vẽ **boundary** giữa gameplay ECS, **renderer**, **physics** — không học API GL/PhysX sâu.
2. Dùng **adapter/facade** (Phase 12) wrap third-party engines.
3. Sync **Transform** ↔ physics body **one direction per phase** per step.
4. Tránh **leaky abstraction** `#include <glad/gl.h>` in gameplay headers.
5. **Fixed timestep** physics vs render interpolate (bài 1 tie-in).

## Điều kiện tiên quyết

- Phase 12 bài 7: Adapter.
- Phase 14 bài 1, 3, 5.
- Phase 11: CMake separate targets.
- VS Code + C++17.

## Khái niệm

```
┌─────────────────────────────────────────────────────────┐
│  GAMEPLAY (domain)                                      │
│  ECS: Transform, Velocity, Health, Collider (data)      │
│  Systems: movement, damage — NO OpenGL / PhysX headers  │
└───────────────┬─────────────────────┬───────────────────┘
                │ interfaces            │
        ┌───────▼────────┐      ┌───────▼────────┐
        │ IRenderer      │      │ IPhysicsWorld  │
        │ (platform)     │      │ (platform)     │
        └───────┬────────┘      └───────┬────────┘
                │                       │
           OpenGL/Vulkan            Box2D/PhysX
```

**Integration flow one frame:**

```
1. inputSystem
2. gameplay movement (non-physics kinematic)
3. physicsWorld.step(fixedDt)     // internal sim
4. physicsSyncToEcs()             // read positions → Transform
5. renderSystem.draw(world)       // read Transform + Sprite
```

**Never:** render mutates physics; physics reads input directly without system.

## Mental Model

```
ECS Transform = SOURCE OF TRUTH render
Physics body  = SOURCE OF TRUTH simulation (dynamic objects)

Dynamic entity: after step physics → write Transform
Kinematic entity: gameplay writes Transform → push to physics before step
Static: level load once
```

## Syntax

### Interface ports (domain)

```cpp
// domain/iphysics.h — no third-party includes
struct Vec3 { float x, y, z; };

struct IPhysicsBody {
    virtual ~IPhysicsBody() = default;
    virtual void setPosition(Vec3 p) = 0;
    virtual Vec3 position() const = 0;
};

struct IPhysicsWorld {
    virtual ~IPhysicsWorld() = default;
    virtual void step(float fixedDt) = 0;
    virtual IPhysicsBody* createBody(/* desc */) = 0;
};
```

### Adapter stub platform

```cpp
// platform/physics_box2d_stub.cpp
struct BoxBody : IPhysicsBody {
    Vec3 pos{};
    void setPosition(Vec3 p) override { pos = p; }
    Vec3 position() const override { return pos; }
};

struct BoxWorld : IPhysicsWorld {
    void step(float dt) override { (void)dt; /* box2d Step */ }
    IPhysicsBody* createBody(/*...*/) override { return new BoxBody(); }
};
```

### Sync system

```cpp
void syncPhysicsToEcs(World& w, IPhysicsWorld& pw, const BodyMap& entityToBody) {
    for (const auto& [e, body] : entityToBody) {
        if (Transform* t = w.transform(e)) {
            Vec3 p = body->position();
            t->x = p.x; t->y = p.y;
        }
    }
}
```

## Ví dụ 1 — Beginner

CMake:

```cmake
add_library(domain ...)      # NO GL
add_library(platform_render ...)
add_library(platform_physics ...)
target_link_libraries(app PRIVATE domain platform_render platform_physics)
```

Headless server build **excludes** `platform_render`.

## Ví dụ 2 — Real World

Character controller: gameplay sets desired velocity; physics resolves collision slide; sync back Transform — not manual wall push hack in gameplay.

## Ví dụ 3 — Common Mistake

**Sai:** `#include "physx.h"` in `movement_system.cpp`.

**Sai:** render **raycast** gameplay logic in draw call — frame order wrong.

**Sai:** variable dt physics step tied render once — unstable.

## Ví dụ 4 — Professional

Double buffering transforms: sim writes buffer A; render reads buffer B previous frame + interpolate alpha (advanced).

Plugin renderer DLL implements `IRenderer` factory load runtime.

## Common Mistakes

1. **Two truths** Transform and body diverge forgot sync.
2. Scale/rotation sync **ignored** — physics 2D rotation vs sprite.
3. Destroy entity forget **destroy body** leak.
4. **Thread** physics step parallel render read race — sync barrier.
5. Unit test gameplay **without** GPU — mock `IRenderer` null.

## Deep Dive

### Fixed step multiple

Physics may step 2× while render once — sync after all steps or interpolate buffer.

### Collision callbacks

Physics → event queue → damage system end frame — not direct Health mutate re-entrant.

## Practice

### Level 1 — Basic (~5)

**L1.1** Gameplay includes GL headers?

**L1.2** sync direction dynamic body after step?

**L1.3** IPhysicsWorld purpose?

**L1.4** Headless build excludes?

**L1.5** Fixed dt physics why?

### Level 2 — Understanding (~5)

**L2.1** Kinematic vs dynamic sync direction?

**L2.2** Adapter pattern here role?

**L2.3** Collision callback queue why?

**L2.4** Render reads what components?

**L2.5** CMake enforce layers how?

### Level 3 — Application (~3)

**L3.1** IRenderer drawSprite(Transform, SpriteHandle) mock log.

**L3.2** Stub physics step moves body vx*dt sync Transform.

**L3.3** CMake domain/platform split compile test.

### Level 4 — Challenge (~2)

**L4.1** Event queue collision → applyDamage system.

**L4.2** Interpolate render between physics states alpha.

### Level 5 — Expert Challenge

**L5.1** Plugin DLL IRenderer load `dlopen` sketch cross-platform notes.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.2
Physics → ECS Transform (read body pos write transform).

### L2.1
Kinematic: ECS → physics before step. Dynamic: physics → ECS after step.

### L4.1
```cpp
struct CollisionEvent { Entity a, b; };
queue.push(...); // end frame damageSystem drains
```

**Better version:** One sync function documented team-wide — no ad hoc copies.

</details>

## Debugging Challenge

Entity sinks through floor — Transform y updated gameplay, physics body not, render uses Transform.

1. Diagnose two truths? 2. Fix workflow?

<details>
<summary>SPOILER — Debugging</summary>

1. Gameplay moved Transform only — body stale collision.
2. Dynamic: only drive via physics; or kinematic flag push Transform→body pre-step consistently.

</details>

## Quiz

1. Boundary gameplay/render?
2. Dynamic sync direction?
3. Adapter wraps?
4. Headless server build?
5. Collision event queue?

## Homework

1. Mock IRenderer + IPhysicsWorld + one frame pipeline log order.
2. CMake split compile headless target.
3. Diagram your engine boundaries ASCII.

## What You Should Remember

- **Gameplay ECS** không include GPU/physics headers.
- **Interfaces + adapters** at boundaries (Phase 12).
- **One sync policy** kinematic vs dynamic per step.
- Physics **fixed dt**; render **interpolate**.
- Events **queued** from callbacks — systems process orderly.

## Next Lesson

**Bài 7 — Job System for Engine Work**
