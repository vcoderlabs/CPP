# Bài 1 — Classes & Objects: thành viên, `this`

> Phase 2 · Object-Oriented C++ · Độ khó ★★☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **class** (bản thiết kế) và **object** (thể hiện cụ thể trong bộ nhớ).
2. Khai báo **member data** và **member functions**; hiểu chúng gắn với từng object.
3. Giải thích **`this`** là con trỏ tới object đang gọi hàm thành viên.
4. Dự đoán object nằm **stack hay heap** và lifetime bắt đầu/kết thúc khi nào.
5. Viết class nhỏ với interface rõ ràng, không lộ trạng thái nội bộ bừa bãi.

## Điều kiện tiên quyết

- Phase 1: biến, kiểu, hàm, scope, `struct`, tham chiếu cơ bản.
- Toolchain Phase 0: biên dịch `.cpp` trong VS Code (Windows / macOS / Linux).
- Chuẩn C++: curriculum dùng **C++17** trở lên (`-std=c++17`).

## Khái niệm

**Class** mô tả *cấu trúc dữ liệu + hành vi* chung cho một loại thực thể. **Object** là một biến có kiểu class — mỗi object có bản sao **member data** riêng, nhưng **member functions** (code) thường dùng chung (một bản trên đĩa, nhiều object gọi).

```
Class Player          Object trên stack          Object khác
┌──────────────┐      ┌──────────────┐           ┌──────────────┐
│ std::string  │      │ name="An"    │           │ name="Binh"  │
│ int hp       │  →   │ hp=100       │     +     │ hp=80        │
│ void attack()│      │ (trong stack)│           │ (trong stack)│
└──────────────┘      └──────────────┘           └──────────────┘
     blueprint              instance                  instance
```

Compiler **không** “chạy class”. Class chỉ tồn tại lúc biên dịch. Runtime chỉ có **objects** và mã máy của member functions.

### `this`

Trong member function không-`static`, compiler ngầm truyền **`this`** — con trỏ tới object đang gọi. `this->hp` và `hp` (trong thân hàm) thường cùng nghĩa. Dùng `this` khi cần phân biệt tham số và member (ví dụ `this->name = name`).

## Mental Model

```
Stack frame khi gọi p.attack()

  p  (object Player trên stack)
  ┌─────────────────┐
  │ name            │
  │ hp              │
  └────────▲────────┘
           │ this trỏ vào đây
  attack() { hp -= 10; }   // sửa hp của *this*
```

- **Khởi tạo object:** compiler gọi constructor (Bài 2) — lifetime **bắt đầu**.
- **Hủy object:** destructor khi ra khỏi scope (stack) hoặc `delete` (heap) — lifetime **kết thúc**.
- Member function **không copy** mỗi object; chỉ data members chiếm RAM theo số object.

## Syntax

```cpp
class TênClass {
public:
    // interface — phần bên ngoài được phép dùng
    void memberFunc();

private:
    // implementation detail — ẩn khỏi client
    int dataMember_{};
};

// Định nghĩa ngoài class (tùy chọn)
void TênClass::memberFunc() {
    // this->dataMember_ ...
}
```

Quy ước Modern C++: `class` mặc định **private**; `struct` mặc định **public** — dùng `struct` cho POD/agregate đơn giản, `class` khi có invariant cần bảo vệ.

## Ví dụ 1 — Beginner

Class `Counter` đếm số lần gọi `tick()`:

```cpp
#include <iostream>

class Counter {
public:
    void tick() { ++count_; }
    int value() const { return count_; }

private:
    int count_{0};  // khởi tạo in-class (C++11+)
};

int main() {
    Counter a;
    Counter b;
    a.tick();
    a.tick();
    b.tick();
    std::cout << a.value() << ' ' << b.value() << '\n';  // 2 1
}
```

`a` và `b` là hai object độc lập — mỗi cái có `count_` riêng trên stack.

## Ví dụ 2 — Real World

`Vec2` cho game 2D — member functions thao tác trên chính object:

```cpp
#include <cmath>

class Vec2 {
public:
    Vec2(float x, float y) : x_{x}, y_{y} {}

    float length() const {
        return std::sqrt(x_ * x_ + y_ * y_);
    }

    Vec2 normalized() const {
        const float len = length();
        if (len == 0.f) return *this;
        return Vec2{x_ / len, y_ / len};
    }

    void translate(float dx, float dy) {
        x_ += dx;
        y_ += dy;
    }

    float x() const { return x_; }
    float y() const { return y_; }

private:
    float x_, y_;
};
```

`const` sau hàm: promise không sửa object — gọi được trên `const Vec2&`.

## Ví dụ 3 — Common Mistake

**Lỗi:** dùng member function `static`-like — không có `this`, nhưng vẫn truy cập member không qua object:

```cpp
class Bad {
public:
    int get() { return value_; }  // OK
    static int broken();          // KHÔNG có this
private:
    int value_{};
};
// int Bad::broken() { return value_; }  // LỖI biên dịch
```

**Runtime UB:** trả về tham chiếu tới member local tạm — ngoài phạm vi bài, nhưng hay gặp khi nhầm object lifetime.

## Ví dụ 4 — Professional

Tách `.h` / `.cpp` — `player.h` khai báo; `player.cpp` define ctor/`takeDamage`/`isAlive`. Build mọi OS:

```bash
c++ -std=c++17 -Wall -Wextra player.cpp main.cpp -o game
```

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Quên `;` sau `class { ... }` | Lỗi biên dịch kỳ lạ ở dòng sau |
| Mọi thứ `public` | Phá encapsulation — Bài 3 |
| Member function không `const` khi chỉ đọc | Không gọi được trên `const` object |
| Nhầm class vs object khi debug | Sửa “class” nhưng không rebuild object mới |

## Deep Dive

- **Object layout:** alignment/padding — `sizeof(MyClass)` có thể > tổng members (Phase 3).
- **`this` kiểu:** `T*` hoặc `const T*` tùy hàm `const`.

## Practice

### Level 1 — Basic (~5)

1. Class `Rectangle` với `width`, `height`, hàm `area()`.
2. Hai object `Rectangle`; in diện tích khác nhau.
3. Thêm `scale(float factor)` nhân cả hai cạnh.
4. Dùng `this->width` trong một hàm (so sánh với bỏ `this`).
5. Vẽ stack diagram: hai `Rectangle` trong `main`.

### Level 2 — Understanding (~5)

6. Giải thích vì sao `a.tick()` biết sửa `count_` của `a`, không phải `b`.
7. Khi nào cần viết `T::func()` ngoài class thay vì inline trong class?
8. `const` member function khác non-`const` ở chỗ compiler kiểm tra gì?
9. `struct Point { int x, y; };` vs `class Point` — khác default access thôi?
10. Dự đoán output nếu truyền `Counter` by value vs by reference vào hàm.

### Level 3 — Application (~3)

11. Class `BankAccount`: nạp/rút/số dư; không cho số dư âm.
12. Class `Stopwatch`: `start`, `stop`, `elapsedMs` (dùng `<chrono>`).
13. Tách `Stopwatch` thành `.h` + `.cpp`; CMakeLists tối thiểu.

### Level 4 — Challenge (~2)

14. Class `StringView`-like đơn giản: con trỏ + length (chưa copy string) — chỉ đọc.
15. Thiết kế `Inventory` slot cố định (mảng) — chưa dùng `vector` (Phase 4).

<details>
<summary>SPOILER — Solutions (chỉ mở khi đã tự làm)</summary>

### Level 1
- **Bài 1–3:** `area() const { return width_ * height_; }`; hai object khác kích thước.
- **Bài 4:** `this->width_ = width;` khi tham số trùng tên member.
- **Bài 5:** Hai khối stack riêng, mỗi khối có bản copy members.

### Level 2
- **Bài 6:** `this` trỏ object gọi; binding tại call site.
- **Bài 7:** Giảm compile time, ẩn implementation, tránh circular include.
- **Bài 8:** Compiler cấm gán member trong hàm `const`.
- **Bài 9:** Đúng — khác default visibility; semantic convention quan trọng hơn.
- **Bài 10:** By value copy object + `count_`; by ref dùng chung state.

### Level 3–4 (phác thảo)
- **BankAccount:** private `balance_`; `withdraw` kiểm tra `amount <= balance_`.
- **Stopwatch:** lưu `time_point`; `elapsed` = diff khi stopped.
- **StringView-like:** `const char* data_; std::size_t size_;` — không sở hữu bộ nhớ (preview ownership Phase 3).

</details>

## Debugging Challenge

```cpp
class Widget {
public:
    int id() { return id_; }
private:
    int id_{0};
};

void printId(const Widget& w) {
    std::cout << w.id() << '\n';  // dòng này
}
```

1. Compiler báo gì? 2. Sửa tối thiểu? 3. Vì sao `const` object cần `const` member?

<details>
<summary>SPOILER — Debugging</summary>

1. Không thể gọi non-`const` member trên `const Widget&`.
2. Đổi thành `int id() const { return id_; }`.
3. `const` reference promise không sửa object; non-`const` member có thể sửa → vi phạm contract.

</details>

## Quiz

1. Class tồn tại lúc runtime không?
2. Mỗi object có bản copy member **functions** riêng không?
3. `this` có thể null không? (trong member function bình thường)
4. Default access của `class` vs `struct`?
5. `explicit` constructor (preview) giải quyết vấn đề gì?

## Homework

1. Hoàn thiện `Player` + `Vec2` mini-demo in ra combat log đơn giản.
2. Đọc stack diagram cho 3 object cùng class trong một hàm.
3. (Tùy chọn) Refactor một `struct` Phase 1 thành `class` có private fields.

## Điều cần nhớ

- **Class = blueprint; object = instance có lifetime riêng.**
- Member data **per object**; code member function **shared**.
- **`this`** = con trỏ tới object hiện tại; **`const`** member = chỉ đọc.
- Chuẩn bị cho Bài 2: construction/destruction định nghĩa khi lifetime bắt đầu/kết thúc.

## Bài tiếp theo

**Bài 2 — Constructors, destructors, initialization lists, delegating constructors**
