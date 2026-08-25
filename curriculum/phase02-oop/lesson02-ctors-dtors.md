# Bài 2 — Constructors, Destructors, Init Lists, Delegating Ctors

> Phase 2 · Object-Oriented C++ · Độ khó ★★☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **initialization** (constructor) và **assignment** (toán tử gán).
2. Viết **constructor**, **destructor**, và **member initializer list** đúng thứ tự.
3. Dùng **delegating constructor** (C++11) tránh lặp logic.
4. Dự đoán thứ tự gọi ctor/dtor khi object nested hoặc trong container.
5. Áp dụng **Rule of 0** preview — ưu tiên member tự quản lý tài nguyên.

## Điều kiện tiên quyết

- Bài 1: class, object, `this`, `const` member.
- Phase 1: references, `std::string` cơ bản.

## Khái niệm

**Constructor** không phải “hàm tạo object” theo nghĩa OS cấp RAM — compiler đã reserve storage. Constructor **khởi tạo** từng subobject/member (initialization). **Destructor** chạy khi lifetime kết thúc — dọn dẹp trước khi storage được thu hồi.

```
Lifetime object stack:

  scope enter → [ ctor members theo thứ tự khai báo ]
              → [ ctor body ]
              → ... dùng object ...
  scope exit  → [ dtor body ]
              → [ dtor members ngược thứ tự ]
```

### Init list vs gán trong body

```cpp
Widget(int n) : count_{n} {}           // initialization ✓
Widget(int n) { count_ = n; }           // default-init rồi assign — kém với const/ref/member không default
```

Members **`const`**, **reference**, hoặc không có default constructor **bắt buộc** init list.

### Delegating constructor

Một constructor gọi constructor khác cùng class — tránh duplicate validation:

```cpp
Player() : Player("Unknown") {}
Player(std::string name) : name_{std::move(name)}, hp_{100} {}
```

## Mental Model

```
Player p{"An"};   // stack

  ┌─────────────────────────────┐
  │ std::string name_  (heap?)  │  ← string ctor trong init list
  │ int hp_ = 100               │
  └─────────────────────────────┘
         ↑
    Player::Player ctor chạy 1 lần
         ↓ scope kết thúc
    ~Player → ~string → hp_ trivial
```

## Syntax

```cpp
class T {
public:
    T();                              // default
    explicit T(int x);                // converting (explicit!)
    T(const T& other);                // copy (compiler-generated nếu hợp lệ)
    T(T&& other) noexcept;            // move — Phase 5
    ~T();                             // destructor

    T(int a, int b) : a_{a}, b_{b} {} // init list
    T(int a) : T(a, 0) {}             // delegating
private:
    int a_, b_;
};
```

`= default` / `= delete` (Modern C++):

```cpp
T() = default;
T(const T&) = delete;  // không cho copy
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>

class Greeter {
public:
    Greeter() : Greeter("World") {}  // delegate

    explicit Greeter(std::string target)
        : target_{std::move(target)} {
        std::cout << "ctor: " << target_ << '\n';
    }

    ~Greeter() {
        std::cout << "dtor: " << target_ << '\n';
    }

    void greet() const {
        std::cout << "Hello, " << target_ << "!\n";
    }

private:
    std::string target_;
};

int main() {
    Greeter g{"C++"};
    g.greet();
}  // ~Greeter in "dtor: C++"
```

## Ví dụ 2 — Real World

`ConnectionConfig` game server — validate trong ctor, không object invalid:

```cpp
#include <stdexcept>
#include <string>

class ConnectionConfig {
public:
    ConnectionConfig(std::string host, unsigned short port)
        : host_{std::move(host)}, port_{port} {
        if (host_.empty()) throw std::invalid_argument("host empty");
        if (port == 0) throw std::invalid_argument("port zero");
    }

    const std::string& host() const { return host_; }
    unsigned short port() const { return port_; }

private:
    std::string host_;
    unsigned short port_;
};
```

Object **luôn** ở trạng thái hợp lệ sau ctor thành công — invariant (Bài 3).

## Ví dụ 3 — Common Mistake

**Thứ tự init list ≠ thứ tự tham số — theo thứ tự KHAI BÁO trong class:**

```cpp
class Bug {
public:
    Bug(int x) : b_{x}, a_{b_} {}  // a_ dùng b_ chưa init đúng → UB
private:
    int a_, b_;
};
```

Compiler **cảnh báo** (`-Wreorder`) trên Clang/GCC nếu bật `-Wall`.

## Ví dụ 4 — Professional

Rule of 0 — class chỉ gồm members tự RAII (`std::string`, `std::vector` — Phase 4):

```cpp
#include <vector>
#include <string>

class SessionLog {
public:
    SessionLog(std::string sessionId, std::vector<std::string> events)
        : sessionId_{std::move(sessionId)}
        , events_{std::move(events)} {}
    // Không viết dtor/copy/move — compiler sinh đúng nếu members OK

    const std::string& id() const { return sessionId_; }
    std::size_t eventCount() const { return events_.size(); }

private:
    std::string sessionId_;
    std::vector<std::string> events_;
};
```

Chỉ viết dtor/copy/move tùy chỉnh khi class **trực tiếp** quản lý raw resource (Phase 3).

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Init list bỏ quên `const`/ref member | Không biên dịch |
| Virtual call trong ctor cơ sở | Gọi phiên bản base, không phải derived — surprise |
| `throw` trong ctor | Dtor các subobject đã ctor được gọi; object không hoàn thiện không tồn tại |
| Destructor không virtual cho base polymorphic | UB khi `delete` qua base pointer — Bài 5 |

## Deep Dive

- **Explicit constructor:** chặn `void f(Player p); f("x");` — cần `f(Player{"x"})`.
- **std::initializer_list ctor** vs delegating — khác overload resolution.
- **Placement new** (Phase 11 preview): ctor trên buffer có sẵn — engine/game memory pools.

## Practice

### Level 1 — Basic (~5)

1. Class `Timer` lưu `durationMs`; ctor `explicit`, in log ctor/dtor.
2. Default ctor delegate tới ctor có tham số.
3. Member `const int id_`; chỉ init qua init list.
4. Vẽ thứ tự in khi `Timer t1; Timer t2;` trong cùng scope.
5. `= delete` default ctor — khi nào hợp lý?

### Level 2 — Understanding (~5)

6. Khác nhau: `string s{"a"};` vs `string s; s = "a";` với member `string`.
7. Ctor body chạy trước hay sau init list members?
8. Nếu ctor throw, dtor của members đã init có chạy không?
9. Compiler-generated copy ctor làm gì với `std::string` member?
10. `explicit` ngăn implicit conversion ở đâu?

### Level 3 — Application (~3)

11. `RgbColor(r,g,b)` validate 0–255; throw nếu sai.
12. `FileHandle`-like giả lập: ctor nhận path, dtor in "closed" (chưa mở file thật).
13. Nested: class `Engine` chứa `Greeter`; dự đoán thứ tự ctor/dtor.

### Level 4 — Challenge (~2)

14. Implement `Matrix2x2` với init list 4 phần tử.
15. Thiết kế ctor private + static factory `CreateValidated(...)` — preview Factory.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Init list chạy **trước** ctor body.
- Ctor throw → dtors subobjects đã hoàn thành.
- Copy ctor member-wise; `string` copy deep.
- `explicit` chặn implicit từ single-arg ctor.

### Level 3–4
- `RgbColor`: `if (r>255) throw ...`
- Nested: member ctors trước enclosing ctor body; dtor ngược.
- Factory: `static CreateValidated` return optional hoặc throw.

</details>

## Debugging Challenge

```cpp
class Order {
public:
    Order(int price, int qty) : qty_{qty}, total_{price * qty_} {}
private:
    int total_, qty_;
};
```

Giá trị `total_` sai trên một số compiler. Tìm bug và sửa.

<details>
<summary>SPOILER — Debugging</summary>

Thứ tự khai báo: `total_` trước `qty_` → init `total_` trước khi `qty_` có giá trị ctor. **Sửa:** đổi thứ tự member trong class hoặc init list khớp declaration order; hoặc khai báo `qty_` trước `total_`.

</details>

## Quiz

1. Destructor tự động gọi khi nào (stack object)?
2. Init list bắt buộc với loại member nào?
3. Delegating ctor có thể delegate tới chính nó vô hạn không?
4. `= default` vs ctor rỗng viết tay — khác gì với trivial type?
5. Rule of 0 khuyên gì?

## Homework

1. Refactor class Bài 1 thêm ctor/dtor có log; quan sát thứ tự.
2. Viết `ConnectionConfig` test throw với port 0.
3. Bật `-Wall -Wreorder` và sửa mọi warning reorder.

## Điều cần nhớ

- **Ctor = initialization; assignment sau = gán lại.**
- **Init list** theo thứ tự **khai báo** member, không thứ tự trong list.
- **Dtor** chạy tự động — RAII bắt đầu từ đây (Phase 3).
- **Rule of 0** khi members đã tự quản lý tài nguyên.

## Bài tiếp theo

**Bài 3 — Encapsulation & invariants**
