# Bài 13 — Error handling: exceptions vs error codes (intro)

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Phân biệt **error code** (return/`optional`/`expected` preview) vs **exceptions**.
2. Viết **`try`/`catch`/`throw`** cơ bản; hiểu stack unwinding (liên hệ Bài 4).
3. Biết **khi nào** exception phù hợp vs code path lỗi thường xuyên.
4. **`noexcept`**, exception safety cơ bản (preview Phase 3).
5. Không dùng exception cho flow control; luôn có chiến lược khi failure.

## Điều kiện tiên quyết

- Bài 4 (lifetime), Bài 10 (functions), Bài 12 (TU).

## Khái niệm

**Error code:** hàm trả `bool`, `int` code, hoặc `std::optional<T>` — caller **bắt buộc** check.

**Exception:** `throw` tạo object lỗi; runtime tìm handler `catch` — unwinding stack, gọi destructor automatic objects (RAII cleanup — Phase 3).

```
Normal path:  foo → bar → baz → return
Exception:    foo → bar → throw → ~locals → ~locals → catch in main
```

**Guideline curriculum (intro):**
- **Expected failures** thường xuyên (file not found, bad user input) → error code / optional.
- **Exceptional** / không thể local handle (constructor fail, invariant broken) → exception.
- Game loop hot path / embedded realtime — thường **tránh** exception (profile Phase 13).

## Mental Model

```cpp
bool parse_port(const std::string& s, int& out) {
    if (invalid) return false;   // expected — no throw
    out = value;
    return true;
}

void load_config(const std::string& path) {
    if (!exists)
        throw std::runtime_error("missing config");  // exceptional for this layer
}
```

## Cú pháp

```cpp
#include <stdexcept>
#include <iostream>

double divide(double a, double b) {
    if (b == 0.0)
        throw std::invalid_argument("divide by zero");
    return a / b;
}

int main() {
    try {
        std::cout << divide(1, 0) << '\n';
    } catch (const std::invalid_argument& e) {
        std::cerr << e.what() << '\n';
        return 1;
    }
    return 0;
}
```

Standard exceptions: `<stdexcept>` — `runtime_error`, `logic_error`, `invalid_argument`…

Cross-platform: `-fno-exceptions` trên một số embedded — biết project có bật exceptions.

## Ví dụ 1 — Beginner

Try/catch cơ bản:

```cpp
#include <iostream>
#include <stdexcept>

int main() {
    try {
        throw std::runtime_error("something failed");
    } catch (const std::runtime_error& e) {
        std::cout << "caught: " << e.what() << '\n';
    }
    return 0;
}
```

Catch **by const reference** — tránh slice/copy.

## Ví dụ 2 — Real World

Parse port — error code (expected failure):

```cpp
#include <iostream>
#include <optional>
#include <string_view>

std::optional<int> parse_port(std::string_view text) {
    if (text == "80") return 80;
    if (text == "443") return 443;
    return std::nullopt;
}

int main() {
    if (auto p = parse_port("8080")) {
        std::cout << *p << '\n';
    } else {
        std::cerr << "invalid port\n";
        return 1;
    }
    return 0;
}
```

Server config validation: hàng nghìn lần invalid input → không throw mỗi lần.

## Ví dụ 3 — Common Mistake

Catch `(...)` nuốt mọi lỗi; hoặc throw int:

```cpp
try {
    // ...
} catch (...) {
    // silent — BAD in production
}

throw 42;   // works but non-idiomatic — dùng std::exception hierarchy
```

Throw destructor — **std::terminate** nếu unwinding (Phase 3).

Quên check error code:

```cpp
parse_port(s, port);
use(port);   // BUG if parse failed
```

## Ví dụ 4 — Professional

Layered: low-level code, high-level quyết định throw:

```cpp
#include <fstream>
#include <sstream>
#include <stdexcept>
#include <string>

std::string read_file(const std::string& path) {
    std::ifstream in(path);
    if (!in)
        throw std::runtime_error("cannot open: " + path);
    std::ostringstream ss;
    ss << in.rdbuf();
    return ss.str();
}

int main() {
    try {
        auto cfg = read_file("server.cfg");
        (void)cfg;
    } catch (const std::exception& e) {
        std::cerr << e.what() << '\n';
        return 1;
    }
    return 0;
}
```

RAII: `ifstream` destructor đóng file dù throw.

## Common Mistakes

1. Exception cho control flow (`throw` end loop).
2. Exception trên hot path mỗi frame game.
3. Catch by value — slicing.
4. Destructor throw — terminate.
5. Không document API throw hay không — caller không biết check gì.

## Deep Dive

### Exception guarantees (preview)

Basic / strong / noexcept — Phase 3 khi viết RAII containers.

### `-fno-exceptions`

STL một số path dùng exception (`vector::at`) — project policy phải thống nhất.

### `std::expected` (C++23)

Unified error code + value — Phase 8.

## Practice

### Level 1 — Basic (~5)

1. `throw` runtime_error, catch in main.
2. Return `false` vs throw — khi file missing?
3. `e.what()` returns?
4. Catch `const std::exception&` — why?
5. `return 1` from main on error?

### Level 2 — Understanding (~5)

6. Stack unwinding gọi destructor?
7. `noexcept` meaning preview?
8. `optional` vs exception tradeoff?
9. `new` fail throws `bad_alloc` — catch?
10. Re-throw `throw;` inside catch?

### Level 3 — Application (~3)

11. `parse_int` optional + main check.
12. `read_file` throws; wrapper returns optional string.
13. Document 3 hàm: throws or error code.

### Level 4 — Challenge (~2)

14. Constructor cannot return error code — how fail?
15. Game tick: validate input error code design.

### Level 5 — Expert Challenge

16. Exception safety during vector push — strong guarantee sketch.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 2
- Expected user typo → optional/false; missing deploy file at startup → throw or fatal log.

### Bài 14
- Throw from constructor (after cleanup partial — Phase 3) or factory `optional<T>`/`expected`.

</details>

## Debugging Challenge

```cpp
void setup() {
    resource* r = new resource();
    if (!configure(r)) return;  // leak if configure fails
    delete r;
}
```

Fix with RAII preview + error strategy.

<details>
<summary>SPOILER — Debugging</summary>

Use unique_ptr; configure returns bool; no leak on early return; exception if contract severe.

</details>

## Quiz

1. Catch by ref reason?
2. Exception hot loop?
3. optional for?
4. Unwinding destroys?
5. throw in destructor?

## Homework

1. Implement parse with optional + version with throw — compare.
2. List 5 failures: code vs exception.
3. Read compiler flag exceptions enabled on your build.

## What You Should Remember

- **Check error codes**; **catch exceptions** at boundary phù hợp.
- Catch **`const std::exception&`**.
- **RAII** + unwinding = destructors still run.
- Hot path → prefer **codes/optional**; constructor/destruct failures → often **throw**.
- Document failure mode của mỗi API.

## Next Lesson

**Phase 1 Review + Beginner Checkpoint** → `review.md`
