# Bài 8 — Visitor Pattern

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu **double dispatch**: `accept(visitor)` + `visit(concrete)`.
2. Thêm **operations mới** lên hierarchy class **ổn định** không sửa mọi node.
3. So sánh Visitor vs virtual method per op vs `std::variant` + `std::visit`.
4. Nhận **downside**: thêm class node mới → sửa mọi visitor.
5. Áp dụng: AST eval, scene export, serialization pass.

## Điều kiện tiên quyết

- Phase 2: virtual, inheritance hierarchy.
- Phase 7–8: `std::variant`, `std::visit` (C++17).
- Phase 4: `vector` of nodes.
- VS Code + C++17.

## Khái niệm

Classic Visitor:

```cpp
struct IVisitor {
    virtual void visit(Circle& c) = 0;
    virtual void visit(Square& s) = 0;
};

struct Circle {
    void accept(IVisitor& v) { v.visit(*this); }
    double radius{};
};
```

**Double dispatch:** runtime type của node **và** visitor operation.

```
shape.accept(visitor)
    → visitor.visit(static_type_of_shape)
```

| Cần mở rộng | Pattern phù hợp |
|-------------|-----------------|
| Operations mới (export, area, debug) | Visitor |
| Node types mới (Triangle) | Virtual methods hoặc variant (dễ hơn visitor) |

## Mental Model

```
vector<unique_ptr<IShape>> scene
         │
         ▼ foreach accept
   ┌─────────────┐
   │ AreaVisitor │──visit(Circle)──▶ π r²
   │             │──visit(Square)──▶ side²
   └─────────────┘
```

**std::variant alternative (Modern C++):**

```cpp
using Shape = std::variant<Circle, Square>;
double area(const Shape& s) {
    return std::visit([](const auto& x) { return x.area(); }, s);
}
```

No virtual — **value semantics**, cache friendlier.

## Syntax

### Classic accept/visit

```cpp
struct IShape {
    virtual ~IShape() = default;
    virtual void accept(IVisitor& v) = 0;
};
```

### std::visit lambda

```cpp
std::visit(overloaded{
    [](const Circle& c) { /* */ },
    [](const Square& s) { /* */ },
}, shape);
```

(C++ needs helper `overloaded` template — common snippet.)

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

struct Circle { double r; };
struct Square { double side; };
using Shape = std::variant<Circle, Square>;

double area(const Shape& s) {
    return std::visit([](const auto& x) -> double {
        using T = std::decay_t<decltype(x)>;
        if constexpr (std::is_same_v<T, Circle>) return 3.14159 * x.r * x.r;
        else return x.side * x.side;
    }, s);
}

int main() {
    Shape s = Circle{2.0};
    std::cout << area(s) << '\n';
}
```

## Ví dụ 2 — Real World

Scene **export JSON** pass — visitor không pollute `Mesh` class:

```cpp
struct JsonExportVisitor : ISceneVisitor {
    void visit(Mesh& m) override { /* emit mesh json */ }
    void visit(Light& l) override { /* ... */ }
};
for (auto& node : scene) node->accept(exporter);
```

Alternative: reflection/codegen (Phase 16) — visitor hand-maintained tedious.

## Ví dụ 3 — Common Mistake

**Sai:** visitor method `visit(IShape&)` single dispatch — không overload resolve runtime type.

**Sai:** const-correctness — `accept` non-const nhưng visitor read-only cần `accept(IVisitor&) const`.

**Sai:** hierarchy 20 types — mỗi visitor 20 methods — maintenance nightmare.

## Ví dụ 4 — Professional

**Acyclic visitor** (Iglberger): type-safe visit without base `visit(IShape&)` overload set explosion — template `visit<T>` dynamic_cast chain.

Game ECS: ** không** classic Visitor on entities — **systems iterate components** (Phase 14) thay vì accept/visit per entity OOP.

## Common Mistakes

1. Visitor khi hierarchy **thay đổi liên tục** — wrong tool.
2. Quên **const overload** accept/visit.
3. `unique_ptr<IShape>` slice — factory return correct derived.
4. variant **max size** alignment — large types bloat.
5. Visitor holds **state** — not thread-safe parallel traverse.

## Deep Dive

### std::variant discriminated union

Storage inline — no vtable; visit = jump table.

### LLVM/clang AST

Real codebase heavy visitor — good reading Phase 16.

## Practice

### Level 1 — Basic (~5)

**L1.1** Double dispatch là gì?

**L1.2** accept() one line làm gì?

**L1.3** Thêm operation Export — visitor hay sửa Circle?

**L1.4** Thêm class Triangle — visitor hay variant pain?

**L1.5** variant vs virtual size/perf sketch?

### Level 2 — Understanding (~5)

**L2.1** Visitor violates which SOLID for new node type?

**L2.2** const visitor pattern?

**L2.3** `overloaded` helper why?

**L2.4** Scene graph `vector<unique_ptr>` traverse?

**L2.5** ECS alternative to visitor?

### Level 3 — Application (~3)

**L3.1** AreaVisitor classic + variant version — compare LOC.

**L3.2** DebugPrintVisitor indent tree.

**L3.3** Two-pass: collect + process visitor state.

### Level 4 — Challenge (~2)

**L4.1** Acyclic visitor sketch type-safe.

**L4.2** Parallel traverse read-only — thread local visitor state.

### Level 5 — Expert Challenge

**L5.1** Codegen visitor from macro list SHAPE_TYPES.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.3
Visitor — add ExportVisitor, không sửa Circle (Open/Closed for ops).

### L1.4
Visitor — sửa mọi IVisitor impl. variant — sửa visit lambda/overload set.

### L3.1
Classic ~2 classes/ shape + visitor interface; variant ~1 visit lambda — fewer files, tighter coupling compile.

**Better version:** std::variant for closed small sets; hierarchy + visitor for large stable AST.

</details>

## Debugging Challenge

`visit` always hits wrong overload — slices object in container `vector<IShape>` push by value.

1. Bug? 2. Fix?

<details>
<summary>SPOILER — Debugging</summary>

1. Object slicing — only IShape subobject stored.
2. `vector<unique_ptr<IShape>>` or variant value store.

</details>

## Quiz

1. Visitor solves which change axis?
2. Double dispatch mechanism?
3. variant visit benefit?
4. New node type problem?
5. ECS relation?

## Homework

1. Shape variant 3 types + 2 operations (area, print).
2. Classic visitor same — table compare.
3. Read clang AST visitor doc intro — 2 sentences.

## What You Should Remember

- Visitor = **ops vary**, hierarchy **stable**.
- **accept/visit** = double dispatch.
- Modern: **`std::variant` + `visit`** often simpler small sets.
- New **node type** hurts visitor — plan accordingly.
- Game runtime prefers **ECS systems** over OOP visitor per entity.

## Next Lesson

**Bài 9 — Layered vs ECS Architecture:** tổ chức hệ thống lớn, cầu nối Phase 14.
