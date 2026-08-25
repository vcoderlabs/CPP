# Bài 7 — Job System for Engine Work

> Phase 14 · Game/Engine Programming · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Liên kết **Phase 9 thread pool** với engine **job/task** model.
2. Chia frame work: **parallel for** over entities/components chunks.
3. Tránh **data races** — read-only phases, component write isolation, sync barriers.
4. Thiết kế **job graph** simple: cull jobs → anim jobs → (barrier) → render prep.
5. Biết khi **single-thread** ECS đủ — profile before parallelize (Phase 13).

## Điều kiện tiên quyết

- Phase 9: thread pool, mutex, atomics.
- Phase 14 bài 3: ECS World.
- Phase 13: false sharing, profiling.
- VS Code + C++17.

## Khái niệm

**Job** = unit work `std::function<void()>` hoặc function pointer + context.

**Job system** = thread pool + queue + (optional) counter/barrier wait.

```
Frame:
  submit N animation jobs (entity ranges)
  wait barrier
  submit M cull jobs
  wait
  render main thread only
```

| Parallelize | Caution |
|-------------|---------|
| Read-only cull test Transform | Safe if no writes |
| Update Velocity | Partition entities disjoint sets |
| Add/remove components | **Main thread only** or locked |
| Physics step | Usually **single** thread library — don't fight |

## Mental Model

```
Main thread                Worker threads
    │                           │
    ├── submit jobs 0..k ──────▶ run chunk entities [i..i+64)
    ├── submit jobs k+1..n ───▶ ...
    ├── wait(all) ◀─────────── atomic counter zero
    └── render (GPU)
```

**False sharing:** job counters `alignas(64)` per worker (Phase 13 bài 2).

## Syntax

### Minimal job counter barrier

```cpp
#include <atomic>
#include <functional>
#include <thread>
#include <vector>

class JobCounter {
public:
    explicit JobCounter(int n) : remaining_{n} {}
    void done() {
        if (remaining_.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            std::lock_guard lk(m_);
            cv_.notify_all();
        }
    }
    void wait() {
        std::unique_lock lk(m_);
        cv_.wait(lk, [this] { return remaining_.load() == 0; });
    }
private:
    std::atomic<int> remaining_;
    std::mutex m_;
    std::condition_variable cv_;
};

void parallelFor(std::size_t count, std::size_t chunk,
                 const std::function<void(std::size_t begin, std::size_t end)>& fn,
                 int numThreads) {
    const std::size_t jobs = (count + chunk - 1) / chunk;
    JobCounter counter(static_cast<int>(jobs));
    std::vector<std::thread> pool;
    std::atomic<std::size_t> nextJob{0};

    for (int t = 0; t < numThreads; ++t) {
        pool.emplace_back([&, t] {
            while (true) {
                std::size_t j = nextJob.fetch_add(1);
                if (j >= jobs) break;
                std::size_t b = j * chunk;
                std::size_t e = std::min(b + chunk, count);
                fn(b, e);
            }
            counter.done(); // simplified — real: each job signals
        });
    }
    for (auto& th : pool) th.join();
}
```

(Simplified pedagogical — production use Phase 9 thread pool + work stealing library.)

### ECS parallel movement (disjoint indices)

```cpp
void movementParallel(std::vector<Transform>& transforms,
                      const std::vector<Velocity>& velocities,
                      float dt, /* job system */) {
    parallelFor(transforms.size(), 256, [&](std::size_t b, std::size_t e) {
        for (std::size_t i = b; i < e; ++i) {
            transforms[i].x += velocities[i].vx * dt;
            transforms[i].y += velocities[i].vy * dt;
        }
    }, std::thread::hardware_concurrency());
}
```

Requires **SoA parallel arrays** same index — map ECS harder parallelize.

## Ví dụ 1 — Beginner

Single-thread baseline 10k movement — profile; parallel 4 threads — measure speedup not linear if memory bound (Phase 13).

## Ví dụ 2 — Real World

Animation skinning jobs per mesh chunk; main thread submit GPU buffers after barrier.

Server (Phase 15): worker pool zones simulate regions — careful entity migration.

## Ví dụ 3 — Common Mistake

**Parallel** `unordered_map` ECS mutation — data race UB.

**Parallel** without profile — slower than single due overhead.

**Lock** every entity update — contention serializes.

## Ví dụ 4 — Professional

EnTT `group` contiguous run parallel_for; Unity Job System Burst — same concepts.

**fiber job system** advanced — out scope; know name.

## Common Mistakes

1. Race on **same component** two jobs.
2. **Destroy entity** concurrent — crash.
3. GPU resource create on worker — invalid API thread.
4. Job granularity too small — overhead dominates.
5. No **determinism** option networked game — parallel order non-deterministic float.

## Deep Dive

### Work stealing deque

Thread finishes early steals from others — load balance.

### Deterministic sim

Fixed order serial for replay; or deterministic reduction passes.

## Practice

### Level 1 — Basic (~5)

**L1.1** Job vs thread difference concept?

**L1.2** Barrier purpose frame?

**L1.3** ECS map parallel movement hard why?

**L1.4** GPU work which thread?

**L1.5** False sharing job counters?

### Level 2 — Understanding (~5)

**L2.1** parallelFor chunk size trade?

**L2.2** Read-only cull parallel safe?

**L2.3** Physics library threads?

**L2.4** Determinism network concern?

**L2.5** When not parallelize?

### Level 3 — Application (~3)

**L3.1** SoA movement parallelFor benchmark vs serial.

**L3.2** JobCounter wait 8 dummy jobs.

**L3.3** Document main-thread-only operations list.

### Level 4 — Challenge (~2)

**L4.1** Phase 9 thread pool integrate parallelFor.

**L4.2** Double-buffer transforms workers write main reads.

### Level 5 — Expert Challenge

**L5.1** Job graph DAG topo sort 5 nodes design.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.3
Map iteration + non-disjoint storage — races; hash bucket locks messy.

### L3.1
Expect sub-linear speedup if memory bound — document.

### L2.5
n small, profile shows overhead, non-deterministic sim forbidden.

**Better version:** Parallel read phases; structural changes main thread end frame.

</details>

## Debugging Challenge

Random crashes/heisenbugs movement parallel — two jobs same index overlap chunk bug.

1. Fix chunk boundaries? 2. TSAN?

<details>
<summary>SPOILER — Debugging</summary>

1. Ensure `[b,e)` half-open disjoint cover 0..n-1 exactly once.
2. Build `-fsanitize=thread` confirm race; fix partition.

</details>

## Quiz

1. Job system vs pool?
2. Barrier when?
3. SoA parallel why?
4. Main thread GPU?
5. Determinism issue?

## Homework

1. parallelFor SoA movement speedup table 1/2/4/8 threads.
2. List engine tasks safe parallel vs main-only.
3. Read Phase 9 thread pool notes — integrate stub.

## What You Should Remember

- **Profile first** — parallel not free lunch.
- **SoA + chunk parallel_for** natural ECS path.
- **Structural changes** main thread; workers compute.
- **Barriers** before GPU/render phases.
- Phase 15 server jobs — same patterns different domain.

## Next Lesson

**Phase 14 Review** — checkpoint trước Phase 15 Game Server.
