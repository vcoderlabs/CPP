# Bài 3 — CMake: từ một file đến project có tests

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Viết `CMakeLists.txt` từ **single-file** → **multi-file** → **library + exe**.
2. Dùng **modern CMake** (`target_*`, không global `include_directories` bừa bãi).
3. Cấu hình **C++ standard**, warnings, build types (Debug/Release).
4. Tích hợp **CTest** + Catch2 hoặc GoogleTest.
5. Mở project trong **VS Code** (CMake Tools extension) trên Windows/macOS/Linux.

## Điều kiện tiên quyết

- Bài 1–2: compile/link concepts.
- Phase 0: VS Code, terminal.
- CMake ≥ 3.16 khuyến nghị (3.20+ cho presets).

## Khái niệm

**CMake** là **meta-build system** — sinh Ninja/Make/VS solution, không thay compiler.

```
CMakeLists.txt  ──►  cmake -B build  ──►  build.ninja / Makefile
                              │
                              ▼
                         cmake --build build  ──►  app, tests
```

### Modern CMake mental model

```
Target = node (executable, static lib, shared lib, interface)
         │
         ├── target_sources
         ├── target_include_directories (PUBLIC/PRIVATE/INTERFACE)
         ├── target_link_libraries
         └── target_compile_features / options
```

**PUBLIC** = consumer cũng cần; **PRIVATE** = chỉ mình target; **INTERFACE** = header-only.

## Mental Model

### Evolution path (bài này)

```
Step 1: add_executable(app main.cpp)

Step 2: add_executable(app main.cpp util.cpp)
        target_include_directories(app PRIVATE src)

Step 3: add_library(calc STATIC calc.cpp)
        target_link_libraries(app PRIVATE calc)

Step 4: enable_testing()
        add_subdirectory(tests)
```

### Out-of-source build

```
project/
  CMakeLists.txt
  src/
  build/          ← gitignore — artifacts here
```

Không commit `build/` — reproducible trên mọi máy.

## Syntax

### Step 1 — Single file

```cmake
cmake_minimum_required(VERSION 3.16)
project(hello LANGUAGES CXX)

add_executable(hello main.cpp)
target_compile_features(hello PRIVATE cxx_std_17)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/hello
```

**Windows (MSVC generator):**

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Debug
.\build\Debug\hello.exe
```

### Step 2 — Multi-file

```cmake
add_executable(server
    src/main.cpp
    src/session.cpp
    src/config.cpp
)
target_include_directories(server PRIVATE src)
target_compile_options(server PRIVATE
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
    $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra -Wpedantic>
)
```

### Step 3 — Library + executable

```cmake
add_library(net STATIC
    src/net/socket.cpp
    src/net/buffer.cpp
)
target_include_directories(net PUBLIC include)

add_executable(server src/main.cpp)
target_link_libraries(server PRIVATE net)
```

### Step 4 — Tests (Catch2 via FetchContent)

`tests/CMakeLists.txt`:

```cmake
include(FetchContent)
FetchContent_Declare(
  Catch2
  GIT_REPOSITORY https://github.com/catchorg/Catch2.git
  GIT_TAG        v3.5.4
)
FetchContent_MakeAvailable(Catch2)

add_executable(calc_tests test_calc.cpp)
target_link_libraries(calc_tests PRIVATE calc Catch2::Catch2WithMain)
include(Catch)
catch_discover_tests(calc_tests)
```

Root:

```cmake
enable_testing()
add_subdirectory(tests)
```

```bash
cmake --build build
ctest --test-dir build --output-on-failure
```

### VS Code

1. Extension: **CMake Tools** (+ C/C++).
2. `CMake: Select Kit` → Clang/GCC/MSVC.
3. `CMake: Configure` / `Build` / `Debug` — dùng `launch.json` generated.

`.vscode/settings.json` gợi ý:

```json
{
  "cmake.configureOnOpen": true,
  "cmake.buildDirectory": "${workspaceFolder}/build"
}
```

## Ví dụ 1 — Beginner

Minimal project:

```
mini/
  CMakeLists.txt
  main.cpp
```

```cmake
cmake_minimum_required(VERSION 3.16)
project(mini LANGUAGES CXX)
add_executable(mini main.cpp)
target_compile_features(mini PRIVATE cxx_std_17)
```

## Ví dụ 2 — Real World

Game **tool** pipeline:

```cmake
option(BUILD_TOOLS "Build offline tools" ON)

add_library(core STATIC src/core/asset.cpp src/core/log.cpp)
target_include_directories(core PUBLIC include)

add_executable(asset_baker tools/asset_baker.cpp)
target_link_libraries(asset_baker PRIVATE core)

if(BUILD_TOOLS)
  add_executable(shader_compiler tools/shader_compiler.cpp)
  target_link_libraries(shader_compiler PRIVATE core)
endif()
```

`cmake -DBUILD_TOOLS=OFF` — skip heavy tools (CI matrix).

## Ví dụ 3 — Common Mistake

**Global pollution (legacy CMake):**

```cmake
# BAD
include_directories(include)
link_libraries(pthread)
add_executable(a a.cpp)
add_executable(b b.cpp)  # accidentally links pthread + wrong includes
```

**Modern fix:** mọi thứ `target_*` trên từng target.

**Generator expressions** for multi-config (MSVC):

```cmake
target_compile_definitions(app PRIVATE $<$<CONFIG:Debug>:DEBUG_BUILD>)
```

## Ví dụ 4 — Professional

**Install + export** (preview):

```cmake
install(TARGETS calc EXPORT CalcTargets
        ARCHIVE DESTINATION lib
        RUNTIME DESTINATION bin)
install(DIRECTORY include/ DESTINATION include)
```

**Presets** (`CMakePresets.json`) — team dùng chung Debug/Release/Ninja:

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "ninja-debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug" }
    }
  ]
}
```

```bash
cmake --preset ninja-debug
```

## Common Mistakes

1. **Build in-source** — clutter + path hell.
2. **Quên `target_link_libraries`** — compile OK, link fail.
3. **PUBLIC vs PRIVATE** sai — leak includes/transitive deps.
4. **Không set `cxx_std_17`** — compiler default cũ.
5. **MSVC multi-config** — quên `--config Debug` khi build/test.

## Deep Dive

### `INTERFACE` library (header-only)

```cmake
add_library(json INTERFACE)
target_include_directories(json INTERFACE include)
target_link_libraries(app PRIVATE json)
```

### `FetchContent` vs `find_package`

FetchContent: vendor source at configure time. `find_package`: system/package manager install.

### `compile_commands.json`

```bash
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ...
# VS Code clangd uses this for IntelliSense
```

## Practice

### Level 1 — Basic (~5)

**L1.1** Lệnh configure + build out-of-source?

**L1.2** `add_executable` vs `add_library(STATIC)`?

**L1.3** PUBLIC vs PRIVATE include?

**L1.4** Chạy tests sau build?

**L1.5** VS Code extension name for CMake?

### Level 2 — Understanding (~5)

**L2.1** Generator Ninja vs "Unix Makefiles"?

**L2.2** Vì sao `target_link_libraries` propagate với PUBLIC?

**L2.3** `FetchContent` chạy lúc nào?

**L2.4** Multi-config vs single-config generator?

**L2.5** `CMAKE_BUILD_TYPE` trên Visual Studio?

### Level 3 — Application (~3)

**L3.1** Scaffold project: `lib`, `app`, `tests/` — full CMake tree.

**L3.2** Thêm warning flags cross-platform với generator expression.

**L3.3** `ctest -R calc` filter one test.

### Level 4 — Challenge (~2)

**L4.1** Option `ENABLE_ASAN` thêm `-fsanitize=address` (Clang/GCC only).

**L4.2** Split header-only `math.hpp` as INTERFACE target.

### Level 5 — Expert Challenge

**L5.1** `CMakePresets.json` + `CMakeUserPresets.json` local override pattern.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`cmake -S . -B build` then `cmake --build build`.

### L1.2
Executable = program; STATIC = `.a` archive linked into targets.

### L1.3
PUBLIC = dependents see includes; PRIVATE = only this target compiles with them.

### L1.4
`ctest --test-dir build --output-on-failure`.

### L1.5
CMake Tools (Microsoft).

### L2.1
Ninja = fast, common with LLVM/Clang workflows; Make = traditional.

### L2.2
PUBLIC deps become usage requirements for consumers linking you.

### L2.3
Configure time — downloads before generate (needs network once).

### L2.4
VS = Debug+Release same build dir; Ninja often single CMAKE_BUILD_TYPE.

### L2.5
Ignored for compile flags per-config — use `$<CONFIG:Debug>` genex.

### L3.1 Sample root

```cmake
cmake_minimum_required(VERSION 3.16)
project(demo LANGUAGES CXX)
add_subdirectory(src)
enable_testing()
add_subdirectory(tests)
```

### L4.1

```cmake
if(ENABLE_ASAN)
  add_compile_options($<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address -fno-omit-frame-pointer>)
  add_link_options($<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>)
endif()
```

</details>

## Debugging Challenge

CMake configure OK; build error:

```
undefined reference to `Session::run()'
```

`server` links `core` but `session.cpp` not in any target sources.

1. Find fix in CMake not C++.
2. How catch at configure time?
3. VS Code symptom?
4. Would `target_sources` help mid-project?
5. Link vs compile error?

<details>
<summary>SPOILER — Debugging</summary>

1. Add `session.cpp` to `target_sources(server ...)` or library that server links.
2. Optional static assert / dummy link test; review `target_sources` lists in review.
3. IntelliSense may show symbol; link fails at build.
4. Yes — `target_sources(server PRIVATE src/session.cpp)`.
5. **Link error** — compile of main.cpp succeeded via header declaration.

</details>

## Quiz

1. CMake sinh ra gì?
2. Out-of-source build why?
3. `FetchContent` vs system package?
4. `ctest` dùng khi nào?
5. PUBLIC link meaning?

## Homework

1. Convert 2-file manual build (Bài 1) sang CMake — commit `CMakeLists.txt` only in notes.
2. Add Catch2 test failing cố ý — verify `ctest` red, fix green.
3. Configure VS Code CMake Kit — screenshot or note compiler path.

## What You Should Remember

- **Targets** + **usage requirements** = modern CMake.
- Always **out-of-source** `build/`.
- **Generator expressions** for MSVC vs Clang/GCC.
- **CTest** + FetchContent = reproducible tests.
- **compile_commands.json** feeds IDE/clangd.

## Next Lesson

**Bài 4 — Debugging với LLDB và GDB**.
