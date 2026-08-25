# Bài 2 — Linking & Libraries: static, dynamic, symbols

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **static library** (`.a`/`.lib`) và **shared/dynamic library** (`.so`/`.dylib`/`.dll`).
2. Đọc **symbol table**: defined (`T`/`D`), undefined (`U`), weak, mangled names.
3. Giải thích **link-time** vs **load-time** vs **run-time** linking.
4. Build và link thủ công với Clang/GCC và MSVC.
5. Tránh lỗi phổ biến: duplicate symbol, wrong order, missing `-l`, ABI mismatch.

## Điều kiện tiên quyết

- Bài 1: compilation pipeline, object files, TU, declaration vs definition.
- Phase 1: namespaces, `extern`, basic headers.

## Khái niệm

**Linking** ghép object files và libraries thành executable hoặc shared library, **resolve** mọi reference symbol → địa chỉ thật.

```
  main.o  ──U──► foo()     math.o ──T──► foo()
         \                    /
          ╲                  ╱
           ▼                ▼
         LINKER ──► app (foo's address patched into main.o call sites)
```

### Static vs Dynamic

| | **Static** | **Dynamic (shared)** |
|---|------------|----------------------|
| **File** | `.a` (Unix), `.lib` (MSVC static) | `.so`, `.dylib`, `.dll` |
| **Khi nào copy code** | Link time — code embed vào exe | Load time — OS loader map DLL |
| **Exe size** | Lớn hơn | Nhỏ hơn (share DLL) |
| **Update lib** | Re-link exe | Thay `.so`/`.dll` (cẩn thận ABI) |
| **Deploy** | Ít file | Cần DLL trên PATH/RPATH |

### Symbol visibility

| `nm` | Ý nghĩa |
|------|---------|
| `T` / `t` | Defined in **T**ext (code), global / local |
| `D` / `d` | **D**ata — initialized global |
| `B` / `b` | **B**SS — uninitialized |
| `U` | **U**ndefined — cần linker |

C++ **name mangling**: `foo(int)` → `_Z3fooi` (Itanium ABI) — `c++filt` demangle.

## Mental Model

### Static link — “photocopy vào sách”

```
libmath.a = [add.o][mul.o]  ──archive──► linker lấy add.o khi cần symbol add
                                           unused .o có thể bỏ (–gc-sections)
app = main.o + add.o (from archive) + CRT
```

### Dynamic link — “mượn sách thư viện lúc chạy”

```
app (main.o) ──needs──► libmath.so @ runtime
         PLT/GOT stub ──► loader resolves address first call (lazy bind)
```

**Windows:** `math.dll` + import lib `math.lib` (stub) — link với import lib, chạy cần DLL.

## Syntax

### Tạo static library

```bash
# Clang/GCC
clang++ -std=c++17 -c math_ops.cpp -o math_ops.o
ar rcs libmath.a math_ops.o          # Linux/macOS
# hoặc
llvm-ar rcs libmath.a math_ops.o

# Link
clang++ main.cpp -L. -lmath -o app   # -L search path, -lmath → libmath.a
```

**MSVC:**

```powershell
cl /std:c++17 /c math_ops.cpp
lib math_ops.obj /OUT:math.lib
cl /std:c++17 main.cpp math.lib
```

### Tạo shared library

```bash
# Linux
clang++ -std=c++17 -fPIC -shared math_ops.cpp -o libmath.so

# macOS
clang++ -std=c++17 -dynamiclib math_ops.cpp -o libmath.dylib

# Link app against shared
clang++ main.cpp -L. -lmath -Wl,-rpath,'$ORIGIN' -o app

# Windows DLL — export __declspec(dllexport) / .def file
```

### Visibility (best practice)

```cpp
// api.hpp
#pragma once
#ifdef BUILDING_MATH
  #define MATH_API __attribute__((visibility("default")))  // GCC/Clang
#else
  #define MATH_API
#endif
MATH_API int add(int a, int b);
```

MSVC: `__declspec(dllexport)` / `dllimport`.

## Ví dụ 1 — Beginner

`lib` static:

```cpp
// greet.hpp
#pragma once
const char* greet_name();
```

```cpp
// greet.cpp
#include "greet.hpp"
const char* greet_name() { return "Engine"; }
```

```cpp
// main.cpp
#include "greet.hpp"
#include <iostream>
int main() { std::cout << greet_name() << '\n'; }
```

```bash
clang++ -std=c++17 -c greet.cpp -o greet.o
ar rcs libgreet.a greet.o
clang++ -std=c++17 main.cpp -L. -lgreet -o hello
./hello
```

## Ví dụ 2 — Real World

Game **physics** module — static link vào dedicated server (single deployable):

```
server/
  CMakeLists.txt
  src/main.cpp
  physics/
    collision.cpp  → libphysics.a (static)
    broadphase.cpp
```

**Lý do static:** server binary độc lập, không lo thiếu `.so` trên production VM.

**Client mod SDK:** shared `.dll` — plugins load runtime.

## Ví dụ 3 — Common Mistake

**Circular dependency** static libs:

```
libA.a needs symbol from libB.a
libB.a needs symbol from libA.a
```

Link order: `clang++ main.o -lA -lB` có thể fail; thử `-lA -lB -lA` (linker scan lại).

**MSVC:** `/WHOLEARCHIVE:libA.lib` force include all objects.

**Wrong:** duplicate `int add` in two `.cpp` → **multiple definition** at link.

## Ví dụ 4 — Professional

**Inspect dependencies (cross-platform):**

```bash
# macOS
otool -L ./app

# Linux
ldd ./app

# Windows
dumpbin /dependents app.exe
```

**Demangle:**

```bash
nm app | c++filt
```

**Debug undefined reference:**

```
main.o: U _ZN3net7connectERKNSt7stringE
# → net::connect(std::string const&) missing — add net.cpp to link or -lnet
```

## Common Mistakes

1. **`-lfoo` trước object cần nó** — một số linker cần `main.o -lfoo` không phải `-lfoo main.o`.
2. **Quên `-L`** — tìm lib ở cwd nhưng linker search default paths only.
3. **Link static lib nhưng header declare `dllimport`** (Windows).
4. **Mix CRT** — MSVC `/MD` vs `/MT` mismatch → subtle crashes.
5. **Expose C++ class qua DLL** without stable ABI — dùng C API `extern "C"`.

## Deep Dive

### Linker scripts (Linux embedded)

`ld` script đặt section layout — ngoài scope daily C++, biết tồn tại.

### `-Wl,--as-needed`

Linux: chỉ link `.so` thực sự cần — giảm dependency chain.

### `LD_LIBRARY_PATH` vs `RPATH`

Prefer **RPATH/RUNPATH** baked at link (`-Wl,-rpath,$ORIGIN`) hơn env var production.

## Practice

### Level 1 — Basic (~5)

**L1.1** Extension static lib trên Linux vs Windows?

**L1.2** `U` trong `nm` nghĩa gì?

**L1.3** Static vs dynamic — file deploy nào nhiều hơn?

**L1.4** `-lmath` tìm file tên gì trên Linux?

**L1.5** `c++filt` dùng để làm gì?

### Level 2 — Understanding (~5)

**L2.1** Vì sao archive `.a` có thể chứa nhiều `.o` nhưng linker không lấy hết?

**L2.2** Import library Windows vs static `.lib` — cùng extension, khác gì?

**L2.3** `-fPIC` cần khi nào?

**L2.4** ODR violation vs duplicate symbol at link — liên quan?

**L2.5** Lazy binding dynamic linker — hệ quả debug?

### Level 3 — Application (~3)

**L3.1** Build `libcalc.a`, link vào 2 exe khác nhau — verify symbol không duplicate.

**L3.2** Build `libcalc.so` + app; `ldd`/`otool -L` paste output.

**L3.3** Tạo undefined reference cố ý; fix bằng thêm object vào link line.

### Level 4 — Challenge (~2)

**L4.1** Circular static libs — reproduce minimal, fix order.

**L4.2** Export C API `extern "C" MATH_API int add(int,int);` — explain mangling off.

### Level 5 — Expert Challenge

**L5.1** Đọc về **ABI** — list 3 rules khi update shared library (vtable, std::string layout, compiler version).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`.a` / `.lib` (static archive).

### L1.2
Undefined — symbol referenced but not defined in this object.

### L1.3
Dynamic — exe + `.so`/`.dll` (và có thể nhiều version deps).

### L1.4
`libmath.a` or `libmath.so` — `-l` strips `lib` prefix and adds `.a`/`.so`.

### L1.5
Demangle C++ symbol names for human reading.

### L2.1
Linker chỉ pull `.o` members from archive that satisfy **currently** unresolved symbols.

### L2.2
Import lib = stub for DLL link; static lib = full object code embedded.

### L2.3
Shared library on Linux/macOS — position independent code.

### L2.4
ODR = one def per program; duplicate = two strong defs same symbol at link.

### L2.5
First call resolves; breakpoints on PLT need `-fno-plt` / know GOT (advanced).

### L3.1–L3.3
Standard ar + link commands; `ldd` shows libcalc.so path.

### L4.1
`clang++ main.o -lA -lB -lA` or merge libs.

### L4.2
`extern "C"` prevents name mangling — stable C linkage for DLL exports.

### L5.1
Same compiler/CRT; don't change class layout; version `.so` (`libfoo.so.1`).

</details>

## Debugging Challenge

```bash
clang++ main.o -lmylib -o app
# undefined reference to `Database::open()'
```

Library built; header included; `Database::open()` defined in `db.cpp`.

1. Find root cause (3 possibilities).
2. `nm libmylib.a | grep open` — what if empty?
3. Fix.
4. Windows equivalent symptom?
5. Would `-Wl,--whole-archive` help when?

<details>
<summary>SPOILER — Debugging</summary>

1. (a) `db.o` not in archive; (b) wrong mangling/signature; (c) link order / wrong lib.
2. Empty → `db.cpp` never archived — rebuild lib.
3. `ar rcs libmylib.a db.o ...` and link after main.o.
4. LNK2019 unresolved external symbol.
5. If symbol in archive member never pulled — whole-archive forces all objects.

</details>

## Quiz

1. Static lib merge code lúc nào?
2. `.dll` cần gì thêm khi link MSVC?
3. `T` vs `U` in nm?
4. `-fPIC` purpose?
5. `extern "C"` why for DLL?

## Homework

1. Build static lib 2 files + consumer exe — document exact commands 3 OS (pick what you have + note others).
2. Run `nm -C` on your exe — find 5 mangled→demangled symbols.
3. Read one `ldd`/`otool -L` output — list all non-system libs.

## What You Should Remember

- **Static** = code in exe; **dynamic** = load at runtime.
- **Symbols** bridge TUs — linker resolves `U` → `T`.
- **Link order** matters for static archives.
- **C API** + visibility for stable DLL boundaries.
- Inspect with **nm**, **ldd**, **otool**, **dumpbin**.

## Next Lesson

**Bài 3 — CMake: single file → multi-file → lib → exe → tests**.
