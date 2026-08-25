# Bài 5 — std::shared_ptr / std::weak_ptr: shared ownership & cycles

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Dùng **`std::shared_ptr`** khi **nhiều owner** cùng lifetime object — biết **cost** (control block, atomic ref count).
2. Tạo bằng **`std::make_shared`** — một allocation, cache-friendly hơn `shared_ptr(new T)`.
3. Phá **reference cycles** bằng **`std::weak_ptr`** — không tăng strong count.
4. Quyết định **unique vs shared**: default `unique_ptr`, shared chỉ khi semantics yêu cầu.
5. Nhận anti-pattern: `shared_ptr` everywhere, cyclic graphs, `this` shared_from_this sai.

## Điều kiện tiên quyết

- Bài 4 (`unique_ptr`).
- Phase 2: inheritance, virtual dtor.

## Khái niệm

**Shared ownership:** object destroy khi **strong count = 0**.

```
shared_ptr ──┐
shared_ptr ──┼──► [object T] + [control block: strong_count, weak_count]
shared_ptr ──┘
```

**`weak_ptr`:** observe không own — `lock()` → temporary `shared_ptr` nếu còn sống.

**Cycle leak:**

```
A ──shared──► B
▲            │
└──shared────┘
strong counts never 0 → leak
```

Fix: một chiều `weak_ptr` (parent→child weak, child→parent shared) hoặc restructure ownership.

## Mental Model

```
make_shared<Foo>()
  ┌──────────────────────────────┐
  │ control block | Foo object   │  single heap chunk
  └──────────────────────────────┘

weak_ptr::lock()
  if strong>0 → shared_ptr copy
  else → empty shared_ptr
```

## Cú pháp

```cpp
#include <memory>

auto p = std::make_shared<int>(42);
std::shared_ptr<int> q = p;   // ref count 2
p.reset();                    // count 1, object lives
q.reset();                    // count 0, destroy

std::weak_ptr<int> w = q;     // before reset — observe
if (auto locked = w.lock()) { /* use *locked */ }

// Convert unique → shared (rare):
// std::shared_ptr<T> s = std::move(unique); // need shared_ptr move ctor from unique
```

**`enable_shared_from_this`:** class base helper — chỉ dùng khi object **đã** managed by `shared_ptr`.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <memory>

int main() {
    auto a = std::make_shared<std::string>("hello");
    std::shared_ptr<std::string> b = a;
    std::cout << "use_count=" << a.use_count() << '\n';  // 2
    b.reset();
    std::cout << *a << " count=" << a.use_count() << '\n';
}
```

## Ví dụ 2 — Real World

Asset cache engine — shared read-only mesh:

```cpp
#include <memory>
#include <string>
#include <unordered_map>

class Mesh { /* GPU data */ public: explicit Mesh(std::string path); };

class MeshCache {
public:
    std::shared_ptr<const Mesh> load(const std::string& path) {
        if (auto it = cache_.find(path); it != cache_.end())
            return it->second;
        auto m = std::make_shared<Mesh>(path);
        cache_[path] = m;
        return m;
    }
private:
    std::unordered_map<std::string, std::shared_ptr<const Mesh>> cache_;
};
```

Nhiều entity **share** mesh — unload khi cache entry evict + no external refs.

## Ví dụ 3 — Common Mistake

Cycle + `shared_ptr` parent/child:

```cpp
#include <memory>

struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;  // cycle if both strong
};

void leakCycle() {
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b;
    b->prev = a;  // LEAK — counts stay >=1
}
```

**Fix:** `std::weak_ptr<Node> prev;` trên child back-ref.

## Ví dụ 4 — Professional

Observer không extend lifetime — `weak_ptr`:

```cpp
#include <memory>
#include <vector>
#include <algorithm>

class EventSource {
public:
    void subscribe(const std::shared_ptr<class IListener>& listener) {
        listeners_.emplace_back(listener);
    }
    void notify() {
        listeners_.erase(
            std::remove_if(listeners_.begin(), listeners_.end(),
                [](const std::weak_ptr<IListener>& w) {
                    return w.expired();
                }),
            listeners_.end());
        for (auto& w : listeners_) {
            if (auto s = w.lock()) s->onEvent();
        }
    }
private:
    std::vector<std::weak_ptr<class IListener>> listeners_;
};
```

Source **không** own listeners — tránh cycle và leak subscribers.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| `shared_ptr` default thay `unique_ptr` | Atomic overhead, ownership mơ hồ |
| `shared_ptr(this)` trong ctor | Double control block → double delete |
| Cyclic `shared_ptr` | Memory leak |
| Mix `shared_ptr` từ `new` riêng lẻ | Extra allocation, exception path leak |
| Long-lived `shared_ptr` to huge object | RAM không giải phóng — design cache/evict |

## Deep Dive

- **Aliasing constructor:** `shared_ptr` trỏ subobject — advanced.
- **Atomic ref count** — thread-safe increment; object data **không** tự thread-safe.
- **`owner_before`** — compare identity control block.

## Practice

### Level 1 — Basic (~5)

1. Object destroy khi strong count bao nhiêu?
2. `weak_ptr` tăng strong count không?
3. `use_count()` dùng để debug — tại sao không logic production?
4. `make_shared` vs `shared_ptr(new T)` — allocation khác gì?
5. Default ownership pointer curriculum khuyên?

### Level 2 — Understanding (~5)

6. Vẽ cycle A↔B và fix bằng weak.
7. Khi nào mesh cache dùng shared hợp lý?
8. `enable_shared_from_this` dùng khi nào?
9. `shared_ptr<const T>` ý nghĩa?
10. Copy `shared_ptr` cost?

### Level 3 — Application (~3)

11. Sửa `Node` cycle — một chiều weak.
12. Cache `shared_ptr<Texture>` + hàm `evict(path)`.
13. Listener list weak — subscribe/unsubscribe sketch.

### Level 4 — Challenge (~2)

14. So sánh ownership graph: scene tree parent owns children (`unique_ptr`) vs all `shared_ptr`.
15. Thiết kế rule: “chỉ cache và async handoff dùng shared” — viết guideline team.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Destroy at strong count 0.
- weak does not extend life; lock() bumps temporarily.
- Prefer unique; shared for shared cache/observer graphs.

### Level 3–4
- Child holds `weak_ptr<Parent>`; parent `vector<unique_ptr<Child>>`.
- Scene tree: unique down, raw/non-owning up — zero cycle.

</details>

## Debugging Challenge

```cpp
struct Widget : std::enable_shared_from_this<Widget> {
    std::shared_ptr<Widget> getPtr() {
        return shared_from_this();
    }
};

void oops() {
    Widget w;
    auto p = w.getPtr();  // UB
}
```

Giải thích và sửa.

<details>
<summary>SPOILER — Debugging</summary>

`shared_from_this` requires object **already** owned by `shared_ptr`. Stack `Widget w` → UB. **Fix:** `auto w = std::make_shared<Widget>(); auto p = w->getPtr();`

</details>

## Quiz

1. Strong count = 0 → điều gì xảy ra?
2. Cycle leak fix bằng gì?
3. `weak_ptr::lock()` return gì nếu object dead?
4. Vì sao không `shared_ptr` mọi chỗ?
5. Virtual dtor với `shared_ptr<Base>`?

## Homework

1. Implement cycle fix Node parent/child.
2. Benchmark không cần chạy — liệt kê 2 overhead của `shared_ptr` vs raw/unique.
3. Refactor một `shared_ptr` không cần thiết → `unique_ptr`.

## Điều cần nhớ

- **Default: `unique_ptr`** — shared là ngoại lệ có lý do.
- **`make_shared`** — prefer over split new.
- **Cycles = weak back-edges** hoặc redesign ownership tree.
- **`enable_shared_from_this`** chỉ sau object trong `shared_ptr`.

## Bài tiếp theo

**Bài 6 — Dangling, use-after-free, double-free, memory leaks**
