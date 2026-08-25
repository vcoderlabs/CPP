# Bài 9 — AddressSanitizer & UndefinedBehaviorSanitizer hàng ngày

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Bật **ASan** (AddressSanitizer) và **UBSan** trên **macOS/Linux (Clang/GCC)** và **Windows (MSVC/Clang)**.
2. Đọc **report** sanitizer — file, dòng, loại bug (heap-buffer-overflow, UAF, leak).
3. Tích hợp flags vào **CMake** + **VS Code** tasks — workflow hàng ngày.
4. Phân biệt ASan vs Valgrind vs MSVC debug heap — khi dùng cái nào.
5. Biết **chi phí** (chậm ~2x, memory) — chỉ debug build, không ship production.

## Điều kiện tiên quyết

- Bài 6 (memory bugs).
- Phase 0: CMake/compile cơ bản.

## Khái niệm

**Sanitizer** = compiler instrumentation runtime phát hiện UB/memory bug **sớm**, crash có stack trace thay vì corruption im lặng.

| Tool | Bắt gì | Platform |
|------|--------|----------|
| **ASan** | OOB heap/stack, UAF, double-free, leak (LSan) | Clang/GCC best; MSVC `/fsanitize=address` (VS 2019 16.9+) |
| **UBSan** | Shift overflow, misaligned, signed overflow, vptr | Clang/GCC `-fsanitize=undefined`; MSVC hạn chế hơn |
| **MSVC debug** | `_CrtDumpMemoryLeaks`, heap checks | Windows native |
| **Valgrind** | ASan-like chậm hơn | Linux/macOS (mac limited) |

**Everyday rule:** Debug build + ASan/UBSan on CI/local trước khi merge memory-touching code.

## Mental Model

```
Normal run: UAF → maybe print 42
ASan run:   UAF → ERROR red report + stack + shadow memory map hint
```

## Cú pháp — CMake (cross-platform)

```cmake
# CMakeLists.txt — option
option(ENABLE_SANITIZERS "Build with ASan+UBSan" OFF)

if(ENABLE_SANITIZERS)
    if(MSVC)
        add_compile_options(/fsanitize=address /Zi)
        add_link_options(/fsanitize=address)
        # UBSan on MSVC: limited — prefer ClangCL on Windows for full set
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang|GNU")
        add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer -g)
        add_link_options(-fsanitize=address,undefined)
    endif()
endif()
```

**Configure:**

```bash
# macOS / Linux
cmake -B build-asan -DENABLE_SANITIZERS=ON
cmake --build build-asan
./build-asan/my_app

# Windows MSVC (Developer Command Prompt / VS Code terminal)
cmake -B build-asan -DENABLE_SANITIZERS=ON
cmake --build build-asan --config Debug
build-asan\Debug\my_app.exe
```

**Clang on Windows:** install LLVM, `-T ClangCL` hoặc set `CC=clang++` — ASan+UBSan đầy đủ hơn MSVC.

## VS Code

`.vscode/tasks.json` — build task trỏ `build-asan`. **Run and Debug** dùng `preLaunchTask` build asan. Terminal integrated hiện report màu (Clang).

**Không cần** probe machine — copy flags vào project; bật khi cần debug memory.

## Ví dụ 1 — Beginner

Bug cố ý — ASan bắt:

```cpp
#include <iostream>

int main() {
    int* p = new int{1};
    delete p;
    std::cout << *p << '\n';  // heap-use-after-free
    return 0;
}
```

Build ASan → report: `ERROR: AddressSanitizer: heap-use-after-free` + `main` line.

## Ví dụ 2 — Real World

Vector OOB — hay gặp game logic:

```cpp
#include <vector>

int sumBad(const std::vector<int>& v) {
    int s = 0;
    for (std::size_t i = 0; i <= v.size(); ++i)  // off-by-one
        s += v[i];
    return s;
}
```

ASan: `heap-buffer-overflow` hoặc container check (libstdc++ `_GLIBCXX_DEBUG` bổ sung).

## Ví dụ 3 — Common Mistake

Chạy **Release** `-O3` không sanitizer → bug “biến mất”:

```cpp
// UBSan catches signed overflow — Release may assume UB never happens
int f(int a, int b) { return a + b; }  // UB if signed overflow
```

**Workflow:** Debug + sanitizers first; Release để perf sau khi clean.

Quên **link** sanitizer flags — compile OK, link fail hoặc no instrumentation:

```cmake
# WRONG: only add_compile_options without add_link_options
```

## Ví dụ 4 — Professional

CMake preset team (Phase 11 preview):

```json
{
    "name": "asan",
    "inherits": "default",
    "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "ENABLE_SANITIZERS": "ON"
    }
}
```

CI matrix: `ubuntu-clang-asan`, `macos-asan` — Windows job MSVC asan hoặc clang-cl.

**LeakSanitizer** (gộp ASan): `export ASAN_OPTIONS=detect_leaks=1` (Linux/macOS default often on).

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| ASan + old MSVC | Không support — dùng VS mới hoặc Clang |
| Mix ASan lib prebuilt không instrument | False or miss — build all deps with sanitizer |
| Ship ASan build to player | Chậm, fat binary |
| Ignore UBSan “continuation” | UB đã xảy ra — fix, đừng suppress sớm |

## Deep Dive

- **Shadow memory** ASan — 1 bit poison mapping (concept).
- **UBSan `trap` vs `recover`** — `-fsanitize-undefined-trap-on-error`.
- **ThreadSanitizer (TSan)** — Phase 9 concurrency.

## Practice

### Level 1 — Basic (~5)

1. ASan viết tắt gì? Bắt UAF không?
2. Flag GCC/Clang bật ASan+UBSan?
3. MSVC tương đương ASan?
4. Sanitizer build dùng `-O0`/`-O2`?
5. Valgrind vs ASan — ai nhanh hơn?

### Level 2 — Understanding (~5)

6. Đọc report: `READ of size 4` nghĩa gì?
7. Vì sao cần `-fno-omit-frame-pointer`?
8. LSan phát hiện leak khi nào? (process exit)
9. UBSan signed overflow — fix kiểu gì?
10. Windows full UBSan — compiler khuyên?

### Level 3 — Application (~3)

11. Thêm `ENABLE_SANITIZERS` vào CMake project nhỏ.
12. Chạy Bài 6 debugging challenge dưới ASan — paste report structure (không cần máy thật: mô tả expected).
13. VS Code task `build-asan` sketch JSON.

### Level 4 — Challenge (~2)

14. Thiết kế CI step 5 dòng: configure, build, run tests, fail on sanitizer error.
15. Bảng quyết định: bug symptom → tool (ASan/UBSan/TSan/Valgrind).

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- `-fsanitize=address,undefined` compile **and** link.
- MSVC `/fsanitize=address`; UBSan partial — ClangCL on Windows for parity.
- Debug `-O0` or `-Og` typical; ASan works with `-O1`.
- LSan at exit reports still reachable allocations.

### Level 3–4
- Expected ASan: heap-use-after-free at line `*p`.
- CI: `ctest` after build; sanitizer exits non-zero on error.

</details>

## Debugging Challenge

```cpp
#include <cstdlib>

int main() {
    int* a = static_cast<int*>(std::malloc(sizeof(int)));
    *a = 1;
    free(a);
    free(a);
    return 0;
}
```

ASan/UBSan report gì? So với không sanitizer.

<details>
<summary>SPOILER — Debugging</summary>

**ASan:** `attempting double-free` at second `free`. Without sanitizer: crash unpredictable or silent heap corruption.

</details>

## Quiz

1. ASan primary use?
2. Link flag quan trọng vì sao?
3. MSVC vs Clang sanitizer coverage?
4. Chạy sanitizer trên Release có nên không?
5. TSan dùng khi nào (preview)?

## Homework

1. Thêm sanitizer option vào project CMake curriculum.
2. Gây 3 bug (UAF, leak, OOB) — dự đoán report trước khi chạy.
3. Đọc LLVM AddressSanitizer doc — mục “Usage” một trang.

## Điều cần nhớ

- **Sanitizer = safety net hàng ngày** — không thay thinking ownership.
- **Clang/GCC:** `-fsanitize=address,undefined` compile **+** link.
- **Windows:** MSVC ASan OK; UBSan đầy đủ → cân nhắc **Clang**.
- **Debug build trước Release** khi code đụng memory/concurrency.

## Bài tiếp theo

**Phase 3 Review + Checkpoint** — `review.md`
