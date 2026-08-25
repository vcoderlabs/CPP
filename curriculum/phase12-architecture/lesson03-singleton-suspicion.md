# Bài 3 — Singleton & Suspicion

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **Singleton classic** và các biến thể (Meyers, lazy, eager).
2. Liệt kê **vấn đề thực tế**: testability, hidden dependency, lifetime order, threading.
3. Biết **thay thế** bằng dependency injection, service locator (cẩn thận), context object.
4. Implement **thread-safe Meyers Singleton** đúng C++11+ và hiểu vì sao vẫn có thể là smell.
5. Phân biệt **true global state** vs **single instance by design** (logger, hardware).

## Điều kiện tiên quyết

- Phase 3: static storage duration, RAII.
- Phase 9: mutex, static local init thread-safety (C++11).
- Phase 11: static initialization order fiasco.
- VS Code + Clang/GCC/MSVC, C++17+.

## Khái niệm

**Singleton** đảm bảo class chỉ có **một instance** và cung cấp **global access point**.

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst; // Meyers — C++11 thread-safe init
        return inst;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};
```

**Suspicion (Iglberger, community):** Singleton thường là **global variable đội lốt** — che giấu coupling, khó test, khó mock.

| Vấn đề | Hậu quả |
|--------|---------|
| Hidden dependency | Hàm gọi `Config::instance()` — không thấy trong signature |
| Test isolation | Test A ảnh hưởng Test B qua global |
| Init order | Static Singleton cross-TU — UB risk |
| Concurrency | Lazy init pre-C++11 cần double-checked locking (fragile) |

## Mental Model

```
                    ┌─────────────────┐
  mọi module ──────▶│ Config::instance│───▶ static Config (BSS/data)
                    └─────────────────┘
                           │
                     hidden edge in dependency graph
```

**Better mental model:**

```
main() ──▶ ServiceContainer ──▶ Config& passed to components ctor
                │
                └── test injects MockConfig
```

## Syntax

### Meyers Singleton (preferred nếu bắt buộc Singleton)

```cpp
static Logger& instance() {
    static Logger logger; // init once, thread-safe C++11
    return logger;
}
```

### Deleted copy/move

```cpp
Logger(const Logger&) = delete;
Logger& operator=(const Logger&) = delete;
Logger(Logger&&) = delete;
```

### Alternative: namespace + function

```cpp
namespace app {
    Config& config(); // defined in .cpp — hide static inside
}
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

class Counter {
public:
    static Counter& get() {
        static Counter c;
        return c;
    }
    void inc() { ++n_; }
    int value() const { return n_; }
    Counter(const Counter&) = delete;
private:
    Counter() = default;
    int n_{0};
};

int main() {
    Counter::get().inc();
    Counter::get().inc();
    std::cout << Counter::get().value() << '\n'; // 2
}
```

## Ví dụ 2 — Real World

Engine ** không** dùng Singleton cho mọi thứ — `RenderContext` inject vào systems:

```cpp
class RenderSystem {
public:
    explicit RenderSystem(IRenderDevice& device) : device_{device} {}
    void draw(const World& w) { /* use device_ */ }
private:
    IRenderDevice& device_;
};

// main
RenderDevice device;
RenderSystem render{device};
```

Chỉ **hardware/OS wrapper** (optional) có thể single instance: windowing API.

## Ví dụ 3 — Common Mistake

**Sai:** Singleton destructor phụ thuộc Singleton khác — static destruction order UB.

```cpp
// TU1
FileLog& FileLog::instance() { static FileLog f; return f; }
// TU2 — dtor FileLog gọi Config::instance() đã destroyed
```

**Compiler:** không báo — **crash exit**.

**Fix:** tránh work trong static dtor; dùng `atexit` hoặc explicit shutdown `app::shutdown()`.

## Ví dụ 4 — Professional

Test với DI:

```cpp
struct ITime { virtual std::chrono::nanoseconds now() = 0; };
struct FakeTime : ITime { /* fixed clock */ };

class GameLoop {
public:
    explicit GameLoop(ITime& clock) : clock_{clock} {}
private:
    ITime& clock_;
};

TEST(GameLoop, tick) {
    FakeTime fake;
    GameLoop loop{fake};
    // deterministic
}
```

## Common Mistakes

1. Coi Singleton = **free global** everywhere.
2. **Double-checked locking** tự viết pre-C++11.
3. Singleton **implements interface** nhưng không inject interface.
4. **Reset** Singleton giữa tests — hack fragile.
5. Multithread **lazy** không Meyers.

## Deep Dive

### Service Locator

`ServiceLocator::get<ILogger>()` — vẫn global, nhưng type-keyed; test có thể register mock. Vẫn hidden dependency nếu lạm dụng.

### Monostate vs Singleton

Monostate: mọi instance share static data — hiếm, confusing.

## Practice

### Level 1 — Basic (~5)

**L1.1** Meyers Singleton init thread-safe từ C++ version nào?

**L1.2** Tại sao delete copy ctor?

**L1.3** `get()` trả reference vs pointer?

**L1.4** Hidden dependency là gì?

**L1.5** Static local nằm segment nào (data/BSS)?

### Level 2 — Understanding (~5)

**L2.1** 3 lý do Singleton khó unit test.

**L2.2** Static initialization order fiasco — ví dụ 2 TU.

**L2.3** DI thay Singleton — trade-off boilerplate?

**L2.4** Khi Singleton **chấp nhận được**?

**L2.5** Service Locator vs DI?

### Level 3 — Application (~3)

**L3.1** Refactor `Game::instance().update()` → inject `Game&` / components.

**L3.2** Logger: interface + inject vs Singleton — chọn và justify.

**L3.3** Test hai case với FakeClock inject.

### Level 4 — Challenge (~2)

**L4.1** Singleton lazy trên heap + `once_flag` — so với Meyers.

**L4.2** Plugin DLL unload — Singleton static trong DLL danger.

### Level 5 — Expert Challenge

**L5.1** Thiết kế `AppContext` struct chứa services — pass const ref qua systems (ECS-style).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
C++11 — magic statics initialization thread-safe.

### L2.1
(1) Shared state tests. (2) Khó reset. (3) Order-dependent.

### L3.1
`class Game { void update(Input&, Render&); };` — no static.

### L4.1
Meyers đơn giản hơn; heap + once_flag cho control destroy timing (hiếm cần).

**Better version:** No Singleton — `main` owns `AppServices`, pass references.

</details>

## Debugging Challenge

Unit test pass alone, fail full suite — shared `Config::instance()` state.

1. Root cause? 2. Fix không dùng Singleton reset hack?

<details>
<summary>SPOILER — Debugging</summary>

1. Test order — global state leak.
2. Inject `Config` per test fixture hoặc `AppContext` fresh mỗi test.

</details>

## Quiz

1. Meyers Singleton thread-safe vì sao?
2. Hidden dependency example?
3. Init order fiasco?
4. Thay Singleton bằng gì cho test?
5. Khi nào global OK?

## Homework

1. Viết test fail vì Singleton — rồi refactor DI pass.
2. Liệt kê 5 Singleton trong codebase OSS (engine) — đánh giá có cần?
3. Đọc Meyers Effective C++ Item 4 — tóm tắt.

## What You Should Remember

- Singleton = **global state** — default suspicious.
- **Meyers** nếu bắt buộc; prefer **inject interface**.
- **Test** cần replace dependencies — Singleton fights this.
- Static **dtor order** — crash silent at exit.
- Engine pro: **`AppContext` / service bag**, not `X::instance()` everywhere.

## Next Lesson

**Bài 4 — Observer:** event dispatch, decoupling publisher/subscriber.
