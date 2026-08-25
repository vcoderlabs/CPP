# Bài 4 — Debugging với LLDB và GDB

> Phase 11 · Systems Programming · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Build **Debug** với symbols (`-g`) trên Clang/GCC/MSVC.
2. Dùng **LLDB** (macOS/Linux/Windows LLVM) và **GDB** (Linux) — breakpoints, step, backtrace.
3. Inspect **variables, memory, registers**, và đọc **call stack**.
4. Debug từ **VS Code** với `launch.json` + CMake Tools.
5. Phân biệt **debug vs release** behavior (optimization `-O0` vs `-O2`).

## Điều kiện tiên quyết

- Bài 1–3: build pipeline, CMake Debug config.
- Phase 1: pointers, references, functions, basic STL containers.

## Khái niệm

**Debugger** gắn vào process (hoặc core dump), dừng tại instruction, cho phép inspect state **runtime**.

```
Source (with -g)  ──►  DWARF/PDB debug info maps PC ↔ line, variables ↔ stack slots
                              │
                         LLDB/GDB
                              │
                    break, step, print, bt
```

### Debug build flags

| Platform | Symbols | No optimize (typical) |
|----------|---------|------------------------|
| Clang/GCC | `-g` | `-O0` |
| MSVC | `/Zi` + `/DEBUG` link | `/Od` |

CMake: `CMAKE_BUILD_TYPE=Debug` hoặc `--config Debug` (MSVC).

## Mental Model

### Stack frame khi break

```
Call stack (high → low address often):
  main()           ← frame 0 (current if stopped in main)
    └─ process()
         └─ handlePacket()
              └─ parse()   ← PC here, locals visible
```

**Step Over** (`next`/`n`): không vào callee.  
**Step Into** (`step`/`s`): vào function call.  
**Step Out** (`finish`): chạy đến return frame hiện tại.

### Breakpoint types

| Type | Use |
|------|-----|
| Line | `break file.cpp:42` |
| Function | `break parse` |
| Conditional | `break 42 if i == 0` |
| Watchpoint | stop when memory writes (advanced) |

## Syntax

### LLDB (macOS default, Linux/Windows with LLVM)

```bash
clang++ -std=c++17 -g -O0 -o app main.cpp
lldb ./app
```

```
(lldb) breakpoint set --name main
(lldb) run
(lldb) next
(lldb) print vec.size()
(lldb) frame variable
(lldb) bt
(lldb) continue
```

**One-liner:**

```bash
lldb -o 'b main' -o run -o 'bt' -o quit -- ./app
```

### GDB (Linux — often `gdb` or `cgdb`)

```bash
g++ -std=c++17 -g -O0 -o app main.cpp
gdb ./app
```

```
(gdb) break main
(gdb) run
(gdb) next
(gdb) print vec.size()
(gdb) info locals
(gdb) backtrace
(gdb) continue
```

### MSVC debugger (command line preview)

```powershell
cl /std:c++17 /Zi /Od /EHsc main.cpp /link /DEBUG
devenv app.exe   # or VS Code F5
```

**Windows LLDB:** same commands as macOS if using LLVM kit.

### VS Code `launch.json` (CMake Debug)

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug (LLDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${command:cmake.launchTargetPath}",
      "args": [],
      "cwd": "${workspaceFolder}",
      "MIMode": "lldb",
      "preLaunchTask": "CMake: build"
    }
  ]
}
```

Linux GDB variant: `"MIMode": "gdb"`, `"miDebuggerPath": "/usr/bin/gdb"`.

## Ví dụ 1 — Beginner

```cpp
#include <vector>
#include <iostream>

int sum(const std::vector<int>& v) {
    int s = 0;
    for (int x : v) s += x;  // break here
    return s;
}

int main() {
    std::vector<int> data{1, 2, 3, 4};
    std::cout << sum(data) << '\n';
}
```

LLDB:

```
breakpoint set -f main.cpp -l 6
run
print v.size()
print x
next
```

## Ví dụ 2 — Real World

Server crash in handler — **post-mortem backtrace**:

```cpp
void handleClient(int fd) {
    Packet p = readPacket(fd);
    process(p);  // segfault inside
}
```

Running under debugger:

```
(lldb) run
# crash
(lldb) bt
# 0 process  1 handleClient  2 main
(lldb) frame select 1
(lldb) print p
```

Production: core dump + `lldb -c core ./server` (Linux `ulimit -c unlimited`).

## Ví dụ 3 — Common Mistake

**Debug Release build** — `-O2` inline/optimize away variables:

```cpp
int compute() {
    int a = 1, b = 2;
    return a + b;  // print a → optimized out
}
```

**Fix:** Debug config `-O0 -g`; or `volatile` chỉ để học (không dùng production trick).

**Heisenbug:** `std::cout` in multi-thread changes timing — use breakpoints + log levels.

## Ví dụ 4 — Professional

**Conditional breakpoint** — spam loop:

```cpp
for (int i = 0; i < 1000000; ++i) {
    tick(i);
}
```

```
(lldb) breakpoint set -f sim.cpp -l 5 -c 'i == 999999'
```

**Pretty-print STL** (LLDB):

```
(lldb) settings set target.load-script-from-symbol-file true
# or ~/.lldbinit: command script import lldb.macosx.heap
```

GDB: `python` pretty printers from `gcc`/`libstdc++` often auto with modern GDB.

## Common Mistakes

1. **Quên `-g`** — disassembly only, no line numbers.
2. **Debug optimized code** — variables `<optimized out>`.
3. **Breakpoint wrong binary** — rebuilt elsewhere, stale path.
4. **Step Into `std::` noise** — dùng `next` hoặc `thread step-out`.
5. **MSVC Debug vs Release** mix DLL CRT — attach fail or heap corrupt.

## Deep Dive

### AddressSanitizer + debugger

ASan aborts with report — debugger catches; run ASan build under LLDB to inspect at fault (`frame variable`).

### Reverse debugging (record)

GDB `record` / RR (Linux) — replay execution; advanced but powerful for intermittent bugs.

### `attach` vs `launch`

```
(lldb) process attach --pid 12345
(gdb) attach 12345
```

Debug long-running server without restart.

## Practice

### Level 1 — Basic (~5)

**L1.1** Flag symbols Clang vs MSVC?

**L1.2** LLDB command step one line không vào hàm?

**L1.3** `bt` / `backtrace` in ra gì?

**L1.4** VS Code `MIMode` for LLDB?

**L1.5** `-O0` tại sao cho debug?

### Level 2 — Understanding (~5)

**L2.1** DWARF vs PDB?

**L2.2** Frame vs thread?

**L2.3** Conditional breakpoint syntax LLDB?

**L2.4** Core dump workflow Linux?

**L2.5** `print` vs `frame variable`?

### Level 3 — Application (~3)

**L3.1** Debug off-by-one loop — find line with breakpoint + watch `i`.

**L3.2** CMake Debug build + VS Code F5 — document steps.

**L3.3** Intentional null deref — capture `bt`, identify frame.

### Level 4 — Challenge (~2)

**L4.1** Debug multi-file: wrong result from `add` — step into library.

**L4.2** Attach to running process (sleep loop) — break and inspect.

### Level 5 — Expert Challenge

**L5.1** Write `.lldbinit` one command alias `bmain` → break main.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`-g` vs `/Zi` + `/DEBUG`.

### L1.2
`next` (n).

### L1.3
Call stack — chain of functions to current PC.

### L1.4
`"MIMode": "lldb"`.

### L1.5
Variables stay in stack slots; less reorder/inline.

### L2.1
DWARF = ELF/Mach-O debug format; PDB = Windows Program Database.

### L2.2
Frame = one activation; thread = independent execution stack.

### L2.3
`breakpoint set ... -c 'expr'`.

### L2.4
`ulimit -c unlimited`; reproduce; `gdb app core`.

### L2.5
`frame variable` = locals in scope; `print` = arbitrary expression.

### L3.1–L3.3
Standard LLDB/GDB session — break before loop end, print index.

### L4.1
Step into `add`, inspect args/registers per ABI.

### L5.1
`command alias bmain breakpoint set --name main`.

</details>

## Debugging Challenge

```cpp
std::vector<int> make() {
    std::vector<int> v{1, 2, 3};
    return v;
}
int main() {
    auto x = make();
    std::cout << x[3] << '\n';  // bug
}
```

1. UB type?
2. LLDB stop before crash — `print x.size()`?
3. Fix.
4. ASan catch?
5. Release `-O2` still crash?

<details>
<summary>SPOILER — Debugging</summary>

1. Out-of-bounds — UB.
2. Size 3; index 3 invalid (0-based).
3. `x.at(3)` throws or check size; use `x[2]` if intended last.
4. ASan **may** catch heap buffer if implementation guards; not guaranteed for `operator[]`.
5. Still UB — may crash or print garbage.

</details>

## Quiz

1. Minimum flags debug Clang?
2. `next` vs `step`?
3. Optimized-out variable cause?
4. Core dump tool?
5. CMake build type debug?

## Homework

1. Debug 3-file CMake project — set 2 breakpoints, paste `bt` 5 frames.
2. Configure VS Code launch for your OS (LLDB or GDB) — verify hit breakpoint.
3. Compare same bug Debug `-O0` vs Rel `-O2` — note variable visibility.

## What You Should Remember

- **Always `-g -O0`** (Debug) khi học debugger.
- **LLDB** macOS/LLVM; **GDB** Linux; **VS** MSVC native.
- **bt** = where am I; **frame select** = inspect caller context.
- Optimizer **lies** — don't debug Release like Debug.
- VS Code + CMake Tools = daily workflow.

## Next Lesson

**Bài 5 — Sanitizers: ASan, UBSan, TSan + Valgrind**.
