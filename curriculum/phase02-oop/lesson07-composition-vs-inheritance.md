# Bài 7 — Composition vs Inheritance: Prefer Composition

> Phase 2 · Object-Oriented C++ · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Áp dụng **decision framework**: inheritance vs **has-a** composition.
2. Nhận **inheritance for implementation reuse** là code smell.
3. Refactor hierarchy shallow sang **composed objects** + interfaces nhỏ.
4. Hiểu **LSP** ở mức thực dụng — khi derived không thay thế base được.
5. Chọn **Strategy via composition** (`std::function` / interface member) thay deep tree.

## Điều kiện tiên quyết

- Bài 5–6: inheritance, virtual, abstract interface.
- Phase 1: `#include <functional>` (optional).

## Khái niệm

**Inheritance (is-a):** `Square : Shape` — client coi Square **là** Shape.

**Composition (has-a):** `Car` **có** `Engine`, `Wheel[]` — không `Car : Engine`.

```
Inheritance (chỉ khi LSP thật):

   Employee
      ▲
   Manager   OK nếu mọi nơi cần Employee, Manager dùng được

Composition (default):

   GameServer
   ├── SessionManager sessions_
   ├── TickScheduler   scheduler_
   └── ITransport&     transport_
```

### Decision framework

Hỏi theo thứ tự:

1. **Substitutability:** Mọi nơi dùng base, derived có **hành vi hợp lệ** không?
2. **Variation axis:** Bạn đổi **implementation** hay **identity**? Implementation → composition.
3. **Lifetime/ownership:** Part có tồn tại độc lập object cha không?
4. **Depth:** Hierarchy > 2–3 tầng? Cân nhắc flatten + compose.
5. **Compile coupling:** Cần plugin/binary boundary? Interface + composition.

**Rule of thumb curriculum:** **Prefer composition**; inheritance cho interface ổn định + LSP rõ.

## Mental Model

```
BAD:  class FlyingCar : public Car, public Airplane { ... };

GOOD: class Vehicle {
        Engine engine_;
        std::unique_ptr<IMotionStrategy> motion_;
      };
```

## Syntax

Composition với interface:

```cpp
class IPathfinder {
public:
    virtual ~IPathfinder() = default;
    virtual std::vector<Tile> find(const Tile& from, const Tile& to) = 0;
};

class NPC {
public:
    explicit NPC(std::unique_ptr<IPathfinder> pf)
        : pathfinder_{std::move(pf)} {}

    void moveTo(const Tile& goal) {
        auto path = pathfinder_->find(pos_, goal);
        // ...
    }

private:
    Tile pos_;
    std::unique_ptr<IPathfinder> pathfinder_;  // has-a
};
```

Composition với **`std::function`** (không cần hierarchy):

```cpp
class Button {
public:
    using Callback = std::function<void()>;

    void setOnClick(Callback cb) { onClick_ = std::move(cb); }
    void click() { if (onClick_) onClick_(); }

private:
    Callback onClick_;
};
```

## Ví dụ 1 — Beginner

**Sai:** `class Stack : public std::vector<int>` — lộ toàn bộ vector API, phá invariant stack.

**Đúng:**

```cpp
class Stack {
public:
    void push(int v) { data_.push_back(v); }
    int pop() {
        int v = data_.back();
        data_.pop_back();
        return v;
    }
    bool empty() const { return data_.empty(); }

private:
    std::vector<int> data_;  // has-a, không public inherit
};
```

## Ví dụ 2 — Real World

Game **Weapon** không nên `Sword : Weapon : Item : Entity` sâu vô hạn.

```cpp
class Weapon {
public:
    Weapon(std::string name, int dmg) : name_{std::move(name)}, dmg_{dmg} {}
    int damage() const { return dmg_; }
    const std::string& name() const { return name_; }

private:
    std::string name_;
    int dmg_;
};

class Combatant {
public:
    void equip(Weapon w) { weapon_ = std::move(w); }
    int attackPower() const { return weapon_.damage(); }

private:
    Weapon weapon_;  // composition
};
```

Đổi weapon = swap member, không đổi type Combatant.

## Ví dụ 3 — Common Mistake

**Square : Rectangle** — setWidth phá invariant square (LSP violation):

```cpp
class Rectangle { public: virtual void setWidth(int w); virtual void setHeight(int h); };
class Square : public Rectangle {
    void setWidth(int w) override { setHeight(w); }  // hack
};
```

**Fix:** Không inherit; dùng `Shape` interface + `Square`/`Rectangle` riêng, hoặc `std::variant`.

## Ví dụ 4 — Professional

**Entity** engine style nhẹ (pre-ECS):

```cpp
class Transform { /* pos, rot */ };
class HealthComponent { /* Bài 3 */ };

class Entity {
public:
    Transform& transform() { return transform_; }
    HealthComponent& health() { return health_; }

private:
    Transform transform_;
    HealthComponent health_;
};
```

Thêm behavior = thêm component member, không subclass Entity.

## Lỗi thường gặp

| Smell | Hướng xử lý |
|-------|-------------|
| Empty override `{}` | Interface quá lớn — split |
| Base class full of virtual defaults | Composition + strategy |
| `protected` hack for subclass | Friend hiếm hoặc compose |
| Mixin inheritance tầng 4+ | Component map / ECS |

## Deep Dive

- **Policy-based design** (Phase 7): template composition compile-time.
- **ECS** (Phase 14): composition at scale — entities = IDs, components = pools.
- **Delegate pattern** = composition + `std::function`.

## Practice

### Level 1 — Basic (~5)

1. Refactor `Stack : vector` → has-a vector.
2. `Person` has-a `Address`, không `Person : Address`.
3. Liệt kê 3 is-a sai trong đời thường (VD: Duck : Bird OK?).
4. `EmailNotifier` has-a `SmtpClient` vs inherit?
5. Vẽ has-a diagram cho `GameServer`.

### Level 2 — Understanding (~5)

6. LSP violation Square/Rectangle — giải thích caller bị gì?
7. Khi nào public inherit **đúng**? (interface + substitutability)
8. `std::function` vs `IHandler*` trade-offs?
9. Composition ảnh hưởng compile time coupling thế nào?
10. “Inherit for reuse” ví dụ từ stdlib nên tránh?

### Level 3 — Application (~3)

11. Refactor `FlyingMonster : Monster, IFly` thành compose `Movement`.
12. `AudioSystem` compose `unique_ptr<IAudio>` inject ctor.
13. UI `Panel` chứa `vector<unique_ptr<IWidget>>` thay subclass panel.

### Level 4 — Challenge (~2)

14. Viết ADR 1 trang: chọn composition cho renderer backend.
15. So sánh depth-3 inheritance vs 3 composed interfaces — maintenance.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Person/Address: address đổi, person identity giữ — has-a.
- Inherit std::vector: expose `push_front` etc. breaks stack contract.
- LSP: caller setWidth(5) setHeight(10) expect area 50; Square break.

### Level 3–4
- FlyingMonster: `Monster` + `FlyingBehavior fly_;` delegate.
- Panel composition: add/remove widgets runtime without new Panel subclass.

</details>

## Debugging Challenge

Bug: thêm `Admin : User` override `canDelete()` luôn true; sau đó `User& u = admin; if (!u.canDelete())` fail audit. Phân tích LSP / model sai.

<details>
<summary>SPOILER — Debugging</summary>

Role không phải subtype của User identity — **composition** `User` + `Role permissions_` hoặc capability set. Inheritance gợi ý mọi Admin là User substitutable mọi context — sai domain.

</details>

## Quiz

1. “Prefer composition” không có nghĩa “never inherit” — khi nào inherit?
2. has-a vs is-a một câu?
3. Strategy pattern liên quan composition thế nào?
4. Code smell empty virtual override?
5. ECS extreme form của pattern nào?

## Homework

1. Refactor 1 hierarchy cũ (giả hoặc thật) sang composition.
2. Viết decision checklist 5 câu cho project game/server.
3. Implement `Button` + `std::function` callback.

## Điều cần nhớ

- **Default: compose; inherit cho interface + LSP rõ ràng.**
- **Không inherit để reuse implementation** — inherit type relationship.
- **Square/Rectangle** là canonical LSP trap.
- Polymorphism có **runtime (virtual)** và **compile-time (template)** — Bài 8.

## Bài tiếp theo

**Bài 8 — Runtime vs compile-time polymorphism**
