# Bài 5 — Scene, Entity & Spatial Partitioning

> Phase 14 · Game/Engine Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **Scene** as container: entities, systems tick, load/unload boundary.
2. Phân biệt **scene graph** (hierarchy transform) vs **flat ECS world**.
3. Hiểu **spatial partitioning** mục đích: cull, collision broadphase, queries.
4. Biết **uniform grid**, **quadtree**, **BVH** — concept + when which.
5. Không implement full physics — **integration point** design only.

## Điều kiện tiên quyết

- Phase 14 bài 2–3: ECS World.
- Phase 6: trees/grids basics.
- Phase 13: complexity intuition.
- VS Code + C++17.

## Khái niệm

**Scene** = gameplay level instance:

```
Scene "forest_01"
├── World (ECS entities/components)
├── Active systems list + order
├── Resource references (tilemap, music handle)
└── load()/unload()/update(dt)
```

**Scene graph (rendering legacy):**

```
Root
 └── Player
      └── Sword (local transform parent chain)
```

ECS approach: **Transform** + **Parent** component; system computes world matrix — no deep OOP node.

**Spatial partitioning** — divide space to reduce O(n²) checks:

| Structure | Best when |
|-----------|-----------|
| **Uniform grid** | Similar size objects, dense world |
| **Quadtree** | 2D sparse uneven distribution |
| **BVH** | 3D rendering raycast, varied sizes |
| **Brute force** | n < ~100 — often enough prototype |

## Mental Model

```
All entities brute:     n*(n-1)/2 pairs

Grid cell size C:       only check entities in same/adjacent cells
                        ~O(n) average uniform distribution

Render cull:            camera frustum vs grid cells → visible set
```

## Syntax

### Uniform grid sketch

```cpp
#include <unordered_map>
#include <vector>
#include <cstdint>

using Entity = std::uint32_t;

struct CellKey {
    int cx, cy;
    bool operator==(const CellKey& o) const { return cx == o.cx && cy == o.cy; }
};

struct CellKeyHash {
    std::size_t operator()(CellKey k) const {
        return std::hash<int>()(k.cx) ^ (std::hash<int>()(k.cy) << 1);
    }
};

class UniformGrid {
public:
    void insert(Entity e, float x, float y, float cellSize) {
        CellKey k{int(x / cellSize), int(y / cellSize)};
        grid_[k].push_back(e);
        entityCell_[e] = k;
    }

    std::vector<Entity> queryNeighbors(float x, float y, float cellSize) const {
        std::vector<Entity> out;
        int cx = int(x / cellSize), cy = int(y / cellSize);
        for (int dy = -1; dy <= 1; ++dy)
            for (int dx = -1; dx <= 1; ++dx) {
                CellKey k{cx + dx, cy + dy};
                if (auto it = grid_.find(k); it != grid_.end())
                    for (Entity e : it->second) out.push_back(e);
            }
        return out;
    }

private:
    std::unordered_map<CellKey, std::vector<Entity>, CellKeyHash> grid_;
    std::unordered_map<Entity, CellKey> entityCell_;
};
```

### Scene wrapper

```cpp
class Scene {
public:
    void load(const std::string& path);
    void unload();
    void update(float dt);
    World& world() { return world_; }
private:
    World world_;
    UniformGrid broadphase_;
};
```

## Ví dụ 1 — Beginner

100 entities brute 4950 pairs; grid cell 10 units maybe ~300 pair checks — measure your distribution.

## Ví dụ 2 — Real World

Open world: streaming **scene chunks** load/unload by player grid cell; each chunk own ECS subset.

Server (Phase 15): interest management — only replicate entities in neighbor cells to client.

## Ví dụ 3 — Common Mistake

**Grid cell too large** — still many per cell no win.

**Grid too small** — entity spans cells not inserted all — missed collision.

**Parent transform** not updated before broadphase — wrong cell.

## Ví dụ 4 — Professional

Physics engine (Box2D, PhysX) owns internal tree — your ECS **sync** Transform ↔ physics body at boundaries (bài 6).

## Common Mistakes

1. Scene **God object** owns everything Singleton.
2. Rebuild grid **every frame** O(n) OK; forget **clear** stale cells.
3. Quadtree premature **prototype** n=50.
4. Mix scene graph pointer parent with ECS duplicate truth.
5. **Floating origin** large coords precision — rebase world periodically.

## Deep Dive

### Hierarchical transform system

Post-order traverse Parent edges compute `worldMatrix`.

### Loose octrees / multi-grid

Large entities in multiple cells.

## Practice

### Level 1 — Basic (~5)

**L1.1** Scene contains what 3 things?

**L1.2** Broadphase purpose?

**L1.3** Grid cell size effect?

**L1.4** Quadtree dimension?

**L1.5** Brute force OK when?

### Level 2 — Understanding (~5)

**L2.1** Scene graph vs ECS transform?

**L2.2** queryNeighbors 3x3 why?

**L2.3** Chunk streaming concept?

**L2.4** Interest management server?

**L2.5** Reinsert entity when move cell?

### Level 3 — Application (~3)

**L3.1** UniformGrid insert + query demo print neighbor count.

**L3.2** Scene load spawn 20 entities from list file.

**L3.3** Compare brute vs grid pair count code instrument.

### Level 4 — Challenge (~2)

**L4.1** Parent component world pos compute recursive.

**L4.2** Chunk load/unload entity migrate between World instances.

### Level 5 — Expert Challenge

**L5.1** Design doc frustum cull + grid visible set pipeline.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L2.5
When entity crosses cell boundary — remove old cell list, insert new.

### L3.3
Print pairs brute vs grid candidates — grid ≤ brute always.

**Better version:** Use physics lib broadphase before custom BVH production.

</details>

## Debugging Challenge

Missed collision two entities overlapping — one not in queried cells.

1. Causes? 2. Fix?

<details>
<summary>SPOILER — Debugging</summary>

1. Cell size too small entity not reinserted; query radius wrong; sync transform late.
2. Rebuild grid each frame prototype; or track cell change; larger entity multi-cell insert.

</details>

## Quiz

1. Scene role?
2. Broadphase why?
3. Uniform grid trade?
4. Parent transform ECS?
5. Streaming chunks?

## Homework

1. Grid vs brute pair counter 200 random entities.
2. Scene load file 10 spawns into World.
3. Sketch quadtree vs grid your game world.

## What You Should Remember

- **Scene** = world instance + systems + assets boundary.
- **Spatial partition** for scale — not always day one.
- **Grid** simple 2D start; **physics lib** often owns 3D tree.
- **Parent** component replaces deep scene graph OOP.
- Server **interest** = spatial relevance (Phase 15).

## Next Lesson

**Bài 6 — Render & Physics Integration Boundaries**
