# Bài 1 — Compilation Pipeline: từ source đến binary

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **4 giai đoạn** chính: preprocessor → compiler → assembler → linker.
2. Giải thích **translation unit (TU)** và vì sao mỗi `.cpp` compile độc lập.
3. Chạy từng bước pipeline thủ công với **Clang/GCC** và tương đương **MSVC**.
4. Đọc output trung gian (`.i`, `.s`, `.o`/`.obj`) và hiểu chúng chứa gì.
5. Dự đoán lỗi xảy ra ở **stage nào** (preprocess vs compile vs link).

## Điều kiện tiên quyết

- Phase 0–1: biết biên dịch `hello.cpp`, hiểu `#include`, function declaration/definition.
- Phase 0 Bài 2: toolchain cơ bản (VS Code, terminal).
- C++17 trở lên. Compiler: **Clang** hoặc **GCC** (macOS/Linux), **MSVC** hoặc **Clang-cl** (Windows).

## Khái niệm

**Compilation pipeline** là chuỗi chuyển đổi từ text C++ sang **executable** (hoặc shared library). Bạn không “chạy `.cpp`” — bạn chạy **binary** đã qua pipeline.

```
  hello.cpp
      │
      ▼  [1] Preprocessor (cpp / clang -E)
  hello.i          ← #include mở rộng, #define thay thế, #if loại bỏ
      │
      ▼  [2] Compiler (clang++ -S / cl /c)
  hello.s          ← assembly (human-readable mnemonics)
      │
      ▼  [3] Assembler (as / clang -c)
  hello.o / hello.obj   ← object file: machine code + symbol table + relocations
      │
      ▼  [4] Linker (ld / link.exe)
  hello / hello.exe     ← executable: resolved addresses, merged sections
```

### Translation Unit (TU)

Một **TU** = một `.cpp` **sau** preprocessor. Compiler chỉ thấy TU — không thấy file `.cpp` khác trực tiếp (trừ header đã `#include`).

| Khái niệm | Ý nghĩa |
|-----------|---------|
| **Declaration** | Cho compiler biết symbol tồn tại (`void foo();`) |
| **Definition** | Cấp phát storage + body (`void foo() { ... }`) |
| **ODR** (One Definition Rule) | Mỗi non-inline function/variable **một** definition trong toàn program |
| **Object file** | Machine code **chưa** biết địa chỉ symbol từ TU khác |

### Preprocessor vs Compiler

| Preprocessor | Compiler |
|--------------|----------|
| Text substitution | Parse C++ grammar, type-check |
| `#include`, `#define`, `#ifdef` | Generate IR / assembly |
| Không hiểu `class`, `template` đầy đủ | Hiểu overload, template instantiation |

## Mental Model

### Stack vs pipeline artifacts

```
SOURCE (stack: editor buffer)     hello.cpp
    │
PREPROCESSED (file or stdout)     millions of lines if include <iostream>
    │
ASSEMBLY (file)                   mov, call, jmp — platform-specific
    │
OBJECT (disk)                     .text .data .bss + SYMTAB
    │
EXECUTABLE (disk)                 PT_LOAD segments, entry _start/main
```

### Ai báo lỗi gì?

```
#error, #warning           → preprocessor
syntax, type mismatch      → compiler
undefined reference        → linker
duplicate symbol           → linker
multiple definition        → linker (ODR violation)
```

## Syntax

### Chạy từng stage — Clang/GCC (macOS / Linux)

```bash
# 1) Preprocess only → stdout
clang++ -std=c++17 -E hello.cpp -o hello.i

# 2) Compile to assembly
clang++ -std=c++17 -S hello.cpp -o hello.s

# 3) Assemble to object
clang++ -std=c++17 -c hello.cpp -o hello.o

# 4) Link to executable
clang++ hello.o -o hello

# Hoặc một lệnh (default: cả 4 stage)
clang++ -std=c++17 -Wall -Wextra hello.cpp -o hello
```

**GCC:** thay `clang++` bằng `g++` — flags tương tự.

### MSVC (Developer PowerShell / x64 Native Tools)

```powershell
# Preprocess
cl /std:c++17 /E hello.cpp > hello.i

# Compile to object (skip assembly file by default)
cl /std:c++17 /c hello.cpp

# Link (cl tự gọi link.exe khi không /c)
cl /std:c++17 hello.obj
```

### Xem symbols trong object file

```bash
# macOS / Linux
nm hello.o
objdump -t hello.o

# Windows (llvm-nm nếu cài LLVM tools)
llvm-nm hello.obj
dumpbin /symbols hello.obj   # MSVC tool
```

## Ví dụ 1 — Beginner

`main.cpp`:

```cpp
#include <iostream>

#define GREET(name) std::cout << "Hi, " << name << '\n'

int main() {
    GREET("world");
    return 0;
}
```

**Thử preprocessor:**

```bash
clang++ -std=c++17 -E main.cpp | tail -20
# GREET đã biến thành std::cout << ...
# #include <iostream> → hàng nghìn dòng từ header
```

**Build đầy đủ (VS Code terminal):**

```bash
clang++ -std=c++17 -Wall -Wextra -o greet main.cpp && ./greet
# Windows MSVC:
# cl /std:c++17 /EHsc /W4 main.cpp && main.exe
```

## Ví dụ 2 — Real World

Hai file — minh họa compile riêng, link chung:

`math_ops.hpp`:

```cpp
#pragma once
int add(int a, int b);
```

`math_ops.cpp`:

```cpp
#include "math_ops.hpp"
int add(int a, int b) { return a + b; }
```

`main.cpp`:

```cpp
#include "math_ops.hpp"
#include <iostream>

int main() {
    std::cout << add(2, 3) << '\n';
}
```

```bash
clang++ -std=c++17 -c math_ops.cpp -o math_ops.o
clang++ -std=c++17 -c main.cpp -o main.o
clang++ math_ops.o main.o -o app
./app   # 5
```

**Engine/server pattern:** mỗi `.cpp` compile song song (build farm); linker ghép cuối — scale project lớn.

## Ví dụ 3 — Common Mistake

**Sai:** define function trong header, include từ nhiều `.cpp`.

```cpp
// bad.hpp
inline void helper() {}  // OK — inline
void helper2() {}        // BAD if included in 2+ .cpp → duplicate symbol at link
```

| Stage | Compiler thấy gì? | Linker thấy gì? |
|-------|-------------------|-----------------|
| Mỗi TU compile OK | `helper2` definition trong mỗi `.o` | **multiple definition of `helper2`** |

**Fix:** `inline` (C++17), hoặc `static` trong `.cpp`, hoặc declare header / define một `.cpp`.

**UB?** Không — **link error**, không chạy được.

## Ví dụ 4 — Professional

**Conditional compile** — preprocessor chọn code path:

```cpp
#if defined(_WIN32)
    #include <windows.h>
#elif defined(__APPLE__)
    #include <unistd.h>
#else
    #include <unistd.h>
#endif

void sleep_ms(int ms) {
#if defined(_WIN32)
    Sleep(static_cast<DWORD>(ms));
#else
    usleep(ms * 1000);
#endif
}
```

**Inspect defines:**

```bash
clang++ -std=c++17 -dM -E - < /dev/null | grep -E '__linux__|__APPLE__|_WIN32'
# Windows: cl /std:c++17 /dM /E nul | findstr WIN
```

Cross-platform game/server code dùng preprocessor **tối thiểu** — prefer `#if` feature detect + abstraction layer (Phase sau).

## Common Mistakes

1. **Nhầm `#include "x.hpp"` copy code** — nó paste vào TU; guard/`#pragma once` chống double include **trong một TU**, không phải across `.cpp`.
2. **Khai báo trong header, quên define** → `undefined reference` lúc link.
3. **Define trong header không inline** → duplicate symbol.
4. **Chạy `-E` rồi compile `.i` cũ** sau khi sửa `.cpp` — artifact stale.
5. **Tưởng linker type-check** — linker chỉ match **symbol names** (C++ mangling phức tạp hơn, nhưng không phải full type system).

## Deep Dive

### `-save-temps` (GCC/Clang)

```bash
clang++ -std=c++17 -save-temps=obj main.cpp -o main
# Tạo main.ii, main.s, main.o cùng thư mục
```

### Compiler driver

`clang++` / `g++` / `cl` là **driver** — gọi `cpp`, `cc1`, `as`, `ld` ẩn. `-v` (GCC/Clang) in command thật:

```bash
clang++ -v -std=c++17 main.cpp -o main 2>&1 | tail -30
```

### `main` vs `_start`

OS loader chạy `_start` (CRT) → init runtime → gọi `main`. Linker đặt entry point — không phải trực tiếp `main` (platform-specific).

## Practice

### Level 1 — Basic (~5)

**L1.1** Liệt kê 4 stage pipeline theo thứ tự và output file mỗi stage.

**L1.2** Lệnh nào chỉ tạo `.o` không link? (Clang và MSVC)

**L1.3** `#include <vector>` làm gì ở stage nào?

**L1.4** `undefined reference to 'foo'` — lỗi compiler hay linker?

**L1.5** Chạy `-E` trên file 10 dòng có `#include <iostream>` — ước lượng số dòng output?

### Level 2 — Understanding (~5)

**L2.1** TU là gì? Một project 5 file `.cpp` có bao nhiêu TU?

**L2.2** Vì sao header guard cần thiết trong **một** TU?

**L2.3** Khác biệt `-c` và không `-c` với Clang?

**L2.4** Object file chứa machine code đầy đủ chưa? Còn thiếu gì trước khi chạy?

**L2.5** `#define NDEBUG` ảnh hưởng stage nào trước?

### Level 3 — Application (~3)

**L3.1** Tách `utils.cpp`/`utils.hpp`/`main.cpp`; build 3 bước `-c` + link; paste lệnh.

**L3.2** Dùng `nm` liệt kê symbol `add` trong `math_ops.o` — `T` vs `U` nghĩa gì?

**L3.3** Tạo lỗi duplicate symbol cố ý; paste link error; fix bằng `inline`.

### Level 4 — Challenge (~2)

**L4.1** `-save-temps` — so sánh size `.ii` vs `.cpp`; giải thích.

**L4.2** Godbolt: paste hàm đơn giản, xem assembly Clang vs MSVC khác register calling convention thế nào (high level).

### Level 5 — Expert Challenge

**L5.1** Đọc man `ld` (Linux) hoặc `link /help` (MSVC) — ghi 3 flag hữu ích (dead strip, library path, entry).

## SPOILER — Solutions

<details>
<summary>Mở đáp án (chỉ sau khi đã tự làm)</summary>

### L1.1
Preprocessor → `.i`; Compiler → `.s` (optional); Assembler → `.o`; Linker → executable.

### L1.2
Clang: `clang++ -c file.cpp`. MSVC: `cl /c file.cpp`.

### L1.3
Preprocessor — text paste + macro expand.

### L1.4
**Linker** — compile OK vì có declaration; thiếu definition ở object nào đó.

### L1.5
Hàng nghìn đến hàng chục nghìn dòng (implementation `<iostream>` lớn).

### L2.1
Một `.cpp` sau preprocess = 1 TU. 5 `.cpp` → 5 TU (trừ header-only tricks).

### L2.2
Tránh include cùng header 2 lần trong một TU → redefinition types.

### L2.3
`-c` dừng ở object; không `-c` driver link luôn nếu có entry `main`.

### L2.4
Chưa resolve external symbols; thiếu địa chỉ final, CRT, library dependencies.

### L2.5
Preprocessor — `#ifdef NDEBUG` loại code trước parse.

### L3.1 Solution sketch

```bash
clang++ -std=c++17 -c utils.cpp -o utils.o
clang++ -std=c++17 -c main.cpp -o main.o
clang++ utils.o main.o -o app
```

### L3.2
`T` = text section defined; `U` = undefined (cần linker resolve).

### L3.3
Define non-inline function in header included by 2 `.cpp` → link error; fix `inline void f(){}` or move to `.cpp`.

### L4.1
`.ii` chứa toàn bộ expanded headers → lớn hơn nhiều lần `.cpp`.

### L4.2
Windows x64 often MSVC `rcx, rdx, r8, r9`; System V AMD64: `rdi, rsi, rdx, rcx, r8, r9` — ABI lesson tie-in.

### L5.1
Examples: `-dead_strip` (macOS), `/OPT:REF` (MSVC), `-Lpath`, `-lfoo`.

**Why:** Hiểu pipeline = debug build nhanh hơn (biết stage nào fail).

**Alternative:** `bear -- clang++ ...` for compile_commands.json (Bài 3 CMake).

**Complexity:** Preprocess O(size includes); compile dominates.

</details>

## Debugging Challenge

Buggy project:

```cpp
// api.hpp
#pragma once
int compute(int x);

// api.cpp  — FILE MISSING from build
// main.cpp
#include "api.hpp"
int main() { return compute(1); }
```

Build: `clang++ -std=c++17 main.cpp -o app`

1. **Find:** Error message exact stage?
2. **Explain:** Tại sao compile pass nếu chỉ có declaration?
3. **Fix:** Two valid approaches.
4. **Why:** Nếu thêm empty `compute(){}` trong header?
5. **Sanitizer:** ASan có giúp không?

<details>
<summary>SPOILER — Debugging</summary>

1. **Link error** `undefined reference to compute`.
2. Compiler thấy declaration trong header; không cần body để compile `main.cpp`.
3. (a) Add `api.cpp` with definition, link both; (b) define `inline int compute(int x){...}` in header.
4. Empty body link OK nhưng wrong semantics; ODR if non-inline in multiple TUs still bad.
5. ASan **no** — not memory issue.

</details>

## Quiz

1. Stage nào xử lý `#ifdef`?
2. Extension object file macOS vs Windows?
3. TU là gì?
4. `-c` flag làm gì?
5. Duplicate symbol — stage nào?

## Homework

1. Build 2-file project bằng **4 lệnh riêng**; lưu `hello.s` và mô tả 3 dòng assembly của `main`.
2. Chạy `nm` trên `.o` — chụp output, giải thích 1 symbol `U` và 1 `T`.
3. Paste 1 link error thật từ project bạn (hoặc tạo cố ý) vào notes.

## What You Should Remember

- Pipeline: **preprocess → compile → assemble → link**.
- **TU** = một `.cpp` sau preprocess; compile **per TU**.
- **Compiler** type-check; **linker** resolve symbols.
- Lỗi **undefined reference** = link; **redefinition** = ODR/link.
- Driver một lệnh ≠ một stage — biết flag tách stage để debug.

## Next Lesson

**Bài 2 — Static vs dynamic libraries, symbols**.
