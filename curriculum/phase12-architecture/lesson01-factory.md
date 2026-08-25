# Bài 1 — Factory & Abstract Factory

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích **vấn đề tạo object** khi ctor phụ thuộc runtime type hoặc platform.
2. Triển khai **Simple Factory**, **Factory Method**, **Abstract Factory** bằng Modern C++.
3. So sánh **virtual factory** vs **registry + function pointer/lambda** vs **`std::variant` + visitor**.
4. Nhận ra khi nào factory **che giấu quá nhiều** và nên dùng DI trực tiếp.
5. Áp dụng factory cho **game asset / enemy spawn** mà không rải `new` khắp codebase.

## Điều kiện tiên quyết

- Phase 2: inheritance, virtual, composition.
- Phase 3: RAII, `std::unique_ptr`, ownership.
- Phase 7: templates, lambdas (registry factory).
- Toolchain: **VS Code** + **Clang/GCC** (macOS/Linux) hoặc **MSVC/Clang-cl** (Windows). C++17+.

## Khái niệm

**Factory** tách **logic tạo object** khỏi **logic sử dụng object**. Client chỉ biết interface (`IEnemy`, `ITextureLoader`), không biết class cụ thể (`Goblin`, `D3DTexture`).

```
Client code                    Factory layer                 Concrete types
─────────────                  ─────────────                 ──────────────
spawn("goblin")  ──request──▶  EnemyFactory::create()  ──▶  Goblin
loadTexture(path) ──request──▶ TextureFactory::create() ──▶ OpenGLTexture / D3DTexture
```

| Pattern | Ai tạo? | Mở rộng thế nào? |
|---------|---------|------------------|
| **Simple Factory** | Một hàm/class static chọn type | Sửa factory (vi phạm OCP nếu switch lớn) |
| **Factory Method** | Subclass override `create()` | Thêm subclass factory |
| **Abstract Factory** | Family of products (UI kit, renderer backend) | Thêm factory implementation mới |

Trong C++ hiện đại, factory thường trả **`std::unique_ptr<Interface>`** — ownership rõ ràng, không leak.

## Mental Model

### Stack vs heap khi factory trả pointer

```
STACK (client)                         HEAP
┌─────────────────────┐               ┌──────────────┐
│ unique_ptr<IEnemy>  │──owns────────▶│ Goblin obj   │
│   e = factory()     │               │ vtable ──▶   │
└─────────────────────┘               └──────────────┘
     │ dtor unique_ptr ──▶ delete virtual ~Goblin()
```

Factory **không** giữ ownership lâu dài (trừ object pool — pattern khác). Client hoặc container sở hữu.

### Before → After

```
BAD:  if (type == "goblin") e = new Goblin();   // raw new, switch rải rác
GOOD: auto e = registry.create("goblin");       // một điểm đăng ký
BEST: auto e = makeEnemy<Goblin>();             // compile-time nếu type biết sẵn
```

## Syntax

### Simple Factory (Modern C++)

```cpp
enum class EnemyKind { Goblin, Orc };

std::unique_ptr<IEnemy> makeEnemy(EnemyKind k) {
    switch (k) {
        case EnemyKind::Goblin: return std::make_unique<Goblin>();
        case EnemyKind::Orc:    return std::make_unique<Orc>();
    }
    return nullptr; // hoặc throw
}
```

### Registry Factory (mở rộng không sửa switch)

```cpp
using Creator = std::function<std::unique_ptr<IEnemy>()>;

class EnemyRegistry {
public:
    void registerType(std::string id, Creator c) { map_[std::move(id)] = std::move(c); }
    std::unique_ptr<IEnemy> create(const std::string& id) const {
        if (auto it = map_.find(id); it != map_.end()) return it->second();
        throw std::runtime_error("unknown enemy: " + id);
    }
private:
    std::unordered_map<std::string, Creator> map_;
};
```

### Abstract Factory (renderer family)

```cpp
struct IRenderFactory {
    virtual ~IRenderFactory() = default;
    virtual std::unique_ptr<ITexture> createTexture() = 0;
    virtual std::unique_ptr<IShader>  createShader()  = 0;
};

struct OpenGLFactory : IRenderFactory { /* ... */ };
struct VulkanFactory : IRenderFactory { /* ... */ };
```

## Ví dụ 1 — Beginner

Simple factory cho shape 2D:

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Shape {
    virtual ~Shape() = default;
    virtual void draw() const = 0;
};

struct Circle : Shape {
    void draw() const override { std::cout << "Circle\n"; }
};

struct Square : Shape {
    void draw() const override { std::cout << "Square\n"; }
};

std::unique_ptr<Shape> makeShape(const std::string& name) {
    if (name == "circle") return std::make_unique<Circle>();
    if (name == "square") return std::make_unique<Square>();
    return nullptr;
}

int main() {
    auto s = makeShape("circle");
    if (s) s->draw();
}
```

**Build (VS Code terminal):**

```bash
# macOS / Linux
clang++ -std=c++17 -Wall -Wextra -o factory_demo factory_demo.cpp && ./factory_demo

# Windows (Developer PowerShell, MSVC)
cl /std:c++17 /EHsc /W4 factory_demo.cpp && factory_demo.exe
```

## Ví dụ 2 — Real World

Game enemy spawn từ data file (JSON key → type id):

```cpp
// Đăng ký một lần lúc startup
EnemyRegistry reg;
reg.registerType("goblin", [] { return std::make_unique<Goblin>(hp{30}); });
reg.registerType("orc",    [] { return std::make_unique<Orc>(hp{80}); });

// Runtime: đọc spawn table
for (const auto& entry : spawnTable) {
    auto enemy = reg.create(entry.typeId);
    enemy->setPosition(entry.x, entry.y);
    world.add(std::move(enemy));
}
```

**Ownership:** `world.add` nhận `unique_ptr` — không copy enemy nặng.

## Ví dụ 3 — Common Mistake

**Sai:** factory trả `IEnemy*` raw — client quên `delete`.

```cpp
IEnemy* makeBad(const std::string& t) {
    if (t == "goblin") return new Goblin(); // leak nếu exception sau đó
    return nullptr;
}
```

**Compiler:** không bắt leak — **runtime** hoặc ASan mới thấy.

**Fix:** `return std::make_unique<Goblin>();`

**Sai thứ hai:** switch factory **khổng lồ** trong mọi module — vi phạm Single Responsibility.

## Ví dụ 4 — Professional

Policy-based factory không virtual (template + concepts C++20 preview):

```cpp
template<typename ConcreteEnemy>
requires std::derived_from<ConcreteEnemy, IEnemy>
std::unique_ptr<IEnemy> make() {
    return std::make_unique<ConcreteEnemy>();
}

// Hot path compile-time — zero vtable dispatch khi type cố định
auto boss = make<Dragon>();
```

Kết hợp: registry cho data-driven spawn; template factory cho code path biết type compile-time.

## Common Mistakes

1. Trả **raw pointer** từ factory — ownership mơ hồ.
2. **Switch on string** mọi nơi thay vì registry tập trung.
3. Factory **biết quá nhiều** — import mọi concrete header → rebuild chậm.
4. Quên **virtual dtor** trên interface — `unique_ptr<IEnemy>` delete sai type.
5. Abstract Factory **overkill** khi chỉ có một product family nhỏ.

## Deep Dive

### PIMPL + Factory

Factory có thể trả `unique_ptr<IWidget>` while concrete class ẩn trong `.cpp` — giảm compile dependency (Phase 11 linking).

### Exception safety

`std::make_unique` + factory: nếu ctor throw, không leak partial state (unlike `new` + assign).

### OCP trade-off

Registry đăng ký ở startup **mở** cho plugin (dynamic load `.so`) — pattern engine modding.

## Practice

### Level 1 — Basic (~5)

**L1.1** Viết `makeShape("triangle")` trả `nullptr` — client xử lý thế nào?

**L1.2** Factory trả `unique_ptr` — ai gọi destructor?

**L1.3** Thêm case `"ellipse"` vào switch — mấy file phải sửa (simple factory)?

**L1.4** `registerType` nhận lambda — lambda capture gì nếu cần default HP?

**L1.5** Vẽ diagram: client stack, heap object, vtable.

### Level 2 — Understanding (~5)

**L2.1** Phân biệt Factory Method vs Abstract Factory — một câu mỗi cái.

**L2.2** Vì sao `std::make_unique<Base>(Derived{})` cần ctor accessible?

**L2.3** Registry vs switch — trade-off compile-time vs runtime?

**L2.4** Khi nào **không** cần factory (direct `make_unique`)?

**L2.5** Plugin load `.dll` — factory đăng ký lúc nào?

### Level 3 — Application (~3)

**L3.1** Implement `LoggerFactory` tạo `ConsoleLogger` / `FileLogger` từ config string.

**L3.2** Abstract factory `IUIFactory`: `createButton`, `createLabel` — 2 theme Dark/Light.

**L3.3** Refactor 30-dòng switch spawn → registry + unit test đăng ký.

### Level 4 — Challenge (~2)

**L4.1** Factory trả `std::variant<Goblin, Orc, Slime>` thay virtual — pros/cons.

**L4.2** Thread-safe registry (Phase 9) — `registerType` vs `create` locking.

### Level 5 — Expert Challenge

**L5.1** Thiết kế factory cho asset async load (future/promise) — ownership handoff.

## SPOILER — Solutions

<details>
<summary>Mở đáp án (chỉ sau khi đã tự làm)</summary>

### L1.1
Client check `if (!s) log error` hoặc throw — không dereference null.

### L1.2
`unique_ptr` destructor → virtual `~IEnemy` → `~Goblin`.

### L1.3
Simple factory tập trung: **1 file** (factory.cpp). Switch rải: nhiều file.

### L1.4
`[hp = 30]` capture hoặc factory nhận `SpawnParams`.

### L2.1
**Factory Method:** subclass override creation. **Abstract Factory:** family related products.

### L2.2
`make_unique` gọi `new Derived` — ctor phải visible tại call site (hoặc friend).

### L3.1 Solution sketch

```cpp
std::unique_ptr<ILogger> makeLogger(std::string_view kind) {
    if (kind == "console") return std::make_unique<ConsoleLogger>();
    if (kind == "file")    return std::make_unique<FileLogger>("app.log");
    throw std::invalid_argument("logger kind");
}
```

### L4.1
Pros: no vtable, cache-friendly. Cons: mọi visitor phải handle mọi type; thêm type = sửa variant.

**Complexity:** `create` O(1) hash map; switch O(n) types worst case.

**Better version:** `std::unordered_map<string_view, Creator>` + string interning.

</details>

## Debugging Challenge

```cpp
struct Base { virtual void go() {} }; // thiếu virtual ~Base
struct Derived : Base { ~Derived() { std::cout << "~D\n"; } };

std::unique_ptr<Base> make() { return std::make_unique<Derived>(); }
```

1. **Find:** Thiếu gì?
2. **Explain:** `~Derived` có chạy khi destroy `unique_ptr<Base>`?
3. **Fix:** Một dòng.
4. **Sanitizer:** UB không — nhưng leak resource nếu Derived owns pointer?

<details>
<summary>SPOILER — Debugging</summary>

1. Virtual destructor trên `Base`.
2. Không — undefined behavior / partial destroy.
3. `virtual ~Base() = default;`
4. Có thể leak member của Derived nếu dtor không chạy đúng.

</details>

## Quiz

1. Factory giải quyết vấn đề gì?
2. `unique_ptr` vs raw pointer từ factory?
3. Abstract Factory khác Factory Method thế nào?
4. Registry pattern lợi ích chính?
5. Khi nào factory là over-engineering?

## Homework

1. Viết enemy registry đọc 3 dòng CSV `type,x,y` spawn vào `vector<unique_ptr<IEnemy>>`.
2. So sánh file size binary: virtual vs `std::variant` (3 types) — ghi nhận xét ngắn.
3. Đọc *Game Programming Patterns* chương Factory — 3 bullet takeaway.

## What You Should Remember

- Factory = **tách creation khỏi use**; ownership = **`unique_ptr`**.
- **Registry** mở OCP hơn switch khổng lồ.
- **Abstract Factory** = family products (backend, theme).
- Luôn **virtual dtor** trên interface polymorphic.
- C++ cho phép **compile-time factory** (template) khi type biết sẵn.

## Next Lesson

**Bài 2 — Builder:** xây object phức tạp từng bước, tránh telescoping constructor.
