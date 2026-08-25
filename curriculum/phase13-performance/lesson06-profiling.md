# Bài 6 — Profiling Workflow

> Phase 13 · Performance Engineering · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **sampling** vs **instrumentation** profiler.
2. Dùng công cụ **theo OS**: Windows Performance Analyzer / Very Sleepy, macOS Instruments, Linux `perf`.
3. Thực hiện workflow: reproduce → profile Release → identify hot → fix → verify.
4. Đọc **flame graph** / call tree — inclusive vs exclusive time.
5. Kết hợp **sanitizer** (Phase 11) vs profiler — mục đích khác nhau.

## Điều kiện tiên quyết

- Phase 11: debug symbols `-g`, CMake `RelWithDebInfo`.
- Phase 13 bài 5: benchmarking.
- VS Code + native debugger familiarity.

## Khái niệm

**Sampling profiler:** interrupt process periodically, record IP → statistical hot functions. Low overhead.

**Instrumentation:** hooks every call — accurate but heavy; distorts micro timings.

```
App run (Release + debug symbols)
        │
        ▼
Sample 1000x/sec → aggregate 45% updatePhysics, 30% renderSubmit
        │
        ▼
Optimize updatePhysics first — not hash function in menu
```

## Mental Model

| Build | Use |
|-------|-----|
| `-O2 -g` RelWithDebInfo | profile readable stacks |
| `-O0` Debug | profile misleading speeds |
| ASan build | find bugs, not perf truth |

## Syntax / Tools by Platform

### Windows

| Tool | Notes |
|------|-------|
| **Visual Studio Profiler** | CPU Usage tool, integrated VS Code via VS Build Tools |
| **Very Sleepy** | Lightweight sampling, attach process |
| **Windows Performance Recorder/Analyzer (WPR/WPA)** | Deep system |

```powershell
# Build RelWithDebInfo
cmake --build build --config RelWithDebInfo
# VS: Debug → Performance Profiler → CPU Usage
```

### macOS

| Tool | Notes |
|------|-------|
| **Instruments** (Xcode) | Time Profiler template |
| **sample** CLI | `sample <pid> 10 -file profile.txt` |

```bash
# Build with symbols
clang++ -O2 -g -std=c++17 -o game game.cpp
# Instruments: Product → Profile → Time Profiler
# Or attach Instruments to running process from VS Code terminal
```

### Linux

| Tool | Notes |
|------|-------|
| **perf** | `perf record`, `perf report` |
| **Hotspot** | GUI for perf |
| **heaptrack** | memory allocations |

```bash
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
cmake --build build
perf record -g ./build/game --benchmark-mode
perf report
# FlameGraph (optional clone Brendan Gregg repo)
perf script | stackcollapse-perf.pl | flamegraph.pl > fg.svg
```

### VS Code integration

- **CMake Tools**: select `RelWithDebInfo`.
- **C/C++ extension**: launch.json `"MIMode": "lldb"` / `"gdb"` for debug; profiler usually external attach.
- **CodeLLDB**: debug builds; profile via OS tools attach to terminal PID.

```json
// .vscode/launch.json snippet — debug symbols
{
  "name": "Launch RelWithDebInfo",
  "type": "lldb",
  "request": "launch",
  "program": "${workspaceFolder}/build/game",
  "cwd": "${workspaceFolder}"
}
```

## Ví dụ 1 — Beginner

CPU hog intentional:

```cpp
void hot() { volatile double x = 0; for (int i = 0; i < 50'000'000; ++i) x += i; }
void cold() { /* noop */ }
int main() { hot(); cold(); }
```

Profile — `hot` dominates; `cold` invisible. Validates toolchain.

## Ví dụ 2 — Real World

Game frame spike: profile 10 s gameplay — discover `std::string` concat in combat log every hit. Fix: ring buffer text or throttle.

## Ví dụ 3 — Common Mistake

Profile **Debug** — STL slow debug iterators dominate falsely.

Optimize function **0.1%** time — wasted.

Profile without **repro** fixed seed — non deterministic hard compare.

## Ví dụ 4 — Professional

**Tracy**, **Remotery**, **Optick** — frame markers game engines:

```cpp
ZoneScoped; // macro marks scope in Tracy
```

Link instrumentation zones + sampling for context.

## Common Mistakes

1. No **symbols** — useless `???`.
2. **Debug** profile numbers.
3. Ignore **GPU** bound — CPU profile clean but FPS low.
4. Single sample **one frame** spike miss.
5. Optimize from profile **without** re-profile verify.

## Deep Dive

### Inclusive vs exclusive

Inclusive: time in func + callees. Exclusive: body only. Optimize high exclusive leaf.

### Multithread profile

Per-thread view — lock contention shows wait stacks (Phase 9 tie-in).

## Practice

### Level 1 — Basic (~5)

**L1.1** Sampling vs instrumentation?

**L1.2** RelWithDebInfo why?

**L1.3** perf record purpose?

**L1.4** Instruments template name Time Profiler?

**L1.5** Inclusive time?

### Level 2 — Understanding (~5)

**L2.1** ASan vs profiler?

**L2.2** GPU bound detection hint?

**L2.3** Flame graph read?

**L2.4** Attach vs launch profile?

**L2.5** Debug iterator false hot?

### Level 3 — Application (~3)

**L3.1** Profile hot/cold demo OS của bạn — screenshot call tree.

**L3.2** RelWithDebInfo CMake preset document.

**L3.3** Before/after one opt re-profile percent change.

### Level 4 — Challenge (~2)

**L4.1** Linux flamegraph pipeline one-liner doc.

**L4.2** Tracy zone 3 scopes game loop mock.

### Level 5 — Expert Challenge

**L5.1** Write team profiling playbook 1 page cross-platform.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.5
Inclusive includes children; exclusive function body only.

### L3.1
Expect >95% hot() exclusive in demo.

**Better version:** Always fix top inclusive frame contributor after reproduce.

</details>

## Debugging Challenge

Profile shows 40% `malloc` — small string allocations combat text.

1. Next steps 3? 2. Verify fix?

<details>
<summary>SPOILER — Debugging</summary>

1. heaptrack/Instruments Allocations; remove alloc hot path; string pool.
2. Re-profile malloc <5%; benchmark frame time median.

</details>

## Quiz

1. Sampling profiler how works?
2. Best build type profile?
3. perf on Linux?
4. Instruments on macOS?
5. Inclusive vs exclusive?

## Homework

1. Profile intentional hot/cold — attach screenshot notes (no share needed — write findings).
2. CMake RelWithDebInfo preset commit local project.
3. List 3 tools your OS + one limitation each.

## What You Should Remember

- Profile **Release + symbols** (`RelWithDebInfo`).
- **Sampling** first for games/apps hot path.
- **Win/macOS/Linux** each has solid free tooling.
- Fix **top inclusive** contributor; re-profile always.
- Profiler finds **where**; benchmark proves **change** isolated.

## Next Lesson

**Bài 7 — SIMD Intro (Conceptual)**
