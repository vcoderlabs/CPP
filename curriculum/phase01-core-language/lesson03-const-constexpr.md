# Bài 3 — `const` và `constexpr` từ ngày đầu

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Dùng **`const`** để bảo vệ giá trị không đổi sau init — const-correctness.
2. Phân biệt **`const` variable**, **`const` reference**, **`const` member function** (preview).
3. Hiểu **`constexpr`** = có thể tính lúc **compile-time** nếu biểu thức đủ hằng.
4. Biết khi nào `const` giúp compiler, khi nào giúp người đọc code.
5. Tránh `const` sai chỗ (ví dụ pointer: const data vs const pointer).

## Điều kiện tiên quyết

- Bài 1–2 (biến, kiểu, init).

## Khái niệm

**`const`** = cam kết: sau initialization, **không gán lại** qua tên đó. Compiler enforce.

**`constexpr`** = (C++11+) biểu thức/hàm có thể đánh giá tại **compile time**. Biến `constexpr` **bắt buộc** init bằng constant expression.

```
const     → "read-only qua tên này" (có thể vẫn tính runtime)
constexpr → "có thể là compile-time constant"
```

Mọi `constexpr` object là `const`, không phải mọi `const` đều `constexpr`.

### const và pointer (đọc từ phải sang trái)

```cpp
const int* p;      // pointer tới const int — không sửa *p
int* const p;      // const pointer — không đổi địa chỉ p
const int* const p; // cả hai
```

## Mental Model

```
const int MAX_HP{100};
  ┌─────────────┐
  │ 100 (fixed) │  ← gán MAX_HP = 200 → lỗi compile
  └─────────────┘

constexpr int TICK = 20;
  compiler có thể thay TICK bằng literal 20 trong mã máy — không cần load từ RAM
```

## Cú pháp

```cpp
const double pi{3.141592653589793};
constexpr int max_players{64};
constexpr int ticks_per_sec{20};

void demo(const int& value);   // không copy, không sửa qua ref (Bài 8, 10)

// C++17: if constexpr preview (Bài 9)
// if constexpr (std::is_same_v<T, int>) { ... }
```

Hằng số compile-time cho mảng C-style (Bài 6):

```cpp
constexpr std::size_t N{10};
int arr[N];   // OK nếu N constexpr
```

## Ví dụ 1 — Beginner

Hằng config game — tránh magic number:

```cpp
#include <iostream>

int main() {
    const int max_level{99};
    int player_level{42};

    // max_level = 100;  // ERROR
    if (player_level > max_level)
        player_level = max_level;

    std::cout << player_level << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Server tick — `constexpr` cho biên compile-time:

```cpp
#include <iostream>

constexpr int tick_rate_hz{30};
constexpr int ms_per_tick{1000 / tick_rate_hz};

int main() {
    std::cout << "ms_per_tick=" << ms_per_tick << '\n';  // 33
    return 0;
}
```

`1000/30` integer division — biết trước; document nếu cần làm tròn khác.

## Ví dụ 3 — Common Mistake

Nhầm `const` pointer vs pointer to const:

```cpp
#include <iostream>

int main() {
    int x{10};
    int y{20};
    const int* p = &x;   // *p read-only
    // *p = 5;           // ERROR
    p = &y;              // OK — p không const

    int* const q = &x;   // q fixed
    *q = 5;              // OK
    // q = &y;           // ERROR
    std::cout << x << '\n';
    return 0;
}
```

| Sai | Hậu quả |
|-----|---------|
| Sửa `*p` khi `const int*` | Compile error (tốt) |
| Nghĩ `const int*` = pointer const | Logic sai khi reassign `p` |

## Ví dụ 4 — Professional

`constexpr` function — validate lúc compile:

```cpp
#include <iostream>

constexpr int square(int n) { return n * n; }

int main() {
    constexpr int area = square(8);   // 64 at compile time
    int arr[square(4)];               // size 16 — VLA-style via constexpr
    std::cout << area << ' ' << sizeof(arr) << '\n';
    return 0;
}
```

Production: dùng `std::array` (Phase 4) thay raw array; ý tưởng constexpr giữ nguyên.

## Common Mistakes

1. Bỏ qua `const` trên tham số read-only (`void f(string s)` → `const string&`).
2. `const int x;` global/static zero-init; local const **phải** init ngay.
3. Cast bỏ const (`const_cast`) để sửa — UB nếu object thật sự const.
4. Nghĩ `constexpr` mọi thứ — hàm phức tạp C++11/14/17 mở rộng dần; C++20 chặt hơn.
5. `constexpr` object trong `.cpp` vs header — ODR (Bài 12).

## Deep Dive

### const correctness

API rõ ràng: input read-only → `const T&`. Compiler + reviewer hiểu intent.

### constexpr if (preview Bài 9)

Nhánh compile-time loại code không dùng — template metaprogramming nhẹ.

### Literal types

`constexpr` object phải literal type — destructor trivial, init constant expression (rules đầy đủ Phase 7/8).

## Practice

### Level 1 — Basic (~5)

1. `const int a{5};` — thử gán lại.
2. `constexpr int b{2*3};` in ra.
3. Viết `const double g{9.81};`
4. `const int*` vs `int const*` — giống nhau?
5. Local `const int c;` không init — compile?

### Level 2 — Understanding (~5)

6. Mọi `constexpr` var có phải `const`?
7. `const` global nằm segment nào? (Bài 4)
8. Vì sao `const string&` parameter tốt hơn by value cho string lớn?
9. `constexpr int f(int x) { return x; }` — `f(5)` compile-time?
10. `const_cast` khi nào hợp lệ?

### Level 3 — Application (~3)

11. File config: `constexpr` port default, `const` string_view tên service.
12. Hàm `clamp` nhận `const int& min, max, value`.
13. Bảng macro `#define MAX 100` → `constexpr int Max{100}` — liệt kê 3 lợi.

### Level 4 — Challenge (~2)

14. `constexpr` sqrt tự viết (integer) — dùng trong `std::array` size.
15. Pointer: vẽ 4 combo `const` + `*` cho `int`.

### Level 5 — Expert Challenge

16. `constinit` (C++20) vs `constexpr` init global — một đoạn so sánh.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 4–5
- **4:** Giống — `const int*` = pointer to const int.
- **5:** Local const không init → error.

### Bài 6
- **Yes** — constexpr implies const for objects.

### Bài 9
- **Yes** nếu `x` constant expression.

### Bài 10
- Chỉ hợp lệ nếu object gốc **không** thật sự const; sửa originally-const = UB.

### Bài 13
- Type-safe, scope, debuggable name.

</details>

## Debugging Challenge

```cpp
void print(char* s) { /* ... */ }
int main() {
    const char msg[] = "hello";
    print(msg);  // ERROR
}
```

1. Why error?
2. Fix signature?
3. Principle?

<details>
<summary>SPOILER — Debugging</summary>

1. Array const decay → `const char*` không gán `char*`.
2. `void print(const char* s)` hoặc `string_view`.
3. const-correctness — không bỏ const im lặng.

</details>

## Quiz

1. `constexpr int x{3};` — x có thể nằm read-only data không?
2. `int* const p` — sửa được `*p`?
3. const member function (preview) — sửa member?
4. Magic number anti-pattern?
5. `const` reference prolong lifetime temporary?

## Homework

1. Refactor 1 file: thay magic numbers bằng `constexpr`.
2. Viết 4 dòng khai báo pointer const combos + comment.
3. Thử `constexpr` function với vòng lặp (C++14+).

## What You Should Remember

- **`const`** = không đổi qua tên; **`constexpr`** = compile-time khi có thể.
- Pointer: đọc **`const` từ phải sang trái**.
- Parameter read-only → **`const T&`** (sớm).
- Không `const_cast` để phá readonly thật.
- Const-correctness là thói quen pro từ Phase 1.

## Next Lesson

**Bài 4 — Scope, storage duration, lifetime** → `lesson04-scope-lifetime.md`

