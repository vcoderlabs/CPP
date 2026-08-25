# Bài 4 — Observer Pattern

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô tả **publish-subscribe**: subject thông báo nhiều observer khi state đổi.
2. Triển khai classic Observer, **std::function** callbacks, **signal/slot** style.
3. Xử lý **lifetime**: observer destroy trước subject — weak_ptr, unsubscribe.
4. Áp dụng: **game events** (onDamage, onCollect), UI, network message bus.
5. Nhận **re-entrancy** và iterate-while-modify bugs.

## Điều kiện tiên quyết

- Phase 2: virtual, inheritance (optional).
- Phase 4: `std::vector`, algorithms.
- Phase 3: `std::function`, lambdas, `weak_ptr`.
- Phase 9: thread safety basics (notify off lock).
- VS Code + C++17.

## Khái niệm

```
Subject (HP changed)                    Observers
      │                                    │
      ├──notify──▶ HUD.update(hp)          │
      ├──notify──▶ Achievement.check()     │
      └──notify──▶ Audio.playHurt()        │
```

**Loose coupling:** Subject không biết concrete HUD — chỉ gọi interface/callback.

| Cách implement | Ưu | Nhược |
|----------------|-----|-------|
| Virtual `IObserver` | OOP rõ | vtable, inheritance |
| `std::function<void(Event)>` | Flexible, lambda | Không automatic unsubscribe |
| `std::vector<weak_ptr<IObserver>>` | Lifetime safe | Check expired mỗi notify |

## Mental Model

```
HEAP                          STACK (frame notify)
┌─────────────┐              ┌──────────────────────┐
│ Subject     │──listeners──▶│ vector<function>     │
│  hp_ = 50   │   copy?      │  [λ1, λ2, λ3]        │
└─────────────┘              └──────────────────────┘
       │ notify(): for each cb → có thể re-enter subscribe/unsubscribe
```

**Rule:** defer add/remove listener during notify (queue changes).

## Syntax

### std::function based

```cpp
using Handler = std::function<void(const Event&)>;

class EventBus {
public:
    void subscribe(Handler h) { handlers_.push_back(std::move(h)); }
    void publish(const Event& e) {
        for (const auto& h : handlers_) h(e);
    }
private:
    std::vector<Handler> handlers_;
};
```

### Token unsubscribe

```cpp
using Id = std::size_t;
Id subscribe(Handler h) { /* store map id→h */ return nextId++; }
void unsubscribe(Id id) { /* erase */ }
```

## Ví dụ 1 — Beginner

```cpp
#include <functional>
#include <iostream>
#include <vector>

class Button {
public:
    using ClickHandler = std::function<void()>;
    void onClick(ClickHandler h) { handlers_.push_back(std::move(h)); }
    void click() { for (auto& h : handlers_) h(); }
private:
    std::vector<ClickHandler> handlers_;
};

int main() {
    Button btn;
    btn.onClick([] { std::cout << "clicked\n"; });
    btn.click();
}
```

## Ví dụ 2 — Real World

Game event bus — damage dealt:

```cpp
struct DamageEvent { EntityId src, dst; int amount; };

class CombatBus {
public:
    auto listen(std::function<void(const DamageEvent&)> cb) -> Token;
    void emit(const DamageEvent& e);
};

// Systems subscribe at init
bus.listen([](const DamageEvent& e) { stats.record(e); });
bus.listen([](const DamageEvent& e) { audio.playHit(); });
```

## Ví dụ 3 — Common Mistake

**Sai:** notify trong loop subscribe tự modify vector → iterator invalidate.

```cpp
void publish(E e) {
    for (auto& h : handlers_) {
        h(e); // callback gọi subscribe() → reallocate vector
    }
}
```

**Fix:** copy handlers snapshot hoặc defer mutations.

**Sai:** lambda capture `[this]` — `this` destroyed, subject còn gọi callback → UB.

## Ví dụ 4 — Professional

Thread-safe bus (Phase 9): mutex protect list; **copy handlers** ra ngoài lock rồi invoke.

```cpp
void publish(const Event& e) {
    std::vector<Handler> copy;
    { std::lock_guard lk(m_); copy = handlers_; }
    for (auto& h : copy) h(e); // no lock during callback
}
```

## Common Mistakes

1. **Dangling** `this` in lambda observers.
2. **Re-entrant** modify listener list.
3. Observer **quá nhiều** — debug hell (who listens?).
4. Sync notify **slow handler** blocks game thread.
5. Quên **unsubscribe** — leak closures holding resources.

## Deep Dive

### CRTP observable / boost::signals2 / entt::emitter

Production code often uses library — know semantics: scoped connection, trackable object.

### Event queue vs immediate notify

Engine: push event queue, process end-of-frame — deterministic order.

## Practice

### Level 1 — Basic (~5)

**L1.1** Subject vs Observer role?

**L1.2** `std::function` empty — gọi crash?

**L1.3** Multicast — mấy observer nhận 1 publish?

**L1.4** Push vs pull model observer?

**L1.5** Vẽ re-entrancy bug diagram.

### Level 2 — Understanding (~5)

**L2.1** weak_ptr observer pattern sketch.

**L2.2** Vì sao copy handlers trước notify?

**L2.3** Observer vs direct call `hud.update()`?

**L2.4** Memory: lambda + `[this]` lifetime contract?

**L2.5** Event queue lợi ích frame game?

### Level 3 — Application (~3)

**L3.1** `Health` subject, 2 lambdas log + assert low HP.

**L3.2** Token unsubscribe — subscribe trong scope RAII token.

**L3.3** Deferred subscribe queue during publish.

### Level 4 — Challenge (~2)

**L4.1** Priority listeners — sort order notify.

**L4.2** Filtered bus — subscribe chỉ `DamageEvent`.

### Level 5 — Expert Challenge

**L5.1** Type-safe event bus template `bus.on<T>(handler)` — no void*.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.2
`if (h) h();` — empty function false, skip.

### L3.2 RAII Token

```cpp
struct Connection {
    EventBus* bus{};
    Id id{};
    ~Connection() { if (bus) bus->unsubscribe(id); }
};
```

### L5.1
`unordered_map<type_index, vector<function<void(const void*)>>>` + template wrapper cast.

**Better version:** `entt::sink` / dedicated small lib vs hand-roll.

</details>

## Debugging Challenge

Crash khi đóng UI window — button còn handler trỏ widget destroyed.

1. Cause? 2. Fix patterns (3)?

<details>
<summary>SPOILER — Debugging</summary>

1. Dangling `this` in lambda.
2. weak_ptr trackable, scoped_connection dtor unsubscribe, destroy button trước clear handlers.

</details>

## Quiz

1. Observer decouple gì?
2. Re-entrancy risk?
3. Push model là gì?
4. Thread-safe publish pattern?
5. Khi nào event queue hơn immediate?

## Homework

1. Mini bus 3 event types + 2 subscribers + unsubscribe test.
2. Simulate re-entrant subscribe — fix deferred.
3. *Game Programming Patterns* Observer ch — 3 bullets.

## What You Should Remember

- Observer = **notify many without naming them**.
- **`std::function` + lifetime`** — #1 bug source.
- **Snapshot/defer** khi notify có thể mutate list.
- Game: cân nhắc **event queue** end frame.
- Type-safe bus > stringly typed global events.

## Next Lesson

**Bài 5 — Strategy & Command:** algorithm interchangeable & action encapsulation.
