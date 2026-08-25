# Bài 2 — Mutex & Lock Guards: mutex, lock_guard, unique_lock, scoped_lock

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Dùng `std::mutex` + RAII locks để bảo vệ **critical section**, loại bỏ data race trên shared mutable state.
2. Chọn đúng: `lock_guard` (đơn giản), `unique_lock` (defer, try, unlock sớm, CV), `scoped_lock` (multi-mutex, deadlock-safe order).
3. Hiểu ** không copy mutex**, ** không lock cùng mutex 2 lần** trên cùng thread (UB nếu không recursive).
4. Tránh **lock ordering** deadlock khi giữ nhiều mutex.
5. Build/debug multithread với flags `-pthread` / MSVC tương đương trên cả 3 OS.

## Điều kiện tiên quyết

- Bài 9.1: threads, join, shared state.
- Phase 3: RAII — lock guard là RAII cho mutex.
- Phase 8: lambdas.

## Khái niệm

**Data race** (C++ memory model): hai+ thread truy cập cùng location, ít nhất một **write**, không có happens-before sync → **UB**.

**Mutex** (mutual exclusion): chỉ một thread giữ lock tại một thời điểm. `lock()` block; `unlock()` release. **Luôn** pair qua RAII — exception-safe.

| Type | Khi dùng |
|------|----------|
| `std::mutex` | Mutex cơ bản, không recursive |
| `std::recursive_mutex` | Re-lock cùng thread (hiếm cần — refactor tốt hơn) |
| `std::shared_mutex` | Readers-writer (C++17, preview) |

**Lock wrappers:**

| Wrapper | Đặc điểm |
|---------|----------|
| `lock_guard<Mutex>` | Construct lock, destruct unlock; không move (C++11); C++17 có `adopt_lock` |
| `unique_lock<Mutex>` | defer, try, timed, `unlock()` thủ công, move, compatible condition_variable |
| `scoped_lock<M...>` (C++17) | Lock nhiều mutex **deadlock-free** (internal `std::lock`) |

Platform: `std::mutex` map pthread mutex (POSIX) / SRWLock critical section (Windows) — portable qua STL.

## Mental Model

```
Thread A                    mutex m                Thread B
   │                          │                       │
   ├── lock_guard{m} ────────►│ locked by A           │
   │   critical section       │                       ├── lock() BLOCKED
   │   ++shared_counter       │                       │
   └── ~lock_guard unlock ───►│ free ────────────────►│ acquires
```

Multi-mutex deadlock (bad):

```
A: lock(m1) ... lock(m2)
B: lock(m2) ... lock(m1)   → circular wait
```

`scoped_lock{m1,m2}`: gọi `std::lock(m1,m2)` — thứ tự nội bộ tránh deadlock classic.

## Syntax

```cpp
#include <mutex>
#include <thread>

std::mutex m;
int counter = 0;

void increment() {
    std::lock_guard lock{m};  // CTAD C++17
    ++counter;
}
```

`unique_lock`:

```cpp
std::unique_lock lk{m, std::defer_lock};
prepare();           // không giữ lock
lk.lock();
// ...
lk.unlock();         // optional early release
do_io_without_lock();
```

`scoped_lock` (C++17):

```cpp
std::mutex a, b;
{
    std::scoped_lock lock{a, b};
    // both locked, released in reverse order at scope end
}
```

### VS Code / compile

Giống Bài 1: `-pthread` (Clang/GCC), MSVC `/std:c++17`. Không cần flag riêng cho mutex beyond thread link.

## Example 1 — Beginner

Fix race trên counter:

```cpp
#include <iostream>
#include <mutex>
#include <thread>
#include <vector>

std::mutex m;
long long total = 0;

void add(int n) {
    for (int i = 0; i < n; ++i) {
        std::lock_guard lock{m};
        ++total;
    }
}

int main() {
    std::thread a{add, 100'000};
    std::thread b{add, 100'000};
    a.join(); b.join();
    std::cout << total << '\n';  // 200000
}
```

**Cost:** lock/unlock mỗi increment — chậm; Bài 4 dùng atomic cho counter đơn giản.

## Example 2 — Real World

Thread-safe log buffer (game server):

```cpp
#include <mutex>
#include <sstream>
#include <string>
#include <vector>

class LogSink {
    std::mutex m_;
    std::vector<std::string> lines_;
public:
    void append(std::string line) {
        std::lock_guard lock{m_};
        lines_.push_back(std::move(line));
    }
    std::vector<std::string> snapshot() {
        std::lock_guard lock{m_};
        return lines_;  // copy under lock
    }
};
```

Copy `lines_` dưới lock → snapshot nhất quán; trade-off allocation.

## Example 3 — Common Mistake

Quên lock:

```cpp
void bad() {
    if (total < limit)   // check outside lock
        total++;         // race TOCTOU
}
```

Double lock non-recursive:

```cpp
void f() {
    std::lock_guard lk{m};
    g();  // g() cũng lock m → UB deadlock self
}
```

Return pointer to data under lock:

```cpp
const std::string& get_name() {
    std::lock_guard lk{m_};
    return name_;  // BUG: ref outlives lock
}
```

## Example 4 — Professional

`unique_lock` + hand-over (condition variable prep Bài 3):

```cpp
std::mutex m;
bool ready = false;

void producer() {
    {
        std::lock_guard lk{m};
        ready = true;
    } // unlock before notify — pattern detail in lesson 3
}

void consumer_wait() {
    std::unique_lock lk{m};
    // lk.unlock() possible before long work re-lock
}
```

Bank transfer — **scoped_lock** two accounts:

```cpp
struct Account { std::mutex m; int balance{0}; };

void transfer(Account& from, Account& to, int amt) {
    std::scoped_lock lock{from.m, to.m};
    from.balance -= amt;
    to.balance += amt;
}
```

Global lock order alternative: always lock lower `id` first — document invariant.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Lock quá lớn (whole function + IO) | Thu hẹp critical section |
| Lock order không nhất quán | `scoped_lock` hoặc fixed order |
| `mutable` member + const method lock | OK pattern for thread-safe const API |
| Dùng mutex cho read-heavy | `shared_mutex` |
| Sleep trong khi giữ lock | Giảm contention, deadlock risk |

## Deep Dive

### Mutex không copy/move

`std::mutex` non-copyable — thường là member hoặc `shared_ptr` to impl nếu container cần move object chứa mutex.

### `adopt_lock`

Thread đã `m.lock()` thủ công → `lock_guard{m, std::adopt_lock}` chỉ unlock on destruct.

### Performance

Mutex uncontended ≈ vài chục ns; contended → kernel futex/parking. Profile trước khi micro-opt (Bài 4 atomics).

## Practice

### Level 1 — Basic (~5)

1. 2 thread increment shared int với `lock_guard`.
2. Wrap counter class `SafeCounter` với mutex member.
3. Dùng `scoped_lock` lock 2 mutex.
4. `try_lock` với `unique_lock` — in success/fail.
5. CTAD `lock_guard` C++17 vs explicit template.

### Level 2 — Understanding (~5)

1. Vì sao `lock_guard` không move (C++11)?
2. Khi nào **phải** `unique_lock` thay vì `lock_guard`?
3. Chứng minh scenario deadlock 2 mutex không scoped_lock.
4. `const` method thread-safe — pattern?
5. Mutex vs atomic cho `int++`?

### Level 3 — Application (~3)

1. Thread-safe `std::unordered_map` wrapper (single mutex — coarse).
2. Producer ghi vector, consumer đọc size — mutex bảo vệ.
3. Benchmark locked vs atomic counter 1M ops.

### Level 4 — Challenge (~2)

1. Implement `ReadWriteLock` với `shared_mutex`.
2. Lock hierarchy: numeric rank, assert order debug build.

### Level 5 — Expert

Fine-grained locking cho hash map (bucket locks) — sketch trade-offs.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.2 SafeCounter

```cpp
class SafeCounter {
    std::mutex m_;
    int v_{0};
public:
    void inc() { std::lock_guard lk{m_}; ++v_; }
    int get() const { std::lock_guard lk{m_}; return v_; }
};
```

Note: `get() const` locks `mutable std::mutex m_`.

### L2.3 Deadlock sketch

`t1: lock(m1); sleep; lock(m2);` / `t2: lock(m2); sleep; lock(m1);` → block forever.

### L2.5

Atomic cho single counter; mutex khi invariant nhiều field (e.g. transfer).

### L3.1

Template wrapper `get(K)`, `set(K,V)` each under `lock_guard`.

**Complexity:** O(1) lock per op; contention dominates.

**Better version:** `shared_mutex` read paths; or concurrent hash map (advanced).

</details>

## Debugging Challenge

```cpp
std::mutex m;
void a() { std::lock_guard l{m}; b(); }
void b() { std::lock_guard l{m}; /* ... */ }
```

1. Find bug. 2. UB hay hang? 3. Fix options. 4. TSan? 5. recursive_mutex when?

<details>
<summary>SPOILER — Debugging</summary>

1. Self-deadlock — non-recursive relock.
2. Hang (hoặc UB per standard for deadlock).
3. Tách inner scope không lock; `recursive_mutex`; refactor không nested lock.
4. TSan may report deadlock.
5. Legacy callback chains — prefer redesign.

</details>

## Quiz

1. `lock_guard` unlock khi nào?
2. `scoped_lock` C++17 giải quyết gì?
3. Data race vs race condition (informal)?
4. Vì sao không return ref sau unlock?
5. Windows backend của `std::mutex`?

## Homework

1. Hoàn thiện L3.1 map wrapper + unit test 2 thread.
2. Viết deadlock repro + fix bằng `scoped_lock`.
3. Đọc *C++ Concurrency in Action* §3.2 — ghi 5 bullet.

## What You Should Remember

- **RAII lock** — never raw `lock()`/`unlock()` scattered.
- **`unique_lock`** cho flexibility + condition_variable.
- **`scoped_lock`** cho multi-mutex.
- Giữ critical section **nhỏ**.
- Mutex bảo vệ **invariants** trên shared data.

## Next Lesson

**Bài 3 — Condition variables & producer/consumer**.
