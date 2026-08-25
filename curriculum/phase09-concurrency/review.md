# Review Phase 9 — Concurrency & Parallelism

> Phase 9 · Concurrency & Parallelism · Checkpoint trước Networking (Phase 10)

## Mục tiêu review

Review này kiểm tra xem bạn đã:

- tạo và quản lý thread đúng (join/detach, lifetime args)
- đồng bộ shared state bằng mutex/RAII locks và condition variables
- dùng atomics + memory order **đủ an toàn**, không relaxed mù quáng
- dùng future/promise/async có ý thức giới hạn
- chẩn đoán race/deadlock với TSan (hoặc path tương đương trên Windows)
- implement thread pool và hiểu job system cho engine/server

**Không có lời giải trong file này.** Chỉ mở solutions khi bạn yêu cầu riêng sau (hoặc xem SPOILER trong từng lesson).

## Checkpoint Gate (Phase 9)

Theo `ROADMAP.md`, output phase: thread pool hoạt động, chẩn đoán race/deadlock, atomics đơn giản đúng.

Rubric tự chấm:

```text
90–100% -> Continue to Phase 10 (Networking)
75–89%  -> Review weak topics (CV, memory order, TSan), then continue
60–74%  -> Stop — làm lại pool + producer/consumer + TSan labs
<60%    -> Repeat Phase 9 lessons
```

Năm nhóm năng lực:

1. Thread lifecycle & argument/lifetime rules
2. Mutex/CV & producer/consumer correctness
3. Atomics & release/acquire reasoning
4. Futures/async + TSan workflow
5. Thread pool + job system design for engine/server

## Tóm tắt kiến thức

### 1. Threads (`std::thread`)

- Process vs thread; shared heap/global, stack riêng.
- **Joinable** → phải join hoặc detach; destructor terminate nếu còn joinable.
- Args copy/decay — reference qua `std::ref`.
- Windows: Win32 threads; POSIX: pthreads — ẩn sau `std::thread`.
- Raw thread không scale → pool.

### 2. Mutex & locks

- Data race = UB; mutex + RAII (`lock_guard`, `unique_lock`, `scoped_lock`).
- `unique_lock` cho CV, try/timed, unlock sớm.
- `scoped_lock` multi-mutex deadlock-safe.
- Critical section nhỏ; không return ref sau unlock.

### 3. Condition variables

- Luôn `wait(lock, predicate)` — spurious wakeup.
- Producer/consumer bounded queue: `not_empty` / `not_full`.
- Shutdown: `done` flag + `notify_all`.
- Notify sau state change (thường sau unlock).

### 4. Atomics

- `fetch_*`, `operator++`, CAS — không `x = x + 1` trên atomic.
- Một atomic ≠ invariant nhiều field → mutex.
- Relaxed cho metrics; release/acquire cho publish/subscribe flag.

### 5. Memory ordering (just enough)

- **relaxed**: atomicity only
- **release** store + **acquire** load = handoff non-atomic payload (single-writer rules)
- **seq_cst** default — OK khi chưa chắc
- Test ARM/weak memory — x86 có thể che bug

### 6. Future / async / promise

- Store future từ `async`; policy `launch::async` nếu cần song song thật.
- Promise/future one-shot + exception propagation.
- `packaged_task` + pool submit → future.
- Không spam `async` 1000 task.

### 7. Races, deadlocks, TSan

- Data race (UB) vs race condition logic (TOCTOU).
- Deadlock: lock cycle — fix order / `scoped_lock`.
- TSan: `-fsanitize=thread -pthread` (Clang/GCC); Windows native → WSL/Clang-cl.
- TSan clean ≠ logic đúng.

### 8. Thread pool

- N workers, job queue, mutex + CV, graceful shutdown.
- Exception trong worker — catch/log.
- Submit + optional future API.

### 9. Job system

- Jobs not threads; fork-join; frame/tick barriers.
- Engine: parallel chunks; server: zone shards.
- Tránh oversubscription; IO thread tách compute pool.

## Mental models cần nhớ

### Thread lifecycle

```text
std::thread t{fn};
// MUST join() or detach() before ~t
// args: copy unless std::ref
```

### Mutex RAII

```text
lock_guard  -> simple scope lock
unique_lock -> wait, defer, unlock early
scoped_lock -> multiple mutexes, no deadlock order bug
```

### Condition variable

```text
while (!predicate) wait;
// never if (!pred) wait once
```

### Release-acquire publish

```text
write data
release store ready=true
--- other thread ---
acquire load ready
read data  // safe
```

### Pool vs job

```text
Pool     = workers + queue of tasks
Job sys  = scheduling + dependencies + frame barriers + data partitions
```

## Tóm tắt cú pháp quan trọng

```cpp
#include <thread>
#include <mutex>
#include <condition_variable>
#include <atomic>
#include <future>

std::thread t{worker, std::ref(state)};
t.join();

std::mutex m;
std::lock_guard lk{m};
std::unique_lock ul{m};
std::scoped_lock sl{m1, m2};

std::condition_variable cv;
cv.wait(ul, [&]{ return ready; });
cv.notify_one();

std::atomic<int> c{0};
c.fetch_add(1, std::memory_order_relaxed);
flag.store(true, std::memory_order_release);
while (!flag.load(std::memory_order_acquire)) {}

auto f = std::async(std::launch::async, task, args...);
int r = f.get();

std::promise<int> p;
auto fut = p.get_future();
p.set_value(42);
```

### Toolchain (cross-platform)

| OS | Compile gợi ý |
|----|----------------|
| macOS/Linux | `clang++ -std=c++17 -g -pthread -fsanitize=thread ...` |
| Windows MSVC | `/std:c++17` — TSan: WSL2 + Clang |
| Windows MinGW | `-pthread` + Clang TSan nếu có |

VS Code: `tasks.json` build thường + build TSan riêng.

## Những lỗi hay gặp nhất

1. Quên join → `std::terminate`.
2. Detach + capture reference stack caller.
3. `if (!pred) cv.wait` thay vì predicate loop.
4. Data race counter — quên mutex/atomic.
5. `x = x + 1` trên `atomic` tưởng đủ.
6. Relaxed flag publish payload — bug ARM.
7. Discard temporary `std::async` future.
8. Deadlock hai mutex thứ tự ngược.
9. Thread pool shutdown hang — sai wait predicate.
10. 100 threads thay vì pool — oversubscription.

## 20 câu hỏi khái niệm

1. Vì sao `std::thread` destructor gọi `terminate` nếu joinable?
2. `std::ref` giải quyết vấn đề gì khi truyền argument vào thread?
3. Phân biệt join và detach — khi nào detach hợp lệ?
4. Data race theo C++ standard là gì?
5. Vì sao `lock_guard` không dùng với `condition_variable::wait`?
6. Spurious wakeup là gì và xử lý thế nào?
7. Bounded producer/consumer cần mấy condition variable và vì sao?
8. Khi nào `notify_all` bắt buộc?
9. Vì sao `atomic<int> x; x = x + 1` vẫn có thể race?
10. Relaxed vs acquire/release — use case mỗi loại?
11. Release-acquire pair bảo vệ non-atomic data thế nào?
12. Vì sao test trên x86 không đủ cho portable lock-free?
13. Default memory order của atomic operations?
14. `std::async` default policy implementation freedom nghĩa là gì?
15. Vì sao không nên bỏ qua future return từ `async`?
16. Promise destroyed trước `set_value` hậu quả gì?
17. TSan phát hiện gì — không phát hiện gì?
18. Cách reproduce/fix deadlock hai mutex?
19. Thread pool shutdown protocol đúng?
20. Job system khác thread pool ở điểm nào cho game frame / server tick?

## 10 bài coding

1. Tạo 4 thread cộng partial sum `vector<int>` — phiên bản **sai** (race), chạy TSan, sửa bằng mutex, sửa lại bằng atomic/local partial + merge.
2. Implement `BlockingQueue<int>` bounded capacity 8: push/pop blocking, shutdown an toàn.
3. Release-acquire: thread A ghi struct (2 field) qua pointer + atomic ready flag; thread B đọc — không dùng mutex.
4. `std::async` parallel merge sort **một level** trên `vector<int>` size 10_000.
5. Promise/future: worker thread tính hash string, main `get()` + bắt exception nếu string rỗng.
6. Reproduce deadlock 2 mutex; fix bằng `scoped_lock`; document timeline.
7. **Thread pool** hoàn chỉnh: `submit(void())`, shutdown, TSan stress 5 giây.
8. Thread pool `submit` template trả `future<Ret>` cho 8 tác vụ tính square.
9. **JobSystem** `run_parallel(count, fn, done)` fork-join in `vector<float>` size 16×1024.
10. Mini server tick sketch: 4 zone parallel update `Player` array disjoint ranges + barrier trước in snapshot.

## 5 bài debugging

1. Quên `join()` trước main return — identify terminate path.
2. `std::thread` capture `[&local]` + `detach` — dangling.
3. Consumer hang sau producer done — missing done flag / notify.
4. `ready.store(relaxed)` + read payload — ARM-visible bug; identify orders.
5. Thread pool destructor hang — wrong CV predicate on shutdown.

## 3 bài challenge

1. Thiết kế + implement CMake project `phase09_pool_demo`: pool + job system + TSan CI script (bash/powershell) — README giải thích build 3 OS.
2. So sánh perf: 1000× `thread+join` vs pool vs job parallel-for — bảng thời gian + phân tích overhead.
3. Thiết kế 1 trang **job graph** cho frame engine (cull → animate → physics) hoặc server tick (AI → regen → broadcast): jobs, barriers, thread ownership, data partitions.

## Final Test

### Phần A — Lý thuyết ngắn

1. Giải thích happens-before giữa mutex unlock/lock và giữa release/acquire trong ≤8 dòng.
2. Tại sao condition variable cần mutex khi wait?
3. Khi nào atomic không thay thế được mutex?
4. Tại sao game server thường tách IO thread và compute pool?
5. Liệt kê bước shutdown thread pool an toàn.

### Phần B — Code reading

Đọc và chỉ ra bug/risk (data race, deadlock, lifetime, memory order):

```cpp
#include <thread>
#include <atomic>

int data = 0;
std::atomic<bool> ok{false};

void producer() {
    data = 42;
    ok.store(true, std::memory_order_relaxed);
}

void consumer() {
    while (!ok.load(std::memory_order_relaxed)) {}
    assert(data == 42);
}

std::mutex m1, m2;
void t1() { std::lock_guard a{m1}; std::lock_guard b{m2}; }
void t2() { std::lock_guard b{m2}; std::lock_guard a{m1}; }
```

Yêu cầu:

- Ít nhất 3 vấn đề độc lập.
- Phân loại: UB / logic / hang / platform-specific.
- Đề xuất hướng sửa (không cần code đầy đủ).

### Phần C — Coding practical

Viết project nhỏ gồm:

1. `ThreadPool` (≥2 workers) + `submit` trả `future`.
2. Parallel tính tổng `vector<int>` qua pool.
3. TSan build clean trên máy bạn (hoặc ghi rõ blocker Windows + WSL plan).

Yêu cầu thêm:

- Graceful shutdown trong destructor.
- Comment memory order nếu dùng atomic flag stop.
- 5 dòng giải thích lifetime captures trong jobs.

### Phần D — Gate reflection

Tự trả lời:

1. Tôi có tự tin viết producer/consumer không lost wakeup?
2. Yếu nhất: mutex, CV, atomics/order, TSan, pool, job design?
3. Sẵn sàng Phase 10 (socket + threaded server dùng pool) chưa?

## Điều kiện qua gate

Chỉ sang Phase 10 khi:

- pool + shutdown + future submit hoạt động
- giải thích được release/acquire handoff
- chạy TSan ít nhất một lần và sửa được report
- phân biệt data race vs logic race
- vẽ được job/barrier cho một frame/tick đơn giản

## Tài liệu ôn nhanh

- Bài 1–2: thread + mutex
- Bài 3: CV producer/consumer
- Bài 4–5: atomic + ordering
- Bài 6: future/async
- Bài 7: TSan
- Bài 8–9: pool + job system

Sách tham chiếu: *C++ Concurrency in Action* (Williams) — đọc song song Phase 9.
