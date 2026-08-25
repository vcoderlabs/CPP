# Bài 12 — Namespaces, headers, translation units, ODR

> Phase 1 · Core Language Foundations · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Dùng **namespace** tránh xung đột tên; `::` scope resolution.
2. Tách **header (`.h/.hpp`)** vs **implementation (`.cpp`)** đúng cách.
3. Hiểu **translation unit (TU)** và pipeline compile → link.
4. Tuân **ODR** — One Definition Rule — tránh duplicate symbol / UB.
5. `#pragma once` / include guards; không `#include` vòng.

## Điều kiện tiên quyết

- Bài 10 (declaration vs definition).

## Khái niệm

**Namespace** gom tên:

```cpp
namespace game {
namespace server {
    void tick();
}
}
// game::server::tick()
```

**Translation unit:** mỗi `.cpp` sau preprocess → compile riêng → `.o`/`.obj` → **linker** ghép.

**Header:** khai báo, inline/template, `constexpr` nhỏ — **include** vào nhiều TU.

**ODR:** Mỗi entity (function non-inline, global variable) có **đúng một definition** trong toàn program. Header không define non-inline function/global nhiều lần (trừ inline/ template).

## Mental Model

```
  player.hpp          player.cpp           main.cpp
  (declarations)      (definitions)        (uses)
       │                    │                  │
       └──── #include ──────┴── compile ───────┘
                    │                │
                    ▼                ▼
                 player.o          main.o
                    └────── link ──────┘
                              ▼
                           game.exe
```

## Cú pháp

```cpp
// math.hpp
#pragma once
namespace math {
    int add(int a, int b);
    inline int square(int x) { return x * x; }
}

// math.cpp
#include "math.hpp"
namespace math {
    int add(int a, int b) { return a + b; }
}

// main.cpp
#include "math.hpp"
#include <iostream>
int main() {
    std::cout << math::add(2, 3) << '\n';
}
```

Build multi-file:

```bash
clang++ -std=c++17 -c math.cpp -o math.o
clang++ -std=c++17 -c main.cpp -o main.o
clang++ math.o main.o -o game
```

VS Code: CMakeLists (Phase 11) hoặc tasks.json gọi lệnh trên.

## Ví dụ 1 — Beginner

Namespace + using chọn lọc:

```cpp
#include <iostream>

namespace ui {
    void banner() { std::cout << "=== GAME ===\n"; }
}

int main() {
    ui::banner();
    using ui::banner;  // chỉ trong scope này
    banner();
    return 0;
}
```

Tránh `using namespace std;` trong header.

## Ví dụ 2 — Real World

Module game vs network:

```cpp
// net.hpp
#pragma once
namespace net { bool connect(const char* host, int port); }

// game.hpp
#pragma once
namespace game { void tick(); }
```

Tên ngắn trong namespace (`tick`) không pollute global.

## Ví dụ 3 — Common Mistake

Define function trong header không `inline` — **multiple definition** link error:

```cpp
// bad.hpp
#pragma once
int factor() { return 2; }  // included in 2 .cpp → 2 definitions
```

Fix: `inline int factor()` hoặc define trong một `.cpp`.

Global variable trong header:

```cpp
// bad.hpp
int g_count = 0;  // ODR violation in multiple TU
```

Fix: `extern int g_count;` header + `int g_count = 0;` một `.cpp`.

## Ví dụ 4 — Professional

Anonymous namespace — internal linkage file-local:

```cpp
// logger.cpp
namespace {
    void write_internal(const char* msg) { /* ... */ }
}
void log_public(const char* msg) { write_internal(msg); }
```

Symbol không export ra linker — encapsulation TU-level.

## Common Mistakes

1. `#include` `.cpp` file.
2. Circular include A→B→A — forward declare khi có thể.
3. Thiếu `#pragma once`/guard.
4. `extern` quên define → linker undefined reference.
5. Macro trùng tên namespace/function.

## Deep Dive

### Linkage

`static` global / anonymous namespace → **internal**. `extern` declaration → **external**.

### Inline functions ODR

Multiple identical definitions in headers OK if inline — compiler merge.

### `std` namespace

Không thêm vào `namespace std` types không của bạn — UB.

## Practice

### Level 1 — Basic (~5)

1. Tạo `utils.hpp/cpp` với `int min(int,int)`.
2. `namespace app { void run(); }`
3. `#pragma once` purpose?
4. Compile 2 `.cpp` link 1 exe — lệnh?
5. `::global` meaning?

### Level 2 — Understanding (~5)

6. TU là gì?
7. Declaration trong header, definition in cpp — why?
8. ODR one definition means?
9. `inline` in header function?
10. Forward declare `class Player;` — khi nào đủ?

### Level 3 — Application (~3)

11. Project 3 file: main, math, io namespaces.
12. Fix duplicate symbol `int util()`.
13. `extern` global config một definition.

### Level 4 — Challenge (~2)

14. Include guard vs `#pragma once` portability.
15. Vẽ dependency graph 4 headers — break cycle.

### Level 5 — Expert Challenge

16. `inline` variable (C++17) in header — ODR for globals.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 4
```bash
clang++ -c a.cpp -o a.o && clang++ -c b.cpp -o b.o && clang++ a.o b.o -o app
```

### Bài 12
- Move definition to single `.cpp` or mark `inline`.

</details>

## Debugging Challenge

```
duplicate symbol _factor in:
    a.o
    b.o
```

Both include `bad.hpp` with non-inline `int factor(){return 2;}` — fix?

<details>
<summary>SPOILER — Debugging</summary>

Add `inline` or move to `.cpp` with declaration in header.

</details>

## Quiz

1. ODR applies to?
2. Header should include?
3. `using namespace std` in header?
4. Linker job?
5. Anonymous namespace linkage?

## Homework

1. Build 3-file project command line (your OS).
2. Refactor 1 header violating ODR.
3. Sketch TU diagram for mini project.

## What You Should Remember

- **namespace** = logical grouping; **`::`** qualifies.
- **Header declare, cpp define** (non-inline).
- **ODR:** one definition per program per entity.
- **`inline`** / anonymous namespace / `extern`+single `.cpp` — tools ODR.
- **Never** `#include` `.cpp`.

## Next Lesson

**Bài 13 — Error handling: exceptions vs error codes** → `lesson13-error-handling.md`

