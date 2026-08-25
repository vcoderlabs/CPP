# Bài 4 — Resource & Asset Management

> Phase 14 · Game/Engine Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Thiết kế **ResourceManager** — load, cache, reference by handle/id.
2. Dùng **`std::shared_ptr` vs unique ownership** + cache map — Phase 3 RAII.
3. **Handle indirection** (`TextureId`) — stable reference, hot reload pointer swap.
4. Async load preview — background thread returns, main thread commit (Phase 9).
5. Tránh load duplicate path, circular includes, GPU resource lifetime.

## Điều kiện tiên quyết

- Phase 3: smart pointers, RAII, Rule of Zero.
- Phase 11: filesystem, CMake asset path.
- Phase 12: Factory/Adapter for loaders.
- VS Code + C++17.

## Khái niệm

```
Request "textures/hero.png"
    → cache hit? return existing Handle
    → miss? load file → store → return Handle

Sprite component stores TextureHandle not raw GPU pointer
```

| Pattern | Use |
|---------|-----|
| `Handle = uint32_t` index + generation | stable, serializable |
| `shared_ptr` cache value | auto evict hard — refcount |
| `unique_ptr` + explicit cache | engine control unload |
| Path string key | cache dedup |

**Ownership:** GPU texture owned by **RenderDevice/ResourceManager** — gameplay holds Handle only.

## Mental Model

```
STACK/HANDLE              RESOURCE CACHE (manager)           GPU/HEAP
Sprite.texId = 7    ──▶   table[7] → TextureAsset          GLuint texId
                          path → 7 map
                          refcount or manual unload policy
```

Destroy texture: invalidate handle generation — components detect stale.

## Syntax

### Handle + cache

```cpp
#include <memory>
#include <string>
#include <unordered_map>

using TextureHandle = std::uint32_t;

struct TextureAsset {
    std::string path;
    unsigned gpuId{0}; // placeholder API id
};

class TextureManager {
public:
    TextureHandle load(const std::string& path) {
        if (auto it = pathToHandle_.find(path); it != pathToHandle_.end())
            return it->second;
        auto asset = std::make_shared<TextureAsset>();
        asset->path = path;
        asset->gpuId = uploadPlaceholder(path); // Adapter to GL/Vulkan
        TextureHandle h = static_cast<TextureHandle>(assets_.size());
        assets_.push_back(asset);
        pathToHandle_[path] = h;
        return h;
    }

    const TextureAsset* get(TextureHandle h) const {
        if (h >= assets_.size()) return nullptr;
        return assets_[h].get();
    }

private:
    std::vector<std::shared_ptr<TextureAsset>> assets_;
    std::unordered_map<std::string, TextureHandle> pathToHandle_;

    static unsigned uploadPlaceholder(const std::string& path) {
        (void)path;
        return 1u; // stub
    }
};
```

### Sprite component data-only

```cpp
struct Sprite { TextureHandle texture{}; float u0{0}, v0{0}, u1{1}, v1{1}; };
```

## Ví dụ 1 — Beginner

Double load same path — cache returns same handle:

```cpp
TextureManager tm;
auto a = tm.load("a.png");
auto b = tm.load("a.png");
assert(a == b);
```

## Ví dụ 2 — Real World

Hot reload: manager reloads `hero.png`, swaps `shared_ptr` at handle index — sprites unchanged handle value, render sees new gpuId.

Packaging: build ships `assets.pak` — manager reads virtual path mount.

## Ví dụ 3 — Common Mistake

**Sai:** every Sprite `shared_ptr<Texture>` — refcount churn duplicate paths.

**Sai:** unload texture while handle still in components — UAF render.

**Sai:** load sync big level **main thread** — frame hitch.

## Ví dụ 4 — Professional

Separate **metadata** (cpu) vs **GPU resource** (gpu thread submit). `RenderSystem` resolves Handle → gpuId each frame or cached bind table.

Reference: `entt::resource`, custom pool Phase 3 style.

## Common Mistakes

1. **Path string compare** case sensitivity Windows/macOS.
2. No **working directory** rule VS Code launch cwd.
3. **Circular** `#include` mesh header in gameplay — handle only forward.
4. Leak GPU — no RAII wrapper `GlTexture`.
5. **shared_ptr cycles** loader callbacks.

## Deep Dive

### std::filesystem path key

Normalize canonical path for cache key cross-platform.

### Stream async

`std::async` load png bytes → main thread upload GPU — Phase 9 sync.

## Practice

### Level 1 — Basic (~5)

**L1.1** Handle vs raw pointer benefit?

**L1.2** Cache dedup key?

**L1.3** Who owns GPU texture?

**L1.4** Sprite stores what?

**L1.5** Double load path result?

### Level 2 — Understanding (~5)

**L2.1** shared_ptr cache evict issue?

**L2.2** Hot reload mechanism?

**L2.3** Async load main thread rule GPU APIs?

**L2.4** Generation stale handle?

**L2.5** vs Factory pattern load?

### Level 3 — Application (~3)

**L3.1** TextureManager load/get + unit test dedup.

**L3.2** RAII GlTexture stub dtor decrements leak counter.

**L3.3** Sprite component + RenderSystem resolve handle log.

### Level 4 — Challenge (~2)

**L4.1** Reference counting manual + unload when zero.

**L4.2** Async load queue mock commit frame N+1.

### Level 5 — Expert Challenge

**L5.1** Package mount VFS path resolve design doc.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L2.3
Most GPU APIs require create/upload from **main/render thread** — worker prepares bytes only.

### L4.1
`refcount[h]--; if 0 erase GPU` — manager tracks.

**Better version:** Handles + centralized manager — never raw GPU in gameplay components.

</details>

## Debugging Challenge

Textures black after reload — new gpuId but RenderSystem caches old bind.

1. Fix? 2. Invalidate cache when?

<details>
<summary>SPOILER — Debugging</summary>

1. Per-handle version or invalidate bind cache on reload event.
2. Manager signals dirty handle set each reload.

</details>

## Quiz

1. Handle purpose?
2. Cache dedup how?
3. GPU ownership?
4. Async load thread split?
5. Hot reload idea?

## Homework

1. TextureManager full stub + 3 path tests.
2. Document asset cwd VS Code launch.json.
3. List unload policy options 3 bullets.

## What You Should Remember

- Gameplay holds **handles**, manager owns **resources**.
- **Cache** by normalized path — no duplicate load.
- **RAII** GPU wrappers — Phase 3 non-negotiable.
- **Async** load bytes off thread; GPU create main thread typical.
- Hot reload = swap asset at handle index + invalidate render cache.

## Next Lesson

**Bài 5 — Scene, Entity & Spatial Partitioning (Conceptual)**
