# Bài 9 — static Members & friend (Tránh lạm dụng)

> Phase 2 · Object-Oriented C++ · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Dùng **static data/function members** cho state/logic **gắn class**, không từng object.
2. Hiểu **static local** trong function (lazy init) vs static member.
3. Biết **`friend`** phá encapsulation có kiểm soát — khi nào chấp nhận được.
4. Tránh **friend hell** và **singleton abuse** (preview anti-pattern).
5. Phân biệt static vs namespace free functions cho utility.

## Điều kiện tiên quyết

- Bài 1–8: class, encapsulation, linkage cơ bản Phase 1.
- Phase 0: một translation unit compile được.

## Khái niệm

**Static member function:** không có `this` — gọi `Class::func()` hoặc qua object (nhưng không truy cập non-static members trực tiếp).

**Static data member:** **một** biến cho cả class (storage duration static) — định nghĩa ngoài class (trước C++17 inline var):

```cpp
class IdGenerator {
public:
    static int next() { return ++counter_; }
private:
    static inline int counter_{0};  // C++17 inline static
};
```

### friend

**Friend function/class** được phép truy cập **private/protected** — không qua public API:

```cpp
class Matrix {
    friend Matrix operator*(const Matrix& a, const Matrix& b);
private:
    // ...
};
```

Dùng cho: operator symmetry, tight coupling test fixture **hiếm**, legacy bridge.

**Nguyên tắc curriculum:** nếu cần nhiều friend → thiết kế lại API hoặc dùng **public accessor có kiểm soát**.

## Mental Model

```
Object instances          Static (class-wide)
┌────┐ ┌────┐ ┌────┐         counter_ = 3
│ id │ │ id │ │ id │              ▲
└────┘ └────┘ └────┘              │
                              shared by all
```

Friend = **contract đặc biệt** — compile cho phép bypass boundary; con người phải discipline.

## Syntax

```cpp
class Logger {
public:
    static Logger& instance();  // Meyers singleton — dùng cẩn thận

    void log(std::string msg);

    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;

private:
    Logger() = default;
};

// Meyers (function-local static)
Logger& Logger::instance() {
    static Logger inst;
    return inst;
}
```

**Friend operator<<:**

```cpp
class Player {
    friend std::ostream& operator<<(std::ostream& os, const Player& p);
public:
    explicit Player(std::string name) : name_{std::move(name)} {}
private:
    std::string name_;
};

std::ostream& operator<<(std::ostream& os, const Player& p) {
    return os << "Player(" << p.name_ << ')';
}
```

Alternative Modern: **`getName()` public** + free function format — không cần friend.

## Ví dụ 1 — Beginner

Đếm số object đang sống:

```cpp
#include <iostream>

class AliveCounter {
public:
    AliveCounter() { ++alive_; }
    ~AliveCounter() { --alive_; }

    static int alive() { return alive_; }

private:
    static inline int alive_{0};
};

int main() {
    AliveCounter a, b;
    std::cout << AliveCounter::alive() << '\n';  // 2
}
```

## Ví dụ 2 — Real World

**Factory id** entity game server — static atomic preview (Phase 9):

```cpp
#include <cstdint>

class EntityId {
public:
    static std::uint64_t generate() {
        return ++nextId_;
    }

    explicit EntityId(std::uint64_t v) : value_{v} {}
    std::uint64_t value() const { return value_; }

private:
    static inline std::uint64_t nextId_{0};
    std::uint64_t value_;
};
```

Per-object `value_`; generator **class-wide**.

## Ví dụ 3 — Common Mistake

**Friend lạm dụng:**

```cpp
class BankAccount {
    friend class Hacker;  // mọi method private đều mở
    friend void audit();  // + 20 friends
private:
    int balance_;
};
```

**Fix:** `audit()` nhận snapshot read-only qua public API hoặc interface riêng cho compliance module.

**Static global state hidden:**

```cpp
class Config {
    static std::map<string,string> data_;  // mutable everywhere
};
```

Khó test — inject `Config` object thay singleton (Bài 7 composition).

## Ví dụ 4 — Professional

**Không friend** — test qua public contract:

```cpp
class Queue {
public:
    void push(int v);
    bool tryPop(int& out);
    std::size_t size() const;

    // for tests only — still public but documented
    void clearForTest() { /* ... */ }
};
```

Hoặc **`friend class QueueTest`** trong file test — acceptable trong codebase lớn với discipline.

Utility **namespace** thay static class:

```cpp
namespace math {
    inline double degToRad(double d) { return d * 3.141592653589793 / 180.0; }
}
```

Không cần class wrapper static-only.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Quên define static member (pre-C++17) | Linker error |
| Static init order fiasco (globals) | UB khó debug — tránh static phức tạp cross-TU |
| Singleton mọi nơi | Hidden coupling, test khó |
| Friend thay getter hợp lý | API khó maintain |

## Deep Dive

- **ODR** cho static inline C++17 — one definition.
- **Thread-safe** static local init (C++11) — Meyers singleton init.
- **Anonymous namespace** trong `.cpp` thay `static` free functions — internal linkage.

## Practice

### Level 1 — Basic (~5)

1. `ObjectCounter` static alive như ví dụ.
2. `MathUtils` namespace `sqr(int)`.
3. Static method `parse(string)` không cần object.
4. Giải thích vì sao static method không dùng `this`.
5. Inline static member C++17 — lợi ích?

### Level 2 — Understanding (~5)

6. Friend operator<< vs public getter — trade-off?
7. Singleton vs inject dependency — testability?
8. Static data shared giữa threads — cần gì? (mutex — Phase 9)
9. `friend class` forward declaration đủ không?
10. Khi nào **không** dùng class static-only (dùng namespace)?

### Level 3 — Application (~3)

11. `IdGenerator` thread-unsafe — mô tả bug; fix preview với `atomic`.
12. Refactor friend format function → public `toString()`.
13. Thiết kế `Settings` inject thay global singleton.

### Level 4 — Challenge (~2)

14. Liệt kê 3 lý do tránh singleton trong game server.
15. Viết guideline team: khi nào được phép `friend` (≤3 rules).

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Static method: no instance → no `this`.
- Friend << : cần private fields; getter adds copy/allocation — domain trade-off.
- Singleton: hidden global; tests can't swap mock.

### Level 3–4
- IdGenerator race: two same ids — `std::atomic<uint64_t>`.
- Server: test isolation, multi-instance, init order — prefer context object.

</details>

## Debugging Challenge

Linker error: `undefined reference to Foo::count_` — class khai báo `static int count_;` trong header, quên define trong `.cpp` (pre-C++17).

<details>
<summary>SPOILER — Debugging</summary>

Thêm trong `.cpp`: `int Foo::count_ = 0;` hoặc dùng `static inline int count_{0};` trong class (C++17).

</details>

## Quiz

1. Static member thuộc object hay class?
2. Friend có phá encapsulation không?
3. Meyers singleton init thread-safe (C++11)?
4. Namespace utility vs static-only class?
5. Phase 2 kết thúc — skill chính bạn có?

## Homework

1. Implement `ObjectCounter` + demo ctor/dtor log.
2. Refactor 1 friend thành public API sạch hơn.
3. Viết 1 trang “anti-singleton” cho project giả server.

## Điều cần nhớ

- **static** = class-level; đừng nhầm với static local trong function.
- **friend** = scalpel, không phải default tool.
- **Prefer namespace** cho stateless utils.
- Phase 2 xong → **Phase 3 RAII/ownership** — nền tảng memory safety.

## Bài tiếp theo

**Phase 2 Review + Checkpoint** — `review.md`
