# Bài 11 — `auto`, type deduction, khi nào không dùng

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Dùng **`auto`** cho biến local khi kiểu rõ từ RHS.
2. Hiểu **`auto` drops top-level const/reference** — cần `const auto&`.
3. **`auto` return type** (C++14) và **`decltype`** preview.
4. Biết **khi không dùng auto** — API public, narrowing, clarity.
5. **`auto&&` range-for** — copy vs ref (Phase 5 preview).

## Điều kiện tiên quyết

- Bài 10 (functions, templates light).

## Khái niệm

**`auto`** bảo compiler **deduce type** từ initializer — vẫn **static typing** (compile-time), không phải dynamic.

```cpp
auto i = 42;           // int
auto d = 3.14;         // double
const auto& ref = vec[0]; // const ref
```

**Pitfall:**

```cpp
const int x = 5;
auto y = x;            // int, NOT const int — const dropped
const auto y2 = x;     // const int
```

**`auto` return:** compiler deduce từ return statements — all must match.

## Mental Model

```
auto x = expr;
     │
     └── compiler computes type of expr (after template rules)
         declares variable of that type
```

## Cú pháp

```cpp
auto sum = a + b;
auto& item = vec.front();       // non-const ref
const auto& view = heavy_obj;   // read-only alias

for (auto x : container)        // copy each
for (auto& x : container)       // mutate
for (const auto& x : container) // read-only — default cho phần tử lớn

auto lambda = [](int n) { return n * 2; };
```

## Ví dụ 1 — Beginner

Iterator-style without verbose type (preview):

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3};

    for (auto n : v)
        std::cout << n << ' ';
    std::cout << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Deduce từ factory function:

```cpp
#include <iostream>
#include <memory>
#include <string>

std::unique_ptr<std::string> make_label(int id) {
    return std::make_unique<std::string>("id-" + std::to_string(id));
}

int main() {
    auto label = make_label(42);   // unique_ptr<string>
    std::cout << *label << '\n';
    return 0;
}
```

Phase 3: `unique_ptr` ownership rõ.

## Ví dụ 3 — Common Mistake

Copy trong range-for khi cần ref:

```cpp
std::vector<std::string> names{"a", "b"};
for (auto s : names)
    s += "!";   // copies only — names unchanged

for (auto& s : names)
    s += "!";   // mutates
```

`auto` deduce `string` by value trong range-for.

## Ví dụ 4 — Professional

Explicit khi API cần rõ:

```cpp
#include <cstdint>

std::int32_t packet_size();   // public API — name type rõ

void process() {
    auto local = packet_size();  // OK — local scope
    // ...
}
```

Header public: tránh `auto` parameter (C++20 `auto` params = templates).

## Common Mistakes

1. `auto x;` — không deduce được, error.
2. `auto` với braced init `{1,2}` — có thể thành `initializer_list`.
3. Dùng auto che narrowing (`auto x = 3.5f` OK but `auto y = {3.5}` tricky).
4. `auto&` bind temporary — illegal unless const ref rules.
5. Quá nhiều `auto` — code khó đọc (`auto a = foo(bar(baz()))`).

## Deep Dive

### `decltype`

`decltype(expr)` lấy type của expression — metaprogramming Phase 7.

### `auto` vs macro type

Replace verbose iterator: `for (auto it = v.begin(); it != v.end(); ++it)` — prefer range-for.

### Structured bindings (C++17)

`auto [x, y] = pair;` — Phase 4.

## Practice

### Level 1 — Basic (~5)

1. `auto a=1, b=2.0;` — legal?
2. `const auto c = 5;`
3. Range-for `const auto&` on vector string.
4. `auto` lambda add.
5. Deduce type of `5/2`.

### Level 2 — Understanding (~5)

6. `auto` drops const — demo.
7. `auto&&` universal ref preview?
8. `auto` return function — two return types?
9. When braced init → `initializer_list`?
10. `auto*` pointer deduce?

### Level 3 — Application (~3)

11. Refactor verbose iterator → range-for + auto.
12. `auto` local from `make_unique`.
13. Fix loop không mutate vector.

### Level 4 — Challenge (~2)

14. `auto x = {1,2,3};` type?
15. Rule: 3 cases **avoid** auto.

### Level 5 — Expert Challenge

16. `if (auto p = get(); p)` init-statement + auto.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1
- **Not legal** — `auto` must be per variable with initializer in separate decls (C++17 structured different).

Actually `auto a=1, b=2.0` - in C++, `auto a=1, b=2.0` - b deduces double? For `auto a = 1, b = 2.0` - I think this is ill-formed because deduced types differ for a and b in same auto declaration. Yes ill-formed.

### Bài 5
- **int** (integer division).

### Bài 14
- `std::initializer_list<int>` typically.

### Bài 15
- Public API, need explicit width (int32_t), obscured init.

</details>

## Debugging Challenge

```cpp
const std::vector<int> v{1,2,3};
for (auto x : v)
    x = 10;
// v unchanged — why? fix?
```

<details>
<summary>SPOILER — Debugging</summary>

Copy — use `for (auto& x : v)` but v is const — need non-const vector or `const_cast` not for this exercise.

</details>

## Quiz

1. `auto` dynamic typing?
2. const dropped when?
3. Range-for mutate needs?
4. `auto` without initializer?
5. Public header param auto until C++20?

## Homework

1. Rewrite 5 loops with appropriate auto/&/const&.
2. List 3 anti-patterns auto.
3. Try `auto x = {1,2};` print type via trick or compiler error reading.

## What You Should Remember

- **`auto` = deduced static type** — still C++ strong typing.
- **`const auto&`** for read-only heavy temporaries/lvalues.
- Range-for mutate → **`auto&`** (non-const container).
- Public API: **explicit types**; local: auto OK.
- Don't hide types when clarity suffers.

## Next Lesson

**Bài 12 — Namespaces, headers, TU, ODR** → `lesson12-namespaces-odr.md`

