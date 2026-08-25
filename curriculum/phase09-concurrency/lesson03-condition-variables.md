# Bài 3 — Condition Variables: producer/consumer & chờ có điều kiện

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Dùng `std::condition_variable` + `std::unique_lock` để **chờ predicate** thay vì spin/busy-wait.
2. Implement **producer/consumer** bounded queue đúng (no lost wakeup, no spurious wakeup bugs).
3. Phân biệt `notify_one` vs `notify_all`; khi nào predicate phải trong loop.
4. Hiểu **spurious wakeup** và vì sao luôn `while (!pred) wait`.
5. Cross-platform: CV map pthread_cond / Win32 CONDITION_VARIABLE — API C++ portable.

## Điều kiện tiên quyết

- Bài 9.1–9.2: thread, mutex, `unique_lock`.
- Phase 4: `std::queue`, `std::deque`.

## Khái niệm

**Condition variable (CV)** = cơ chế block thread cho đến khi **điều kiện trên shared state** đúng, kết hợp mutex:

1. Thread giữ `unique_lock` trên mutex bảo vệ state.
2. `wait(lock, pred)` atomically **unlock → sleep → re-lock** khi notify hoặc spurious wakeup.
3. Thread khác đổi state, **notify** under cùng mutex protocol (best practice).

**Producer/consumer:** producer push item vào buffer; consumer pop khi có data. Bounded buffer → consumer chờ non-empty, producer chờ non-full.

**Lost wakeup:** notify trước khi consumer wait, không có ai nhận → consumer sleep mãi. Fix: predicate + mutex, check trước wait.

## Mental Model

```
Producer                          Queue + mutex              Consumer
   │                                  │                         │
   ├── lock ── push item ── notify ──►│◄── lock ── wait(empty?) │
   │                                  │         pop item          │
   └── unlock                         │                         └──
```

Wait internals (conceptual):

```
wait(lock, pred):
  while !pred():
    unlock mutex; sleep on CV; lock mutex  // spurious wakeups OK
```

## Syntax

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>

std::mutex m;
std::condition_variable cv;
std::queue<int> q;
bool done = false;

void consumer() {
    std::unique_lock lk{m};
    cv.wait(lk, [] { return !q.empty() || done; });
    int v = q.front(); q.pop();
}

void producer(int x) {
    {
        std::lock_guard lk{m};
        q.push(x);
    }
    cv.notify_one();
}
```

C++20: `std::condition_variable_any` + lockable khác mutex (rare).

### Platform

| OS | Backend |
|----|---------|
| POSIX | `pthread_cond_*` |
| Windows | `CONDITION_VARIABLE` / Vista+ |

VS Code debug: breakpoint trong consumer khi wait — thread suspended until notify.

## Example 1 — Beginner

Signal simple ready flag:

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>

std::mutex m;
std::condition_variable cv;
bool ready = false;

void worker() {
    std::unique_lock lk{m};
    cv.wait(lk, [] { return ready; });
    std::cout << "go\n";
}

int main() {
    std::thread t{worker};
    {
        std::lock_guard lk{m};
        ready = true;
    }
    cv.notify_one();
    t.join();
}
```

## Example 2 — Real World

Bounded blocking queue (server work queue preview):

```cpp
#include <condition_variable>
#include <mutex>
#include <optional>
#include <queue>

template<typename T>
class BlockingQueue {
    std::mutex m_;
    std::condition_variable not_empty_, not_full_;
    std::queue<T> q_;
    std::size_t cap_;
public:
    explicit BlockingQueue(std::size_t cap) : cap_{cap} {}

    void push(T item) {
        std::unique_lock lk{m_};
        not_full_.wait(lk, [&] { return q_.size() < cap_; });
        q_.push(std::move(item));
        lk.unlock();
        not_empty_.notify_one();
    }

    T pop() {
        std::unique_lock lk{m_};
        not_empty_.wait(lk, [&] { return !q_.empty(); });
        T item = std::move(q_.front());
        q_.pop();
        lk.unlock();
        not_full_.notify_one();
        return item;
    }
};
```

Pattern: notify **sau** release lock (optional optimization — tránh waiter wake rồi block lại ngay trên mutex producer giữ).

## Example 3 — Common Mistake

Wait không predicate loop:

```cpp
// BAD
if (q.empty()) cv.wait(lk);  // spurious wakeup → pop empty UB
```

Notify không hold invariant:

```cpp
q.push(x);
cv.notify_one();  // OK often, but push should be under lock
```

Shutdown forgotten:

```cpp
// consumer wait forever if producer done — need done flag + notify_all
```

Use `notify_all` on shutdown so all workers exit.

## Example 4 — Professional

Multi-consumer thread pool stub (Bài 8 full):

```cpp
void worker_loop(BlockingQueue<std::function<void()>>& jobs, std::atomic<bool>& stop) {
    while (true) {
        auto job = jobs.pop();  // or timeout + check stop
        if (!job) break;
        (*job)();
    }
}
```

Game engine: main thread push render commands, worker pop — same pattern.

Timed wait:

```cpp
if (cv.wait_for(lk, 30ms, pred)) { /* met */ }
else { /* timeout */ }
```

Server heartbeat / join shutdown with timeout.

## Common Mistakes

| Mistake | Hậu quả |
|---------|---------|
| `wait` với `lock_guard` | Compile error — cần `unique_lock` |
| Predicate thiếu `done`/stop | Hang at exit |
| `notify_one` khi cần broadcast predicate reset | Starvation / stuck |
| Pop outside lock after wait | Race |
| Busy-wait `while(!pred)` spin | CPU burn |

## Deep Dive

### Spurious wakeup

POSIX cho phép wakeup không do notify — **bắt buộc** predicate loop. `wait(lock, pred)` wrap loop.

### `notify_one` vs `notify_all`

- **one** consumer woke — one job ready.
- **all** — shutdown, predicate change affects everyone, broadcast config.

### Thundering herd

`notify_all` nhiều thread cùng compete mutex — cân nhắc `notify_one` + fair queue.

## Practice

### Level 1 — Basic (~5)

1. Two-thread handoff: A set flag, B wait CV.
2. Single producer single consumer queue `int`.
3. Add `done` flag graceful exit.
4. `wait_for` timeout demo.
5. In spurious wakeup comment — show wrong `if` vs `while`.

### Level 2 — Understanding (~5)

1. Vì sao `wait` release mutex?
2. Lost wakeup scenario vẽ timeline.
3. Khi notify under lock vs after unlock?
4. `condition_variable_any` use case?
5. CV vs atomic wait (C++20) — khi nào?

### Level 3 — Application (~3)

1. Bounded queue capacity 8, 2 producers 2 consumers stress.
2. Log pipeline: producer strings, consumer flush file.
3. Shutdown: producers join, `notify_all`, workers exit.

### Level 4 — Challenge (~2)

1. Priority queue + CV (high priority wake first) — sketch.
2. Multiple conditions one mutex (`not_empty`, `not_full`) — already in Ex2; extend metrics.

### Level 5 — Expert

Implement `try_pop` non-blocking + `pop` blocking unified API.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.2 SPSC queue

Core = Example 2 without cap or cap=∞.

### L2.2 Lost wakeup

Producer: lock; push; notify; unlock. Consumer chưa start wait → notify mất. Consumer wait later OK **if** check queue non-empty in predicate after lock — state đã có item nên không sleep forever. Lost wakeup problem khi **predicate false at notify AND consumer hasn't queued wait yet** — mutex + recheck fixes.

### L3.1

4 threads, atomic counters produced/consumed; assert sum match.

**Complexity:** push/pop O(1); wait O(schedule).

**Better version:** lock-free SPSC ring buffer (Phase 13); MPMC harder.

</details>

## Debugging Challenge

Consumer hang at exit; producer finished.

1. Find. 2. Explain predicate. 3. Fix. 4. Why `notify_all`? 5. TSan?

<details>
<summary>SPOILER — Debugging</summary>

1. Consumer blocked on `wait(!empty)` — queue empty, no done flag.
2. Predicate không bao gồm shutdown.
3. `done=true` under lock + `notify_all`.
4. All waiters must re-check predicate.
5. TSan không bắt hang; debugger thread list.

</details>

## Quiz

1. CV cần lock type gì?
2. Spurious wakeup là gì?
3. Bounded buffer cần mấy CV?
4. `notify_one` khi nào đủ?
5. Producer/consumer trong game server ví dụ?

## Homework

1. Hoàn thiện `BlockingQueue<string>` + test shutdown.
2. Vẽ timeline lost wakeup + fix.
3. Đọc cppreference `condition_variable::wait` — 3 bullets.

## What You Should Remember

- **Always** `wait(lock, predicate)` ≡ while loop.
- Producer/consumer = mutex + state + CV.
- Shutdown = **flag + notify_all**.
- `unique_lock` mandatory for wait.
- Notify after state change under correct locking.

## Next Lesson

**Bài 4 — Atomics**.
