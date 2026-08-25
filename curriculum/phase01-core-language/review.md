# Phase 1 Review — C++ Core Language Foundations

> **Beginner Checkpoint** · Sau Bài 1–13 · Không có đáp án — hỏi khi cần SPOILER solutions

---

## Tóm tắt phase

Phase 1 xây nền **syntax + memory mechanics** trước OOP:

| Chủ đề | Bài | Mental model cốt lõi |
|--------|-----|----------------------|
| Biến & kiểu | 1–2 | Tên + type + bytes; init ≠ assign; đo `sizeof` |
| const / constexpr | 3 | Read-only; compile-time khi có thể |
| Scope & lifetime | 4 | Scope = tên; lifetime = object; 4 storage durations |
| Stack vs heap | 5 | Automatic vs dynamic; tránh naked `new` |
| Array & string | 6 | `std::string` default; decay mất size |
| Pointer | 7 | Address + type; `nullptr`; OOB = UB |
| Reference | 8 | Alias; `const&` input; không ref local |
| Control flow | 9 | Range-for; switch + break; `if constexpr` preview |
| Functions | 10 | `const&` param; overload; nodiscard |
| auto | 11 | Deduction; const dropped; khi không dùng |
| ODR & TU | 12 | Header/cpp; one definition |
| Errors | 13 | Error code vs exception; RAII + unwinding |

---

## Mental models recap

### Đường đi dữ liệu trong hàm

```
Caller stack frame
    │ pass by value  → copy bits
    │ pass const&    → alias (no copy)
    ▼
Callee frame — automatic locals die at }
    │ return by value → copy/move out
    ▼
Caller nhận kết quả
```

### Bộ nhớ (simplified)

```
[ code | static data | heap ↑ ... ↓ stack ]
   TU globals/static    new/delete      locals
```

### const-correctness chain

```
constexpr config → const& read API → no dangling ref → check errors
```

---

## Key syntax recap

```cpp
int x{0};                          // init
const int N{64};
constexpr int tick_hz{20};

void f(const std::string& in, int& out);
std::optional<int> parse(std::string_view s);

int* p = nullptr;
int& r = x;

for (const auto& e : container) { }

namespace game { void tick(); }

try { } catch (const std::exception& e) { }
```

Build đa file (mọi OS):

```bash
clang++ -std=c++17 -Wall -Wextra -c a.cpp -o a.o
clang++ -std=c++17 -Wall -Wextra -c b.cpp -o b.o
clang++ a.o b.o -o app
```

---

## Common mistakes recap

1. Uninitialized local read → **UB**
2. Signed integer overflow → **UB**
3. Return reference/pointer to local automatic → **dangling**
4. `new`/`delete` mismatch, leak on early return
5. C-string buffer overflow
6. Dereference `nullptr` / wild pointer
7. `switch` thiếu `break` không chủ ý
8. Pass large object by value không cần
9. Define non-inline function in header → **ODR/link error**
10. Bỏ quên error code / nuốt exception

---

## 20 câu hỏi lý thuyết (Concept)

Trả lời bằng lời của bạn; không cần code trừ khi câu yêu cầu.

1. Phân biệt **declaration**, **definition**, **initialization**, **assignment** — cho ví dụ một dòng mỗi loại.

2. Vì sao đọc biến local `int x;` chưa gán là UB? Compiler có bắt buộc báo lỗi không?

3. `sizeof(int)` có luôn bằng 4 không? Bạn xác minh trên máy mình thế nào?

4. Signed overflow và unsigned overflow — standard C++ xử lý khác nhau ra sao?

5. `const int*` vs `int* const` — vẽ hoặc mô tả cái gì không đổi được.

6. **`constexpr`** khác **`const`** ở điểm nào quan trọng nhất?

7. Phân biệt **scope**, **lifetime**, **storage duration** — một ví dụ mỗi khái niệm.

8. Automatic storage gắn với cơ chế nào (stack/heap/static)?

9. Vì sao curriculum khuyên tránh **naked `new`/`delete`** dù vẫn dạy chúng?

10. **Array decay** là gì? Hậu quả khi truyền C array vào hàm không kèm size?

11. Khi nào dùng **`std::string`**, khi nào vẫn cần **`const char*`**?

12. Pointer arithmetic: `int* p; p+1` nhảy bao nhiêu byte (typical `int`)?

13. **`nullptr`** tốt hơn `NULL`/`0` cho overload resolution thế nào?

14. Reference khác pointer ở ba điểm: null, reseat, syntax.

15. Vì sao **`const T&`** là default cho input read-only object lớn?

16. **`if constexpr`** khác `if` runtime — ai evaluate điều kiện, khi nào?

17. Overload resolution: có thể overload hai hàm chỉ khác **return type** không?

18. **`auto`** có làm C++ thành dynamic typing không? `auto` bỏ **`const`** top-level thế nào?

19. **ODR** (One Definition Rule) — entity nào chỉ được **một definition** trong program?

20. So sánh **error code**/`optional` vs **exception** — một tình huống nên dùng mỗi loại.

---

## 10 bài tập coding

Viết code C++17, biên dịch được trên Windows/macOS/Linux. Không cần CMake (command line OK).

### C1 — Stats bundle
Viết `struct Stats { int hp; int mp; };` và hàm `void heal(Stats& s, int amount)` cộng HP tối đa 100. `main` demo.

### C2 — Clamp
`int clamp(int value, const int& lo, const int& hi)` — trả value trong [lo, hi]. Dùng `const&` cho bounds.

### C3 — Fixed table
`constexpr std::array<int, 5>` bảng damage; hàm `int damage_at(int level)` với bounds check trả 0 nếu invalid.

### C4 — String utils
Nhận `const std::string& name` — trả `true` nếu length 3–16 và chỉ chữ cái `[A-Za-z]` (ASCII đơn giản).

### C5 — Pointer walk
Hàm `int sum(const int* data, std::size_t n)` — không dùng `[]`, chỉ pointer arithmetic. Test với mảng stack.

### C6 — Swap references
`void swap_values(int& a, int& b)` — không dùng std::swap.

### C7 — Port parser
`std::optional<int> parse_port(std::string_view text)` — parse số nguyên 1–65535; invalid → nullopt. Không throw.

### C8 — Mini namespace project
Tách 3 file: `math.hpp/cpp` (`namespace math { int gcd(int,int); }`), `main.cpp`. Build link tay.

### C9 — Enum dispatch
`enum class Cmd { Quit, Move, Attack };` + `void handle(Cmd c)` dùng `switch` — in mô tả mỗi lệnh.

### C10 — Safe divide
`std::optional<double> divide(double a, double b)` — b = 0 → nullopt. Phiên bản thứ hai `double divide_or_throw(...)` throw `std::invalid_argument`. So sánh trong comment.

---

## 5 bài debugging

Tìm lỗi, giải thích (compile / runtime / UB / logic), đề xuất fix. Không cần chạy sanitizer trừ khi bạn muốn thử thêm.

### D1 — Uninitialized

```cpp
int total{};
for (int i = 0; i < 5; ++i)
    total += values[i];  // values is int values[5] — but total line wrong?
// Actually bug: int total; without {}
```

*(Gợi ý: sửa file — `total` chưa init.)*

### D2 — Dangling reference

```cpp
const std::string& nickname() {
    std::string n = "hero";
    return n;
}
```

### D3 — Leak on return

```cpp
void load() {
    int* buf = new int[256];
    if (!open_resource()) return;
    delete[] buf;
}
```

### D4 — ODR duplicate

Header `helpers.hpp`:
```cpp
#pragma once
int helper_id() { return 1; }
```
Included in `a.cpp` and `b.cpp` — link fails. Explain and fix.

### D5 — Switch fallthrough

```cpp
switch (mode) {
case 1: setup(); 
case 2: run(); break;
default: break;
}
```
`setup()` chạy cả khi mode=2 — có phải bug?

---

## 3 bài challenge

### X1 — Text command parser
Đọc `std::string line` dạng `"MOVE 3"` hoặc `"ATTACK"`. Parse thành `Cmd` + optional int argument. Dùng `string_view`/`substr` — không throw trên input user; in lỗi rõ ràng.

### X2 — Memory layout prediction
Cho đoạn:

```cpp
void foo() {
    int a{1};
    int b{2};
    int* p = &a;
    int& r = b;
    *p = 3;
    r = 4;
}
```

Vẽ stack frame **trước và sau** (giá trị `a`, `b`). Giải thích từng dòng theo lifetime/alias.

### X3 — Mini module design
Thiết kế API namespace `config` với:
- `constexpr int default_port{8080}`
- `bool load_from_file(const std::string& path)` — error code
- `int port()` — trả port hiện tại
- Một global state **chỉ** define trong một `.cpp` (ODR-safe)

Viết header + cpp skeleton (implementation có thể stub) và `main` demo flow.

---

## Final test — Beginner Checkpoint

**Thời gian gợi ý:** 90–120 phút · **Đậu:** ≥ 70% tổng điểm (tự chấm hoặc nhờ mentor).

| Phần | Số câu | Trọng số |
|------|--------|----------|
| Lý thuyết (Concept 1–20) | 20 | 40% — mỗi câu 2 điểm |
| Coding C1–C6 | 6 bắt buộc | 30% — 5 điểm/bài |
| Debugging D1–D3 | 3 bắt buộc | 15% — 5 điểm/bài |
| Challenge X1 hoặc X2 | 1 chọn | 15% |

### Tiêu chí coding (rubric gợi ý)

- **Correctness (40%)** — chạy đúng spec.
- **Modern C++ (25%)** — init `{}`, `const&`, `optional`, không naked owning raw pointer.
- **Memory safety (20%)** — không dangling, không leak trong bài.
- **Structure (15%)** — tên rõ, tách hàm hợp lý, header guard nếu multi-file.

### Câu hỏi oral bonus (tuỳ chọn)

1. Vẽ address space process với stack/heap/static.
2. Trace compile+link 2 TU có `extern int g;`.
3. Khi nào bạn chọn exception thay vì `optional` trong server startup?

---

## Cổng sang Phase 2

Khi pass checkpoint, bạn nên tự tin:

- Giải thích **từng dòng** small program theo stack/ lifetime.
- Viết function API với **`const&`**, **`[[nodiscard]]`**, error strategy rõ.
- Build **multi-file** không vi phạm ODR.
- Tránh các UB phổ biến Phase 1 checklist.

**Tiếp theo:** Phase 2 — Object-Oriented C++ (`lesson01-classes-objects.md` trong `phase02-oop/`).

---

## Ghi chú cho mentor / self-study

- Không có SPOILER trong file này — cố ý.
- Sanitizer (`-fsanitize=address,undefined`) nên dùng từ Phase 3/11; preview OK trên D1/D3.
- Windows: MSVC `/W4 /EHsc`; Clang/GCC `-Wall -Wextra -pedantic`.
