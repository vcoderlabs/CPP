# Bài 8 — Reference vs pointer

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Hiểu **reference** (`T&`) là alias — phải bind lúc init, không reseat.
2. So sánh reference vs pointer — khi nào dùng cái nào.
3. Dùng **`const T&`** cho read-only parameter lớn.
4. Nhận **dangling reference** và lifetime extension rules.
5. `std::reference_wrapper` preview cho container of references.

## Điều kiện tiên quyết

- Bài 7 (pointers).

## Khái niệm

**Lvalue reference** `T& ref = obj;` — `ref` là tên khác của `obj`. Không null “hợp lệ”, không đổi bind sang object khác.

**Pointer** `T* p` — có thể null, reseat, arithmetic.

```
int x = 10;
int& r = x;    // r IS x
int* p = &x;   // p holds address

r = 20;  // x becomes 20
*p = 30; // x becomes 30
```

**`const T&`** bind tới temporary — lifetime temporary kéo dài đến hết lifetime của reference (special rule).

## Mental Model

```
Parameter passing:

void by_val(int a)     // copy — stack mới
void by_ref(int& a)    // alias — không copy
void by_cref(const int& a)  // read-only alias — preferred input
```

## Cú pháp

```cpp
void increment(int& n) { ++n; }

template<typename T>
void print(const T& value) {
    std::cout << value;
}

int x{1};
increment(x);

const std::string& name = std::string{"temp"};  // extends temp lifetime
```

**Rvalue reference** `T&&` — Phase 5 (move). Giờ chỉ biết tồn tại.

## Ví dụ 1 — Beginner

Swap bằng reference:

```cpp
#include <iostream>

void swap_int(int& a, int& b) {
    int tmp = a;
    a = b;
    b = tmp;
}

int main() {
    int x{1}, y{2};
    swap_int(x, y);
    std::cout << x << ' ' << y << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Hàm tính damage không copy struct lớn (preview struct Phase 2):

```cpp
#include <iostream>

struct Stats { int atk; int def; };

int compute_damage(const Stats& attacker, const Stats& defender) {
    int raw = attacker.atk - defender.def;
    return raw > 0 ? raw : 0;
}

int main() {
    Stats player{50, 10}, mob{30, 5};
    std::cout << compute_damage(player, mob) << '\n';
    return 0;
}
```

`const&` = không sửa, không copy đắt.

## Ví dụ 3 — Common Mistake

Reference to dangling temporary **sai chỗ**:

```cpp
#include <iostream>
#include <string>

const std::string& bad() {
    std::string s = "ok";
    return s;   // dangling reference — UB
}

int main() {
    // std::cout << bad();  // UB
    return 0;
}
```

Return **`std::string` by value** hoặc `static` (hiếm) thay vì `const string&` tới local.

## Ví dụ 4 — Professional

Optional output qua pointer; input qua const ref:

```cpp
#include <iostream>

bool parse_port(const std::string& text, int& out_port) {
    // simplified — real code dùng std::from_chars
    if (text == "8080") {
        out_port = 8080;
        return true;
    }
    return false;
}

int main() {
    int port{};
    if (parse_port("8080", port))
        std::cout << port << '\n';
    return 0;
}
```

Output parameter: pointer hoặc optional/`expected` (Phase sau); **multiple outputs** pointer OK; **input** → `const&`.

## Common Mistakes

1. Reference chưa init (`int& r;`).
2. Bind reference tới temporary rồi temporary die (trừ const ref rule).
3. Dùng non-const ref khi chỉ đọc — mất const-correctness.
4. `T&&` forward ref nhầm với const ref (Phase 5).
5. Vector of references — illegal; dùng `reference_wrapper`.

## Deep Dive

### Reference vs pointer trong API

| | Reference | Pointer |
|--|-----------|---------|
| Null | No (must bind) | Yes |
| Reseat | No | Yes |
| Syntax | Cleaner | Explicit `*` |
| Optional | Poor fit | Good fit |

### Binding to subobject

`const int& r = vec[0];` — vec reallocate → ref dangling (Phase 4 iterator invalidation).

## Practice

### Level 1 — Basic (~5)

1. `int a{5}; int& r=a; r=6;` in `a`.
2. `const int& cr = 42;` legal?
3. Viết `double&` không init — compile?
4. Reference reseat — thử `int& r=a; r=b;` nghĩa là gì?
5. `void f(int&)` vs `void f(int*)`.

### Level 2 — Understanding (~5)

6. Temporary lifetime extension khi nào?
7. Vì sao `operator<<` nhận `const string&`?
8. Return `T&` vs `T`?
9. Reference sizeof?
10. Pointer to reference?

### Level 3 — Application (~3)

11. Refactor `void f(string s)` → `const string&`.
12. `max(a,b)` return reference to larger — an toàn?
13. Optional out-param `bool read(int* out)`.

### Level 4 — Challenge (~2)

14. `const int& r = std::max(a,b);` lifetime?
15. When pointer beats reference in game engine?

### Level 5 — Expert Challenge

16. `std::reference_wrapper<T>` in `vector` — 5-line example.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 2
- **Legal** — binds to temporary int, extends.

### Bài 4
- **Assignment** to object `a` referenced — not reseat.

### Bài 12
- Safe if returns one of parameters by ref; **not** local.

### Bài 14
- `max` returns ref to one of lvalues — OK if a,b live in scope.

</details>

## Debugging Challenge

```cpp
std::string build();
const std::string& s = build();  // if build returns by value?
```

Explain lifetime if `build()` returns `string` by value.

<details>
<summary>SPOILER — Debugging</summary>

Temporary from return extends until `s` init complete; `s` is const ref to temporary — OK until end of full expression... Actually: `const string& s = build();` extends temporary to lifetime of `s` — OK for scope of s.

</details>

## Quiz

1. Reference reseat?
2. `const T&` purpose?
3. Null reference?
4. ref vs pointer optional arg?
5. Dangling ref cause?

## Homework

1. Bảng 5 hàng so sánh ref vs pointer.
2. Refactor 3 hàm dùng `const&`.
3. Fix 2 dangling ref bugs.

## What You Should Remember

- **Reference = alias** — must init, no reseat.
- Input read-only → **`const T&`** default.
- Output optional / nullable → **pointer**.
- Don't return ref to local automatic.
- Move/rvalue ref — Phase 5.

## Next Lesson

**Bài 9 — Control flow Modern C++** → `lesson09-control-flow.md`

