# Bài 7 — Race Conditions, Deadlocks & ThreadSanitizer (TSan)

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Phân biệt **data race** (UB) vs **race condition** (logic bug, có thể “legal” memory-wise).
2. Nhận diện **deadlock** (mutex cycle), **livelock**, **starvation**.
3. Chạy **ThreadSanitizer (TSan)** trên Clang/GCC (macOS/Linux/WSL); biết **Visual Studio** alternatives trên Windows native.
4. Sửa bug từ TSan report: stack, two threads, variable.
5. Thói quen: build sanitizer config trong VS Code tasks.

## Điều kiện tiên quyết

- Bài 9.1–9.6: threads, mutex, atomics, futures.
- Phase 11 preview: sanitizers concept.

## Khái niệm

**Data race (C++ standard):** concurrent access same memory location, at least one write, no happens-before → **UB**. TSan primary target.

**Race condition (informal):** outcome depends on scheduling — e.g. two threads check-then-act duplicate ticket sell — có thể **không** TSan nếu mỗi access đã mutex (logic vẫn sai).

**Deadlock:** threads circular wait for resources (mutex).

**Livelock:** threads “busy reacting” không progress (retry forever).

**Starvation:** thread never gets lock (unfair scheduler / priority).

### TSan

Compile-time instrumentation — detects races at runtime overhead ~5–15×.

| Platform | Command |
|----------|---------|
| **macOS/Linux Clang** | `clang++ -std=c++17 -g -fsanitize=thread -pthread main.cpp -o app` |
| **GCC** | `-fsanitize=thread` (similar) |
| **Windows MSVC native** | Không TSan — dùng **WSL2**, **Clang-cl**, hoặc VS **Concurrency Visualizer** / static analysis partial |
| **Windows MinGW** | Clang with TSan if build supports |

Run: `./app` — report on stderr với two stacks.

## Mental Model

### Data race

```
Thread1: load x ── write x+1 ── store x
Thread2:        load x ── write x+1 ── store x
         interleave → lost increment (UB)
```

### Deadlock

```
T1: lock(A) ── wait B
T2: lock(B) ── wait A
     ═══════════════
         cycle
```

## Syntax — TSan workflow

**VS Code `tasks.json`:**

```json
{
  "label": "build TSan",
  "type": "shell",
  "command": "clang++",
  "args": [
    "-std=c++17", "-g", "-O1",
    "-fsanitize=thread",
    "-pthread",
    "${file}",
    "-o", "${fileDirname}/${fileBasenameNoExtension}_tsan"
  ]
}
```

Run binary from integrated terminal — read report.

Example race:

```cpp
#include <thread>

int counter = 0;

void bump() {
    for (int i = 0; i < 100'000; ++i)
        ++counter;
}

int main() {
    std::thread a{bump}, b{bump};
    a.join(); b.join();
}
```

TSan: `WARNING: ThreadSanitizer: data race on counter`.

Fix: `std::mutex` or `std::atomic<int>`.

## Example 1 — Beginner

TSan detect race on shared vector push (no lock):

```cpp
std::vector<int> v;
void w() { for (int i=0;i<1000;++i) v.push_back(i); }
// two threads → TSan + possible crash
```

Fix: mutex around push or preallocate + atomic index (advanced).

## Example 2 — Real World

Game server session map — read/write without lock:

```cpp
std::unordered_map<int, Session> sessions;

void on_packet(int id, Packet p) {
    sessions[id].apply(p);  // race if two threads same id or rehash
}
```

Fix: shard mutex per bucket or `shared_mutex` + careful iterator invalidation — prefer one mutex per subsystem first.

## Example 3 — Common Mistake

“Works on my machine” — x86 TSO hides some reorder bugs; ARM exposes. TSan catches data races regardless.

Ignoring report “optional” — UB không guaranteed crash.

Deadlock not always TSan — use **deadlock detector** in TSan for lock order ( `-fsanitize=thread` includes deadlock reports for mutex cycles in some versions).

False sense: TSan clean ≠ logic race-free.

## Example 4 — Professional

Workflow CI:

```bash
clang++ -std=c++17 -g -O1 -fsanitize=thread -pthread tests/concurrency_test.cpp -o test_tsan
./test_tsan
# exit non-zero on race
```

Pair with **ASan** separate builds (cannot always combine all sanitizers).

Engine team: TSan build config nightly; developers run before merge.

Diagnose report:

```
READ at thread T1 stack ...
WRITE at thread T2 stack ...
Location is counter of size 4
```

Map to source line → add sync → re-run until clean.

## Common Mistakes

| Issue | Action |
|-------|--------|
| TSan + ASan same binary | Often unsupported — separate builds |
| Optimized away `-O0` too aggressive inline | `-O1` typical for TSan |
| Miss logic race | Code review + stress test |
| Fix with `volatile` | Wrong |
| Deadlock fix only `try_lock` ignore | Masking — fix order |

## Deep Dive

### Happens-before & TSan

TSan tracks vector clocks approximating happens-before from mutex, atomics, thread join.

### Windows path

Recommend **WSL2 Ubuntu + Clang TSan** for Windows-primary devs. Native MSVC: `/analyze`, AppVerifier limited — not replacement.

### Performance under TSan

Slow — dev/debug only, not ship build.

## Practice

### Level 1 — Basic (~5)

1. Introduce race counter — run TSan, paste report.
2. Fix with mutex — verify clean.
3. Fix same with atomic — verify clean.
4. Deadlock 2 mutex — reproduce hang, TSan deadlock section if available.
5. Fix deadlock `scoped_lock`.

### Level 2 — Understanding (~5)

1. Data race vs race condition example each.
2. Why UB worse than wrong result?
3. TSan false positives when?
4. `join` creates happens-before?
5. Can TSan catch use-after-free cross-thread?

### Level 3 — Application (~3)

1. Producer/consumer bug missing lock — TSan find.
2. Bank transfer TOCTOU logic race (mutex but wrong order) — explain not TSan.
3. Add TSan task VS Code project.

### Level 4 — Challenge (~2)

1. Minimal race ARM-visible memory order — fix orders (Bài 5).
2. Thread pool stress 10s TSan clean.

### Level 5 — Expert

Run Helgrind (Valgrind) vs TSan — compare one sample.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.4 Deadlock

```cpp
std::mutex m1, m2;
void t1() { std::lock_guard l1{m1}; std::this_thread::sleep_for(1ms); std::lock_guard l2{m2}; }
void t2() { std::lock_guard l2{m2}; std::this_thread::sleep_for(1ms); std::lock_guard l1{m1}; }
```

Fix: `scoped_lock{m1,m2}` both threads.

### L2.4

`thread::join()` synchronizes-with completed thread — writes before thread end visible after join.

### L3.2 TOCTOU

```cpp
if (balance >= amt) { sleep; balance -= amt; }  // two threads both pass check
```

Mutex held entire check+debit fixes logic.

**Complexity:** TSan O(1) overhead per memory op instrumented.

**Better version:** continuous TSan CI + code review lock protocol doc.

</details>

## Debugging Challenge

TSan clean but output sometimes wrong ticket count (100 tickets, sold 101).

```cpp
std::mutex m;
int sold = 0;
void sell() {
    std::lock_guard lk{m};
    if (sold < 100) { std::this_thread::sleep_for(1ms); sold++; }
}
```

1. Data race? 2. Bug type? 3. Fix? 4. TSan help? 5. Test?

<details>
<summary>SPOILER — Debugging</summary>

1. No — mutex protects `sold`.
2. Logic race / TOCTOU inside lock? Actually check+inc under same lock — should be OK. Bug if check outside: move sleep outside or keep invariant atomic transaction.
3. If variant without lock on check — full critical section including check and increment.
4. TSan won't flag logic-only if synced.
5. Stress test 100 threads.

(Revised classic bug: check outside lock — student version should show that.)

</details>

## Quiz

1. Data race definition one line?
2. TSan flag compile?
3. Windows native TSan?
4. Deadlock four conditions (informal)?
5. join happens-before?

## Homework

1. TSan three programs: race, deadlock, clean pool stub.
2. Document VS Code task TSan your OS.
3. Read TSan paper summary — 1 paragraph.

## What You Should Remember

- **Data race = UB** — fix with mutex/atomic + orders.
- TSan = best dynamic race finder Clang/GCC — run often.
- Windows → WSL/Clang-cl path for TSan.
- Clean TSan ≠ correct logic — test invariants.
- Deadlock → lock ordering / `scoped_lock`.

## Next Lesson

**Bài 8 — Thread pool from scratch**.
