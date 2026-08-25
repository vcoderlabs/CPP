# Bài 9 — Job System Design: engine & game server

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Phân biệt **thread pool** vs **job system**: dependencies, parallelism batches, fiber/coroutine optional (concept).
2. Thiết kế job graph đơn giản: job function + counter dependency (fork-join).
3. Map sang **game engine** (frame parallel: culling, animation, physics steps) và **game server** (zone simulation shards, packet handling batches).
4. Tránh false sharing, oversubscription, và main thread block on `future.get()` every frame.
5. Tích hợp pool Bài 8 thành job scheduler tối thiểu portable.

## Điều kiện tiên quyết

- Bài 9.1–9.8: full concurrency stack.
- Phase 6: graphs intro (dependency).
- Phase 14/15 preview: game loop, server tick (roadmap).

## Khái niệm

**Job** = unit work nhỏ, thường **data-oriented** (range entities, chunk mesh) thay vì “one thread per subsystem”.

**Job system** adds:

- **Scheduling** — when job runnable (dependencies done).
- **Parallelism control** — worker count, main thread participates?
- **Memory** — job allocator arena per frame (engine).
- **Sync** — finish frame barrier before render/submit network.

```
Frame N:
  Main: submit root jobs → worker pool executes → wait frame barrier
  Render uses results (Phase 14)
```

**Engine example:**

| Job | Parallelism |
|-----|-------------|
| Frustum cull entities | parallel for chunks |
| Skinning | parallel per mesh batch |
| Physics substeps | sequential or parallel islands |

**Server example:**

| Job | Parallelism |
|-----|-------------|
| Process zone A/B players | shard by zone |
| Serialize snapshots | parallel per viewer group |
| Network send | often single IO thread (Phase 10) |

**Fork-join:** split range → subjobs → atomic counter / barrier when all children done → run continuation.

Platform: job system = user-space on `std::thread` pool — same OS notes as Bài 1.

## Mental Model

```
        Job A (root)
       /    |    \
    Job B  Job C  Job D     ← parallel wave
       \    |    /
        Barrier (all done)
            │
         Job E (continuation)
```

Counter dependency:

```
parent.unfinished = 3
each child end: if (--parent.unfinished == 0) schedule(parent.continuation)
```

## Syntax — Minimal job system

```cpp
#include <atomic>
#include <functional>
#include <memory>
#include <thread>
#include <vector>
#include "ThreadPool.hpp"  // Bài 8

struct Job {
    std::function<void()> work;
    std::function<void()> continuation;
    std::atomic<int> remaining{0};
};

class JobSystem {
    ThreadPool pool_;
public:
    explicit JobSystem(std::size_t n) : pool_{n} {}

    void run_parallel(std::size_t count,
                      std::function<void(std::size_t)> per_index,
                      std::function<void()> done) {
        if (count == 0) { done(); return; }
        auto job = std::make_shared<Job>();
        job->continuation = std::move(done);
        job->remaining.store(static_cast<int>(count));

        for (std::size_t i = 0; i < count; ++i) {
            pool_.submit([job, i, per = per_index] {
                per(i);
                if (job->remaining.fetch_sub(1, std::memory_order_acq_rel) == 1) {
                    if (job->continuation) job->continuation();
                }
            });
        }
    }

    void wait_idle() { /* optional: pool queue drain hook */ }
};
```

Production engines: lock-free job queues, worker sleeps, main helps work stealing — học dần Phase 14.

## Example 1 — Beginner

Parallel for transform 1000 entities:

```cpp
JobSystem js{4};
std::vector<float> positions(1000, 0.f);
js.run_parallel(1000,
    [&](std::size_t i) { positions[i] += 1.f; },
    [&] { std::cout << "frame jobs done\n"; });
// need sync: continuation or sleep hack — production uses barrier/future
```

## Example 2 — Real World — Engine frame

```cpp
void game_frame(JobSystem& js, World& w) {
    std::atomic<bool> physics_done{false};
    js.run_parallel(w.chunk_count(),
        [&](std::size_t c) { w.simulate_chunk(c); },
        [&] { physics_done.store(true, std::memory_order_release); });

    // main: rendering prep while physics runs (if no dependency)
    w.prepare_render_state();

    while (!physics_done.load(std::memory_order_acquire)) { /* or future */ }
    w.submit_draw();
}
```

Separate **IO thread** không chạy heavy jobs — tránh block accept().

## Example 3 — Common Mistake

**Oversubscription:** 8 hardware threads, 8 worker pool + 8 parallel jobs each spawning 8 threads = disaster. Rule: **one pool**, jobs are tasks not threads.

**Main thread `get()` every entity** — kills frame time.

**Shared mutable World without chunk isolation** — races; shard data or mutex per subsystem (prefer SoA chunks Phase 13).

**Job lifetime:** capture `this` of entity destroyed next frame — use handles/epoch.

## Example 4 — Professional

Server tick (authoritative):

```cpp
void tick_zone(Server& s, ZoneId z, JobSystem& js) {
    js.run_parallel(s.player_count(z),
        [&](std::size_t i) {
            auto& p = s.player_at(z, i);
            p.update_ai();
            p.apply_regen();
        },
        [&] { s.mark_zone_ready(z); });
}

void server_frame(Server& s, JobSystem& js) {
    for (ZoneId z : s.active_zones())
        tick_zone(s, z, js);
    s.wait_all_zones();  // barrier before broadcast snapshots
}
```

Network thread pool (Phase 10): accept/decode on IO; game logic jobs on compute pool.

Fiber/coroutine note: C++20 coroutines **không thay** job pool — different layer (async IO); engine vẫn job system cho CPU parallel.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Thread per zone per frame | pool + jobs |
| Global mutex world | partition data |
| No frame barrier | sync before render/net broadcast |
| False sharing hot counters | per-thread local accumulators |
| Priority inversion long jobs | split jobs smaller |

## Deep Dive

### Work stealing

Each worker local deque; idle steal from others — Unreal TaskGraph, enkiTS, etc.

### Main thread as worker

Some engines `pool.wait()` includes main picking jobs — better CPU use.

### Determinism vs parallel

Gameplay logic need deterministic tick — fixed order reduction or single-thread sensitive parts.

## Practice

### Level 1 — Basic (~5)

1. Parallel increment array 10K elements job system.
2. Fork-join counter 4 subjobs print once at end.
3. Measure frame time 100 parallel no-ops vs sequential.
4. Document worker count choice your machine.
5. TSan parallel chunk update disjoint indices.

### Level 2 — Understanding (~5)

1. Pool vs job system one sentence each?
2. Why barrier before render?
3. Server shard by zone pros/cons?
4. Oversubscription example number?
5. Where coroutines fit (Phase 8/10)?

### Level 3 — Application (~3)

1. Mini “world” 16 chunks simulate in parallel + barrier.
2. Two-phase: phase1 parallel write buffers, phase2 parallel read-only merge.
3. Integrate ThreadPool from Bài 8 + JobSystem header only project.

### Level 4 — Challenge (~2)

1. Dependency chain A→B→C without blocking main (continuation graph).
2. Per-thread scratch buffer pool (arena) sketch.

### Level 5 — Expert

Compare your JobSystem API to enkiTS / Unreal TaskGraph docs — 1 page trade-offs.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.2 Fork-join

Use `remaining=4`, each job decrements, last runs `continuation` printing "done once".

### L3.1 Chunks

```cpp
constexpr int chunks = 16;
std::vector<int> data(16000);
js.run_parallel(chunks, [&](std::size_t c) {
    for (int i = c * 1000; i < (c+1)*1000; ++i) data[i]++;
}, [&]{ /* barrier */ });
```

Ensure disjoint ranges — no race.

### L4.1 Chain

Job B scheduled only in A's continuation; C in B's — serial stages, parallel within stage optional.

**Complexity:** O(jobs + schedule overhead).

**Better version:** work-stealing library production; custom only with measured need.

</details>

## Debugging Challenge

Random entity positions wrong under parallel update — same index written twice overlap ranges.

1. Bug class? 2. TSan? 3. Fix partition. 4. Engine lesson? 5. Server analog?

<details>
<summary>SPOILER — Debugging</summary>

1. Data race / wrong chunk bounds.
2. TSan if concurrent write same index.
3. `[c*size, (c+1)*size)` half-open verify.
4. SoA + chunk ownership.
5. Two zones modifying same global — shard or lock global state.

</details>

## Quiz

1. Job vs thread?
2. Fork-join use?
3. Engine frame barrier why?
4. Server zone shard?
5. Oversubscription?

## Homework

1. Build JobSystem + demo 16-chunk simulation CMake project.
2. Write 1-page design: your dream MMORPG server tick + job layout (Capstone preview).
3. Read one engine blog job system — 5 bullets.

## What You Should Remember

- **One pool, many jobs** — không thread spam.
- **Barriers** between pipeline stages (sim → render, tick → broadcast).
- **Data partition** = correctness + perf (cache).
- Engine **parallel-for** + server **shard** cùng pattern.
- Phase 14/15 mở rộng ECS + authoritative networking — nền tảng là Bài 8–9.

## Next Lesson

**Review Phase 9** — mở `curriculum/phase09-concurrency/review.md`.
