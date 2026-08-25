# Bài 6 — State Pattern

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Thay **if/switch state** bằng polymorphic state objects hoặc **state table**.
2. Model **finite state machine (FSM)** cho player, AI, UI screen flow.
3. Handle **transitions**, entry/exit hooks, invalid transition guard.
4. So sánh State vs Strategy (intent khác nhau).
5. Implement FSM **without heap allocation** cho game hot path.

## Điều kiện tiên quyết

- Phase 2: virtual, composition.
- Phase 5: move `unique_ptr` state object.
- Phase 6: state machines concept.
- VS Code + C++17.

## Khái niệm

**State** để context (Player) **ủy quyền behavior** cho object state hiện tại; khi transition, đổi state object.

```
PlayerContext
    │
    ├── state_: IdleState ──onJump()──▶ setState(AirState)
    │
    └── AirState::onLand() ──▶ IdleState
```

| Approach | Heap | Clarity |
|----------|------|---------|
| Polymorphic states | Often yes | OOP classic |
| Enum + switch | No | Simple FSM |
| Transition table | No | Data-driven |

**State vs Strategy:** State **tự đổi** sang state khác; Strategy thường **client** inject algorithm.

## Mental Model

```
STACK                         HEAP (classic OOP)
┌─────────────┐              ┌─────────────┐
│ Player      │──state_─────▶│ IdleState   │
│  hp, pos    │              │ vtable      │
└─────────────┘              └─────────────┘
       on input: state_->handle(input)  // virtual dispatch
```

**No-heap variant:** `enum class State { Idle, Air };` + switch — state = POD trong Player.

## Syntax

### Classic State

```cpp
struct IPlayerState {
    virtual ~IPlayerState() = default;
    virtual void onJump(class Player& p) = 0;
    virtual void update(Player& p, float dt) = 0;
};

struct IdleState : IPlayerState {
    void onJump(Player& p) override { p.setState(std::make_unique<AirState>()); }
    void update(Player& p, float dt) override { /* ground anim */ }
};
```

### Enum FSM (game-friendly)

```cpp
enum class MoveState { Idle, Walk, Fall };

void Player::update(float dt) {
    switch (move_) {
        case MoveState::Idle: if (input.move) move_ = MoveState::Walk; break;
        case MoveState::Walk: /* ... */ break;
        case MoveState::Fall: /* gravity */ break;
    }
}
```

## Ví dụ 1 — Beginner

Door open/closed:

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Door;
struct IDoorState {
    virtual ~IDoorState() = default;
    virtual void open(Door& d) = 0;
    virtual void close(Door& d) = 0;
    virtual std::string name() const = 0;
};

struct ClosedState : IDoorState {
    void open(Door& d) override;
    void close(Door& d) override { std::cout << "already closed\n"; }
    std::string name() const override { return "Closed"; }
};

struct Door {
    std::unique_ptr<IDoorState> state = std::make_unique<ClosedState>();
    void open() { state->open(*this); }
    void setState(std::unique_ptr<IDoorState> s) { state = std::move(s); }
};
```

## Ví dụ 2 — Real World

Player locomotion FSM:

```
Idle ──move──▶ Walk ──stop──▶ Idle
  │                              │
  └──jump──▶ Fall ──ground──▶ Idle
Walk ──jump──▶ Fall
```

Entry hook: Fall → disable coyote time flag reset.

## Ví dụ 3 — Common Mistake

**Sai:** state object giữ **reference/pointer** tới context — context move/reallocate → dangling.

**Sai:** quên **entry/exit** — animation stuck mid transition.

**Sai:** transition trong `update()` và trong `onEvent()` không đồng bộ — double transition.

## Ví dụ 4 — Professional

Hierarchical FSM: `CombatState` sub-states `AttackWindup`, `AttackActive`, `Recover`.

Data-driven: JSON `"from":"Idle","event":"Jump","to":"Fall"` load vào table — designer edit.

## Common Mistakes

1. State pattern cho **2-state** toggle — overkill.
2. **Allocate** new state object mỗi transition — pool reuse `AirState` instance.
3. **God context** — Player 50 methods public to states.
4. Nhầm State vs Strategy.
5. Multithread access state không lock.

## Deep Dive

### pushdown automata

Stack of states — pause menu push on gameplay state.

### ECS component `StateId`

State = component data; systems read `StateId` — no virtual (Phase 14).

## Practice

### Level 1 — Basic (~5)

**L1.1** State vs Strategy — ai đổi state object?

**L1.2** Entry action ví dụ game?

**L1.3** Invalid transition — ignore vs assert?

**L1.4** Enum FSM khi nào đủ?

**L1.5** Vẽ 3-state player diagram.

### Level 2 — Understanding (~5)

**L2.1** `setState` ownership transfer?

**L2.2** Re-entrancy: transition trong entry hook?

**L2.3** Pool 4 state objects — API sketch?

**L2.4** HFSM benefit?

**L2.5** Table-driven load from JSON pitfalls?

### Level 3 — Application (~3)

**L3.1** Door Open/Closed/Locked — key event.

**L3.2** Player Idle/Walk/Jump enum FSM.

**L3.3** Log entry/exit mỗi transition debug.

### Level 4 — Challenge (~2)

**L4.1** Pushdown: Gameplay + Pause overlay state stack.

**L4.2** Serialize FSM state for save game.

### Level 5 — Expert Challenge

**L5.1** Generate transition table compile-time from X-macros.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
State: state object/context. Strategy: client code injects.

### L3.1
Locked::open → ignore or play "locked" sfx unless hasKey → Closed.

### L5.1
```cpp
#define TRANS(S,E,T) ...
// expand to constexpr array validate all states
```

**Better version:** enum + switch in ECS system — 10k entities no virtual.

</details>

## Debugging Challenge

Player stuck in Fall forever — ground collision never transitions.

1. Debug steps? 2. Fix patterns?

<details>
<summary>SPOILER — Debugging</summary>

1. Log state each frame; verify collision event reaches FSM; check guard `onGround`.
2. Centralize transition in one function; entry Fall subscribe ground once.

</details>

## Quiz

1. State pattern intent?
2. State vs Strategy?
3. Entry/exit hook purpose?
4. Enum FSM vs OOP State?
5. HFSM use case?

## Homework

1. Complete player 4-state FSM + debug log transitions.
2. Refactor 40-line switch → state classes — compare LOC.
3. Draw HFSM combat substates.

## What You Should Remember

- State = **behavior depends on mode**; transitions explicit.
- Game hot path: **enum/table** often beats virtual State.
- **Entry/exit** hooks cho animation/audio sync.
- State **có thể tự transition** — khác Strategy.
- ECS Phase 14: state as **data**, systems as logic.

## Next Lesson

**Bài 7 — Adapter & Decorator:** interface mismatch và behavior layering.
