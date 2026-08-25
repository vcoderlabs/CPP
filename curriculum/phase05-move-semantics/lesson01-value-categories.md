# Bài 1 — Value Categories: lvalue, rvalue, xvalue, prvalue, glvalue

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân loại biểu thức C++ thành **lvalue**, **xvalue**, **prvalue**, **glvalue**, **rvalue** — không nhầm với “trái/phải vế gán”.
2. Giải thích vì sao **value category** quyết định overload nào được gọi (copy vs move vs bind reference).
3. Nhận ra **prvalue** (temporary) vs **lvalue** (có địa chỉ ổn định trong scope).
4. Hiểu **xvalue** (expiring value) — ranh giới giữa “còn tên” và “sắp chết”.
5. Dùng mental model để **đọc compiler error** liên quan `T&`, `const T&`, `T&&`.

## Điều kiện tiên quyết

- Phase 1: biến, reference (`T&`, `const T&`), pointer, scope/lifetime.
- Phase 2: class, ctor/dtor, copy ctor preview.
- Phase 3 (preview): RAII, `std::vector`, Rule of 3/5 — bài này dùng `std::string`/`std::vector` làm ví dụ.
- Toolchain: **VS Code** + **Clang/GCC** (macOS/Linux) hoặc **MSVC/Clang-cl** (Windows). C++17 trở lên.

## Khái niệm

**Value category** mô tả **tính chất của biểu thức** (expression) tại **một thời điểm đánh giá** — không phải kiểu (`int`, `std::string`), không phải vị trí lưu trữ (stack/heap).

C++11 chia thành hai nhánh lớn:

```
                    expression
                        │
           ┌────────────┴────────────┐
           │                         │
        glvalue                    rvalue
    (có "identity")            (không identity ổn định
           │                      hoặc sắp hết hạn)
     ┌─────┴─────┐            ┌─────┴─────┐
   lvalue     xvalue       prvalue    (xvalue cũng là rvalue)
  (có tên)  (expiring)    (pure temp)
```

| Category | Ý nghĩa ngắn | Ví dụ |
|----------|--------------|-------|
| **lvalue** | Có identity; thường gán được (trái vế `=`) | `x`, `obj.member`, `*ptr`, `arr[i]` |
| **xvalue** | Có identity **nhưng** sắp bị “cướp” tài nguyên | `std::move(x)`, trả `T&&` từ hàm |
| **prvalue** | Pure rvalue — temporary, literal | `42`, `std::string{"hi"}`, `a + b` |
| **glvalue** | **g**eneralized **lvalue** = lvalue ∪ xvalue | bind `T&`, lấy địa chỉ (một số trường hợp) |
| **rvalue** | xvalue ∪ prvalue | bind `T&&`, move overload |

### Không nhầm “rvalue” với “phải vế”

Trước C++11, “lvalue/rvalue” gần với trái/phải phép gán. **Hôm nay không còn đúng.**

```cpp
int x = 10;
int y = x + 5;   // x là lvalue; x+5 là prvalue — nhưng nằm bên PHẢI dấu =
```

### Compiler dùng value category để làm gì?

1. **Overload resolution** — `void f(T&)` vs `void f(T&&)` vs `void f(const T&)`.
2. **Reference binding** — `T&&` chỉ bind rvalue (với exception quan trọng).
3. **Lifetime extension** — `const T&` có thể kéo dài lifetime prvalue (một số trường hợp).
4. **Move semantics** (Bài 3+) — rvalue → move ctor/assign.

## Mental Model

### Sơ đồ “ai sống ở đâu, ai sắp chết”

```
Scope {                                    STACK
  std::string name{"An"};  ──► lvalue ──► ┌─────────────┐
                                          │ name        │──► heap buffer "An"
                                          └─────────────┘

  greet(name);             ──► truyền lvalue ──► copy hoặc const ref

  greet(std::string{"Bo"}); ──► prvalue temp ──► ┌──────────┐
                                                 │ temp "Bo"│──► (có thể move vào param)
                                                 └──────────┘
                                                 dtor temp cuối full-expression

  auto s = std::move(name); ──► name thành xvalue ──► move, không copy
       │
       └── name vẫn TỒN TẠI nhưng ở trạng thái "valid but unspecified"
}
```

### Bảng tra nhanh (80% case thực tế)

| Biểu thức | Category | Ghi chú |
|-----------|----------|---------|
| Tên biến `v` | lvalue | |
| Hàm trả `T&` | lvalue | |
| Hàm trả `T` (by value) | prvalue | Kết quả thường là temporary |
| Hàm trả `T&&` | xvalue | |
| `std::move(v)` | xvalue | Cast — **không** move thật (Bài 4) |
| Literal `3.14` | prvalue | |
| `T{}` / `T()` | prvalue | |
| `(T&&)v` | xvalue | C-style cast nguy hiểm |
| Subscript `a[i]` nếu `a` là lvalue | lvalue | |
| Prefix `++v` | lvalue | |
| Postfix `v++` | prvalue | Trả bản copy cũ |

## Syntax

### Reference binding rules (C++11+)

```cpp
void sink(T&& x);           // chỉ rvalue (xvalue + prvalue)
void observe(const T& x);   // mọi thứ (lvalue bind const lvalue ref)
void mutate(T& x);          // chỉ lvalue

T&       lref  = obj;       // OK — lvalue
const T& cref  = obj;       // OK
const T& cref2 = T{};       // OK — lifetime extension của prvalue (cẩn thận!)
// T&&    rref  = obj;      // ERROR — lvalue không bind T&&
T&&      rref  = T{};       // OK — prvalue bind T&&
T&&      rref2 = std::move(obj); // OK — xvalue bind T&&
```

### Kiểm tra category trong code (debug học tập)

```cpp
#include <type_traits>

template<typename T>
void show(T&& x) {
    using Cat = std::conditional_t<
        std::is_lvalue_reference_v<T&&>,  // trick: T&& collapse
        std::integral_constant<int, 1>,   // lvalue ref param → lvalue
        std::integral_constant<int, 2>    // else rvalue ref → rvalue
    >;
    // Cat::value == 1 → expression truyền vào là lvalue
    // Cat::value == 2 → rvalue
}
```

Hoặc dùng `if constexpr` + `std::is_lvalue_reference_v` (C++17) — chi tiết Bài 5.

## Ví dụ 1 — Beginner

Phân loại thủ công:

```cpp
#include <iostream>
#include <string>

int main() {
    int a = 1;                    // a: lvalue
    const int& ra = a;            // OK
    // int&& rr = a;              // lỗi biên dịch

    std::string s{"hello"};       // s: lvalue
    std::string t = s;            // copy — s vẫn lvalue
    std::string u = std::move(s); // move — std::move(s) là xvalue

    std::cout << s << ' ' << t << ' ' << u << '\n';
    // s có thể rỗng/unpecified — vẫn hợp lệ để destroy
}
```

**Build (VS Code terminal):**

```bash
# macOS / Linux
clang++ -std=c++17 -Wall -Wextra -o vc_demo vc_demo.cpp && ./vc_demo

# Windows (Developer PowerShell, MSVC)
cl /std:c++17 /EHsc /W4 vc_demo.cpp && vc_demo.exe
```

## Ví dụ 2 — Real World

Game asset handle — overload theo category:

```cpp
#include <iostream>
#include <string>
#include <utility>

class Texture {
public:
    explicit Texture(std::string path) : path_{std::move(path)} {
        std::cout << "load: " << path_ << '\n';
    }
    Texture(const Texture& o) : path_{o.path_ + " (copy)"} {
        std::cout << "copy ctor\n";
    }
    Texture(Texture&& o) noexcept : path_{std::move(o.path_)} {
        std::cout << "move ctor\n";
    }
    const std::string& path() const { return path_; }
private:
    std::string path_;
};

void assignAsset(Texture& t) { /* mutate existing slot */ }
void assignAsset(Texture&& t) { /* move into pool — cheap */ }

int main() {
    Texture a{"hero.png"};           // lvalue
    assignAsset(a);                  // Texture& — không move
    assignAsset(Texture{"bg.png"});  // prvalue → Texture&& overload
    assignAsset(std::move(a));       // xvalue → move overload
}
```

Engine pattern: **lvalue** = asset còn được giữ tên; **rvalue** = temporary hoặc chủ đích “đẩy” vào container.

## Ví dụ 3 — Common Mistake

**Sai:** nghĩ mọi thứ “bên phải dấu `=`” là rvalue.

```cpp
std::vector<int> make();
std::vector<int> v = make();  // make() trả prvalue → có thể copy elision / move
std::vector<int>& ref = make(); // ERROR — prvalue không bind non-const lvalue ref
```

**Compiler bắt:** `cannot bind non-const lvalue reference of type ... to an rvalue`.

**Runtime UB?** Không — lỗi compile-time. Đây là điểm mạnh của hệ thống category.

**Sai thứ hai:** lấy địa chỉ temporary (C++ cũ / extension):

```cpp
// const int& r = 42;   // OK — extended lifetime
// int&       r2 = 42;  // ERROR
```

## Ví dụ 4 — Professional

Đọc error MSVC vs Clang — cùng một lỗi:

```cpp
void consume(std::string&& s);

int main() {
    std::string name{"player"};
    consume(name);  // lvalue → không match string&&
}
```

| Compiler | Thông điệp (rút gọn) |
|----------|----------------------|
| **Clang** | `no matching function for call to 'consume'`; candidate expects rvalue |
| **GCC** | `cannot bind rvalue reference of type 'std::string&&' to lvalue` |
| **MSVC** | `cannot convert argument 1 from 'std::string' to 'std::string &&'` |

**Fix đúng nghĩa:** `consume(std::move(name))` — khi bạn **chủ đích** chuyển quyền sở hữu (Bài 4).

## Common Mistakes

1. **“Rvalue = literal/temporary”** — bỏ sót **xvalue** từ `std::move`, return `T&&`.
2. **Bind `T&&` với lvalue** — quên `std::move` khi muốn move.
3. **Dùng object sau `std::move`** — vẫn legal nhưng chỉ guaranteed-safe: destroy hoặc assign lại.
4. **Nhầm value category với storage** — lvalue có thể trỏ heap (`*ptr` vẫn lvalue).
5. **Postfix `v++` trả prvalue** — `T& r = v++;` fail; prefix `++v` trả lvalue.

## Deep Dive

### glvalue vs rvalue — “identity”

**Identity** ≈ bạn có thể nói “đó là cùng một object” qua scope (địa chỉ ổn định hoặc tên). **Prvalue** thường không có identity riêng trước khi materialize (C++17 **guaranteed copy elision** có thể bỏ temporary hẳn).

### Reference collapsing (preview Bài 5)

```cpp
template<typename T>
void f(T&& param);  // nếu T=int&  → param là int&
                    // nếu T=int   → param là int&&
```

Đây là cơ sở **perfect forwarding**.

### Materialization (C++17)

Prvalue có thể được tạo trực tiếp tại destination — không có bước copy “nhìn thấy” trong source. Value category vẫn là prvalue trong ngữ nghĩa ngôn ngữ; optimizer lo phần còn lại.

## Practice

### Level 1 — Basic (~5)

**L1.1** Phân loại lvalue/prvalue/xvalue: `x`, `42`, `std::move(x)`, `f()`, `++x`, `x++`.

**L1.2** Dòng nào compile? (a) `int& r = x;` (b) `int& r = 1;` (c) `const int& r = 1;`

**L1.3** `std::string s; const std::string& r = s + "!";` — `s+"!"` category gì?

**L1.4** Hàm `void take(std::string&&)` — gọi với biến local `msg` cần gì?

**L1.5** Vẽ stack diagram cho 3 dòng: ctor temp, bind const ref, dtor temp.

### Level 2 — Understanding (~5)

**L2.1** Vì sao `T&` không nhận prvalue (trừ exception)?

**L2.2** `std::move` trả kiểu gì? Category của biểu thức?

**L2.3** Return by value `T f()` — kết quả là lvalue hay prvalue **trong** `f`?

**L2.4** `auto&& u = expr;` — u là lvalue ref hay rvalue ref tùy `expr`?

**L2.5** Giải thích error: `cannot bind ... to rvalue` khi truyền lvalue vào `T&&`.

### Level 3 — Application (~3)

**L3.1** Viết overload `log(const Widget&)` và `log(Widget&&)` in khác nhau; demo 3 call site.

**L3.2** Refactor: hàm chỉ nhận `const T&` thành nhận thêm `T&&` overload cho temporary.

**L3.3** Dùng trait snippet phía trên in category mỗi lần gọi test driver.

### Level 4 — Challenge (~2)

**L4.1** Phân tích full-expression: `std::string a = std::move(b) + c;` — thứ tự category changes.

**L4.2** Đọc [cppreference value categories](https://en.cppreference.com/w/cpp/language/value_category) — liệt kê 5 biểu thức ít gặp (cast, member access) và category.

### Level 5 — Expert Challenge

**L5.1** Viết bảng: với `struct S { int& r; };` — category của subobject reference member khi `S` là prvalue.

## SPOILER — Solutions

<details>
<summary>Mở đáp án ( chỉ sau khi đã tự làm )</summary>

### L1.1
- `x` → lvalue
- `42` → prvalue
- `std::move(x)` → xvalue
- `f()` trả `T` by value → prvalue
- `++x` → lvalue
- `x++` → prvalue

### L1.2
(a) OK nếu `x` là lvalue int. (b) ERROR. (c) OK — const lvalue ref bind prvalue + lifetime extension.

### L1.3
`s + "!"` → prvalue (temporary string).

### L1.4
Cần `take(std::move(msg))` — cast lvalue thành xvalue.

### L1.5
```
make prvalue on stack → bind const string& (extends life) → end full-expr → dtor temp
```

### L2.1
Non-const lvalue ref imply có thể gán lại temporary — temporary không có identity bền → cấm.

### L2.2
Trả `typename std::remove_reference<T>::type&&` — biểu thức `std::move(x)` là **xvalue**.

### L2.3
Trong `return local;` — `local` là lvalue; **return expression** tạo prvalue (move/copy elision).

### L2.4
Forwarding ref behavior: lvalue expr → `T&`; rvalue → `T&&`. `u` luôn là **lvalue** tên biến.

### L2.5
Parameter type `T&&` chỉ rvalue; lvalue cần overload `T&` hoặc `const T&` hoặc `std::move`.

### L3.1 Solution sketch

```cpp
void log(const Widget& w) { std::cout << "observe\n"; }
void log(Widget&& w)      { std::cout << "sink\n"; }
log(w); log(Widget{}); log(std::move(w));
```

### L3.2
Giữ `const T&` cho lvalue; thêm `T&&` cho prvalue/xvalue → tránh copy silent.

### L3.3
Dùng `show(expr)` template — verify output 1/2 khớp dự đoán.

### L4.1
`std::move(b)` → xvalue; `xvalue + c` → prvalue (operator+ trả by value); move/copy vào `a`.

### L4.2
Ví dụ: `dynamic_cast<T&&>(...)`, `static_cast<T&&>(...)`, comma operator rhs, `?:` mixed branches.

### L5.1
Reference member không “re-seat”; prvalue `S` materialize → members bind theo rule ref init — đọc kỹ [class.temporary](https://en.cppreference.com/w/cpp/language/reference_initialization).

**Complexity:** Phân loại O(1) mỗi biểu thức — overhead zero runtime.

**Better version:** Dùng compiler explorer (godbolt.org) xem AST/category với `-fdiagnostics-show-template-tree` (GCC).

</details>

## Debugging Challenge

Code buggy:

```cpp
#include <string>

void ingest(std::string&& data);

int main() {
    std::string packet = loadFromNetwork();
    ingest(packet);  // bug
    process(packet); // vẫn dùng packet
}
```

1. **Find:** Lỗi compile hay logic?
2. **Explain:** Value category của `packet` khi truyền.
3. **Fix:** Hai cách hợp lệ (move vs copy).
4. **Why:** Nếu force cast sai, hậu quả gì sau ingest?
5. **Sanitizer:** ASan có bắt được không?

<details>
<summary>SPOILER — Debugging</summary>

1. **Compile error** — `packet` là lvalue.
2. `ingest` cần rvalue; `packet` named → lvalue.
3. (a) `ingest(std::move(packet))` nếu không cần sau; (b) đổi `ingest` nhận `const std::string&` nếu chỉ đọc.
4. Sau move, `packet` unspecified — `process` có thể logic sai.
5. ASan **không** bắt use-after-move logic; có thể bắt nếu dùng pointer invalidated do reallocation (trường hợp khác).

</details>

## Quiz

1. glvalue gồm những category nào?
2. `std::move(x)` tạo category gì?
3. Postfix increment trả lvalue hay prvalue?
4. Vì sao `int& r = 5` fail?
5. rvalue có nghĩa là “ở phải dấu bằng” không?

## Homework

1. Viết chương trình 20 dòng: 5 biểu thức, in dự đoán category, verify bằng overload `tag(int)` / `tag(double&&)` trick hoặc trait.
2. Chụp **một** compiler error bind `T&&` trên OS của bạn; paste vào notes.
3. Đọc Effective Modern C++ Item 1–3 (Scott Meyers) — ghi 3 câu tóm tắt.

## What You Should Remember

- Value category = **property of expression**, không phải type hay vị trí bộ nhớ.
- **lvalue / xvalue / prvalue** — nhớ **xvalue** (expiring).
- **glvalue** có identity; **rvalue** thường không hoặc sắp hết hạn.
- Reference binding rules là **công cụ compile-time** chọn copy vs move.
- `std::move` chỉ **đổi category** — bài sau mới move thật.

## Next Lesson

**Bài 2 — Copy constructor & copy assignment: cơ chế và bẫy**.
