# Bài 2 — Kiểu cơ bản, sizeof, biểu diễn số, overflow

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Liệt kê **fundamental types** phổ biến và khi nào dùng.
2. Dùng `sizeof` để biết **byte thực tế** trên máy bạn (không đoán).
3. Hiểu số nguyên **có dấu/không dấu**, **two's complement** (mức khái niệm).
4. Nhận ra **integer overflow** và **floating-point** không chính xác tuyệt đối.
5. Chọn `int` vs `std::size_t` vs `std::int64_t` có chủ đích.

## Điều kiện tiên quyết

- Bài 1 (biến, init, kiểu).
- Biên dịch được chương trình C++17.

## Khái niệm

**Fundamental types** do ngôn ngữ định nghĩa — compiler map sang kích thước cụ thể:

| Nhóm | Ví dụ | Ghi chú |
|------|-------|---------|
| Integer | `bool`, `char`, `short`, `int`, `long`, `long long` | Có/không `unsigned` |
| Floating | `float`, `double`, `long double` | IEEE-754 (hầu hết platform) |
| Void | `void` | Không phải object; dùng return/param đặc biệt |
| `char8_t`, `char16_t`, `char32_t`, `wchar_t` | Unicode/wide | Dùng sau với text |

**Quan trọng:** `sizeof(int)` **không** cố định 4 trên mọi máy — đó là **implementation-defined**. Luôn đo bằng code hoặc `<limits>`.

### Overflow

- **Signed overflow** (cộng vượt max): **UB** trong C++.
- **Unsigned overflow**: wrap modulo 2ⁿ — **defined**.

### Float

`0.1 + 0.2 != 0.3` — không phải bug compiler; là giới hạn biểu diễn nhị phân.

## Mental Model

```
int8 (khái niệm):  8 bit, two's complement
  max ~ 127, min ~ -128
  127 + 1 → -128 (signed UB trên int nhỏ; unsigned wrap)

double trên RAM:   [ sign | exponent | fraction ]  — ~8 byte (thường)
```

```
sizeof trả về size_t — "số byte của type/object"
   sizeof(int)     → thường 4 (x64 desktop)
   sizeof(char)    → luôn 1 (theo standard)
   sizeof(bool)    → thường 1 (padding sau có thể khác)
```

## Cú pháp

```cpp
#include <iostream>
#include <limits>
#include <cstdint>

int main() {
    std::cout << sizeof(int) << '\n';
    std::cout << std::numeric_limits<int>::max() << '\n';
    std::int64_t big{1'000'000'000'000LL};
    unsigned char byte{255};
}
```

Fixed-width (khuyến nghị protocol/binary):

```cpp
std::int32_t packet_id;
std::uint16_t port;
```

## Ví dụ 1 — Beginner

In kích thước kiểu trên máy bạn:

```cpp
#include <iostream>

int main() {
    std::cout << "char:  " << sizeof(char) << '\n';
    std::cout << "int:   " << sizeof(int) << '\n';
    std::cout << "double:" << sizeof(double) << '\n';
    return 0;
}
```

Chạy trên Windows/macOS/Linux — so sánh kết quả với bạn khác (có thể khác nhau trên embedded).

## Ví dụ 2 — Real World

ID entity game — cần đúng 32 bit trên mọi server:

```cpp
#include <cstdint>
#include <iostream>

int main() {
    std::int32_t entity_id{42'000'001};
    static_assert(sizeof(entity_id) == 4, "entity_id must be 4 bytes for wire format");
    std::cout << entity_id << '\n';
    return 0;
}
```

`static_assert` fail compile nếu platform lệch — bảo vệ protocol sớm.

## Ví dụ 3 — Common Mistake

Signed overflow — compiler có thể giả định "không overflow" và tối ưu sai:

```cpp
#include <iostream>

int main() {
    int x = 2'147'483'647;   // thường là INT_MAX trên 32-bit int
    x = x + 1;                // signed overflow → UB
    std::cout << x << '\n';   // anything
    return 0;
}
```

| | Signed | Unsigned |
|--|--------|----------|
| Vượt max | UB | Wrap về 0 |
| Dùng cho | Chỉ số có thể âm | Bitmask, hash mod 2ⁿ |

## Ví dụ 4 — Professional

So sánh float — dùng epsilon, không `==`:

```cpp
#include <cmath>
#include <iostream>

bool nearly_equal(double a, double b, double eps = 1e-9) {
    return std::fabs(a - b) <= eps;
}

int main() {
    double a = 0.1 + 0.2;
    double b = 0.3;
    std::cout << std::boolalpha << (a == b) << '\n';           // false thường
    std::cout << nearly_equal(a, b) << '\n';                   // true
    return 0;
}
```

Game physics / server sync position: luôn tolerance.

## Common Mistakes

1. Giả định `int` = 4 byte mọi nơi.
2. Dùng `int` cho `sizeof` result — dùng `std::size_t`.
3. So sánh float bằng `==`.
4. `unsigned` trừ nhỏ hơn lớn → wrap số lớn.
5. `char` signed hay unsigned — **implementation-defined**; dùng `std::uint8_t` / `signed char` nếu cần rõ.

## Deep Dive

### Two's complement (signed int)

Bit pattern của `-1` = all ones cho width đó. Phép `-x` ≈ `~x + 1`. Overflow signed = vùng UB — compiler được phép bỏ qua kiểm tra.

### `size_t`

Kiểu không dấu cho size/index — match với `sizeof`. Dùng cho container `.size()`, vòng lặp index nếu so với size.

### Narrowing trong init

Bài 1: `{}` cấm thu hẹp; fundamental assignment vẫn có thể mất precision (`float` → `int`).

## Practice

### Level 1 — Basic (~5)

1. In `sizeof` cho `bool`, `int`, `long`, `double`.
2. In `numeric_limits<unsigned short>::max()`.
3. Khai báo `std::uint8_t` = 255, cộng 1 — in kết quả.
4. `1.0 / 3.0` in 17 chữ số — quan sát.
5. `sizeof('a')` vs `sizeof(char)` — có thể khác?

### Level 2 — Understanding (~5)

6. Vì sao packet binary dùng `int32_t` thay vì `int`?
7. `-1` lưu trong `unsigned int` — in ra gì?
8. Signed overflow vs unsigned — standard nói gì?
9. `long` 4 hay 8 byte trên Windows LLP64 vs Linux LP64?
10. Khi nào `float` đủ, khi nào bắt buộc `double`?

### Level 3 — Application (~3)

11. Struct header packet: `uint16_t magic`, `uint32_t length` — `static_assert` size.
12. Hàm clamp `int` về `[min,max]` tránh overflow khi cộng.
13. So sánh hai `float` vị trí player.

### Level 4 — Challenge (~2)

14. Dự đoán output `uint8_t a=200, b=100; uint8_t c=a+b;` — giải thích.
15. Giải thích vì sao `100000 * 100000` trong `int` nguy hiểm.

### Level 5 — Expert Challenge

16. Tra `<cfloat>` / `numeric_limits<double>` — `epsilon`, `infinity`. Viết 5 dòng giải thích denormal (khái niệm).

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 3
- **Expected:** `255 + 1 → 0` (mod 256).

### Bài 5
- `'a'` có type `int` (promoted) trong expression — `sizeof('a')` có thể = 4; `sizeof(char)` = 1.

### Bài 7
- **Expected:** `4294967295` (typical 32-bit unsigned max) nếu assign -1.

### Bài 11 — sketch
```cpp
struct Header { std::uint16_t magic; std::uint32_t len; };
static_assert(sizeof(Header) == 6); // có thể padding → kiểm thực tế
```

### Bài 14
- **Expected:** `44` (200+100=300 mod 256) nếu in như integer promote.

### Bài 15
- 10¹⁰ > INT_MAX → signed overflow UB.

</details>

## Debugging Challenge

```cpp
std::uint32_t ms = 3'600'000;  // 1 giờ
ms = ms * 1'000;                // → microsecond?
// ms dùng cho timeout — server disconnect sớm
```

1. Find overflow?
2. Fix type?
3. Wire format nên dùng kiểu gì?

<details>
<summary>SPOILER — Debugging</summary>

1. `3600000 * 1000` > 2³² → unsigned wrap.
2. `std::uint64_t` hoặc chia bước / dùng chrono (Phase sau).
3. Fixed-width + document endian (Phase 10).

</details>

## Quiz

1. `sizeof(char)` theo standard?
2. Unsigned overflow defined không?
3. `0.1+0.2==0.3` reliable không?
4. `int32_t` nằm header nào?
5. `size_t` signed hay unsigned?

## Homework

1. Bảng `sizeof` 10 kiểu trên 2 OS (nếu có) hoặc ghi platform bạn.
2. Demo unsigned wrap vs signed UB (comment rõ UB).
3. Viết `nearly_equal` cho `float`.

## What You Should Remember

- **Đo, đừng đoán** — `sizeof`, `numeric_limits`, `cstdint`.
- Signed overflow = **UB**; unsigned wrap = defined.
- Float: tolerance, không `==`.
- Binary/protocol: fixed-width types.
- `size_t` cho size/index.

## Next Lesson

**Bài 3 — `const` và `constexpr` từ ngày đầu** → `lesson03-const-constexpr.md`

