# Bài 6 — clang-tidy & clang-format: static analysis và style

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Chạy **clang-format** format code theo `.clang-format` team-wide.
2. Chạy **clang-tidy** với checks Modernize, Bugprone, Performance, Readability.
3. Sinh **`compile_commands.json`** (CMake) để tidy hiểu flags/includes.
4. Tích hợp vào **VS Code** (format on save, tidy on build).
5. Mô phỏng **CI workflow** — fail on tidy warnings.

## Điều kiện tiên quyết

- Bài 3: CMake, `compile_commands.json`.
- Phase 1–5: Modern C++ idioms (smart pointers, move, RAII).

## Khái niệm

| Tool | Role |
|------|------|
| **clang-format** | Style transformer (spaces, braces, wrap) — không đổi semantics |
| **clang-tidy** | Static analyzer — pattern match AST, suggest fixes |

```
Source.cpp  ──► clang-format ──► consistent style
           └──► clang-tidy + compile_commands.json ──► warnings + fixits
```

**MSVC note:** clang-tidy/format from **LLVM install** (Windows: LLVM installer, `winget install LLVM`). MSVC compiler vẫn build; tidy dùng Clang frontend parse.

## Mental Model

### compile_commands.json

Mỗi entry = một TU compile command thật:

```json
{
  "directory": "/proj/build",
  "command": "clang++ -I../include -std=c++17 -c ../src/main.cpp",
  "file": "/proj/src/main.cpp"
}
```

Tidy đọc `-I`, `-D`, `-std` — không đoán.

### Check categories (clang-tidy)

| Prefix | Ví dụ |
|--------|-------|
| `modernize-*` | `make_unique`, trailing return |
| `bugprone-*` | infinite loop, bad smart ptr |
| `performance-*` | unnecessary copy |
| `readability-*` | redundant string init |
| `cppcoreguidelines-*` | C++ Core Guidelines |

## Syntax

### `.clang-format` (LLVM base)

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
ColumnLimit: 100
BreakBeforeBraces: Attach
AllowShortFunctionsOnASingleLine: Empty
```

```bash
clang-format -i src/*.cpp include/*.hpp
clang-format --dry-run --Werror src/main.cpp   # CI check
```

### `.clang-tidy`

```yaml
Checks: >
  bugprone-*,
  modernize-*,
  performance-*,
  readability-*,
  -modernize-use-trailing-return-type,
  -readability-magic-numbers
WarningsAsErrors: ''
HeaderFilterRegex: '.*'
```

### Chạy clang-tidy

```bash
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build

clang-tidy -p build src/main.cpp
# all sources:
run-clang-tidy -p build   # if llvm package provides script
```

**Fix applies:**

```bash
clang-tidy -p build -fix-errors src/main.cpp
```

### VS Code

`.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "C_Cpp.clang_format_style": "file",
  "C_Cpp.codeAnalysis.clangTidy.enabled": true,
  "C_Cpp.codeAnalysis.clangTidy.path": "/usr/bin/clang-tidy",
  "cmake.copyCompileCommands": "${workspaceFolder}/compile_commands.json"
}
```

Extension **clangd** alternative: `"clangd.arguments": ["--clang-tidy"]`.

### CMake integration (optional)

```cmake
find_program(CLANG_TIDY clang-tidy)
if(CLANG_TIDY)
  set(CMAKE_CXX_CLANG_TIDY "${CLANG_TIDY};-p;${CMAKE_BINARY_DIR}")
endif()
```

Configure lại — mỗi compile chạy tidy (slow; dev optional).

## Ví dụ 1 — Beginner

Before tidy:

```cpp
#include<iostream>
int main(){int x=1;int y=2;std::cout<<x+y<<std::endl;return 0;}
```

```bash
clang-format -i main.cpp
```

After — readable braces/spaces (theo `.clang-format`).

## Ví dụ 2 — Real World

Legacy raw pointer:

```cpp
Foo* create() { return new Foo(); }
void use() {
    Foo* p = create();
    doWork(p);
    delete p;
}
```

clang-tidy:

```
modernize-make-unique: use std::make_unique
cppcoreguidelines-owning-memory: avoid manual new/delete
```

Refactor RAII — align Phase 3.

## Ví dụ 3 — Common Mistake

**Chạy tidy không `-p build`** — wrong includes → false positives "unknown type".

**Fix:** always `-p` pointing dir with `compile_commands.json`.

**Over-aggressive `-fix`:** review diff — tidy có thể break macro-heavy code.

**Format wars:** commit `.clang-format` once — no personal style in PR.

## Ví dụ 4 — Professional

CI script:

```bash
#!/bin/bash
set -euo pipefail
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build -j
clang-format --dry-run --Werror $(git ls-files '*.cpp' '*.hpp')
clang-tidy -p build $(git ls-files '*.cpp') -- -warnings-as-errors='*'
```

**Pre-commit** (optional): format staged files only.

**MSVC team:** same LLVM tools; build still `cl` or `clang-cl` — tidy parse independent.

## Common Mistakes

1. **No compile_commands.json** — tidy blind.
2. **Tidy version ≠ project** — check CI pin LLVM version.
3. **HeaderFilterRegex `.*`** on huge generated code — slow/noisy.
4. **Fix readability on public API** mass churn — tune `-checks` incrementally.
5. **Ignore NOLINT** abuse — `// NOLINTNEXTLINE` cần comment why.

## Deep Dive

### `clang-analyzer-*`

Path-sensitive deeper analysis — slower; optional nightly job.

### `include-cleaner` (clangd 17+)

Unused includes — complements tidy `readability-redundant-declaration`.

### Alternative: `cppcheck`

No AST from compiler command — good supplement; different rule set.

## Practice

### Level 1 — Basic (~5)

**L1.1** clang-format vs clang-tidy?

**L1.2** File tidy cần từ CMake?

**L1.3** `-i` flag format?

**L1.4** `BasedOnStyle: LLVM` meaning?

**L1.5** VS Code format on save setting?

### Level 2 — Understanding (~5)

**L2.1** Vì sao tidy cần exact compile flags?

**L2.2** `modernize-use-nullptr` example?

**L2.3** `-fix-errors` risk?

**L2.4** Disable one check in `.clang-tidy`?

**L2.5** MSVC without LLVM — can tidy run?

### Level 3 — Application (~3)

**L3.1** Add `.clang-format` + format 3 files.

**L3.2** Enable `bugprone-use-after-move` — fix sample.

**L3.3** CMake export compile_commands + tidy one TU paste 2 warnings.

### Level 4 — Challenge (~2)

**L4.1** CI dry-run format fail on bad file — fix.

**L4.2** HeaderFilter limit to `include/` and `src/` only regex.

### Level 5 — Expert Challenge

**L5.1** Gradual adoption: baseline `clang-tidy-baseline.txt` suppress existing (document tradeoff).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Format = whitespace/braces; tidy = semantic/static checks.

### L1.2
`compile_commands.json` in build dir; `-p build`.

### L1.3
In-place edit file.

### L1.4
Start from LLVM default style template.

### L1.5
`"editor.formatOnSave": true`.

### L2.1
Template/typedef visibility depends on defines/includes.

### L2.2
Replace `#define NULL` pointer compares with `nullptr`.

### L2.3
May apply wrong fix if code uses macros — review git diff.

### L2.4
`-check-name` in Checks with minus prefix.

### L2.5
Need LLVM installed; still analyzes source; build can remain MSVC.

### L3.2
Don't use moved-from except destroy/assign; or reset state.

</details>

## Debugging Challenge

Tidy reports:

```
error: use emplace_back instead of push_back [modernize-use-emplace]
```

On: `vec.push_back(std::string("x"));`

1. Is it always better?
2. When push_back fine?
3. Apply fix?
4. Performance tidies trustworthy?
5. False positive case?

<details>
<summary>SPOILER — Debugging</summary>

1. Not always — `push_back` with existing lvalue string OK.
2. When element already constructed object passed as lvalue.
3. `vec.emplace_back("x");` — avoids temp string if applicable.
4. Measure — tidy hints heuristic.
5. Custom types with only copy ctor — emplace may not help.

</details>

## Quiz

1. tidy needs what JSON file?
2. Format in-place flag?
3. One modernize check name?
4. NOLINT purpose?
5. clangd vs C_Cpp tidy?

## Homework

1. Add `.clang-format` + `.clang-tidy` to mini CMake project — run both.
2. Fix 5 tidy warnings in legacy snippet (raw new, NULL, push_back temp).
3. Enable format on save VS Code — confirm one save reformats.

## What You Should Remember

- **clang-format** = team style; **clang-tidy** = bug/idom checks.
- **`compile_commands.json`** is mandatory for accurate tidy.
- Pin **LLVM version** in CI.
- Enable checks **incrementally** — avoid PR noise.
- Works alongside **sanitizers** — static + dynamic coverage.

## Next Lesson

**Bài 7 — Unit testing & benchmarking (Catch2 / GoogleTest)**.
