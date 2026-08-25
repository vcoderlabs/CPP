# Bài 3 — Minimal ECS From Scratch

> Phase 14 · Game/Engine Programming · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Implement **World** với create/destroy entity, add/get component.
2. Dùng **`unordered_map<Entity, T>`** pedagogical — hiểu limits trước sparse set.
3. Viết **2–3 systems** query thủ công (Transform+Velocity, Health).
4. **Destroy** entity remove all components — no leaks stale.
5. Benchmark vs OOP `vector<unique_ptr<GameObject>>` — Phase 13 tie-in.

## Điều kiện tiên quyết

- Phase 12 bài 9, Phase 14 bài 2.
- Phase 4: unordered_map, vector.
- Phase 13: benchmark discipline.
- VS Code + C++17, CMake optional.

## Khái niệm

Minimal architecture:

```
World
├── nextEntityId_
├── transforms_: map<Entity, Transform>
├── velocities_: map<Entity, Velocity>
├── healths_:     map<Entity, Health>
└── create(), destroy(e), add/remove/get components

Systems: free functions World& + dt
```

Production upgrade path: sparse sets / EnTT — **this lesson map-based clarity first**.

## Mental Model

```
Entity 0: Transform, Velocity
Entity 1: Transform, Health
Entity 2: Transform, Velocity, Health

movementSystem: iterate velocities_ keys, lookup transform
damageSystem: iterate healths_
```

**Destroy entity 1:** erase keys from all maps — centralized `destroy()`.

## Syntax

### Core types

```cpp
#include <unordered_map>
#include <cstdint>
#include <cassert>

using Entity = std::uint32_t;
constexpr Entity kInvalidEntity = ~Entity{0};

struct Transform { float x{0}, y{0}; };
struct Velocity  { float vx{0}, vy{0}; };
struct Health    { int hp{100}; };

class World {
public:
    Entity create() { return nextId_++; }

    void destroy(Entity e) {
        transforms_.erase(e);
        velocities_.erase(e);
        healths_.erase(e);
    }

    void add(Entity e, Transform t) { transforms_[e] = t; }
    void add(Entity e, Velocity v)  { velocities_[e] = v; }
    void add(Entity e, Health h)    { healths_[e] = h; }

    Transform* transform(Entity e) {
        auto it = transforms_.find(e);
        return it == transforms_.end() ? nullptr : &it->second;
    }
    Velocity* velocity(Entity e) {
        auto it = velocities_.find(e);
        return it == velocities_.end() ? nullptr : &it->second;
    }
    Health* health(Entity e) {
        auto it = healths_.find(e);
        return it == healths_.end() ? nullptr : &it->second;
    }

    const std::unordered_map<Entity, Velocity>& velocities() const { return velocities_; }

private:
    Entity nextId_{0};
    std::unordered_map<Entity, Transform> transforms_;
    std::unordered_map<Entity, Velocity>  velocities_;
    std::unordered_map<Entity, Health>    healths_;
};
```

### Systems

```cpp
void movementSystem(World& w, float dt) {
    for (const auto& [e, vel] : w.velocities()) {
        Transform* t = w.transform(e);
        if (!t) continue;
        t->x += vel.vx * dt;
        t->y += vel.vy * dt;
    }
}

void applyDamage(World& w, Entity e, int dmg) {
    if (Health* h = w.health(e)) h->hp -= dmg;
}
```

## Ví dụ 1 — Beginner

Spawn 3 entities demo main:

```cpp
World world;
Entity player = world.create();
world.add(player, Transform{0, 0});
world.add(player, Velocity{1, 0});
world.add(player, Health{100});

for (int i = 0; i < 10; ++i) {
    movementSystem(world, 0.016f);
}
// print player transform x ≈ 0.16
```

**Build:**

```bash
clang++ -std=c++17 -O2 -Wall -Wextra -o ecs_min ecs_min.cpp && ./ecs_min
```

## Ví dụ 2 — Real World

Same World API — later swap storage backend without changing system code signatures (adapter internal).

## Ví dụ 3 — Common Mistake

**Sai:** forget erase component map on destroy — ghost velocity on reused id.

**Sai:** iterate `transforms_` for movement but entity lacks velocity — need query discipline.

**Sai:** store `Entity` dangling after destroy.

## Ví dụ 4 — Professional

Template `ComponentPool<T>` + sparse set next milestone; EnTT after understand manual.

Entity generation:

```cpp
struct EntityHandle { std::uint32_t index, generation; };
```

## Common Mistakes

1. **Map-only** scale 100k — profile hash miss (know limit).
2. Systems **order** wrong — move then collide vs inverse.
3. Component add **duplicate** key overwrite silent.
4. Not **const** correct system read-only passes.
5. **Shared_ptr** components — unnecessary.

## Deep Dive

### System scheduling graph

DAG order: Input → Movement → Collision → Damage → Render.

### Single-thread assumption

Phase 9 parallel systems later — read-only phases careful.

## Practice

### Level 1 — Basic (~5)

**L1.1** destroy() must do what?

**L1.2** movementSystem iterates which map?

**L1.3** Missing Transform — skip why?

**L1.4** Entity id reuse risk?

**L1.5** Component add API?

### Level 2 — Understanding (~5)

**L2.1** Map vs sparse set trade?

**L2.2** Query Transform+Velocity manual vs bitmask?

**L2.3** System free function vs class?

**L2.4** Why separate maps not one struct map?

**L2.5** Benchmark vs OOP expect?

### Level 3 — Application (~3)

**L3.1** Full World 3 components 3 systems main loop 60 iter.

**L3.2** destroy entity mid-loop safe pattern (deferred destroy queue).

**L3.3** Benchmark 10k entities movement vs OOP virtual update.

### Level 4 — Challenge (~2)

**L4.1** ComponentMask + entitiesWith vector cache.

**L4.2** Template add/get ComponentPool single map inside.

### Level 5 — Expert Challenge

**L5.1** Migrate one map to SoA vector parallel entity ids EnTT-style sketch.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Erase entity from **all** component storages.

### L3.2
Mark dead this frame; destroy end frame after systems.

### L3.3
Expect ECS map faster at 10k often — document; OOP vtable+branch.

**Better version:** Deferred destroy + generation handles production.

</details>

## Debugging Challenge

Entity moves after "destroy" — id reused same frame.

1. Bug? 2. Fix generation or defer?

<details>
<summary>SPOILER — Debugging</summary>

1. Immediate reuse id + stale handle.
2. Defer destroy end frame; or generation mismatch check.

</details>

## Quiz

1. World destroy responsibility?
2. System iterates velocities why?
3. Map ECS limit?
4. Deferred destroy why?
5. Next production storage?

## Homework

1. Complete minimal ECS project CMake VS Code.
2. Benchmark report 1k/10k map vs OOP.
3. Draw system DAG your game.

## What You Should Remember

- Hand-roll **World + maps + systems** teaches ECS guts.
- **Centralized destroy** all storages.
- Systems **query** explicit — no magic.
- Map pedagogical — **sparse/SoA** scale path.
- **Defer destroy** + **generation** stale safety.

## Next Lesson

**Bài 4 — Resource & Asset Management**
