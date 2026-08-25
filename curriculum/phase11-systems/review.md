# Phase 11 Review — Systems Programming

> Checkpoint · **Không có đáp án** — tự làm trước khi hỏi hoặc mở SPOILER trong bài học.

## Tóm tắt phase

Phase 11 dạy **toolchain thật** giữa source và running process: compilation pipeline, linking/libraries,
CMake project structure, LLDB/GDB debugging, sanitizers, clang-tidy/format, và unit tests/benchmarks.
Mục tiêu: bạn tự scaffold multi-file project, debug crash, và chạy ASan/ctest trước khi merge.

**Mental models cần giữ:**

```
Source → [cpp] → [compile] → [assemble] → [link] → executable
              TU per .cpp          .o + symbols (T/U)

Static lib  = archive .o pulled at link → code in exe
Dynamic lib = load at runtime → PLT/GOT / DLL + import lib

CMake target graph:
  add_library / add_executable
  target_* (PUBLIC/PRIVATE/INTERFACE)

Debug:  -g -O0 (or MSVC /Zi /Od)
ASan:   -fsanitize=address  (separate from TSan)
TSan:   -fsanitize=thread
UBSan:  -fsanitize=undefined
Valgrind (Linux): runtime Memcheck, no recompile

clang-tidy ← compile_commands.json
clang-format ← .clang-format team contract

Tests: Catch2/GTest → CTest → CI
Benchmark ≠ test (RelWithDebInfo, statistics)
```

**Syntax recap ngắn:**

| Chủ đề | Commands / artifacts |
|--------|----------------------|
| Preprocess | `clang++ -E`, `.i` |
| Object | `clang++ -c`, `.o` / `.obj` |
| Static lib | `ar rcs libfoo.a`, `-lfoo`, `-L` |
| Shared lib | `-fPIC -shared`, `ldd`, `otool -L` |
| Symbols | `nm`, `c++filt`, `U` vs `T` |
| CMake | `cmake -S -B`, `--build`, `target_link_libraries` |
| Debug LLDB | `break`, `run`, `next`, `bt`, `frame variable` |
| Debug GDB | `break`, `run`, `next`, `backtrace`, `info locals` |
| ASan/UB/TSan | `-fsanitize=*`, CMake `ENABLE_ASAN` |
| Valgrind | `valgrind --leak-check=full ./app` |
| Format/tidy | `clang-format -i`, `clang-tidy -p build` |
| Tests | `catch_discover_tests`, `ctest --output-on-failure` |

**Common mistakes recap:**

- Nhầm **compiler error** vs **linker error** (`undefined reference`).
- **Define non-inline** function in header → duplicate symbol.
- **Link order** static archives wrong → false undefined refs.
- Debug **Release optimized** code → variables optimized out.
- **ASan + TSan** same binary.
- **Valgrind on ASan** binary.
- **clang-tidy without** `compile_commands.json`.
- **Benchmark Debug `-O0`** rồi kết luận sai.
- **Flaky tests** (time, network, global state).
- Quên **`--config Debug`** MSVC multi-config.

---

## 20 câu hỏi lý thuyết

1. Liệt kê **4 stage** compilation pipeline và output mỗi stage.
2. **Translation unit** là gì? Project 8 `.cpp` → bao nhiêu TU?
3. `undefined reference to 'foo'` — stage nào báo? Nguyên nhân phổ biến?
4. **ODR** liên quan duplicate symbol thế nào?
5. Khác **static library** vs **shared library** về thời điểm copy code và deploy?
6. `nm` ký hiệu **`U`** vs **`T`**?
7. Vì sao **`-lfoo`** đôi khi phải lặp lại hoặc đặt sau object?
8. **`extern "C"`** dùng khi nào với DLL?
9. CMake **PUBLIC** vs **PRIVATE** `target_include_directories`?
10. **`compile_commands.json`** phục vụ tool nào?
11. Flag debug symbols **Clang** vs **MSVC**?
12. LLDB **`next`** vs **`step`**?
13. Vì sao debug **`-O2`** khó inspect biến local?
14. **ASan** bắt loại bug nào? Overhead rough?
15. **TSan** vs **ASan** — có combine không?
16. **Valgrind Memcheck** khác ASan (recompile, platform)?
17. **UBSan** ví dụ một UB nó bắt?
18. **clang-format** vs **clang-tidy** vai trò?
19. Catch2 **`REQUIRE`** vs **`CHECK`**?
20. **Unit test** vs **benchmark** — mục đích và build type gợi ý?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Tách `add.hpp`/`add.cpp`/`main.cpp`; build bằng **3 lệnh** `-c` + link (Clang/GCC). Paste commands.

**C2.** Tạo `libgreet.a` từ 2 `.o`; link exe; `nm` exe tìm symbol greet.

**C3.** `CMakeLists.txt` minimal: 1 executable C++17, warnings `-Wall -Wextra` (genex MSVC/clang).

**C4.** LLDB hoặc GDB: break trong loop, in biến, paste `bt` 3 frames.

### Cấp độ trung bình (5–7)

**C5.** CMake: `STATIC` lib + exe + `enable_testing` + 1 Catch2 test pass.

**C6.** Build ASan; inject heap buffer overflow; paste 5 dòng report; fix.

**C7.** `.clang-format` + format file; `clang-tidy -p build` fix 2 `modernize-*` warnings.

### Cấp độ nâng cao (8–10)

**C8.** Shared lib `libcalc.so`/`.dylib` + rpath `$ORIGIN`; verify `ldd`/`otool -L`.

**C9.** TSan: 2 threads increment shared `int` — report race; fix mutex.

**C10.** Table-driven tests (≥6 cases) cho parser hex; tag `[parser]`; `ctest -R parser`.

---

## 5 bài debugging

**D1.** Link error `undefined reference to Database::open` — lib có header, thiếu object trong archive. Find/fix.

**D2.** Duplicate symbol non-inline function in header included by 2 `.cpp`. Find/fix (inline or .cpp).

**D3.** Debug Release: variable `<optimized out>` at breakpoint. Explain; rebuild Debug.

**D4.** ASan heap-use-after-free — đọc stack, identify free vs use site; fix ownership.

**D5.** Test pass local fail CI — `getTimestamp()` length. Explain flaky; fix design.

---

## 3 bài challenge

**CH1.** Scaffold full repo layout:

```
project/
  CMakeLists.txt
  cmake/ (optional sanitizer module)
  src/ lib/ include/ tests/
  .clang-format .clang-tidy
```

Document configure/build/test/debug/asan commands **3 OS** (note paths for each).

**CH2.** Circular static libs A↔B — minimal repro; fix link line or restructure.

**CH3.** CI script pseudocode: format check, tidy, build Debug, ctest, ASan job, TSan job (concurrency tests only). Explain why separate jobs.

---

## Bài test cuối phase (120 phút gợi ý)

### Phần A — Lý thuyết (30 điểm)

Trả lời ngắn **10/20** câu lý thuyết phía trên (tự chọn hoặc random).

### Phần B — Thực hành (50 điểm)

1. (15đ) CMake project 2 lib + 1 exe + 3 tests — all green `ctest`.
2. (15đ) Demonstrate one bug caught by ASan + one by UBSan (screenshot/log excerpt).
3. (20đ) Debug session: intentional logic bug, fix after `bt` + inspect locals.

### Phần C — Tooling (20 điểm)

1. (10đ) `clang-format --dry-run --Werror` clean; paste `.clang-format` 5 keys bạn chọn và why.
2. (10đ) `clang-tidy` on full project — zero warnings-as-errors on `src/` (HeaderFilter).

---

## Checkpoint rubric (tự đánh giá)

| Tiêu chí | Ngưỡng pass |
|----------|-------------|
| Pipeline & linking | Giải thích được TU, symbol, static/dynamic; fix link error độc lập |
| CMake | Tạo lib+exe+tests; hiểu PUBLIC/PRIVATE |
| Debugger | Break/step/backtrace trên OS của bạn |
| Sanitizers | Bật ASan, đọc report, fix memory bug |
| Static analysis | Format + tidy với compile_commands |
| Testing | ≥5 tests meaningful; hiểu flaky vs deterministic |

**Pass phase:** ≥ **70%** rubric + hoàn thành **Phần B** thực hành không xem SPOILER.

---

## Tài liệu ôn

- Bài 1–7 trong `curriculum/phase11-systems/`
- [CMake docs](https://cmake.org/cmake/help/latest/)
- [Clang Sanitizer docs](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Catch2 docs](https://github.com/catchorg/Catch2/blob/devel/docs/Readme.md)
- ROADMAP.md § Phase 11

## Bài tiếp theo

**Phase 12 — Software Architecture & Design Patterns** (sau khi hoàn thành review này → Phase 12 Lesson 1).
