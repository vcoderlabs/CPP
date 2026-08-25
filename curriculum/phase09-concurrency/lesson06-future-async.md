# Bài 6 — std::future, std::promise & std::async

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★☆

## Mục tiêu học tập

1. Dùng `std::async` + `std::future` để chạy task và lấy kết quả async.
2. Nối thread hand-built với `std::promise`/`std::future` cho one-shot signal + value.
3. Hiểu launch policy: `async`, `deferred`, `async|deferred` (default).
4. Tránh `.get()` deadlock, future không valid, và fire-and-forget `async` without store future.
5. Cross-platform: `std::async` implementation khác nhau (thread pool vs new thread) — behavior portable, perf không.

## Điều kiện tiên quyết

- Bài 9.1–9.5: threads, mutex, atomics preview.
- Phase 5: move semantics (`future` move-only).
- Phase 8: lambdas, `std::packaged_task`.

## Khái niệm

**Future** = handle tới kết quả **sẽ có sau** (shared state async). **Promise** = producer end ghi value/exception vào shared state.

```
promise.set_value(x)  ──► shared state ◄──  future.get() → x
```

`std::async(f, args...)` → `std::future<Ret>`:

| Policy | Behavior |
|--------|----------|
| `launch::async` | New thread (typical) |
| `launch::deferred` | Lazy — chạy khi `.get()` / `.wait()` trên cùng thread |
| default | Implementation chọn async **hoặc** deferred |

**Khác thread pool:** `async` tiện cho ít task; không thay engine job system (Bài 8–9).

Platform: MSVC/GCC/Clang đều có `<future>`; link thread như Bài 1.

## Mental Model

```
main                          async task
  │                              │
  ├── async(square, 6) ─────────►│ compute 36
  │   future<int> f              │
  ├── f.get() blocks ────────────┘ returns 36
  └── continue
```

Promise/future manual:

```
worker thread: promise.set_value(result)
main:        future.get() unblocks
```

## Syntax

```cpp
#include <future>
#include <iostream>

int square(int x) { return x * x; }

int main() {
    std::future<int> f = std::async(std::launch::async, square, 6);
    std::cout << f.get() << '\n';  // 36
}
```

Promise:

```cpp
std::promise<int> p;
std::future<int> f = p.get_future();
std::thread t{[&p] { p.set_value(42); }};
std::cout << f.get() << '\n';
t.join();
```

Exception propagation:

```cpp
p.set_exception(std::make_exception_ptr(std::runtime_error("fail")));
// f.get() rethrows
```

`wait_for` / `wait_until`:

```cpp
if (f.wait_for(100ms) == std::future_status::ready) { /* ... */ }
```

### VS Code

Debug: breakpoint trước/sau `get()` — observe thread switch (async policy).

## Example 1 — Beginner

Parallel sum two halves:

```cpp
#include <future>
#include <numeric>
#include <vector>

long long sum_range(const std::vector<int>& v, std::size_t b, std::size_t e) {
    return std::accumulate(v.begin() + b, v.begin() + e, 0LL);
}

int main() {
    std::vector<int> v(1'000'000, 1);
    auto mid = v.size() / 2;
    auto f1 = std::async(std::launch::async, sum_range, std::cref(v), 0, mid);
    auto f2 = std::async(std::launch::async, sum_range, std::cref(v), mid, v.size());
    std::cout << f1.get() + f2.get() << '\n';
}
```

`std::cref` vì `async` copy args.

## Example 2 — Real World

Load texture async (engine):

```cpp
#include <future>
#include <string>

struct Texture { std::string name; /* bytes */ };

Texture load_from_disk(std::string path) {
    return Texture{std::move(path)};
}

void game_loop() {
    auto fut = std::async(std::launch::async, load_from_disk, "hero.png");
    // ... other work ...
    Texture tex = fut.get();  // block if not ready
}
```

Better at scale: job system không block main thread — future cho tooling/occasional tasks.

## Example 3 — Common Mistake

Discard future → destructor may block (async policy):

```cpp
std::async(std::launch::async, long_task);  // BAD: temporary future destroyed → wait
```

Deferred surprise:

```cpp
auto f = std::async(std::launch::deferred, heavy);
// heavy chưa chạy until get()
```

Deadlock: `get()` trong thread pool thread waiting chính nó (deferred on same thread).

Multiple `get()`:

```cpp
int x = f.get();
int y = f.get();  // ERROR: future consumed
```

## Example 4 — Professional

`std::packaged_task` + thread pool queue:

```cpp
#include <future>
#include <thread>

int work(int x) { return x * 2; }

int main() {
    std::packaged_task<int(int)> task{work};
    std::future<int> result = task.get_future();
    std::thread t{std::move(task), 21};
    t.join();
    std::cout << result.get() << '\n';
}
```

`shared_future` — multiple gets (read-only result).

Server: RPC handler return `future<Response>` — compose async pipeline (Phase 10 networking).

## Common Mistakes

| Mistake | Hậu quả |
|---------|---------|
| Ignore returned `future` from `async` | Block destructor / lost errors |
| Assume async always parallel | Implementation deferred |
| Capture refs invalid in async args | UB |
| `promise` destroyed before set | broken_future |
| Nested `get()` same thread deferred | deadlock |

## Deep Dive

### Shared state lifetime

`future`/`promise` reference counted state — move-only.

### vs thread + mutex result

Future = structured channel one-shot; less boilerplate than CV + box.

### `std::async` thread explosion

N tasks `async` → N threads possible — use pool (Bài 8).

## Practice

### Level 1 — Basic (~5)

1. `async` square number, print `get()`.
2. Promise/future pass string worker→main.
3. Exception through future try/catch.
4. `wait_for` timeout demo.
5. `launch::deferred` observe lazy run.

### Level 2 — Understanding (~5)

1. Future move-only why?
2. Destructor temporary async future?
3. `shared_future` when?
4. packaged_task vs async?
5. deferred deadlock scenario?

### Level 3 — Application (~3)

1. Parallel merge sort one level (2 async halves).
2. Timed load: `wait_for` fallback default texture.
3. Chain: async A → pass result to async B (manual get then async).

### Level 4 — Challenge (~2)

1. Batch `vector<future<T>>` wait all (use `when_all` sketch C++20 or loop).
2. Cancel không chuẩn — sketch atomic flag + abandon future.

### Level 5 — Expert

Compare `async` perf vs thread pool 1000 tasks — chart.

## SPOILER — Solutions

<details>
<summary>Solutions</summary>

### L1.3

```cpp
std::promise<void> p;
auto f = p.get_future();
std::thread t{[&]{ try { throw std::runtime_error("x"); } catch(...) { p.set_exception(std::current_exception()); }}};
try { f.get(); } catch(const std::exception& e) { /* ok */ }
t.join();
```

### L3.1

Split vector, two async sorts, merge sorted halves — O(n log n) one level.

### L4.1 Wait all

```cpp
for (auto& fu : futures) fu.get();
```

**Complexity:** get blocks O(task time).

**Better version:** C++20 `std::jthread` + stop; executors proposal — use pool.

</details>

## Debugging Challenge

```cpp
void run() {
    std::async(std::launch::async, []{ /* 30s */ });
}
```

1. Bug? 2. Which line? 3. Fix. 4. Exception if task throws? 5. Alternative?

<details>
<summary>SPOILER — Debugging</summary>

1. Temporary future destroyed at `;` — blocks in destructor.
2. End of statement — not stored.
3. `auto f = std::async(...);` then use or join via get.
4. std::terminate if exception not retrieved (implementation) — store future and get.
5. thread + promise or pool submit.

</details>

## Quiz

1. `promise` vs `future` role?
2. Default launch policy?
3. `get()` second time?
4. Exception path?
5. Why not 1000× async in loop?

## Homework

1. L3.1 parallel sum 8 chunks futures.
2. Measure deferred vs async startup.
3. Read cppreference `std::async` — note implementation freedom.

## What You Should Remember

- **Store** future from `async`.
- Specify `launch::async` nếu cần parallelism thật.
- Promise/future = one-shot channel + exceptions.
- `packaged_task` bridges callable → future.
- Scale → **thread pool**, not raw async spam.

## Next Lesson

**Bài 7 — Race conditions & deadlocks + ThreadSanitizer**.
