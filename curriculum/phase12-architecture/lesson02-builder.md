# Bài 2 — Builder Pattern

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải quyết **telescoping constructor** và object có nhiều optional fields.
2. Triển khai **Classic Builder**, **Fluent Builder**, **Director** bằng Modern C++.
3. Phân biệt Builder vs Factory vs aggregate initialization (`struct` + designated initializers C++20).
4. Dùng builder cho **level config**, **HTTP request**, **entity spawn params** trong game/server.
5. Đảm bảo **validity invariant** trước khi `build()` — fail fast.

## Điều kiện tiên quyết

- Phase 1–2: class, ctor, method chaining.
- Phase 3: move semantics, `std::optional`.
- Phase 4: `std::string`, containers.
- VS Code + Clang/GCC/MSVC, C++17+ (C++20 designated init optional).

## Khái niệm

**Builder** tách **construction** thành các bước có tên, tích lũy state, rồi **materialize** object cuối.

```
Bad:  ServerConfig(port, host, ssl, timeout, maxConn, ...); // 12 params, dễ nhầm thứ tự

Good: ServerConfig::builder()
          .host("0.0.0.0")
          .port(8080)
          .enableSsl(true)
          .build();
```

| Thành phần | Vai trò |
|------------|---------|
| **Builder** | Setters trả `Builder&`, giữ state tạm |
| **Product** | Object immutable (hoặc semi) sau `build()` |
| **Director** (optional) | Recipe cố định: `buildProductionServer()` |

Builder phù hợp khi: nhiều optional params, validation phức tạp, cùng construction cho nhiều biến thể.

## Mental Model

```
Builder (stack)                Product (heap hoặc stack)
┌──────────────────┐          ┌─────────────────────┐
│ host_ = "..."    │ build()  │ ServerConfig        │
│ port_ = 8080     │ ───────▶ │  host, port, ssl... │
│ ssl_ = true      │  move    │  (invariants OK)    │
└──────────────────┘          └─────────────────────┘
     reset() hoặc discard builder sau build
```

**Lifetime:** Builder thường **temporary** trên stack; product sống trong scope client hoặc return by value (move).

## Syntax

### Fluent Builder (return *this)

```cpp
class ConfigBuilder {
public:
    ConfigBuilder& host(std::string h) { host_ = std::move(h); return *this; }
    ConfigBuilder& port(int p) { port_ = p; return *this; }

    Config build() {
        if (host_.empty()) throw std::invalid_argument("host required");
        return Config{std::move(host_), port_, ssl_};
    }
private:
    std::string host_;
    int port_{80};
    bool ssl_{false};
};

// Usage
auto cfg = ConfigBuilder{}.host("localhost").port(443).build();
```

### Move-only product

```cpp
Config build() && {  // rvalue builder only — prevent reuse after move
    return Config{std::move(host_), port_};
}
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>

struct Pizza {
    std::string size;
    bool cheese{};
    bool pepperoni{};
};

class PizzaBuilder {
public:
    PizzaBuilder& size(std::string s) { p_.size = std::move(s); return *this; }
    PizzaBuilder& cheese(bool c) { p_.cheese = c; return *this; }
    PizzaBuilder& pepperoni(bool p) { p_.pepperoni = p; return *this; }
    Pizza build() const { return p_; }
private:
    Pizza p_;
};

int main() {
    Pizza order = PizzaBuilder{}.size("large").cheese(true).pepperoni(true).build();
    std::cout << order.size << " cheese=" << order.cheese << '\n';
}
```

**Build:** `clang++ -std=c++17 -Wall -Wextra -o builder_demo builder_demo.cpp && ./builder_demo`

## Ví dụ 2 — Real World

Level loader — optional layers, spawn points, music:

```cpp
Level level = LevelBuilder{}
    .name("forest_01")
    .tilemap("maps/forest.tmx")
    .addSpawn(Spawn{EnemyKind::Goblin, {10, 0, 5}})
    .ambientTrack("audio/forest.ogg")
    .build(); // validate: tilemap exists, ≥1 spawn
```

Director cho preset:

```cpp
Level buildTutorialLevel() {
    return LevelBuilder{}.name("tutorial").addSpawn(...).noCombat().build();
}
```

## Ví dụ 3 — Common Mistake

**Sai:** builder cho phép `build()` nhiều lần sau khi đã move product state.

```cpp
Config c1 = b.build();
Config c2 = b.build(); // duplicate hoặc empty state — bug
```

**Fix:** `build() &&` hoặc set `built_ = true` và throw nếu build lại.

**Sai:** không validate — `port = -1` lọt vào runtime.

## Ví dụ 4 — Professional

C++20 designated initializers thay builder cho POD config:

```cpp
ServerConfig cfg{
    .host = "127.0.0.1",
    .port = 8080,
    .ssl = true,
};
```

Dùng builder khi validation / defaults phức tạp; dùng designated init khi struct đơn giản, compile-time friendly.

## Common Mistakes

1. Builder **mutable shared** — race condition multi-thread.
2. Quên **validate** trong `build()`.
3. Trả reference tới member builder — dangling sau temp destroy.
4. Builder cho **2-field struct** — overkill.
5. `build()` copy nặng — nên move vào product.

## Deep Dive

### CRTP Builder (template)

Giảm virtual overhead — `ConcreteBuilder : BuilderBase<ConcreteBuilder>`.

### std::optional fields

Builder giữ `optional<T>`; product ctor private, chỉ friend builder — invariant enforced.

## Practice

### Level 1 — Basic (~5)

**L1.1** Chain 3 setter fluent — kiểu trả về?

**L1.2** Product nên copyable không sau build?

**L1.3** Director pattern giải quyết gì?

**L1.4** `build() const` vs non-const — khi nào move state?

**L1.5** Vẽ stack: temporary builder → product by value.

### Level 2 — Understanding (~5)

**L2.1** Builder vs Factory — một câu phân biệt.

**L2.2** Telescoping ctor — ví dụ 4-param problematic.

**L2.3** `build() &&` — semantic lợi ích?

**L2.4** Khi designated init đủ, khi cần builder?

**L2.5** Exception trong `build()` — partial state builder?

### Level 3 — Application (~3)

**L3.1** `HttpRequestBuilder`: method, url, headers, body → `HttpRequest`.

**L3.2** Validate: port 1–65535, host non-empty.

**L3.3** Director: `buildDevServer()` vs `buildProdServer()`.

### Level 4 — Challenge (~2)

**L4.1** Builder thread-local cho perf — trade-off.

**L4.2** Immutable builder (functional style) — mỗi setter trả builder mới.

### Level 5 — Expert Challenge

**L5.1** Type-state builder: `HostSet` → `PortSet` → `Buildable` — compile-time enforce order.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`Builder&` (hoặc `Builder&&` fluent).

### L2.1
Factory chọn **type**; Builder assemble **một type phức tạp**.

### L3.1 Sketch

```cpp
HttpRequest build() {
    if (url_.empty()) throw ...
    return HttpRequest{method_, url_, headers_, body_};
}
```

### L5.1
Template params `template<typename State>` — method `port()` chỉ trên `HostSet`.

**Better version:** Poco-style `optional` + `build()` single validation pass.

</details>

## Debugging Challenge

```cpp
class B {
public:
    B& a(int x) { x_ = x; return *this; }
    Product build() { return Product{x_, y_}; } // y_ never set
private:
    int x_{}, y_{};
};
auto p = B{}.a(1).build(); // y_ = 0 silent
```

1. Bug logic gì? 2. Fix? 3. Test?

<details>
<summary>SPOILER — Debugging</summary>

1. Default `y_=0` — có thể invalid.
2. `optional<int> y_`; `build()` requires `y_.has_value()`.
3. Unit test expect throw khi thiếu `b()`.

</details>

## Quiz

1. Builder giải quyết anti-pattern nào?
2. Fluent interface return type?
3. Director là gì?
4. Khi nào không cần builder?
5. `build() &&` ngăn gì?

## Homework

1. LevelBuilder 5 field + validation + 2 director presets.
2. So sánh lines of code: ctor 8-param vs builder.
3. Đọc Iglberger *C++ Software Design* Builder section — 2 ý.

## What You Should Remember

- Builder = **step-by-step construction + validation**.
- Fluent **`return *this`**; prefer **move** into product.
- **Director** = reusable recipes.
- Đơn giản → **designated initializers**; phức tạp → builder.
- **Fail fast** trong `build()`, không half-valid object.

## Next Lesson

**Bài 3 — Singleton & Suspicion:** vì sao Singleton bị nghi ngờ trong Modern C++.
