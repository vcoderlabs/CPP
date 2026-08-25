# Bài 5 — Sanitizers: ASan, UBSan, TSan và Valgrind

> Phase 11 · Systems Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Bật **AddressSanitizer (ASan)**, **UndefinedBehaviorSanitizer (UBSan)**, **ThreadSanitizer (TSan)** với Clang/GCC.
2. Đọc báo cáo sanitizer — file:line, stack, shadow memory (ASan).
3. Tích hợp sanitizers vào **CMake** Debug builds.
4. Biết **MSVC** hỗ trợ AddressSanitizer (Windows 11 / recent VS).
5. Ghi chú **Valgrind** (Linux) khi không có sanitizer compiler.

## Điều kiện tiên quyết

- Bài 1–4: build Debug, debugger basics.
- Phase 3: memory, pointers, UB concepts.

## Khái niệm

**Sanitizer** = compiler instrumentation + runtime library phát hiện bug **at runtime** với overhead (ASan ~2× memory, TSan ~5–15× CPU).

```
Normal build:     bug → maybe crash later / silent corruption
Sanitizer build:  bug → immediate report + stack trace + often abort
```

| Sanitizer | Flag (Clang/GCC) | Catches |
|-----------|------------------|---------|
| **ASan** | `-fsanitize=address` | Heap/stack buffer overflow, use-after-free, double-free, leaks (with LSan) |
| **UBSan** | `-fsanitize=undefined` | Signed overflow, misaligned, null deref UB, shift UB, etc. |
| **TSan** | `-fsanitize=thread` | Data races |

**Không combine ASan + TSan** cùng lúc — build riêng.

## Mental Model

### ASan shadow memory (simplified)

```
Application bytes:  [ valid heap chunk | redzone | freed poison ]
Shadow map:         1 byte shadow ↔ 8 bytes app — "addressable?"
Access redzone → ASan report with allocation stack
```

### UBSan — trap on UB event

```cpp
int x = INT_MAX;
x + 1;  // signed overflow UB — UBSan abort with -fsanitize=undefined
```

Some UBSan checks need `-fsanitize-recover=undefined` for continue (not for prod).

## Syntax

### Clang/GCC — command line

```bash
clang++ -std=c++17 -g -O1 -fsanitize=address -fno-omit-frame-pointer \
    main.cpp -o app_asan
./app_asan
```

**UBSan:**

```bash
clang++ -std=c++17 -g -O1 -fsanitize=undefined main.cpp -o app_ubsan
```

**TSan:**

```bash
clang++ -std=c++17 -g -O1 -fsanitize=thread main.cpp -o app_tsan
```

Link flags: thường compiler driver tự thêm `-fsanitize=*` at link.

### CMake option

```cmake
option(ENABLE_ASAN "AddressSanitizer" OFF)
if(ENABLE_ASAN)
  add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address)
  if(MSVC)
    # VS 2019 16.9+ /fsanitize=address
    add_compile_options(/fsanitize=address)
  endif()
endif()
```

```bash
cmake -B build -DENABLE_ASAN=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

### MSVC AddressSanitizer

```powershell
cl /std:c++17 /Zi /Od /fsanitize=address main.cpp
```

Requires supported Windows + debug runtime pairing — check [MSVC ASan docs](https://learn.microsoft.com/en-us/cpp/sanitizers/asan).

### Valgrind (Linux note — no Clang required)

```bash
# Build plain -g -O0 (no ASan)
g++ -std=c++17 -g -O0 -o app main.cpp
valgrind --leak-check=full --track-origins=yes ./app
```

**Memcheck** = heap leaks, many invalid reads (slower than ASan, no recompile).

**Helgrind/DRD** = race detection alternative to TSan (older, different false positives).

| | ASan (Clang/GCC) | Valgrind Memcheck |
|---|------------------|-------------------|
| Recompile | Yes | No |
| Speed | Faster | Very slow |
| macOS | ASan native | Limited (use ASan) |
| Windows | MSVC/Clang ASan | Not typical |

## Ví dụ 1 — Beginner

Use-after-free:

```cpp
#include <iostream>

int main() {
    int* p = new int{42};
    delete p;
    std::cout << *p << '\n';  // UAF
    return 0;
}
```

ASan output (rút gọn):

```
ERROR: AddressSanitizer: heap-use-after-free
READ of size 4 at 0x...
freed by thread T0 here:
    main.cpp:6:5
previously allocated by thread T0 here:
    main.cpp:5:14
```

## Ví dụ 2 — Real World

Server buffer — off-by-one:

```cpp
void encode(char* dst, std::size_t cap, std::string_view src) {
    for (std::size_t i = 0; i <= src.size(); ++i)  // bug: <=
        dst[i] = src[i];
}
```

ASan: **stack-buffer-overflow** on small stack array in test harness.

Fix: `i < src.size()` + null terminator policy explicit.

## Ví dụ 3 — Common Mistake

**Chạy ASan build với LD_PRELOAD khác** hoặc mix libraries không build ASan → false weirdness.

**Rule:** toàn bộ executable + linked DSOs nên cùng sanitizer flags (or static link test harness).

**TSan + pthread:** link `-pthread`; TSan replaces lock tracking.

**UBSan trong Release `-O2`:** vẫn hữu ích CI; ASan thường `-O1` not `-O0` (performance).

## Ví dụ 4 — Professional

CI matrix (concept):

```yaml
jobs:
  asan:
    run: cmake -DENABLE_ASAN=ON .. && cmake --build . && ctest
  ubsan:
    run: cmake -DENABLE_UBSAN=ON .. && ...
  tsan:
    run: cmake -DENABLE_TSAN=ON .. && ctest -R concurrency
```

**Suppressions** file cho third-party noise — `ASAN_OPTIONS=suppressions=asan.supp`.

## Common Mistakes

1. **Debug `-O0` only** — ASan khuyến nghị `-O1` for better traces.
2. **Quên `-g`** — report thiếu line numbers.
3. **ASan + TSan together** — unsupported.
4. **Ignore leak report** — LSan part of ASan on Linux/macOS (`detect_leaks=1` default).
5. **Valgrind on ASan binary** — double instrumentation — don't.

## Deep Dive

### LeakSanitizer (LSan)

Standalone `-fsanitize=leak` or bundled with ASan — `__lsan_do_leak_check()` at exit.

### MSan (MemorySanitizer)

Uninitialized memory reads — `-fsanitize=memory` — whole program must instrument; advanced.

### False positives TSan

Lock-free code without annotations — `ANNOTATE_HAPPENS_BEFORE` / use `std::mutex` correctly.

## Practice

### Level 1 — Basic (~5)

**L1.1** Flag ASan Clang?

**L1.2** ASan catches double-free?

**L1.3** Combine ASan + TSan?

**L1.4** Valgrind cần recompile?

**L1.5** UBSan catches signed overflow?

### Level 2 — Understanding (~5)

**L2.1** ASan overhead rough?

**L2.2** `-fno-omit-frame-pointer` why with sanitizer?

**L2.3** macOS Valgrind vs ASan?

**L2.4** MSan vs ASan?

**L2.5** `ASAN_OPTIONS=halt_on_error=0`?

### Level 3 — Application (~3)

**L3.1** Inject heap buffer overflow — fix with ASan report.

**L3.2** CMake `ENABLE_ASAN` toggle — verify one test fails then passes.

**L3.3** Data race 2 threads ++counter — TSan report.

### Level 4 — Challenge (~2)

**L4.1** Valgrind memcheck same UAF as L3.1 on Linux — compare output.

**L4.2** UBSan on shift `-1 >> 32` class of bug.

### Level 5 — Expert Challenge

**L5.1** Design CI: when ASan vs TSan job; nightly Valgrind on Linux legacy.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`-fsanitize=address` compile + link.

### L1.2
Yes — double-free / invalid free.

### L1.3
No — separate builds.

### L1.4
No — instruments at runtime (Memcheck).

### L1.5
Yes (signed integer overflow).

### L2.1
~2× memory, ~1.5–2× slowdown typical.

### L2.2
Better stack unwinding in reports.

### L2.3
Use ASan — Valgrind support macOS weak/discontinued for modern OS.

### L2.4
MSan = uninitialized read; needs all-instrumented binary.

### L2.5
Continue after first error (batch finding) — dev only.

### L3.1 Fix
Correct bounds; use `std::vector` or `std::span`.

### L3.3 Fix
`std::mutex` or `std::atomic` with correct memory order.

</details>

## Debugging Challenge

```cpp
std::string_view pick(std::string& s) {
    return s;  // bug pattern
}
int main() {
    auto v = pick(std::string{"temp"});
    std::cout << v << '\n';
}
```

1. UB kind?
2. UBSan/ASan catch?
3. Fix?
4. Valgrind?
5. Compiler warning `-Wall`?

<details>
<summary>SPOILER — Debugging</summary>

1. Dangling `string_view` — UAF on stack buffer of temporary.
2. ASan may catch stack UAF on use; UBSan may not specialize this.
3. Return `std::string` or pass `string_view` from caller-owned storage.
4. May report invalid read on Linux Memcheck.
5. Sometimes lifetime warnings (Clang `-Wdangling`).

</details>

## Quiz

1. ASan primary use?
2. TSan primary use?
3. Valgrind platform note?
4. Why not ASan+TSan?
5. Recommended opt level ASan?

## Homework

1. Build 3 binaries: plain, ASan, UBSan — same bug, paste 3 outcomes.
2. Add CMake sanitizer option — document `cmake -D` line.
3. Linux: run Valgrind `--leak-check=full` on leak sample; paste 10 lines.

## What You Should Remember

- **ASan** = memory errors; **UBSan** = standard UB; **TSan** = races.
- Separate builds; **`-g -O1 -fno-omit-frame-pointer`**.
- **Valgrind** = Linux fallback / no recompile; slow but broad.
- **MSVC** has ASan path — check version docs.
- Run sanitizers in **CI** before merge.

## Next Lesson

**Bài 6 — clang-tidy & clang-format**.
