# Bài 4 — Atomics: atomic operations & khi nào vẫn cần mutex

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Dùng `std::atomic<T>` cho counters, flags, lock-free single-word updates — **không data race**.
2. Hiểu `load`/`store`/`exchange`/`compare_exchange` (CAS) và khi CAS cần loop.
3. Biết giới hạn: atomic **một biến** ≠ invariant nhiều field — vẫn cần mutex.
4. Nhận diện false sharing (preview Phase 13) — padding atomic counters.
5. Build atomic code trên cả 3 OS — `<atomic>` header, không flag link riêng.

## Điều kiện tiên quyết

- Bài 9.1–9.2: race, mutex.
- Phase 1: integer types, bool.

## Khái niệm

**Atomic operation** = indivisible w.r.t. other threads — hardware (LOCK x86, LL/SC ARM) hoặc library fallback.

`std::atomic<T>` — `T` phải **trivially copyable** (typically integral, pointer, `bool`; user type hiếm).

**Không phải** mọi operation atomic:

```cpp
std::atomic<int> a{0};
a = a + 1;  // BAD: load + add + store — race giữa các bước
a.fetch_add(1);  // OK
++a;           // OK — overload atomic
```

**Memory order** default `memory_order_seq_cst` (mạnh nhất, dễ reason) — Bài 5 tinh chỉnh.

| Tool | Use |
|------|-----|
| `fetch_add`, `operator++` | Counters, stats |
| `load`/`store` | Flags, state machine |
| `compare_exchange_weak/strong` | Lock-free stack/queue head, CAS loops |
| `is_lock_free()` | Query implementation |

**Khi vẫn mutex:** update `balance` + `last_tx_id` together; container; invariants phức tạp.

## Mental Model

```
Without atomic:
  Thread1 read(0) ── Thread2 read(0) ── both write(1) → lost update

With atomic fetch_add:
  HW serializes RMW → correct sum
```

Lock-free ≠ wait-free; contention vẫn retry CAS.

## Syntax

```cpp
#include <atomic>
#include <thread>
#include <vector>

std::atomic<int> counter{0};

void bump(int n) {
    for (int i = 0; i < n; ++i)
        counter.fetch_add(1, std::memory_order_relaxed);
}

int main() {
    std::thread a{bump, 100'000};
    std::thread b{bump, 100'000};
    a.join(); b.join();
    // counter == 200'000
}
```

Flag shutdown:

```cpp
std::atomic<bool> stop{false};
// worker: while (!stop.load()) ...
// main: stop.store(true);
```

CAS loop (increment if equals):

```cpp
int expected = counter.load();
while (!counter.compare_exchange_weak(expected, expected + 1)) {
    // expected updated on failure
}
```

### Platform / VS Code

`<atomic>` standard; MSVC/Clang/GCC đều support C++11+. Không cần `-pthread` riêng cho atomic beyond program threads.

Debug: watch atomic in debugger — some show torn reads if not using atomic API in debug view (implementation).

## Example 1 — Beginner

Atomic bool gate:

```cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <thread>

std::atomic<bool> gate{false};

void waiter() {
    while (!gate.load()) { /* spin — prefer CV in prod */ }
    std::cout << "passed\n";
}

int main() {
    std::thread t{waiter};
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    gate.store(true);
    t.join();
}
```

Production: combine atomic + CV (C++20 `atomic_wait`) hoặc mutex/CV.

## Example 2 — Real World

Server request counter + active connections:

```cpp
struct Metrics {
    std::atomic<std::uint64_t> requests{0};
    std::atomic<int> active{0};

    void on_request_start() {
        requests.fetch_add(1, std::memory_order_relaxed);
        active.fetch_add(1, std::memory_order_relaxed);
    }
    void on_request_end() {
        active.fetch_sub(1, std::memory_order_relaxed);
    }
};
```

Relaxed OK cho stats không sync logic khác (Bài 5).

## Example 3 — Common Mistake

```cpp
std::atomic<int> x{0};
void f() { x = x + 1; }  // data race on read-modify-write split
```

```cpp
struct Point { int x, y; };
std::atomic<Point> p;  // ERROR if Point not atomic eligible
```

Two atomics not one invariant:

```cpp
std::atomic<int> size{0};
std::vector<int> data;  // push under mutex; size++ atomic alone WRONG if read without sync
```

## Example 4 — Professional

Reference counting (intrusive):

```cpp
struct ControlBlock {
    std::atomic<long> refs{1};
    void add_ref() { refs.fetch_add(1, std::memory_order_relaxed); }
    bool release() { return refs.fetch_sub(1, std::memory_order_acq_rel) == 1; }
};
```

Lock-free stack head (sketch):

```cpp
struct Node { int v; Node* next; };
std::atomic<Node*> head{nullptr};

void push(Node* n) {
    n->next = head.load();
    while (!head.compare_exchange_weak(n->next, n)) {}
}
```

ABA problem — cần hazard pointers/epoch (advanced); engine dùng job pool thay vì DIY lock-free list thường xuyên.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `atomic` compound non-atomic | `fetch_*`, `operator++` |
| Relaxed everywhere without analysis | Bài 5 — acquire/release |
| Atomic thay mutex cho container | Mutex or concurrent structure |
| `volatile` thay atomic | Wrong — volatile ≠ thread sync |
| Padding shared atomic cache line | `alignas(64)` per hot counter |

## Deep Dive

### `compare_exchange_weak` vs `strong`

Weak có thể fail spuriously on LL/SC — loops OK. Strong cho single attempt logic.

### Lock-free property

`atomic.is_lock_free()` — false → library mutex inside (still no data race on object).

### vs mutex performance

Uncontended atomic RMW nhanh hơn mutex; high contention mutex có thể win (less retry storm).

## Practice

### Level 1 — Basic (~5)

1. Atomic counter 2 threads — verify 1M.
2. `atomic<bool>` stop flag worker loop.
3. `exchange` reset counter to 0, return old.
4. `is_lock_free` print for `int`, `double`.
5. Replace mutex counter Bài 2 — benchmark.

### Level 2 — Understanding (~5)

1. Vì sao `x = x + 1` không atomic?
2. CAS loop giải thích `expected` update.
3. Khi nào atomic **không** đủ cho bank account?
4. `volatile int` vs `atomic<int>`.
5. False sharing là gì (intro)?

### Level 3 — Application (~3)

1. Metrics struct 3 atomics relaxed.
2. Lock-free stack push/pop single-thread consumer multi-producer — sketch hazard.
3. Generation counter + pointer pack (engine handle invalidation preview).

### Level 4 — Challenge (~2)

1. Implement spinlock với `atomic<bool>` CAS — compare mutex.
2. Atomic max: CAS loop on `atomic<int>`.

### Level 5 — Expert

SPSC ring buffer với atomic head/tail indices — memory order Bài 5.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.1

```cpp
std::atomic<long long> c{0};
void work() { for (int i=0;i<500'000;++i) c.fetch_add(1); }
```

### L2.1

`operator+` reads `x` then writes — another thread between → lost update.

### L2.3

Transfer cần lock cả from/to balances — two atomics không atomic together.

### L4.2 Atomic max

```cpp
void atomic_max(std::atomic<int>& a, int v) {
    int cur = a.load();
    while (cur < v && !a.compare_exchange_weak(cur, v)) {}
}
```

**Complexity:** fetch_add O(1) HW; CAS loop O(contention).

**Better version:** use correct memory order (Bài 5); consider `std::atomic_ref` C++20 for existing int.

</details>

## Debugging Challenge

```cpp
std::atomic<int> n{0};
void f() { for (int i=0;i<1000;++i) n = n + 1; }
```

1. Race? 2. TSan? 3. Fix. 4. Final value? 5. Why?

<details>
<summary>SPOILER — Debugging</summary>

1. Yes — non-atomic RMW.
2. TSan reports data race on `n`.
3. `++n` or `fetch_add(1)`.
4. Undefined / less than 2000.
5. Read and write separate atomic ops.

</details>

## Quiz

1. Default memory order?
2. CAS dùng để làm gì?
3. Atomic cho `std::string`?
4. Khi mutex bắt buộc?
5. `fetch_add` return gì?

## Homework

1. Benchmark mutex vs atomic counter (1M, 8 threads).
2. Implement L4.2 + test.
3. Read cppreference `std::atomic` — list 5 operations.

## What You Should Remember

- Atomic = **correct** single-location concurrent updates.
- Dùng **API atomic**, không arithmetic thường.
- Multi-field invariant → **mutex** (or careful lock-free design).
- CAS loops = lock-free building block; know ABA limits.
- Memory ordering = Bài 5 — đừng relaxed mù quáng.

## Next Lesson

**Bài 5 — Memory ordering: relaxed, acquire, release**.
