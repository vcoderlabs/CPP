# Phase 12 Review — Software Architecture & Design Patterns

> Checkpoint · **Không có đáp án** — tự làm trước khi hỏi hoặc mở SPOILER trong bài học.

## Tóm tắt phase

Phase 12 dạy **cấu trúc hệ thống C++ hiện đại**: design patterns với trade-offs thật (không worship GoF), ownership rõ (`unique_ptr`), và lựa chọn kiến trúc **layered vs ECS**. Mỗi pattern: problem → bad solution → pattern → C++ idiom → when NOT.

**Mental models cần giữ:**

```
Factory     → tách creation; trả unique_ptr; registry > giant switch
Builder     → step construction + validate build()
Singleton   → global state smell; prefer inject / AppContext
Observer    → publish/subscribe; lifetime + re-entrancy
Strategy    → swap algorithm; Command → action object + queue/undo
State       → FSM; enum/table hot path vs virtual OOP
Adapter     → translate interface; Decorator → layer behavior
Visitor     → ops on stable hierarchy; variant visit alternative
Layered     → deps downward; ECS → components data + systems logic
```

**Syntax recap ngắn:**

| Pattern | C++ idiom |
|---------|-----------|
| Factory | `make_unique`, registry `unordered_map<string, function<...>>` |
| Builder | fluent `return *this`, `build()` validate |
| Singleton | Meyers `static T inst` — suspicious |
| Observer | `vector<function<void(Event&)>>`, token unsubscribe |
| Strategy | virtual / `function` / template policy |
| Command | `ICommand::execute/undo`, history stack |
| State | `setState(unique_ptr<IState>)` or enum FSM |
| Adapter/Decorator | composition wrap `inner_` |
| Visitor | `accept/visit` or `std::variant` + `visit` |
| ECS | Entity id + component pools + systems |

**Common mistakes recap:**

- Factory trả **raw pointer**.
- Builder **không validate** optional fields.
- **Singleton** khắp nơi — untestable.
- Observer **dangling this**, mutate list while notify.
- Strategy **virtual** inner loop 100k entities không cần thiết.
- Command **undo shallow**.
- State pattern **overkill** 2 states.
- Decorator **10 layers** opaque.
- Visitor khi hierarchy **thay đổi liên tục**.
- **ECS everywhere** including UI/config.
- **Layer violation** — domain includes GPU headers.

---

## 20 câu hỏi lý thuyết

1. Factory Method khác Abstract Factory thế nào?
2. Vì sao factory nên trả `unique_ptr`?
3. Builder giải quyết anti-pattern nào?
4. Ba lý do nghi ngờ Singleton trong C++?
5. Meyers Singleton thread-safe từ phiên bản nào?
6. Observer: re-entrancy bug xảy ra thế nào?
7. Strategy vs State — ai đổi algorithm/state?
8. Command pattern hỗ trợ undo như thế nào?
9. Adapter vs Decorator — thay đổi interface?
10. Visitor double dispatch qua cơ chế nào?
11. Thêm **operation mới** trên stable hierarchy — pattern nào?
12. Thêm **node type mới** — Visitor hay variant đau hơn?
13. Layered architecture: quy tắc dependency?
14. ECS: Entity vs Component vs System?
15. SoA liên quan ECS performance thế nào?
16. Service Locator vs Dependency Injection?
17. Khi nào `std::variant` thay virtual hierarchy?
18. Policy-based template vs virtual Strategy?
19. Facade vs Adapter?
20. Vì sao game engine hay hybrid layered + ECS?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Factory `makeShape(string)` → Circle/Square `unique_ptr<IShape>`.

**C2.** Builder `EmailBuilder` to/cc/subject/body + validate address non-empty.

**C3.** EventBus `subscribe(function)` + `publish(string)` multicast.

**C4.** Enum FSM Door: Closed/Open — open/close transitions + invalid log.

### Cấp độ trung bình (5–7)

**C5.** Enemy registry factory + JSON line spawn `"goblin,10,5"`.

**C6.** CommandHistory: MoveCommand undo position; 3 execute + 2 undo.

**C7.** LoggingDecorator + TimestampDecorator stack on ConsoleLogger.

### Cấp độ nâng cao (8–10)

**C8.** `variant<Circle,Square,Triangle>` + Area visitor lambda + Print.

**C9.** Mini ECS: Position, Velocity, movement system, 100 entities benchmark vs OOP vector<GameObject>.

**C10.** CMake 3 targets: domain (no GL), platform_gl, app — demonstrate layer link.

---

## 5 bài debugging

**D1.** Factory returns raw pointer — leak on exception path. Find/fix/ASan.

**D2.** Singleton Config — tests fail together. Diagnose + refactor DI.

**D3.** Observer callback `[this]` — crash on destroy. Fix 2 ways.

**D4.** Undo command restores wrong field — shallow state. Fix Memento.

**D5.** `vector<IShape>` slicing — visitor always hits base. Fix storage.

---

## 3 bài challenge

**CH1.** Thiết kế plugin enemy mod DLL: registry register at load, factory create — ownership diagram.

**CH2.** Input replay: record Command stream, deterministic replay 100 frames — no wall clock.

**CH3.** Refactor God class `GameObject` (200 lines) → ECS components + 3 systems — migration doc 1 page.

---

## Bài test cuối phase (90 phút gợi ý)

### Phần A — Lý thuyết (30 điểm)

Trả lời ngắn 10/20 câu lý thuyết phía trên.

### Phần B — Coding (50 điểm)

Implement C6 + C8 trong một project VS Code, build cả 3 OS nếu có thể.

### Phần C — Kiến trúc (20 điểm)

Vẽ layered + ECS hybrid cho game mini bạn chọn — justify 5 quyết định.

---

## Rubric checkpoint (Phase 12)

| Tiêu chí | Pass |
|----------|------|
| Giải thích **8+ patterns** với when NOT | ≥70% |
| Coding C1–C7 compile clean | ≥6/10 |
| Debugging D1–D3 root cause đúng | ≥3/5 |
| Layered vs ECS **trade-off** articulate | written clear |
| Ownership (`unique_ptr`) consistent | no raw owning pointers |

**Pass Phase 12** → được vào **Phase 13 Performance Engineering**.

---

## Tài liệu ôn

- *Game Programming Patterns* (Nystrom) — Factory, Observer, State, Component.
- *C++ Software Design* (Iglberger) — patterns vs modern alternatives.
- Phase 12 lessons SPOILER sections — sau khi tự làm exercises.

## Next

**Phase 13 — Performance Engineering:** đo trước khi tối ưu; cache, DOD, profiling cross-platform.
