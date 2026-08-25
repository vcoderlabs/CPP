# Bài 5 — Memory Ordering: relaxed, acquire, release (đủ để không nguy hiểm)

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

1. Giải thích **happens-before** ở mức engineer: release store → acquire load sync data.
2. Dùng `memory_order_relaxed`, `acquire`, `release`, `acq_rel` đúng chỗ — **không** lạm dụng `seq_cst` mù quáng cũng **không** relaxed sai chỗ.
3. Implement **release-acquire handoff**: publish data qua pointer/flag an toàn.
4. Nhận diện bug **reordering** khi thiếu sync (compiler + CPU).
5. Cross-platform: memory model C++ abstract; ARM weak vs x86 TSO — code portable với đúng orders.

## Điều kiện tiên quyết

- Bài 9.4: atomics, load/store, CAS.
- Phase 1: compiler optimization concept (preview).

## Khái niệm

C++ memory model định nghĩa **which writes are visible** to which reads across threads.

**Memory orders (dùng thực tế):**

| Order | Ý nghĩa engineer |
|-------|-------------------|
| `relaxed` | Atomicity only — **no** cross-thread ordering |
| `release` | Store — prior writes **không reorder sau** store này (publish) |
| `acquire` | Load — later reads **không reorder trước** load này (subscribe) |
| `acq_rel` | RMW both (fetch_sub on gate) |
| `seq_cst` | Global total order — default, safest, sometimes slower |

**Release-acquire pair:**

```
Thread A (producer)                Thread B (consumer)
  write data payload                  acquire load ready
  release store ready=true     →      sees ready → read payload OK
```

Không có pair → payload có thể visible **sau** flag hoặc reorder bug.

**Relaxed** OK: independent counters (metrics), không publish pointer/data consumed by logic other thread.

## Mental Model

```
        ┌─────────────────────────────────────┐
        │  Thread A ordinary writes to data   │
        └──────────────────┬──────────────────┘
                           │ release
                           ▼
                    atomic flag = true
                           │
                           │ acquire
                           ▼
        ┌─────────────────────────────────────┐
        │  Thread B sees flag → reads data    │
        └─────────────────────────────────────┘
```

Compiler/CPU có thể reorder plain loads/stores **trừ khi** atomics + orders hoặc mutex.

## Syntax

```cpp
#include <atomic>
#include <string>

std::string payload;  // non-atomic data
std::atomic<bool> ready{false};

void producer() {
    payload = "hello";
    ready.store(true, std::memory_order_release);
}

void consumer() {
    while (!ready.load(std::memory_order_acquire)) { }
    // payload read safe after acquire sees true
    use(payload);
}
```

Mutex: lock/unlock có acquire/release semantics tương đương — **default reason mutex works**.

```cpp
counter.fetch_add(1, std::memory_order_relaxed);
stop.store(true, std::memory_order_release);
```

### Platform note

- **x86**: strong TSO — một số bug ẩn trên x86, **lộ** trên ARM/Apple Silicon.
- **Test ARM behavior**: macOS M-series, Linux aarch64 CI.
- VS Code remote/WSL: test Windows + Linux.

Không viết assembly fence thủ công — dùng `std::atomic` orders.

## Example 1 — Beginner

Relaxed counter vs seq_cst (same result often):

```cpp
std::atomic<int> c{0};
c.fetch_add(1, std::memory_order_relaxed);
int v = c.load(std::memory_order_relaxed);
```

Stats only — relaxed fine.

## Example 2 — Real World

Job system publish (engine):

```cpp
struct Job {
    void (*fn)(void*);
    void* ctx;
};

Job job{};
std::atomic<bool> job_ready{false};

void publish_job(Job j) {
    job = j;  // single writer before flag
    job_ready.store(true, std::memory_order_release);
}

Job* try_consume() {
    if (!job_ready.load(std::memory_order_acquire)) return nullptr;
    return &job;
}
```

Single consumer assumption — MPMC cần queue phức tạp hơn (Bài 9).

## Example 3 — Common Mistake

Relaxed on flag publishing data:

```cpp
payload = x;
ready.store(true, std::memory_order_relaxed);  // BUG: no publish sync
```

Acquire thiếu trên consumer:

```cpp
if (ready.load(std::memory_order_relaxed)) use(payload);  // BUG
```

Dùng `volatile` for sync — wrong tool.

## Example 4 — Professional

Reference count release-acquire destroy:

```cpp
void release_ref(std::atomic<int>& rc, Object* o) {
    if (rc.fetch_sub(1, std::memory_order_acq_rel) == 1) {
        delete o;  // no other thread holds ref
    }
}
```

Fence không cần nếu dùng đúng atomic orders.

**Rule thumb:**

- Publish/subscribe flag → release/acquire
- Pure metrics → relaxed
- Unsure → seq_cst (optimize later with proof)

## Common Mistakes

| Mistake | Hậu quả |
|---------|---------|
| Relaxed on synchronization flag | torn / stale payload |
| Data race on non-atomic payload | UB dù flag đúng |
| seq_cst everywhere “for perf worry” | premature — often fine |
| Double-checked locking sai | need atomic + orders + C++11 pattern |
| Assume x86 behavior = portable | ARM breaks |

## Deep Dive

### Happens-before

If A happens-before B, B sees A's effects. Mutex unlock→lock, release→acquire create edges.

### `consume` (deprecated practice)

Don't use `memory_order_consume` — use acquire.

### When mutex beats atomics

Complex invariants + containers — mutex simpler và đủ nhanh.

## Practice

### Level 1 — Basic (~5)

1. Release-acquire flag + int payload — test 1 producer 1 consumer.
2. Relaxed counter 4 threads — same total?
3. Change release→relaxed — try break on ARM (document if x86 only).
4. Identify sync in `lock_guard` + shared int.
5. List 3 cases relaxed OK.

### Level 2 — Understanding (~5)

1. Giải thích release/acquire bằng lời không jargon.
2. Compiler reorder example (comment pseudo-asm).
3. Mutex vs release-acquire equivalence?
4. `acq_rel` on fetch_sub use case?
5. seq_cst khác acquire/release thế nào (informal)?

### Level 3 — Application (~3)

1. Single-slot channel: struct + atomic version.
2. Metrics relaxed + shutdown flag release/acquire.
3. Document memory order choices in thread pool stop flag.

### Level 4 — Challenge (~2)

1. Fix broken double-checked singleton (sketch C++11).
2. SPSC ring: relaxed indices + acquire load item visibility — research pattern.

### Level 5 — Expert

Read litmus test tool (herd7/cat — optional); explain one ARM-only failure.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.1

Producer sets `data`, `flag.store(true, release)`; consumer `while(!flag.load(acquire));`

### L2.3

Mutex unlock = release, lock = acquire — protected writes visible.

### L3.1 Version slot

```cpp
struct Slot { int value; std::atomic<int> ver{0}; };
// writer: write value; ver.store(n+1, release);
// reader: v=ver.load(acquire); read value if v even/odd protocol
```

**Complexity:** same as atomic ops.

**Better version:** use `std::atomic<std::shared_ptr>` C++20 or queue mutex.

</details>

## Debugging Challenge

```cpp
int data = 0;
std::atomic<bool> ok{false};
void w() { data = 42; ok.store(true, std::memory_order_relaxed); }
void r() { while(!ok.load(relaxed)) {} assert(data==42); }
```

1. Bug on ARM? 2. Fix. 3. TSan catch? 4. x86 pass? 5. Lesson?

<details>
<summary>SPOILER — Debugging</summary>

1. Yes — no sync on `data`.
2. release/acquire on `ok`.
3. TSan may not — not race on atomic; logic bug.
4. Often passes on x86 TSO.
5. Always test weak memory or use mutex/seq_cst until proven.

</details>

## Quiz

1. Relaxed đảm bảo gì?
2. Release paired with?
3. Default atomic order?
4. Mutex implicit order?
5. Vì sao test trên ARM quan trọng?

## Homework

1. Implement L1.1 + write order rationale comments.
2. Find one open-source atomic flag — identify orders.
3. Read Williams Ch3 summary — happens-before 1 paragraph.

## What You Should Remember

- **Release-acquire** = publish/subscribe cho non-atomic data (single writer rules).
- **Relaxed** = counters chỉ, không sync logic.
- **seq_cst** default — OK until profile/prove.
- Portable correctness **≠** x86 behavior.
- Khi không chắc → mutex hoặc seq_cst.

## Next Lesson

**Bài 6 — std::future, promise, async**.
