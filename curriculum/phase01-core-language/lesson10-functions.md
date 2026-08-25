# Bài 10 — Hàm: tham số, return, overloading

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Khai báo/định nghĩa hàm; **prototype** vs body.
2. Chọn **by value**, **`const&`**, **non-const ref**, **pointer** cho parameter.
3. Return **by value** vs **reference** — an toàn lifetime.
4. **Overload** theo parameter list; không overload chỉ return type.
5. **`[[nodiscard]]`**, default arguments (dùng tiết chế).

## Điều kiện tiên quyết

- Bài 8–9 (ref, control flow).

## Khái niệm

**Function** = tên + parameter types + return type + body. Call tạo **stack frame** mới (automatic params/locals).

**Parameter passing:**

| Style | Copy? | Use |
|-------|-------|-----|
| `T` | Yes (move có thể — Phase 5) | Small trivial types |
| `const T&` | No | Read-only input lớn |
| `T&` | No | Output / mutate caller |
| `T*` | No | Optional / nullable |

**Overloading:** cùng tên, **khác signature** (số/kiểu params). Compiler **overload resolution** chọn best match.

## Mental Model

```
call foo(a, b):
  push frame foo
  bind params
  execute body
  return → destroy frame locals
  resume caller
```

## Cú pháp

```cpp
int add(int a, int b) { return a + b; }

void log(std::string_view msg, int level = 0);

[[nodiscard]] bool open_file(const std::string& path);

// overload
void print(int x);
void print(double x);
void print(std::string_view s);
```

Declaration trong header, definition trong `.cpp` (Bài 12).

## Ví dụ 1 — Beginner

By value vs const ref:

```cpp
#include <iostream>
#include <string>

int double_len(std::string s) {        // copy — OK demo, not for huge strings
    return static_cast<int>(s.size() * 2);
}

int double_len_fast(const std::string& s) {
    return static_cast<int>(s.size() * 2);
}

int main() {
    std::string name{"Ada"};
    std::cout << double_len_fast(name) << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Overload cho logging level:

```cpp
#include <iostream>
#include <string_view>

void log_info(std::string_view msg) {
    std::cout << "[info] " << msg << '\n';
}

void log_error(std::string_view msg, int code) {
    std::cout << "[error " << code << "] " << msg << '\n';
}

int main() {
    log_info("server started");
    log_error("bind failed", 48);
    return 0;
}
```

Tên khác nhau cũng được — overload khi cùng concept "log".

## Ví dụ 3 — Common Mistake

Overload chỉ khác return type:

```cpp
// int parse(const char* s);
// double parse(const char* s);  // ERROR — same params
```

Return dangling reference:

```cpp
const std::string& bad();
```

Default argument pitfall:

```cpp
void f(int a, int b = 5);
void f(int a);  // ambiguous with f(a, default)?
```

## Ví dụ 4 — Professional

`[[nodiscard]]` — caller không được bỏ quên kết quả:

```cpp
#include <iostream>

[[nodiscard]] bool connect(const std::string& host, int port) {
    // ...
    return host == "localhost";
}

int main() {
    if (!connect("localhost", 8080))
        return 1;
    return 0;
}
```

Server setup: mọi `connect`/`read` quan trọng phải check.

## Common Mistakes

1. Header khai báo, `.cpp` quên define → linker error.
2. Pass big object by value không cần.
3. Output param quá nhiều — cân nhắc return struct (Phase 2).
4. Recursive không base case — stack overflow.
5. Macro giả function — dùng `inline`/template thật.

## Deep Dive

### Inline

`inline` suggestion — ODR vẫn áp; compiler quyết định. Small helpers in header OK.

### Undefined behavior in signature mismatch

Khai báo khác định nghĩa — UB call qua prototype sai (link hoặc UB).

### `noexcept` (preview)

Document không throw — move optimization Phase 5.

## Practice

### Level 1 — Basic (~5)

1. Viết `int max(int,int)`.
2. Overload `print` int/double.
3. Default arg `greet(name, punct="!")`.
4. Forward declare + define sau.
5. `void` return — khi nào?

### Level 2 — Understanding (~5)

6. Pass `const string&` vs `string` cost?
7. Return `string` by value copy bao nhiêu lần? (NRVO preview)
8. Overload resolution `print(5)` với int/double — int wins?
9. `[[nodiscard]]` nếu bỏ quên?
10. Recursive factorial base case?

### Level 3 — Application (~3)

11. API `clamp(val, min, max)` const ref bounds.
12. Split header/cpp `math.hpp` `add`.
13. `try_connect` nodiscard bool.

### Level 4 — Challenge (~2)

14. Ambiguous overload — fix bằng cast/rename.
15. Thiết kế: 3 output ints — ref vs struct?

### Level 5 — Expert Challenge

16. ADL (Argument Dependent Lookup) preview — `swap` custom type.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 6
- Copy ctor whole string vs alias — O(n) vs O(1).

### Bài 8
- Exact match int preferred over double conversion.

### Bài 10
```cpp
int fact(int n) { return n <= 1 ? 1 : n * fact(n-1); }
```

</details>

## Debugging Challenge

```cpp
// math.hpp
int multiply(int a, int b);

// main.cpp
#include "math.hpp"
int main() { return multiply(2, 3); }
// link error — why?
```

Missing `math.cpp` with definition — explain TU/linker.

<details>
<summary>SPOILER — Debugging</summary>

Declaration without definition → unresolved symbol at link time.

</details>

## Quiz

1. Overload by return only?
2. Best default input string?
3. `[[nodiscard]]` purpose?
4. Function call creates?
5. Default args in declaration or definition?

## Homework

1. Pair header/cpp với 2 overloads.
2. Refactor 3 hàm dùng `const&`.
3. Mark one bool return `[[nodiscard]]`.

## What You Should Remember

- Input lớn → **`const T&`**; small POD → by value OK.
- Return local → **by value**; không ref to local.
- Overload = **different param lists**.
- Check **nodiscard** results — server/engine reliability.
- Declaration/definition tách file — linker (Bài 12).

## Next Lesson

**Bài 11 — `auto` và type deduction** → `lesson11-auto.md`

