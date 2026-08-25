# Bài 1 — Biến, kiểu dữ liệu, khai báo vs định nghĩa vs khởi tạo vs gán

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **declaration**, **definition**, **initialization**, và **assignment** — bốn thao tác compiler xử lý khác nhau.
2. Giải thích biến là **tên** gắn với vùng nhớ có **kiểu** xác định.
3. Biết biến local nằm trên **stack** (preview; chi tiết Bài 4–5).
4. Tránh **uninitialized read** — đọc biến chưa khởi tạo (UB).
5. Khởi tạo theo kiểu Modern C++ (`{}` brace initialization).

## Điều kiện tiên quyết

- Hoàn thành Phase 0 (biên dịch/chạy `main`, đọc lỗi compiler).
- Toolchain: Clang hoặc GCC (macOS/Linux); MSVC hoặc MinGW-w64/Clang (Windows).
- Editor: **VS Code** + extension C/C++.

## Khái niệm

**Biến (variable)** = tên do lập trình viên đặt + **kiểu** (type) + **vùng nhớ** compiler cấp phát.

Compiler dùng kiểu để biết:
- Chiếm bao nhiêu byte (`sizeof` — Bài 2).
- Phép toán hợp lệ (`int + int` vs `int + std::string`).
- Cách đọc/ghi bit trong RAM.

### Bốn thuật ngữ hay nhầm

| Thuật ngữ | Nghĩa | Ví dụ |
|-----------|-------|-------|
| **Declaration** | Giới thiệu tên + kiểu; có thể chưa cấp bộ nhớ | `extern int count;` |
| **Definition** | Declaration **có** cấp bộ nhớ / thân hàm | `int count = 0;` |
| **Initialization** | Gán **giá trị ban đầu** khi object **sinh ra** | `int x{42};` |
| **Assignment** | Ghi đè giá trị **sau khi** object đã tồn tại | `x = 10;` |

Điểm then chốt: `int x;` (local) **không khởi tạo** — giá trị rác → đọc là **UB**. Luôn khởi tạo.

## Mental Model

```
STACK (preview — local trong hàm)
┌──────────┬──────────┬──────────┐
│  x: int  │ y: double│ z: char  │
│  [ 42 ]  │ [ 3.14 ] │  [ 'A' ] │
└──────────┴──────────┴──────────┘
     ▲           ▲          ▲
     │           │          │
   tên x       tên y      tên z  ← compiler map tên → địa chỉ + kiểu
```

**Initialization vs Assignment:**

```
int a = 5;    // khởi tạo: object sinh ra đã có giá trị 5
a = 7;        // gán: object cũ bị ghi đè thành 7

int b{5};     // brace init (Modern C++) — ưu tiên dùng
```

## Cú pháp

```cpp
int count;              // khai báo local — TRÁNH: chưa khởi tạo
int count = 0;          // copy initialization
int count(0);           // direct initialization
int count{0};           // brace initialization — khuyến nghị

count = 42;               // assignment (không phải khởi tạo)

double pi = 3.14159;
char grade = 'A';
bool active = true;
```

Cross-platform build (Terminal trong VS Code):

```bash
# macOS / Linux
clang++ -std=c++17 -Wall -Wextra -o app main.cpp && ./app

# Windows (PowerShell) — MSVC hoặc clang++
cl /EHsc /std:c++17 main.cpp
# hoặc: clang++ -std=c++17 -o app.exe main.cpp
```

## Ví dụ 1 — Beginner

Khai báo, khởi tạo, in ra — mỗi biến có kiểu riêng:

```cpp
#include <iostream>

int main() {
    int hp{100};           // máu nhân vật game
    double speed{1.5};     // tốc độ
    char team{'R'};        // đội Red/Blue
    bool alive{true};

    std::cout << "HP=" << hp << " speed=" << speed << '\n';
    return 0;
}
```

Compiler cấp 4 vùng stack riêng; `std::cout` đọc từng vùng theo kiểu khi in.

## Ví dụ 2 — Real World

Cấu hình server tick rate — khởi tạo ngay, không để rác:

```cpp
#include <iostream>

int main() {
    const int tick_rate_hz{20};      // 20 tick/giây
    int connected_clients{0};
    double delta_seconds{1.0 / tick_rate_hz};

    connected_clients = 3;           // assignment sau khi server nhận kết nối
    std::cout << "delta=" << delta_seconds << " clients=" << connected_clients << '\n';
    return 0;
}
```

`tick_rate_hz` dùng `const` (Bài 3); `connected_clients` thay đổi bằng assignment.

## Ví dụ 3 — Common Mistake

Đọc biến chưa khởi tạo — compiler có thể **không** báo; runtime **UB**:

```cpp
#include <iostream>

int main() {
    int damage;                    // BAD: uninitialized
    std::cout << damage << '\n';   // UB — giá trị rác
    return 0;
}
```

| Câu hỏi | Trả lời |
|---------|---------|
| Compiler bắt? | Thường **không** (có thể cảnh báo `-Wall`). |
| Runtime? | In số ngẫu nhiên hoặc crash — **UB**. |
| Fix | `int damage{0};` hoặc gán trước khi đọc. |

## Ví dụ 4 — Professional

Khởi tạo tường minh + tách declaration/definition qua file (preview ODR — Bài 12):

```cpp
// config.hpp
#pragma once
extern int g_max_players;   // declaration — không cấp bộ nhớ ở đây

// config.cpp
#include "config.hpp"
int g_max_players{64};      // definition + initialization

// main.cpp
#include "config.hpp"
#include <iostream>
int main() {
    std::cout << g_max_players << '\n';
    return 0;
}
```

Global `g_max_players` nằm vùng **static storage** (Bài 4), zero-init trước `main` nếu không ghi giá trị — nhưng vẫn nên khởi tạo tường minh.

## Common Mistakes

1. Nhầm `int x = 5;` lần hai là "khởi tạo" — trong scope đã có `x`, đó là **assignment**.
2. Local không init rồi `if (flag) x = 1; else` quên nhánh → đọc `x` chưa gán.
3. Dùng `=` cho narrowing (`int x = 3.9;`) — mất phần thập phân; `{}` có thể **cấm** narrowing.
4. Đặt tên `1player` hoặc trùng keyword (`int class;`).
5. Nghĩ "biến = hộp chứa object" — đúng hơn: biến **là** object có tên.

## Deep Dive

### Compiler làm gì với `int x{42};`?

1. Nhìn kiểu `int` → thường 4 byte (implementation-defined).
2. Trên stack frame của `main`, **reserve** 4 byte.
3. **Emit** lệnh ghi `42` vào địa chỉ đó.
4. Symbol table: `x` → offset trong frame.

### Copy-init vs direct-init vs brace-init

- `T x = expr;` — copy initialization (có thể elide — Phase 5).
- `T x(expr);` — direct initialization.
- `T x{expr};` — brace; **không thu hẹp** kiểu (`int i{3.5};` lỗi compile).

## Practice

Làm trước — đừng mở SPOILER.

### Level 1 — Basic (~5)

1. Viết `int score{0};` và in ra.
2. Phân biệt một dòng **initialization** và một dòng **assignment** trong cùng hàm.
3. Khai báo `bool running{true};`.
4. Vì sao local `int n;` nguy hiểm?
5. `char c{'Z'};` — dấu ngoặc đơn hay kép?

### Level 2 — Understanding (~5)

6. `int a = 1; int a = 2;` trong cùng scope — compile được không?
7. `extern int x;` trong header vs `int x{0};` trong `.cpp` — ai cấp bộ nhớ?
8. Sau `int v{10}; v = 20;` — object `v` có bị "tạo lại" không?
9. Brace init `int b{300};` với `char c{b};` — điều gì xảy ra?
10. Vẽ stack frame có `int i{1}; double d{2.0};` — mấy vùng, thứ tự?

### Level 3 — Application (~3)

11. Viết struct config game nhỏ: `width`, `height`, `fullscreen` — init tất cả.
12. Sửa bug: hàm trả `damage` tính từ biến chưa init.
13. Tách `g_version` declaration (header) + definition (`.cpp`).

### Level 4 — Challenge (~2)

14. Giải thích vì sao `int x{3.14};` lỗi nhưng `int x = 3.14;` có thể compile (narrowing).
15. Dự đoán output nếu quên init rồi in — tại sao không thể đoán số cố định?

### Level 5 — Expert Challenge

16. So sánh `[[maybe_unused]] int x{0};` vs bỏ hẳn — khi nào cần biến chỉ để side effect constructor (preview Phase 2)?

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- **1:** `std::cout << score;` — in `0`.
- **2:** Ví dụ: `int x{0};` init; `x = 5;` assignment.
- **3:** Hợp lệ; in `1`/`true`.
- **4:** Giá trị indeterminate → UB khi đọc.
- **5:** Ký tự `'Z'` — **đơn** ngoặc đơn.

### Bài 6
- **Expected:** Lỗi redefinition.
- **Why:** Một tên một definition trong scope.

### Bài 7
- **Expected:** `.cpp` với `int x{0};` cấp bộ nhớ; header chỉ khai báo.

### Bài 8
- **Expected:** Không tạo lại; cùng object, giá trị 20.

### Bài 9
- **Expected:** Lỗi narrowing (brace).
- **Why:** `char` không giữ 300 an toàn qua `{}`.

### Bài 10
- Hai vùng trong frame; thứ tự layout implementation-defined (thường theo thứ tự khai báo).

### Bài 11 — mẫu
```cpp
int width{1920}, height{1080};
bool fullscreen{false};
```

### Bài 12
- Init `damage{0};` hoặc mọi nhánh gán trước return.

### Bài 14
- `=` cho phép narrowing implicit; `{}` không.

### Bài 15
- UB — không có output cố định chuẩn.

</details>

## Debugging Challenge

```cpp
int compute() {
    int total;
    for (int i = 0; i < 3; ++i)
        total += i;    // BUG
    return total;
}
```

1. **Find:** Lỗi gì?
2. **Explain:** Vì sao đôi khi "chạy được" nhưng sai?
3. **Fix:** Một dòng.
4. **Why:** Initialization vs assignment.
5. **Sanitizer:** UBSan có thể bắt uninitialized read.

<details>
<summary>SPOILER — Debugging</summary>

1. `total` chưa khởi tạo.
2. UB — giá trị rác + i → kết quả ngẫu nhiên.
3. `int total{0};`
4. `+=` cần giá trị ban đầu — phải init.
5. `-fsanitize=undefined` (Phase 3/11).

</details>

## Quiz

1. Assignment có tạo object mới không?
2. `extern` trong header nghĩa là gì?
3. Local nằm stack hay heap (mặc định)?
4. `{}` init ưu điểm gì với narrowing?
5. Đọc biến chưa init: lỗi compile hay UB?

## Homework

1. Viết chương trình 5 biến kiểu khác nhau, in ra, giải thích từng vùng nhớ (1 câu/biến).
2. Sửa 3 đoạn code có uninitialized read (tự nghĩ hoặc từ Common Mistakes).
3. Thử `int x{3.9};` và `int x = 3.9;` — ghi lại compiler nói gì.

## What You Should Remember

- **Init ≠ assign** — object mới cần giá trị ban đầu rõ ràng.
- Local **luôn** khởi tạo; `{}` là default Modern C++.
- Biến = tên + kiểu + bytes trong memory.
- Uninitialized read = **UB**, không đoán được.
- Declaration/definition tách file — nền cho ODR (Bài 12).

## Next Lesson

**Bài 2 — Kiểu cơ bản, `sizeof`, biểu diễn số, overflow** → `lesson02-fundamental-types.md`

