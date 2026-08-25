# Bài 5 — Strategy & Command

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. **Strategy:** đ encapsulate algorithm family — swap runtime không đổi client code.
2. **Command:** encapsulate request thành object — undo, queue, macro, network relay.
3. Dùng **`std::function`**, virtual strategy, **template policy** (compile-time strategy).
4. Game: AI behavior strategy, input command queue, replay system skeleton.
5. Phân biệt Command vs simple callback vs Observer event.

## Điều kiện tiên quyết

- Phase 2–4: polymorphism, lambdas, containers.
- Phase 5: move semantics cho command queue.
- Phase 7: templates / policy-based design preview.
- VS Code + C++17.

## Khái niệm

**Strategy** — *what algorithm to run:*

```cpp
struct IMoveStrategy { virtual void move(Entity& e) = 0; };
struct ChasePlayer : IMoveStrategy { void move(Entity& e) override; };
struct Patrol     : IMoveStrategy { void move(Entity& e) override; };

class Enemy {
    std::unique_ptr<IMoveStrategy> strategy_;
public:
    void setStrategy(std::unique_ptr<IMoveStrategy> s) { strategy_ = std::move(s); }
    void tick() { if (strategy_) strategy_->move(*this); }
};
```

**Command** — *what action to perform later:*

```cpp
struct ICommand { virtual void execute() = 0; virtual void undo() {} virtual ~ICommand() = default; };
class MoveCommand : public ICommand { /* store prev pos */ };
std::vector<std::unique_ptr<ICommand>> queue;
```

| Pattern | Câu hỏi trả lời | Game ví dụ |
|---------|------------------|------------|
| Strategy | Làm **thế nào**? | AI chase/patrol/flee |
| Command | Làm **gì**, có thể hoãn? | Input buffer, undo, replay |

## Mental Model

```
Strategy (runtime swap)          Command (queue + history)
┌──────────────┐                ┌─────────────────┐
│ Enemy        │                │ InputSystem     │
│  strategy_───┼──▶ Chase      │  queue_[cmd]    │
└──────────────┘                └────────┬────────┘
                                         │ execute each frame
                                         ▼
                                  ┌──────────────┐
                                  │ MoveCmd      │
                                  │ undo: pop pos│
                                  └──────────────┘
```

## Syntax

### std::function strategy (lightweight)

```cpp
using MoveFn = std::function<void(Entity&)>;
void Enemy::setMove(MoveFn fn) { move_ = std::move(fn); }
```

### Command with undo

```cpp
class CommandHistory {
    std::vector<std::unique_ptr<ICommand>> done_;
public:
    void execute(std::unique_ptr<ICommand> cmd) {
        cmd->execute();
        done_.push_back(std::move(cmd));
    }
    void undo() { if (!done_.empty()) { done_.back()->undo(); done_.pop_back(); } }
};
```

## Ví dụ 1 — Beginner

Strategy sort comparator style:

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{3, 1, 4};
    auto asc = [](int a, int b) { return a < b; };
    auto desc = [](int a, int b) { return a > b; };
    std::sort(v.begin(), v.end(), asc);
    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';
    std::sort(v.begin(), v.end(), desc);
    for (int x : v) std::cout << x << ' ';
}
```

STL `Compare` **is** Strategy pattern.

## Ví dụ 2 — Real World

Input command buffer (fighting game):

```cpp
struct IInputCommand {
    virtual void apply(PlayerState& p) = 0;
    virtual ~IInputCommand() = default;
};

class JumpCommand : public IInputCommand {
    void apply(PlayerState& p) override { p.velocity.y = jumpForce; }
};

// Frame: drain queue
while (!pending.empty()) {
    pending.front()->apply(player);
    pending.pop();
}
```

Network: serialize command id + args → server authoritative execute.

## Ví dụ 3 — Common Mistake

**Strategy:** new strategy mỗi frame — allocation churn.

```cpp
enemy.setStrategy(std::make_unique<Chase>()); // every tick — bad
```

**Fix:** set khi state AI đổi; reuse object hoặc enum + switch hot path.

**Command:** undo không lưu ** đủ state** — corrupt.

## Ví dụ 4 — Professional

Policy-based (compile-time strategy) — zero virtual:

```cpp
template<typename MovePolicy>
void tick(Entity& e) { MovePolicy::apply(e); }

using FastEnemy = tick<ChasePolicy>;
```

Chọn virtual khi data-driven; template khi hot path fixed set.

## Common Mistakes

1. Nhầm **Command** với **Observer event** (command có undo/target rõ).
2. Strategy **virtual** trên inner loop 100k entities — cân nhắc ECS + function pointer table.
3. Command queue **không bounded** — memory blow input flood.
4. `std::function` **SBO overflow** → heap alloc surprise.
5. Undo stack và **redo** — quên branch khi execute mới sau undo.

## Deep Dive

### Memento + Command

Memento lưu snapshot; Command có thể hold Memento cho undo.

### Functional command

```cpp
using Cmd = std::function<void()>;
history.push_back({[] { doX(); }, [] { undoX(); }});
```

## Practice

### Level 1 — Basic (~5)

**L1.1** Strategy vs if-else chain — khi nào Strategy thắng?

**L1.2** Command `execute()` vs gọi hàm trực tiếp?

**L1.3** STL sort comparator — pattern gì?

**L1.4** `unique_ptr<ICommand>` ownership ai?

**L1.5** AI đổi chase→patrol — ai gọi `setStrategy`?

### Level 2 — Understanding (~5)

**L2.1** Virtual strategy cost — vtable indirect.

**L2.2** Command pattern cho network replay — serialize gì?

**L2.3** Policy template vs virtual — trade-off.

**L2.4** Macro command (composite) — structure?

**L2.5** Bounded queue drop policy?

### Level 3 — Application (~3)

**L3.1** 3 move strategies + Enemy swap runtime.

**L3.2** MoveCommand undo restore position.

**L3.3** CommandHistory undo/redo 5 levels.

### Level 4 — Challenge (~2)

**L4.1** Serialize commands binary (type id + payload).

**L4.2** Data-driven AI: table strategy id → factory.

### Level 5 — Expert Challenge

**L5.1** Deterministic replay: command stream + fixed seed sim.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Nhiều biến thể algorithm, swap runtime, test riêng từng strategy class.

### L3.2

```cpp
void execute() override { prev_ = e.pos; e.pos += delta; }
void undo() override { e.pos = prev_; }
```

### L5.1
Record `vector<RecordedCmd>` each frame; replay feed same order — no wall clock.

**Better version:** enum AI state + function table avoids virtual per entity in ECS.

</details>

## Debugging Challenge

Undo sau 10 commands chỉ restore partial — Command thiếu deep copy shared state.

1. Bug class? 2. Fix? 3. Test?

<details>
<summary>SPOILER — Debugging</summary>

1. Shallow undo — shared_ptr mutated.
2. Memento snapshot or copy-on-write.
3. Undo redo round-trip property test.

</details>

## Quiz

1. Strategy encapsulate gì?
2. Command hỗ trợ use case nào (3)?
3. STL example of Strategy?
4. Policy template benefit?
5. Command vs Observer?

## Homework

1. Input buffer 3 commands + undo stack editor mini.
2. Benchmark virtual vs function pointer strategy 1M calls.
3. GPP Strategy + Command chapters — compare.

## What You Should Remember

- **Strategy** = interchangeable algorithm; **Command** = action object + queue/undo.
- **`std::function`** OK prototype; hot path → enum/table/template.
- Game input + replay = Command natural fit.
- Undo cần ** đủ state** — không shallow.
- Không over-virtualize inner ECS loops.

## Next Lesson

**Bài 6 — State Pattern:** behavior thay đổi theo internal state machine.
