# Bài 5 — Perfect Forwarding & `std::forward`: Cầu nối tới Templates

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu **universal reference** (`T&&` trong template) vs **rvalue reference**.
2. Dùng **`std::forward`** để preserve value category qua wrapper.
3. Implement **factory** / **emplace** wrapper đúng — không copy thừa.
4. Nắm **reference collapsing** rules (4 cases).
5. Tránh **`std::move` trong generic forwarding** — mất lvalue.

## Điều kiện tiên quyết

- Bài 1, 4: lvalue/xvalue/prvalue, std::move.
- Bài 3: move ctor.
- Phase 7 preview: function template deduction cơ bản.

## Khái niệm

### Vấn đề: wrapper copy mọi thứ

```cpp
template<typename T>
void wrapper(T arg) {  // pass by value — luôn copy/move vào arg
    sink(arg);
}
```

Muốn: truyền **lvalue** → `sink` nhận lvalue; truyền **rvalue** → `sink` nhận rvalue (move).

### Universal reference (forwarding reference)

```cpp
template<typename T>
void wrapper(T&& arg) {  // T&& — universal ref khi T deduced
    sink(std::forward<T>(arg));
}
```

**Không phải** rvalue ref thuần — là template deduction + reference collapsing.

### Reference collapsing

| Original | Bound to | Result |
|----------|----------|--------|
| `T& &` | | `T&` |
| `T& &&` | | `T&` |
| `T&& &` | | `T&` |
| `T&& &&` | | `T&&` |

Khi gọi `wrapper(x)` với `x` lvalue `int` → `T = int&` → `T&&` = `int&`.

Khi gọi `wrapper(5)` → `T = int` → `T&&` = `int&&`.

### std::forward

```cpp
template<typename T>
constexpr T&& forward(std::remove_reference_t<T>& t) noexcept;
template<typename T>
constexpr T&& forward(std::remove_reference_t<T>&& t) noexcept;
```

- Nếu `T` là lvalue ref type → trả lvalue ref.
- Else → trả rvalue ref (`static_cast`).

**Chỉ an toàn** khi `T&&` là universal ref và `T` deduced từ cùng param.

## Mental Model

```
Call: wrapper(std::string{"tmp"});   // prvalue

  T deduced = string (no ref)
  param type = string&&
  forward<string>(param) → string&& → move into sink

Call: wrapper(existing);           // lvalue string

  T deduced = string&
  param type = string&  (collapse)
  forward<string&>(param) → string& → copy/ref into sink
```

### Factory emplace

```
make_unique<T>(args...)
    └─► allocate
    └─► forward<Args>(args)... into T constructor
         └─► lvalue args copied/moved once; rvalue moved
```

## Syntax

```cpp
#include <utility>
#include <memory>
#include <iostream>
#include <string>

template<typename T>
void log_and_sink(T&& value) {
    std::cout << "wrapper\n";
    process(std::forward<T>(value));
}

// C++14 generic lambda
auto make = [](auto&& x) {
    return work(std::forward<decltype(x)>(x));
};

// Variadic factory sketch
template<typename T, typename... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

### `T&&` KHÔNG phải universal khi:

```cpp
void f(int&& x);                    // rvalue ref only — NOT template
template<typename T> void g(T&&);   // universal
Widget&& rref_member;               // class member rvalue ref
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>
#include <utility>

void emit(const std::string& s) { std::cout << "copy/ref " << s << '\n'; }
void emit(std::string&& s)       { std::cout << "move " << s << '\n'; }

template<typename T>
void relay(T&& x) {
    emit(std::forward<T>(x));
}

int main() {
    std::string name{"An"};
    relay(name);              // forward → lvalue → copy/ref overload
    relay(std::string{"Bo"}); // forward → rvalue → move overload
}
```

## Ví dụ 2 — Real World

Message bus — perfect forward callback args:

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <utility>
#include <vector>

class EventBus {
public:
    template<typename Event>
    void publish(Event&& e) {
        for (auto& sub : subscribers_) {
            sub(std::forward<Event>(e));  // careful: multi subscriber may need copy
        }
    }

    void subscribe(std::function<void(const std::string&)> fn) {
        subscribers_.push_back(std::move(fn));
    }

private:
    std::vector<std::function<void(const std::string&)>> subscribers_;
};
```

Production: single-consumer move, multi-consumer clone — thiết kế API rõ.

## Ví dụ 3 — Common Mistake

**Dùng std::move thay forward:**

```cpp
template<typename T>
void bad(T&& u) {
    sink(std::move(u));  // ALWAYS treats as rvalue → move lvalue wrongly
}
```

**Forward sai type parameter:**

```cpp
template<typename T>
void bad2(T&& u) {
    sink(std::forward<decltype(u)>(u));  // WRONG — use std::forward<T>(u)
}
```

**Forwarding reference không deduced:**

```cpp
void helper(Widget&& w) {
    store(std::forward<Widget>(w));  // WRONG pattern — w is lvalue; use std::move(w)
}
```

## Ví dụ 4 — Professional

`emplace_back` style — container wrapper:

```cpp
#include <utility>
#include <vector>

template<typename T>
class Vec {
    std::vector<T> data_;
public:
    template<typename... Args>
    T& emplace_back(Args&&... args) {
        data_.emplace_back(std::forward<Args>(args)...);
        return data_.back();
    }
};

struct Entity {
    Entity(std::string name, int id) : name_{std::move(name)}, id_{id} {}
    std::string name_;
    int id_;
};

// usage:
// v.emplace_back(std::string{"hero"}, 42);  // forward into Entity ctor
```

Bridge tới Phase 7 variadic templates.

## Common Mistakes

1. **`std::move` in forwarding template**.
2. **`forward<T>(u)` sai T** — dùng template param `T` from `T&&`.
3. Nhầm **`T&&` non-template** với universal ref.
4. **Multi-forward** cùng object — move once only.
5. **`forward` without `&&` param** — UB / ill-formed in intent.
6. Generic lambda **`forward<decltype(x)>`** — prefer `auto&&` + correct forward (C++14).

## Deep Dive

### Why two overloads of forward

Rvalue overload `static_assert` — không forward rvalue-as-lvalue incorrectly.

### Special member forwarding

`std::vector` move ctor uses move; `emplace` uses forward — library implemented sẵn pattern.

### SFINAE / constraints preview

```cpp
template<typename T,
         std::enable_if_t<!std::is_lvalue_reference_v<T>, int> = 0>
void sink(T&&);
```

Phase 7 mở rộng với concepts.

## Practice

### Level 1 — Basic (~5)

**L1.1** Universal ref điều kiện gì?

**L1.2** `wrapper(int&& x)` template — universal?

**L1.3** `forward` vs `move` một câu?

**L1.4** `T=int&` collapse `T&&` thành?

**L1.5** `make_unique<T>(args)` forward bao nhiêu args?

### Level 2 — Understanding (~5)

**L2.1** Deduce T khi gọi `relay(str)` với `string str`.

**L2.2** Vì sao param `T&& u` trong body là lvalue?

**L2.3** Reference collapsing 4 dòng — thuộc lòng.

**L2.4** Double forward cùng `u` — hậu quả?

**L2.5** `auto&&` trong range-for với vector — universal?

### Level 3 — Application (~3)

**L3.1** Viết `factory<T>(Args&&...)` trả `unique_ptr<T>`.

**L3.2** Wrapper `invoke(F&& f, Args&&...)` forward vào `f`.

**L3.3** So sánh output: relay with move vs forward — trace 2 calls.

### Level 4 — Challenge (~2)

**L4.1** Implement `Pair<T1,T2>` ctor forwarding both.

**L4.2** EventBus multi-subscriber: design copy-on-publish vs move-once.

### Level 5 — Expert Challenge

**L5.1** Đọc libstdc++ `std::forward` source — explain static_cast branch.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`T&&` where T is deduced template type parameter.

### L1.2
No — explicit `int&&` rvalue ref param.

### L1.3
forward preserves; move forces rvalue.

### L1.4
`int&`.

### L1.5
sizeof...(Args) forwards.

### L2.1
`T = std::string&`.

### L2.2
Named variables are lvalues — has identity in function.

### L2.3
&+&→&, &+&&→&, &&+&→&, &&+&&→&&.

### L2.4
First may move; second use moved-from — bug.

### L2.5
`auto&&` deduced — universal-like for range elements.

### L3.1

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> factory(Args&&... a) {
    return std::make_unique<T>(std::forward<Args>(a)...);
}
```

### L3.2

```cpp
template<typename F, typename... A>
decltype(auto) invoke(F&& f, A&&... a) {
    return std::forward<F>(f)(std::forward<A>(a)...);
}
```

### L3.3
move version always calls rvalue overload even for lvalue str.

### L4.1
`Pair(T1&& a, T2&& b) : first_(std::forward<T1>(a)), second_(std::forward<T2>(b)) {}`

### L4.2
Move-once: first subscriber gets move, rest need clone; or always `const Event&` broadcast.

### L5.1
Conditional return type `T&&` with cast from lvalue ref to ref type T.

</details>

## Debugging Challenge

```cpp
template<typename T>
void enqueue(T&& task) {
    queue_.push_back(std::move(task));
}

template<typename T>
void enqueue_fixed(T&& task) {
    queue_.push_back(???);
}
```

1. Bug với lvalue `Task t`?
2. Fix?
3. Task moved twice in loop?
4. noexcept requirement?
5. Alternative API?

<details>
<summary>SPOILER — Debugging</summary>

1. lvalue moved — caller's t emptied unexpectedly if push moves.
2. `std::forward<T>(task)` or push copy for lvalue policy.
3. Yes if forward+move each iteration same object — design separate clones.
4. vector reallocation — move noexcept on Task.
5. `void enqueue(Task task)` pass-by-value explicit ownership transfer.

</details>

## Quiz

1. Universal reference điều kiện?
2. `forward<T>(x)` — T từ đâu?
3. Collapse `int&& &&`?
4. Vì sao không move forwarding param?
5. `make_unique` liên quan forward thế nào?

## Homework

1. Implement `factory` + test lvalue/rvalue args.
2. Godbolt: compare asm `forward` vs `move` wrapper.
3. Đọc cppreference forwarding reference — ghi 3 counter-examples.

## What You Should Remember

- **`T&&` deduced** = forwarding reference.
- **`std::forward<T>(u)`** preserve category.
- **`std::move`** trong template wrapper = thường sai.
- Reference **collapsing** giải thích deduction.
- Cầu nối sang **variadic factory / emplace** (Phase 7).

## Next Lesson

**Bài 6 — Lifetime trace: visualize copies/moves trong call chain**.
