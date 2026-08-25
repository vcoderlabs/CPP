# Bài 7 — Unit Testing & Benchmarking: Catch2 / GoogleTest

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Viết **unit tests** với **Catch2 v3** (primary) hoặc **GoogleTest**.
2. Tích hợp tests vào **CMake + CTest** (`ctest`, VS Code test UI).
3. Dùng sections, tags, `REQUIRE` vs `CHECK`, fixtures cơ bản.
4. Viết **micro-benchmark** đơn giản (Catch2 benchmark hoặc manual timer + discipline).
5. Biết **khi nào test**, **khi nào benchmark** — không nhầm correctness vs performance.

## Điều kiện tiên quyết

- Bài 3: CMake, `enable_testing`, FetchContent.
- Phase 1–6: functions, classes, STL, exceptions.

## Khái niệm

```
        Unit test                    Benchmark
   "Đúng không?"                  "Nhanh thế nào?"
   deterministic                  noisy — statistics
   CI gate                        local / nightly
   Catch2 REQUIRE                 repeated loops, warm cache
```

### Catch2 vs GoogleTest (chọn một cho project)

| | **Catch2 v3** | **GoogleTest** |
|---|---------------|----------------|
| Header | `catch2/catch_test_macros.hpp` | `gtest/gtest.h` |
| Main | `Catch2::Catch2WithMain` | `gtest_main` |
| CMake | `Catch2::Catch2WithMain` | `GTest::gtest_main` |
| Style | BDD `TEST_CASE` | `TEST(Fixture, Name)` |

Bài dùng **Catch2** làm default; GTest notes song song.

## Mental Model

### Test pyramid (engine/server)

```
        /\
       /E2E\        few — full client/server
      /------\
     / Integr \     some — module + I/O fake
    /----------\
   / Unit tests \   many — pure functions, classes
  /--------------\
```

Unit test **nhanh, isolated, no network** — chạy mỗi commit.

### Arrange – Act – Assert

```cpp
// Arrange
std::vector<int> v{1, 2, 3};
// Act
int s = sum(v);
// Assert
REQUIRE(s == 6);
```

## Syntax

### Catch2 + CMake (FetchContent)

Root đã có `add_subdirectory(tests)` — `tests/CMakeLists.txt`:

```cmake
include(FetchContent)
FetchContent_Declare(
  Catch2
  GIT_REPOSITORY https://github.com/catchorg/Catch2.git
  GIT_TAG        v3.5.4
)
FetchContent_MakeAvailable(Catch2)

add_executable(calc_tests
    test_add.cpp
    test_parse.cpp
)
target_link_libraries(calc_tests PRIVATE calc Catch2::Catch2WithMain)
target_compile_features(calc_tests PRIVATE cxx_std_17)

include(CTest)
include(Catch)
catch_discover_tests(calc_tests)
```

### Test file (Catch2)

```cpp
#include <catch2/catch_test_macros.hpp>
#include "calc.hpp"

TEST_CASE("add positive numbers", "[calc]") {
    REQUIRE(add(2, 3) == 5);
    CHECK(add(-1, 1) == 0);
}

TEST_CASE("divide by zero throws", "[calc][throws]") {
    REQUIRE_THROWS_AS(divide(1, 0), std::domain_error);
}
```

**REQUIRE** = fail stop test; **CHECK** = fail continue.

### GoogleTest equivalent

```cmake
FetchContent_Declare(googletest URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip)
FetchContent_MakeAvailable(googletest)
target_link_libraries(calc_tests PRIVATE calc GTest::gtest_main)
gtest_discover_tests(calc_tests)
```

```cpp
#include <gtest/gtest.h>
TEST(Calc, AddPositive) { EXPECT_EQ(add(2, 3), 5); }
```

### Chạy tests

```bash
cmake --build build
ctest --test-dir build --output-on-failure
ctest -R calc --verbose          # filter regex
./build/tests/calc_tests "[calc]"  # Catch2 tag filter
```

**VS Code:** Testing sidebar (CTest adapter) or CMake Tools test integration.

### Micro-benchmark (Catch2 v3)

```cpp
#include <catch2/benchmark/catch_benchmark.hpp>
#include <vector>
#include <catch2/catch_test_macros.hpp>

TEST_CASE("vector push benchmark", "[!benchmark]") {
    BENCHMARK("push_back 1M ints") {
        std::vector<int> v;
        v.reserve(1'000'000);
        for (int i = 0; i < 1'000'000; ++i)
            v.push_back(i);
        return v;
    };
}
```

Chạy: `./calc_tests --benchmark-samples 100`

**Manual discipline** (no framework):

```cpp
// WRONG for prod decisions — OK learning
auto t0 = std::chrono::steady_clock::now();
// ... work ...
auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(t1 - t0);
```

Pin CPU, warm up, nhiều samples — Phase 13 đi sâu.

## Ví dụ 1 — Beginner

`calc.hpp`:

```cpp
#pragma once
int add(int a, int b);
int divide(int a, int b);
```

Test:

```cpp
TEST_CASE("add works") {
    REQUIRE(add(1, 2) == 3);
}
```

## Ví dụ 2 — Real World

**Packet parser** — table-driven tests:

```cpp
struct Case { std::string hex; bool ok; };

TEST_CASE("parse packet cases", "[net]") {
    for (const auto& c : std::vector<Case>{
        {"0102", true}, {"ff", false}, {"", false}
    }) {
        CAPTURE(c.hex);
        if (c.ok) REQUIRE(parsePacket(fromHex(c.hex)).has_value());
        else REQUIRE_FALSE(parsePacket(fromHex(c.hex)).has_value());
    }
}
```

Server regression: mỗi bug fix = test case không bao giờ quay lại.

## Ví dụ 3 — Common Mistake

**Test private method trực tiếp** — brittle.

**Better:** test public API behavior; `#ifdef TESTING` friend — last resort.

**Flaky test:**

```cpp
REQUIRE(networkConnect("localhost"));  // race if server slow
```

Fix: mock interface, fake clock, deterministic seed.

**Benchmark assert wall time < 1ms** on CI — fails on loaded runner.

## Ví dụ 4 — Professional

**Fixture** (Catch2):

```cpp
class DbFixture {
public:
    DbFixture() { db = openMemDb(); seed(db); }
    ~DbFixture() { close(db); }
    Db* db{};
};

TEST_CASE_METHOD(DbFixture, "query user", "[db]") {
    REQUIRE(queryUser(db, 1).name == "Ada");
}
```

GTest: inherit `::testing::Test`, `SetUp`/`TearDown`.

**CI:**

```bash
ctest --output-on-failure --timeout 60
```

Parallel: `ctest -j 8` (isolated executables).

## Common Mistakes

1. **No tests for bug fixes** — regression repeats.
2. **REQUIRE floating `==`** — dùng `Approx` Catch2 / `EXPECT_NEAR` GTest.
3. **Global state leak** between tests — order dependent failure.
4. **Link test exe thiếu library** — duplicate compile test code.
5. **Benchmark Debug `-O0`** — meaningless; use RelWithDebInfo.

## Deep Dive

### Mock (preview)

GTest `gmock`; Catch2 + `trompeloeil` / hand-rolled virtual interface.

### `std::random` seed

```cpp
TEST_CASE("shuffle deterministic") {
    std::mt19937 rng{42};  // fixed seed
}
```

### Coverage (optional)

`gcov`/`llvm-cov` — Phase 13; `-fprofile-instr-generate` Clang.

## Practice

### Level 1 — Basic (~5)

**L1.1** Catch2 macro assert stop test?

**L1.2** `ctest` discover tests how?

**L1.3** `FetchContent` purpose?

**L1.4** Tag filter Catch2 CLI?

**L1.5** Unit vs integration test?

### Level 2 — Understanding (~5)

**L2.1** REQUIRE vs CHECK?

**L2.2** `catch_discover_tests` vs manual `add_test`?

**L2.3** Why `Catch2WithMain`?

**L2.4** Approx for double?

**L2.5** Benchmark Debug misleading why?

### Level 3 — Application (~3)

**L3.1** CMake project: lib + 5 tests, all green.

**L3.2** Test exception path `REQUIRE_THROWS_AS`.

**L3.3** One Catch2 benchmark compare `push_back` vs `reserve+push`.

### Level 4 — Challenge (~2)

**L4.1** Table-driven 10 cases string parser.

**L4.2** GTest port one Catch2 file — side by side notes.

### Level 5 — Expert Challenge

**L5.1** Design test layout for game `Inventory` class — 8 cases list.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`REQUIRE` (and `REQUIRE_FALSE`, etc.).

### L1.2
CMake `include(Catch)` + `catch_discover_tests` registers each TEST_CASE.

### L1.3
Download dependency at configure — reproducible version pin.

### L1.4
`./tests "[tag]"` or `~[exclude]`.

### L1.5
Unit = one module isolated; integration = modules together/real I/O.

### L2.1
REQUIRE aborts test case; CHECK records failure continues.

### L2.2
Discover auto-registers; manual for scripted/integration.

### L2.3
Provides `main()` calling Catch2 session.

### L2.4
`REQUIRE(x == Approx(3.14).epsilon(0.001));`

### L2.5
No optimization — instruction count not representative.

### L3.1 Sample test_add.cpp

```cpp
#include <catch2/catch_test_macros.hpp>
#include "add.hpp"
TEST_CASE("add") { REQUIRE(add(1,1)==2); }
```

### L3.3
Expect reserve version faster — verify RelWithDebInfo.

### L4.1
Loop `Case` vector with `CAPTURE` on failure.

### L5.1
Add item, stack limit, equip, drop invalid, serialize roundtrip, duplicate id, weight overflow, null slot, iterator.

</details>

## Debugging Challenge

Test passes locally, fails CI:

```cpp
TEST_CASE("timestamp") {
    REQUIRE(getTimestamp().length() == 24);
}
```

1. Why flaky?
2. Fix approach?
3. `CHECK` vs `REQUIRE` if subchecks?
4. Tag skip CI?
5. Catch2 `--order rand` effect?

<details>
<summary>SPOILER — Debugging</summary>

1. Locale/timezone/format differs CI vs local.
2. Parse components; fixed UTC format; inject clock interface.
3. Multiple independent asserts — CHECK all; or split cases.
4. `[!mayfail]` not for this — fix root cause not skip.
5. Exposes order dependency if global state — fix isolation.

</details>

## Quiz

1. Catch2 main target name?
2. CTest command after build?
3. REQUIRE vs CHECK?
4. Benchmark build type?
5. Table-driven benefit?

## Homework

1. Full mini project: `calc` lib, 8 Catch2 tests, CTest green.
2. Add one failing test for bug; fix code; show red→green.
3. Run benchmark RelWithDebInfo — paste summary line compare two approaches.

## What You Should Remember

- **Tests prove correctness**; benchmarks need care + Release-ish build.
- **Catch2 + FetchContent + catch_discover_tests** = standard CMake flow.
- **REQUIRE** stops; **CHECK** collects; **CAPTURE** context on fail.
- **Regression test** every bug fix.
- **ctest** in CI — fast, deterministic, no manual GUI.

## Next Lesson

**Phase 11 Review + Checkpoint** — mở `review.md`.
