# Bài 3 — Reading Open-Source C++ (fmt, spdlog, Catch2, EnTT, asio)

> Phase 16 · Professional C++ · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Áp dụng workflow **build → entry point → trace → modify → debug** cho thư viện lạ.
2. Đọc được header hiện đại: concepts, SFINAE, pimpl, type erasure.
3. So sánh vai trò **fmt / spdlog / Catch2 / EnTT / asio** trong stack game server.
4. Chạy test upstream, thêm log/trace nhỏ, build trên **Windows / macOS / Linux**.
5. Viết **Source-Reading Report** (Project 15) outline.

## Điều kiện tiên quyết

- Phase 7–8 (templates, lambdas).
- Phase 11 (CMake, tests).
- Phase 16 Bài 1–2.

## Khái niệm

Đọc OSS không phải đọc từ dòng 1 → hết file. Workflow chuyên nghiệp:

```text
1. README + docs — problem library giải quyết
2. CMake build + ctests/examples
3. Tìm entry: public API header
4. Trace one call path (vertical slice)
5. Note: ownership, error, thread, hot path alloc
6. Tiny change + test
7. Debug one scenario (breakpoint / log)
```

## Mental Model — Stack placement

```text
┌─────────────────────────────────────┐
│  Your game server (capstone)        │
├──────────┬──────────┬───────────────┤
│  EnTT    │  asio    │  spdlog       │
│  (ECS)   │  (I/O)   │  (logging)    │
├──────────┴──────────┴───────────────┤
│  fmt (formatting) · Catch2 (tests)  │
└─────────────────────────────────────┘
```

## Syntax — Workflow commands (cross-platform)

Clone và build (ví dụ fmt):

```bash
git clone https://github.com/fmtlib/fmt.git
cd fmt
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DFMT_DOC=OFF -DFMT_TEST=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

Windows (Developer PowerShell): cùng lệnh với `-G "Visual Studio 17 2022" -A x64` nếu cần.

macOS/Linux: `-DCMAKE_CXX_COMPILER=clang++` tùy chọn.

## Ví dụ 1 — Beginner: fmt trace

Public API:

```cpp
#include <fmt/format.h>
std::string s = fmt::format("tick={}", 42);
```

Trace path:

1. Mở `include/fmt/format.h` — tìm `format` overload.
2. Follow `detail::vformat` — thấy type erasure + buffer growth.
3. Ghi chú: có allocation không? (small string optimization path).

## Ví dụ 2 — Real World: spdlog

```cpp
#include <spdlog/spdlog.h>
spdlog::info("player {} connected", player_id);
```

Trace:

- `logger` → `sink` → `formatter` (often fmt).
- Thread pool async logger? (`async_logger`) — note thread boundary.

Game server: log tick slow warning — async sink tránh block simulate.

## Ví dụ 3 — Catch2 minimal test read

```cpp
#include <catch2/catch_test_macros.hpp>

TEST_CASE("MoveInput round-trip") {
    MoveInput in{5, 1, 0};
    auto bytes = encode(in);
    auto out = decode(bytes);
    REQUIRE(out.tick_seq == 5);
}
```

Workflow: build Catch2 hoặc `FetchContent` trong CMake capstone — chạy `ctest`.

## Ví dụ 4 — Professional: EnTT + asio slice

**EnTT** — trace `registry.emplace<Transform>(entity)`:

- Sparse set storage — data-oriented (Phase 13 link).
- So sánh với ECS tự viết Phase 14.

**asio** — trace `io_context::run()` + async read:

- Executor model — map tới network thread Phase 15.
- Không cần đọc hết asio — một async echo path đủ.

## Per-library reading guide

| Library | Start file | Trace goal | Modify exercise |
|---------|------------|------------|-----------------|
| **fmt** | `format.h` | `format` → buffer | Custom type `format_as` |
| **spdlog** | `spdlog.h` | log macro → sink | Add custom sink hoặc pattern |
| **Catch2** | `catch_test_macros.hpp` | `TEST_CASE` macro expand | Add one failing test fix |
| **EnTT** | `entt/entity/registry.hpp` | `emplace` storage | Iterate view Transform+Velocity |
| **asio** | `asio.hpp` + example | async echo | Log handler invoke thread |

## Common Mistakes

1. Đọc implementation trước khi build được.
2. Lạc trong template error — đọc public API trư�óc.
3. Sửa nhiều file — không vertical slice.
4. Bỏ qua tests upstream làm spec sống.
5. Copy paste license/header không hiểu dependency.

## Deep Dive

### 1. Reading templates

Khi gặp `std::enable_if_t` / `concept` — hỏi: constraint input nào? instantiate path nào được?

### 2. CMake `FetchContent`

```cmake
include(FetchContent)
FetchContent_Declare(
  fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)
FetchContent_MakeAvailable(fmt)
target_link_libraries(my_server PRIVATE fmt::fmt)
```

Pin `GIT_TAG` — reproducible build.

### 3. Source-Reading Report structure (Project 15)

1. Problem & why this library
2. Build steps (3 OS notes)
3. Architecture diagram (components)
4. One call trace (annotated)
5. Performance/ownership notes
6. Tiny patch or wrapper you wrote
7. What you'd reuse in capstone

## Practice

### Level 1 — Basic (~5)

1. Workflow 7 bước là gì?
2. fmt vs iostream — trade-off một dòng?
3. spdlog async giúp game server thế nào?
4. Catch2 `REQUIRE` vs `CHECK`?
5. EnTT entity là gì (type)?

### Level 2 — Understanding (~5)

1. Vertical slice nghĩa là gì?
2. Vì sao đọc tests trước implementation đôi khi nhanh hơn?
3. asio `io_context` role?
4. EnTT sparse set benefit?
5. `FetchContent` vs system package?

### Level 3 — Application (~3)

1. Build fmt + chạy một test; trace `format("{}", 1)`.
2. Thêm Catch2 test vào project nhỏ; chạy ctest.
3. EnTT: registry 3 entity, view 2 component, iterate.

### Level 4 — Challenge (~2)

1. fmt: format custom struct `Player{id, name}`.
2. asio: compile minimal async echo example; note thread.

### Level 5 — Expert Challenge

1. Viết Source-Reading Report draft 2 trang cho một library (outline Project 15).

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 4 — Bài 1
```cpp
template<> struct fmt::formatter<Player> : fmt::formatter<string_view> {
    auto format(const Player& p, format_context& ctx) const {
        return fmt::format_to(ctx.out(), "{}:{}", p.id, p.name);
    }
};
```
Hoặc C++20 `format_as` free function per fmt docs.

</details>

## Debugging Challenge

Build EnTT example fail template error 50 dòng — chiến lược đọc: file nào mở đầu, tool gì (`-ftemplate-backtrace-limit`)?

## Quiz

1. Entry point header vs implementation file?
2. Ownership question khi đọc asio async handler?
3. Catch2 trong CI — lệnh?
4. spdlog formatter thread-safe assumption?
5. Khi nào không nên đọc sâu OSS (ROI)?

## Homework

1. Hoàn thành vertical slice **một** library (fmt recommended first).
2. CMake FetchContent fmt + spdlog vào capstone skeleton.
3. Bắt đầu Source-Reading Report — section 1–4.

## What You Should Remember

- Build first, trace one path, change one thing, run tests.
- Libraries có vai trò trong stack — đọc có mục tiêu.
- Public API + tests = map; implementation = territory khi cần.
- Cross-platform CMake notes trong report = professional habit.

## Next Lesson

`lesson04-mock-interview-core.md` — mock interview Core/Memory/STL/OOP/Templates/Move/Concurrency/Performance/Architecture.
