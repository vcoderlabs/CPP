# Bài 6 — Mảng, C-string vs `std::string`

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Khai báo **array** C-style và hiểu decay thành pointer.
2. Phân biệt **length cố định** vs runtime (dùng `vector` cho runtime).
3. Dùng **`std::string`** làm default cho text; biết **C-string** (`const char*`) để đọc API C/legacy.
4. Tránh buffer overflow trên C-string.
5. Range-based for trên array/`std::array`/`string`.

## Điều kiện tiên quyết

- Bài 1–5 (biến, pointer preview, heap).

## Khái niệm

**Array:** dãy object **liên tiếp** memory, kích thước (C-style) thường **cố định** lúc compile.

```cpp
int scores[5];           // 5 int liên tiếp — init nên tường minh
int vals[3]{10, 20, 30};
```

**Array decay:** trong hầu hết expression, `scores` → pointer tới phần tử đầu — mất thông tin length (nguồn bug).

**C-string:** `char` array kết thúc `'\0'`. Literal `"hello"` kiểu `const char[6]` (gồm null).

**`std::string`:** class quản lý buffer động — size, append, an toàn hơn; RAII (Phase 3).

## Mental Model

```
scores[5] trên stack:
┌────┬────┬────┬────┬────┐
│ 10 │ 20 │ 30 │  0 │  0 │
└────┴────┴────┴────┴────┘
  ▲
  scores (decay → &scores[0])

std::string s = "hello";
  object s ──► [ h | e | l | l | o ]  (+ capacity heap)
```

## Cú pháp

```cpp
#include <iostream>
#include <string>
#include <array>

int main() {
    int a[4]{1, 2, 3, 4};
    std::array<int, 4> b{1, 2, 3, 4};   // Modern fixed array

    std::string name{"Ada"};
    const char* c_api = name.c_str();     // borrow — name phải sống

    for (int x : b)
        std::cout << x << ' ';
}
```

Cross-platform: `<string>` chuẩn; encoding UTF-8 trên cả 3 OS nếu source file UTF-8.

## Ví dụ 1 — Beginner

Mảng cố định + range-for:

```cpp
#include <iostream>

int main() {
    int hp[3]{100, 85, 60};

    for (int h : hp)
        std::cout << h << ' ';
    std::cout << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Tên người chơi — `std::string`:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string player{"Knight"};
    player += "-01";

    if (player.size() > 20)
        player.resize(20);

    std::cout << player << '\n';
    return 0;
}
```

Log/chat server: luôn biết `size()` — không scan `'\0'` mù.

## Ví dụ 3 — Common Mistake

Buffer overflow C-string:

```cpp
#include <cstring>
#include <iostream>

int main() {
    char buf[4];
    std::strcpy(buf, "hello");   // UB — 5 chars + null > 4
    return 0;
}
```

| | C-string | std::string |
|--|----------|-------------|
| Size | Dễ quên | `.size()` |
| Overflow | UB | Tự grow (exception bad_alloc) |
| API C | Native | `.c_str()` tạm thời |

## Ví dụ 4 — Professional

Fixed lookup table — `std::array` + `constexpr`:

```cpp
#include <array>
#include <iostream>

constexpr std::array<int, 4> damage_table{10, 25, 40, 55};

int damage_for_level(int level) {
    if (level < 0 || level >= static_cast<int>(damage_table.size()))
        return 0;
    return damage_table[level];
}

int main() {
    std::cout << damage_for_level(2) << '\n';
    return 0;
}
```

Biên giới rõ; không decay mất size như C array trong template.

## Common Mistakes

1. `sizeof(arr)/sizeof(arr[0])` sau khi arr decay qua function parameter.
2. So sánh `string` với `==` C-string pointer (địa chỉ) thay vì nội dung.
3. Giữ `const char*` trỏ vào `string` đã destroy.
4. `char c[1] = "a";` — thiếu chỗ cho `'\0'`.
5. Truyền C array vào hàm không nhận size.

## Deep Dive

### `string_view` (preview C++17)

Non-owning slice text — Phase 4/8; tránh copy khi read-only.

### Multibyte / UTF-8

Một `char` ≠ một ký tự Unicode — `std::string` vẫn byte sequence; xử lý Unicode nâng cao sau.

### VLA (Variable Length Array)

Không phải C++ standard — dùng `vector`.

## Practice

### Level 1 — Basic (~5)

1. `int a[5]{}` — in bằng index và range-for.
2. `std::string s{"C++"};` nối `"11"`.
3. `"abc"` có mấy byte literal?
4. `std::array<int,3>` khai báo.
5. `s.c_str()` trả kiểu gì?

### Level 2 — Understanding (~5)

6. Decay là gì?
7. `strlen` vs `string::size` cost?
8. Copy C-string an toàn thay `strcpy`?
9. `string a = b + c;` allocate ở đâu?
10. Array parameter `void f(int a[])` — size?

### Level 3 — Application (~3)

11. Parse CSV một dòng vào `vector<string>` (đơn giản).
12. Validate username length 3–16 với `string`.
13. Thay `char buf[256]` bằng `string` trong input.

### Level 4 — Challenge (~2)

14. Viết hàm không decay mất size: template + `std::array`/`span` preview.
15. So sánh `"hi" == "hi"` trong C++?

### Level 5 — Expert Challenge

16. SSO (Small String Optimization) — khái niệm `string` object size vs heap.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 3
- **6 bytes** (`'a','b','c','\0'` + type const char[4] decay).

### Bài 8
- `strncpy` vẫn dễ lỗi — dùng `string`.

### Bài 15
- So sánh **địa chỉ** pointer — có thể false (two literals may merge or not).

</details>

## Debugging Challenge

```cpp
std::string get_tag() { return "npc"; }
const char* p = get_tag().c_str();
std::cout << p;  // dangling use?
```

Explain and fix.

<details>
<summary>SPOILER — Debugging</summary>

Temporary `string` destroyed after `c_str()` — store `string` then call `c_str()` in scope.

</details>

## Quiz

1. C array size runtime trong standard?
2. Null terminator?
3. Default text type curriculum?
4. Decay mất gì?
5. `std::array` vs C array?

## Homework

1. Convert 1 chương trình C-string sang `string`.
2. Bảng so sánh C-string vs string (5 dòng).
3. `constexpr std::array` lookup.

## What You Should Remember

- Fixed size → **`std::array`** hoặc C array có init rõ.
- Text → **`std::string`**; C-string chỉ khi API cần.
- **Decay** = mất length — thiết kế API truyền size/reference.
- Buffer overflow = UB — tránh `strcpy` mù.
- Range-for = Modern idiom.

## Next Lesson

**Bài 7 — Con trỏ, pointer arithmetic, `nullptr`** → `lesson07-pointers.md`

