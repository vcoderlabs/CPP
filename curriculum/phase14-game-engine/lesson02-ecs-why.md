# Bài 2 — ECS: Why OOP Inheritance Breaks Down

> Phase 14 · Game/Engine Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Chỉ ra **pain** của deep `GameObject` inheritance (diamond, empty update, cache).
2. Định nghĩa ECS: **Entity** (id), **Component** (data), **System** (logic).
3. So sánh ECS với **composition GameObject** bag-of-components lite.
4. Liên kết Phase 12–13: patterns → DOD → ECS storage.
5. Biết khi **OOP entity** vẫn OK (small scope, editor tools).

## Điều kiện tiên quyết

- Phase 2: inheritance limits.
- Phase 12 bài 9: layered vs ECS.
- Phase 13 bài 2–3: cache, SoA.
- VS Code + C++17.

## Khái niệm

**Classic OOP game object:**

```cpp
class Enemy : public Character, public Renderable, public Collidable {
    void update() override; // often empty in base for static props
};
```

Problems:

| Problem | ECS answer |
|---------|------------|
| Combo explosion (FlyingEnemyBoss...) | Add components |
| Empty virtual update all entities | Systems run only matching archetypes |
| Pointer chasing cache miss | Dense component arrays |
| Logic in object hard parallelize | Systems batch process |

**ECS:**

```
Entity 42 = { Transform, Velocity, Health, Sprite }
MovementSystem operates on entities with Transform+Velocity
RenderSystem on Transform+Sprite
```

Entity **không phải class** — chỉ ID + type set signature.

## Mental Model

```
OOP: behavior inside object methods scattered
ECS: data in pools, behavior in systems iterating pools

Frame:
  movementSystem.run(world);
  collisionSystem.run(world);
  renderSystem.run(world);
```

**Composition lite** (middle ground): `GameObject` holds `vector<Component*>` — better than deep inherit, still pointer chasing vs SoA pro ECS libs.

## Syntax

### Entity id + signature sketch

```cpp
using Entity = std::uint32_t;
using ComponentMask = std::uint64_t;

constexpr ComponentMask CM_Transform = 1ull << 0;
constexpr ComponentMask CM_Velocity  = 1ull << 1;
constexpr ComponentMask CM_Health    = 1ull << 2;

struct EntityRecord {
    ComponentMask mask{0};
    bool alive{true};
};
```

### System query concept

```cpp
void movementSystem(World& w) {
    for (Entity e : w.entitiesWith(CM_Transform | CM_Velocity)) {
        auto& t = w.transform(e);
        auto& v = w.velocity(e);
        t.x += v.vx * dt;
    }
}
```

## Ví dụ 1 — Beginner

Feature matrix:

```
           Move  Render  AI  Inventory
Player      ✓     ✓      ✓      ✓
Tree        ✗     ✓      ✗      ✗
Bullet      ✓     ✓      ✗      ✗
```

Inheritance forces fake empty methods; ECS adds components per entity.

## Ví dụ 2 — Real World

10k debris pieces: Transform + Velocity only — MovementSystem touches them; AISystem skips (no AI component).

OOP: 10k objects still virtual `update()` check flags — branch + vtable cost.

## Ví dụ 3 — Common Mistake

**ECS religion:** UI menu as entities — awkward.

**Components with logic heavy** — becomes OOP in disguise; keep components **data-first**.

**God system** accesses every component type — coupling.

## Ví dụ 4 — Professional

Unity DOTS / EnTT / flecs — study after hand-roll bài 3.

Hybrid: gameplay ECS + OOP engine subsystems (`Renderer`, `AudioEngine`).

## Common Mistakes

1. **Deep hierarchy** new feature = new subclass.
2. Component **inherits** ComponentBase virtual — unnecessary.
3. Entity id **reuse** without generation counter — stale reference bug.
4. System order **undefined** — implicit deps wrong.
5. Serialize **pointer** not components.

## Deep Dive

### Entity generation index

`Entity = (index << 32) | generation` — detect stale ids (EnTT style).

### Archetype

Entities same component set → chunk storage together — cache optimal.

## Practice

### Level 1 — Basic (~5)

**L1.1** ECS three letters meaning?

**L1.2** Component data or logic ideally?

**L1.3** System role?

**L1.4** One OOP pain ECS fixes?

**L1.5** Entity is class?

### Level 2 — Understanding (~5)

**L2.1** Diamond inheritance example game?

**L2.2** Empty virtual update cost?

**L2.3** Query Transform+Velocity purpose?

**L2.4** Composition lite vs ECS SoA?

**L2.5** When OOP entities OK?

### Level 3 — Application (~3)

**L3.1** Feature matrix 5 types → component list each.

**L3.2** List 4 systems + component queries.

**L3.3** Argue ECS vs OOP for your mini game 1 paragraph.

### Level 4 — Challenge (~2)

**L4.1** Design component mask 32 types bitwise query.

**L4.2** Stale entity id scenario + generation fix sketch.

### Level 5 — Expert Challenge

**L5.1** Read EnTT entity model doc — compare your sketch.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.2
Mostly **data** (POD); logic in systems (exceptions small helpers OK).

### L4.2
Destroy entity 5, reuse slot 5, old handle 5 affects wrong object — increment generation on destroy.

**Better version:** Hand-roll minimal ECS bài 3 before library.

</details>

## Debugging Challenge

Adding `FlyingEnemy : Enemy` breaks compile diamond from `Renderable` paths.

1. OOP fix painful? 2. ECS alternative?

<details>
<summary>SPOILER — Debugging</summary>

1. Virtual inheritance or refactor hierarchy mess.
2. Entity + {Transform, AI, Sprite, FlyingTag} no inheritance.

</details>

## Quiz

1. ECS composition benefit?
2. Component ideally?
3. System iterates what?
4. OOP cache issue?
5. Hybrid engine pattern?

## Homework

1. Feature matrix your game 6 entity types.
2. List components + systems diagram ASCII.
3. EnTT FAQ skim — 3 bullets.

## What You Should Remember

- Inheritance **combinatorics** explode features.
- ECS = **ids + data pools + systems**.
- Components **POD data**; systems **logic loops**.
- Phase 13 **SoA** is ECS storage why.
- Small jam **OOP OK**; scale sim **ECS wins**.

## Next Lesson

**Bài 3 — Building Minimal ECS From Scratch**
