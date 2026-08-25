# Bài 8 — Thread Pool: implement from scratch

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Thiết kế **thread pool** cố định: N worker threads, shared job queue, graceful shutdown.
2. Kết hợp mutex + condition_variable + `std::function` (hoặc move-only task type).
3. Submit task từ main/network thread; tránh spawn/join per task.
4. API type-safe: template submit trả `std::future` (packaged_task pattern).
5. Cross-platform build; TSan-verify pool (Bài 7).

## Điều kiện tiên quyết

- Bài 9.1–9.7: threads, mutex, CV, futures, TSan.
- Phase 5: move, perfect forwarding preview.
- Phase 8: lambdas, `std::function`.

## Khái niệm

**Thread pool** = workers sleep on empty queue → wake on job → execute → loop until stop.

Components:

```
┌─────────────┐   push job   ┌──────────────┐   pop/wait   ┌─────────┐
│ submitters  │ ───────────► │ queue + mutex│ ◄─────────── │ workers │
└─────────────┘              │ + CV         │              └─────────┘
                             └──────────────┘
```

**Design choices:**

| Choice | Trade-off |
|--------|-----------|
| `std::function<void()>` | Erased, may allocate; easy API |
| Move-only task struct | Better perf, harder type erasure |
| Bounded vs unbounded queue | Backpressure vs memory |
| `notify_one` vs `all` on stop | shutdown semantics |

**Shutdown protocol:**

1. Set `stop = true` under mutex.
2. `notify_all` workers.
3. Workers exit loop on wake seeing stop && queue empty.
4. `join` all worker threads in pool destructor.

Platform: same `-pthread` / MSVC as prior lessons.

## Mental Model

```
Time →
Main:  submit(A) submit(B) shutdown()
W0:    idle ── A ── idle ── B ── exit
W1:    idle ── idle ── (help?) ── exit
```

Work stealing (advanced) — not required here; single global queue OK for learning.

## Syntax — Minimal pool skeleton

```cpp
#include <condition_variable>
#include <functional>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> jobs_;
    std::mutex m_;
    std::condition_variable cv_;
    bool stop_{false};

public:
    explicit ThreadPool(std::size_t n) {
        workers_.reserve(n);
        for (std::size_t i = 0; i < n; ++i) {
            workers_.emplace_back([this] { worker_loop(); });
        }
    }

    ~ThreadPool() {
        {
            std::lock_guard lk{m_};
            stop_ = true;
        }
        cv_.notify_all();
        for (auto& t : workers_) t.join();
    }

    void submit(std::function<void()> job) {
        {
            std::lock_guard lk{m_};
            jobs_.push(std::move(job));
        }
        cv_.notify_one();
    }

private:
    void worker_loop() {
        while (true) {
            std::function<void()> job;
            {
                std::unique_lock lk{m_};
                cv_.wait(lk, [this] { return stop_ || !jobs_.empty(); });
                if (stop_ && jobs_.empty()) return;
                job = std::move(jobs_.front());
                jobs_.pop();
            }
            job();
        }
    }
};
```

## Example 1 — Beginner

Fire 10 print jobs:

```cpp
ThreadPool pool{4};
for (int i = 0; i < 10; ++i)
    pool.submit([i] { std::cout << i << '\n'; });
// pool dtor joins after main scope
```

## Example 2 — Real World

Phase 10 threaded server preview — handle client message:

```cpp
pool.submit([session, pkt = std::move(pkt)] {
    session->handle(std::move(pkt));
});
```

Capture move packet into job — lifetime OK on heap session.

Benchmark vs `std::thread` per message — pool wins at high QPS.

## Example 3 — Common Mistake

Submit after shutdown started — define policy: reject or drain.

```cpp
void submit(...) {
    std::lock_guard lk{m_};
    if (stop_) throw std::runtime_error("pool stopped");
    jobs_.push(...);
}
```

Destructor order: pool destroyed while jobs capture refs to destroyed main objects — **lifetime** submitter responsibility.

`std::function` large lambda → heap alloc — OK for learning.

Worker exception escapes `job()` — **std::terminate** unless catch inside loop:

```cpp
try { job(); } catch (...) { /* log */ }
```

## Example 4 — Professional

Template submit + future:

```cpp
#include <future>
#include <type_traits>

class ThreadPool {
    // ... members as above ...
public:
    template<typename F, typename... Args>
    auto submit(F&& f, Args&&... args)
        -> std::future<std::invoke_result_t<F, Args...>>
    {
        using Ret = std::invoke_result_t<F, Args...>;
        auto task = std::make_shared<std::packaged_task<Ret()>>(
            std::bind(std::forward<F>(f), std::forward<Args>(args)...));
        std::future<Ret> fut = task->get_future();
        submit([task]() { (*task)(); });
        return fut;
    }
};
```

`shared_ptr` giữ packaged_task alive đến worker run.

Config `hardware_concurrency()` default worker count; server may use `N-1` leave core for IO thread.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Lost jobs on shutdown | Drain queue before exit or document drop |
| notify before push | OK if lock held; prefer push then notify outside lock |
| Unbounded queue memory | Bounded + block or reject |
| No exception handler in worker | catch/log |
| Data race on stop flag | mutex or atomic release/acquire |

## Deep Dive

### Move-only job queue

`std::function` copyable — job move OK. For move-only captures, custom task type.

### Affinity / naming

Platform-specific thread naming (pthread_setname_np / Windows SetThreadDescription) — debug only.

### vs `std::async`

Pool amortizes thread creation; predictable load.

## Practice

### Level 1 — Basic (~5)

1. Pool 2 workers, 20 jobs increment atomic counter.
2. Graceful shutdown — all jobs complete.
3. Measure time 1000 jobs pool vs 1000 threads.
4. TSan run pool stress.
5. Worker count = `hardware_concurrency()`.

### Level 2 — Understanding (~5)

1. Vì sao `wait` predicate `stop || !empty`?
2. `notify_one` enough for multiple workers?
3. Destructor join order?
4. packaged_task why shared_ptr?
5. Exception policy options?

### Level 3 — Application (~3)

1. Full pool + `submit` returning future sum parallel.
2. Bounded queue capacity 64 block on full.
3. Integrate simple logging per job id.

### Level 4 — Challenge (~2)

1. `pause`/`resume` pool (stop accepting, drain).
2. Priority queue jobs (high first) — 2 CVs or one heap.

### Level 5 — Expert

Work-stealing deque sketch (single producer per worker + steal) — engine pattern intro.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.3

Expect pool << thread-per-task for 1000 short jobs (ms vs s).

### L3.2 Bounded push

```cpp
not_full_.wait(lk, [&]{ return stop_ || jobs_.size() < cap_; });
```

### L4.2 Priority

`std::priority_queue` with comparator; pop highest; same worker loop.

**Complexity:** submit O(1); schedule depends contention.

**Better version:** dedicated IO thread + compute pool; work stealing in Phase 14.

</details>

## Debugging Challenge

Pool destructor hang.

```cpp
cv_.wait(lk, [this]{ return !jobs_.empty(); }); // wrong stop check
```

1. Symptom? 2. Fix predicate. 3. notify on stop? 4. TSan? 5. Test?

<details>
<summary>SPOILER — Debugging</summary>

1. Workers wait forever empty queue with stop true never checked.
2. `stop_ || !jobs_.empty()` then exit if stop && empty.
3. `notify_all` in destructor after stop=true.
4. N/A hang.
5. Submit 0 jobs shutdown — must exit.

</details>

## Quiz

1. Pool solves problem gì của raw thread?
2. Shutdown steps?
3. Why packaged_task in submit template?
4. Bounded queue benefit?
5. Worker exception default?

## Homework

1. Complete professional submit+futures API.
2. TSan 10s stress 8 workers.
3. Compare design to Phase 10 lesson 5 threaded server needs.

## What You Should Remember

- Fixed workers + queue = server/engine baseline.
- Shutdown = **flag + notify_all + join + drain policy**.
- Catch exceptions in worker loop.
- Future-return submit = ergonomic parallel API.
- Verify TSan clean under load.

## Next Lesson

**Bài 9 — Job system design (engine/server)**.
