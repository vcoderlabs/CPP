# Bài 5 — Inheritance: public/protected/private, virtual, vtable

> Phase 2 · Object-Oriented C++ · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Dùng **public inheritance** cho **is-a** quan hệ semantics (cẩn thận).
2. Hiểu **virtual** bật **dynamic dispatch** — gọi đúng override runtime.
3. Hình dung **vtable/vptr** ở mức khái niệm (không cần đọc assembly).
4. Biết **virtual destructor** bắt buộc khi delete qua base pointer.
5. Nhận **slice** khi copy object derived vào base by value.

## Điều kiện tiên quyết

- Bài 1–4: class, encapsulation, `const`.
- Phase 1: pointers/references cơ bản.

## Khái niệm

**Inheritance** = class derived **mở rộng** class base. **Public inheritance** thường diễn đạt substitutability: `Derived` có thể dùng nơi cần `Base` *nếu* thiết kế đúng.

```
Base* pb = new Derived;   // OK polymorphism
pb->speak();              // virtual → Derived::speak
delete pb;                // cần virtual ~Base()
```

### Access inheritance

| Base member | public inherit | protected inherit | private inherit |
|-------------|----------------|-------------------|-----------------|
| public | public in D | protected in D | private in D |
| protected | protected | protected | private |
| private | không truy cập | không | không |

Curriculum tập trung **public** inheritance; protected/private inheritance hiếm (implementation reuse — cân composition).

### Virtual & vtable (conceptual)

Object có hàm virtual → compiler thêm **vptr** (con trỏ vtable). Gọi virtual = indirect jump qua bảng hàm.

```
Derived object layout (conceptual):

  [ vptr ] ──► vtable_Derived
  [ Base subobject data ]
  [ Derived data ]
```

**Cost:** indirection + không inline dễ dàng; **benefit:** mở rộng behavior runtime.

## Mental Model

```
        Shape (abstract idea)
           ▲
           │ public
     ┌─────┴─────┐
  Circle      Rectangle
  area()      area()
```

Client:

```cpp
void printArea(const Shape& s) {
    std::cout << s.area() << '\n';  // virtual dispatch
}
```

## Syntax

```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;  // pure virtual — Bài 6
};

class Circle : public Shape {
public:
    explicit Circle(double r) : r_{r} {}
    double area() const override { return 3.14159 * r_ * r_; }

private:
    double r_;
};
```

**`override`** (C++11): compiler bắt lỗi sai chữ ký. **`final`** chặn override tiếp.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <memory>
#include <string>

class Animal {
public:
    virtual ~Animal() = default;
    virtual std::string sound() const { return "..."; }
};

class Dog : public Animal {
public:
    std::string sound() const override { return "woof"; }
};

class Cat : public Animal {
public:
    std::string sound() const override { return "meow"; }
};

void greet(const Animal& a) {
    std::cout << a.sound() << '\n';
}

int main() {
    Dog d;
    Cat c;
    greet(d);
    greet(c);
}
```

## Ví dụ 2 — Real World

Render backend engine — **strategy qua virtual** (composition thường tốt hơn — Bài 7):

```cpp
class IRenderBackend {
public:
    virtual ~IRenderBackend() = default;
    virtual void drawSprite(int id, float x, float y) = 0;
};

class OpenGLBackend : public IRenderBackend {
public:
    void drawSprite(int id, float x, float y) override {
        // gọi OpenGL API
    }
};

class NullBackend : public IRenderBackend {
public:
    void drawSprite(int, float, float) override {}  // headless server test
};
```

## Ví dụ 3 — Common Mistake

**Object slicing:**

```cpp
void takeShape(Shape s) {  // by value — CẮT phần derived!
    std::cout << s.area() << '\n';
}
Circle c{5.0};
takeShape(c);  // chỉ copy Shape subobject
```

**Fix:** `const Shape&` hoặc `const Shape*`.

**Missing virtual destructor:**

```cpp
Shape* p = new Circle{1.0};
delete p;  // UB nếu ~Shape không virtual
```

## Ví dụ 4 — Professional

Prefer **`std::unique_ptr<Shape>`** + factory (Phase 3) thay raw `new`/`delete`:

```cpp
std::unique_ptr<Shape> makeCircle(double r) {
    return std::make_unique<Circle>(r);
}
```

Virtual **không** trong ctor/destructor derived — gọi phiên bản **current** class level.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Inheritance cho code reuse only | Fragile base class |
| Quên `override` | Silent bug sai signature |
| Virtual mọi hàm “cho chắc” | Bloat vtable, perf hit |
| Public data trong base | Derived phá invariant |

## Deep Dive

- **Multiple inheritance** (Phase 12): diamond problem, virtual inheritance — tránh nếu chưa cần.
- **NVI (Non-Virtual Interface):** public non-virtual gọi private virtual — template method.
- **Devirtualization:** compiler đôi khi inline nếu biết dynamic type — không rely.

## Practice

### Level 1 — Basic (~5)

1. `Vehicle` virtual `name()`, `Car`/`Bike` override.
2. Mảng `Vehicle*` trỏ tới mixed objects; in names.
3. Thêm virtual dtor; delete qua base pointer.
4. Demo slicing: by value vs reference.
5. Vẽ vtable conceptual cho 2 derived.

### Level 2 — Understanding (~5)

6. Virtual call resolve lúc compile hay runtime?
7. `final` trên class vs method?
8. Vì sao ctor không nên gọi virtual override?
9. `sizeof(Derived)` > `sizeof(Base)` vì gì (vptr)?
10. Protected inheritance use case hiếm?

### Level 3 — Application (~3)

11. `Damageable` interface `applyDamage(int)`; `Player`, `Prop` implement.
12. `InputSource` virtual `poll()`; keyboard vs gamepad stub.
13. Refactor: thay 1 switch enum bằng virtual hierarchy nhỏ.

### Level 4 — Challenge (~2)

14. So sánh perf mental: virtual loop 1M vs switch — khi nào switch thắng?
15. Thiết kế lại `IRenderBackend` bằng **composition** + std::function — preview Bài 7.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Runtime dispatch với virtual; static bind nếu không virtual / object known type.
- Ctor: object type là `Base` trong `Base::Base()` — vtable chưa derived.
- vptr adds pointer size (8 bytes typical 64-bit).

### Level 3–4
- Switch tốt khi set types closed, hot path, cache friendly; virtual khi mở rộng plugin-style.
- Composition: `struct Renderer { std::function<void(int,float,float)> draw; };`

</details>

## Debugging Challenge

Crash khi thoát game: `delete` qua `Widget*`. `Widget` có dtor non-virtual; `Button : Widget` có `std::string label_`.

<details>
<summary>SPOILER — Debugging</summary>

Chỉ gọi `~Widget` — không gọi `~Button` → string không destroy đúng → leak/UB. **Fix:** `virtual ~Widget() = default;`

</details>

## Quiz

1. Public inheritance nghĩa semantics gì (lý tưởng)?
2. Pure virtual khác virtual thường?
3. `override` giúp gì?
4. Object slicing xảy ra khi nào?
5. vtable nằm per-object hay per-class?

## Homework

1. Mini hierarchy `Shape`/`Circle`/`Rect` + `printArea`.
2. Sửa slicing bug trong snippet tự viết.
3. Đo `sizeof` base vs derived (1 compiler, ghi chú).

## Điều cần nhớ

- Inheritance cho **is-a** thật sự — không chỉ share code.
- **Virtual dtor** khi polymorphic delete.
- **Reference/pointer** cho polymorphism; không slice by value.
- Abstract/interface tinh gọn ở Bài 6.

## Bài tiếp theo

**Bài 6 — Abstract classes & interfaces**
