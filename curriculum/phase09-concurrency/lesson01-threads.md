# Bài 1 — Threads: tạo, join, detach & vì sao raw thread khó quản lý

> Phase 9 · Concurrency & Parallelism · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Tạo thread bằng `std::thread`, truyền callable + arguments đúng cách (value/move, không dangling).
2. Phân biệt **join** (chờ kết thúc) vs **detach** (tách khỏi `std::thread`, thread chạy nền).
3. Giải thích thread object **move-only**, destructor gọi `std::terminate` nếu vẫn **joinable**.
4. Nhận ra **data race** khi nhiều thread ghi/chia sẻ state không đồng bộ (preview — Bài 2+).
5. Cấu hình VS Code + compiler flags cơ bản cho multithread trên **Windows / macOS / Linux**.

## Điều kiện tiên quyết

- Phase 3: RAII, scope/lifetime, stack vs heap.
- Phase 5: move semantics, value category (truyền vào thread).
- Phase 8: lambdas, callable objects.
- Toolchain: C++17+, `<thread>`, linker thread support (xem bên dưới).

## Khái niệm

**Process** = một chương trình đang chạy (address space riêng). **Thread** = luồng thực thi **trong cùng process**, chia sẻ heap và global/static; mỗi thread có **stack riêng**.

`std::thread` (C++11) là RAII wrapper quanh OS thread:

| OS | Implementation phía dưới `std::thread` |
|----|----------------------------------------|
| **Linux / macOS** | **pthreads** (`pthread_create`) |
| **Windows (MSVC, MinGW)** | **Win32 threads** (`CreateThread` / `_beginthreadex`) — **không** phải pthread trừ khi bạn link pthread riêng |

→ Portable code: chỉ dùng `std::thread`, không gọi pthread/Win32 trực tiếp trừ khi interop hệ thống.

**Joinable thread**: object `std::thread` gắn với một OS thread đang/ sắp chạy. Phải **join** hoặc **detach** trước khi destroy — nếu không → `std::terminate()`.

## Mental Model

```
main thread                         worker thread
─────────────                       ───────────────
stack: main locals                  stack: worker locals
     │                                    │
     ├─ std::thread t{worker}; ──────────►│ chạy worker()
     │                                    │
     ├─ shared heap ◄───────────────────┤ (CẨN THẬN: race nếu không lock)
     │   global/static                   │
     t.join();  ◄── block until done ────┘ worker return → joinable cleared
```

### Join vs Detach

```
join():   main ──[wait]──────────────► worker ends → tiếp tục main
detach(): main ── không chờ ──► worker chạy nền; KHÔNG được join lại
          phải đảm bảo worker không dùng ref đến stack main sau khi main thoát
```

## Syntax

```cpp
#include <thread>
#include <iostream>

void worker(int id) { std::cout << "tid=" << id << '\n'; }

int main() {
    std::thread t{worker, 42};   // copy/move args vào thread stack
    t.join();                    // hoặc t.detach();
    return 0;
}
```

Lambda:

```cpp
std::thread t{[&]() { /* capture cẩn thận */ }};
```

### Linker / compile (cross-platform)

| OS | Compiler | Compile + link |
|----|----------|----------------|
| **macOS / Linux** | Clang/GCC | `clang++ -std=c++17 -pthread main.cpp -o app` |
| **Windows MSVC** | `cl` | `/std:c++17` — CRT thread support tích hợp |
| **Windows MinGW-w64** | g++ | `-pthread` hoặc `-lpthread` tùy distro |

**VS Code** (`tasks.json` snippet):

```json
{
  "label": "build threads",
  "type": "shell",
  "command": "clang++",
  "args": ["-std=c++17", "-g", "-pthread", "${file}", "-o", "${fileDirname}/${fileBasenameNoExtension}"],
  "group": "build"
}
```

Windows MSVC: dùng `"cl"` với `/EHsc /std:c++17`. MinGW: thêm `-pthread`.

### `hardware_concurrency`

```cpp
unsigned n = std::thread::hardware_concurrency(); // gợi ý số worker; 0 = unknown
```

## Example 1 — Beginner

In ID từ hai thread (chưa đồng bộ stdout — output có thể lẫn):

```cpp
#include <iostream>
#include <thread>

void say(const char* tag) {
    for (int i = 0; i < 3; ++i)
        std::cout << tag << ' ' << i << '\n';
}

int main() {
    std::thread a{say, "A"};
    std::thread b{say, "B"};
    a.join();
    b.join();
}
```

**Compiler:** copy `tag` pointer — OK vì string literal sống suốt program. **Runtime:** `std::cout` không thread-safe cho interleaved lines without sync.

## Example 2 — Real World

Background load asset (engine/server pattern preview):

```cpp
#include <thread>
#include <vector>
#include <string>
#include <iostream>

struct Asset { std::string path; /* ... */ };

void load_asset(Asset& out, std::string path) {
    out.path = std::move(path);
    // simulate IO...
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
}

int main() {
    Asset a, b;
    std::thread t1{load_asset, std::ref(a), "mesh.glb"};
    std::thread t2{load_asset, std::ref(b), "tex.png"};
    t1.join();
    t2.join();
    std::cout << a.path << ' ' << b.path << '\n';
}
```

`std::ref` bọc reference để `std::thread` không copy `Asset` — **lifetime** `a`,`b` phải vượt quá join.

## Example 3 — Common Mistake

```cpp
#include <thread>

void work(int& x) { x = 99; }

int main() {
    int v = 0;
    std::thread t{work, v};  // ERROR: std::thread decay copy → int, not int&
    t.join();
}
```

**Sai:** arguments bind như `std::bind` — lvalue copy. **Fix:** `std::ref(v)`.

**Detach + dangling:**

```cpp
void bad() {
    int local = 1;
    std::thread t{[&local]{ local++; }};
    t.detach();
} // local destroyed — UB nếu thread còn chạy
```

**Compiler:** có thể không báo. **Runtime:** UB, TSan/ASan có thể bắt (Bài 7).

## Example 4 — Professional

Thread-per-task anti-pattern vs giới hạn (preview pool Bài 8):

```cpp
#include <thread>
#include <vector>
#include <functional>
#include <iostream>

int main() {
    const unsigned workers = std::thread::hardware_concurrency();
    std::vector<std::thread> pool;
    pool.reserve(workers);

    for (unsigned i = 0; i < workers; ++i) {
        pool.emplace_back([i] {
            // unit of work placeholder
            std::cout << "worker " << i << '\n';
        });
    }
    for (auto& t : pool) t.join();
}
```

**Professional rule:** spawn/join hàng nghìn thread/giây = overhead lớn (kernel scheduling, stack ~MB/thread). Engine/server dùng **thread pool + job queue** (Bài 8–9).

Move thread:

```cpp
std::thread t1{task};
std::thread t2 = std::move(t1); // t1 không còn joinable
t2.join();
```

## Common Mistakes

| Lỗi | Hậu quả |
|-----|---------|
| Quên join/detach | `std::terminate` khi destroy |
| Detach + capture reference to stack | UB |
| Truyền `T&` không qua `std::ref` | Compile error hoặc copy silent |
| Shared counter `++` không atomic/mutex | Data race (UB) |
| `join()` trên chính thread hiện tại | Deadlock (hiếm nhưng có API check) |

## Deep Dive

### `std::thread` destructor

Nếu `joinable() == true` → `std::terminate()`. **Không** auto-join (khác một số API khác). Lý do: buộc programmer chọn join vs detach có ý thức.

### Argument forwarding

`std::thread` dùng decay-copy vào internal storage, rồi invoke với `std::invoke`. Perfect forwarding không áp dụng trực tiếp cho args — dùng `std::ref`/`std::cref` cho reference.

### Platform note Windows

MSVC `std::thread` map Win32 thread ID; `get_id()` hashable nhưng không phải OS tid trực tiếp. Debug multithread: VS Code + **C/C++** extension, breakpoint per-thread (LLDB/GDB/VS debugger).

## Practice

### Level 1 — Basic (~5)

1. Tạo 1 thread in `std::this_thread::get_id()`.
2. Join 3 thread, mỗi thread sleep 100ms rồi in số thứ tự.
3. Dùng lambda capture by value `int n`; in `n` trong thread.
4. In `hardware_concurrency()` trên máy bạn.
5. Move `std::thread` sang vector, join tất cả.

### Level 2 — Understanding (~5)

1. Giải thích vì sao `std::thread t;` (default) không joinable.
2. Viết code **compile fail** khi truyền non-const ref không qua `std::ref`.
3. So sánh join vs detach cho task nền 10 phút — khi nào detach hợp lệ?
4. Vẽ stack diagram: main + 2 worker, biến shared trên heap.
5. Tại sao `std::cout <<` từ 2 thread có thể ra ký tự xen kẽ?

### Level 3 — Application (~3)

1. Parallel tính tổng `vector<int>` chia chunk (chưa cần đúng 100% — chấp nhận race để so sánh TSan sau).
2. Loader: 4 thread load 4 file path string, ghi vào `vector<string>` qua index (preview race).
3. Benchmark: 1000× `thread{[]{}.join()}` vs 1 thread loop — ghi nhận thời gian.

### Level 4 — Challenge (~2)

1. Wrapper `JoinGuard` RAII join-on-destruct (không copy).
2. `scoped_thread` (C++20 `std::jthread` preview): implement tương tự với stop token stub.

### Level 5 — Expert Challenge

Thiết kế API `run_on_threads(Fn, count, args...)` type-safe, document lifetime requirements.

## SPOILER — Solutions

<details>
<summary>L1–L5 Solutions (click to reveal)</summary>

### L1.1

```cpp
#include <iostream>
#include <thread>
int main() {
    std::thread t{[] { std::cout << std::this_thread::get_id() << '\n'; }};
    t.join();
}
```

### L1.2

```cpp
#include <chrono>
#include <iostream>
#include <thread>
void work(int i) {
    using namespace std::chrono_literals;
    std::this_thread::sleep_for(100ms);
    std::cout << i << '\n';
}
int main() {
    std::thread t0{work, 0};
    std::thread t1{work, 1};
    std::thread t2{work, 2};
    t0.join(); t1.join(); t2.join();
}
```

### L1.3–L1.5

Capture by value: `[n]{...}`; `hardware_concurrency()` in trực tiếp; vector emplace_back + move join loop.

### L2.1

Default `std::thread` = no associated OS thread → `joinable() == false`.

### L2.2

`void f(int&); std::thread t{f, x};` → `int` decay copy, không match `int&`.

### L2.3

Detach OK nếu process sống đủ lâu **và** không capture stack của caller đã destroy; server daemon thường join shutdown thay vì detach mù.

### L3.1 (race version — học TSan)

Chia range, mỗi thread cộng partial vào `long long sum` shared → race. Fix ở Bài 2/4.

### L4.1 JoinGuard

```cpp
struct JoinGuard {
    std::thread t;
    explicit JoinGuard(std::thread th) : t(std::move(th)) {}
    ~JoinGuard() { if (t.joinable()) t.join(); }
    JoinGuard(const JoinGuard&) = delete;
    JoinGuard& operator=(const JoinGuard&) = delete;
};
```

**Complexity:** thread create O(1) kernel call; join blocks O(worker time).

**Better version:** C++20 `std::jthread` + `std::stop_token`.

</details>

## Debugging Challenge

```cpp
#include <thread>

int main() {
    std::thread t{[] { /* long work */ }};
    return 0;  // bug?
}
```

1. **Find:** Lỗi gì khi `main` return?
2. **Explain:** Destructor `std::thread`.
3. **Fix:** join hoặc detach trước return.
4. **Why:** terminate vs leak thread?
5. **Sanitizer:** TSan có liên quan không?

<details>
<summary>SPOILER — Debugging</summary>

1. `std::terminate` — thread vẫn joinable.
2. `~std::thread()` gọi terminate nếu joinable.
3. `t.join();` trước return (hoặc RAII guard).
4. Không leak OS thread nhưng chương trình abort — fail-fast by design.
5. TSan không bắt terminate này; đây là logic API.

</details>

## Quiz

1. `std::thread` trên Linux dùng API gì phía dưới?
2. Joinable nghĩa là gì?
3. Vì sao cần `std::ref`?
4. Detach khi nào nguy hiểm?
5. `hardware_concurrency()` trả 0 nghĩa là gì?

## Homework

1. Viết chương trình join  N thread, N = `hardware_concurrency()`, mỗi thread tính partial sum.
2. Ghi compile line đúng OS của bạn (copy từ terminal).
3. Đọc cppreference `std::thread` — ghi 3 điểm về move-only.

## What You Should Remember

- Thread chia sẻ heap/global; stack riêng → **lifetime + sync** là trọng tâm.
- Luôn **join hoặc detach** trước destroy; prefer **join** + RAII.
- Args vào thread = **copy/decay** trừ khi `std::ref`.
- Raw thread không scale — chuẩn bị pool/job system.
- Windows = Win32 threads; POSIX = pthreads — **ẩn sau** `std::thread`.

## Next Lesson

**Bài 2 — Mutex & lock guards**.
