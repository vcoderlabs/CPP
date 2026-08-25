# Bài 7 — Stack/heap memory layout: bài tập predict-output

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Vẽ **stack frame** khi gọi hàm lồng nhau — thứ tự push/pop.
2. Dự đoán **địa chỉ tương đối** stack (local cao hơn/thấp hơn — platform-dependent nhưng **cùng hướng** trong một chương trình).
3. Phân biệt **storage** stack object vs **dynamic allocation** trên heap.
4. Trace **pointer** trỏ stack vs heap qua call chain.
5. Dự đoán **ctor/dtor order** kết hợp layout (ôn Phase 2).

## Điều kiện tiên quyết

- Phase 1 Bài 5 (stack vs heap).
- Phase 2 Bài 2 (ctor/dtor order).
- Bài 1–6 (RAII, lifetime).

## Khái niệm

**Stack frame** mỗi lần gọi hàm: return address, saved registers, **local variables** — size compile-time (thường).

**Heap block:** `make_unique`/`new` — địa chỉ trả về allocator; **không** “gần” local stack theo thứ tự cố định cross-run.

**Predict-output** trong curriculum: tập trung **thứ tự in** (ctor/dtor), **logic giá trị**, **valid/invalid lifetime** — **không** hard-code địa chỉ hex cụ thể trừ khi in `&x` cùng process một lần chạy.

## Mental Model

```
main frame
  │  local main_a
  ▼
foo frame
  │  local foo_b
  ▼
bar frame
  │  local bar_c
  ▼ pop bar → ~bar_c
  ▼ pop foo
  ▼ pop main

Heap (tách biệt):
  unique_ptr ──► [object X]  lifetime đến khi ptr destroy
```

## Cú pháp hữu ích khi học

```cpp
#include <iostream>

void trace(const char* label, int& x) {
    std::cout << label << " val=" << x << " addr=" << &x << '\n';
}

// So sánh stack locals:
// int a, b; &a vs &b — thứ tự phụ thuộc compiler/arch
```

VS Code: chạy Debug, xem **Variables** panel — stack locals vs heap trong **Watch** `*ptr`.

## Ví dụ 1 — Beginner

Predict output (ctor/dtor):

```cpp
#include <iostream>

struct Tag {
    int id;
    Tag(int i) : id{i} { std::cout << "C" << id << ' '; }
    ~Tag() { std::cout << "D" << id << ' '; }
};

void inner() {
    Tag t{2};
}

int main() {
    Tag t{1};
    inner();
    std::cout << '\n';
}
```

**Đáp án:** `C1 C2 D2 D1` + newline — inner destroy trước outer.

## Ví dụ 2 — Real World

Pointer to stack vs heap trong loader:

```cpp
#include <iostream>
#include <memory>

struct AssetMeta { int id; };

AssetMeta makeStackMeta() {
    AssetMeta m{7};
    return m;  // copy/move out — NOT return &m
}

std::unique_ptr<AssetMeta> makeHeapMeta() {
    return std::make_unique<AssetMeta>(AssetMeta{8});
}

int main() {
    AssetMeta a = makeStackMeta();       // 'a' on main stack (NRVO likely)
    auto b = makeHeapMeta();             // object on heap, pointer in b
    std::cout << a.id << ' ' << b->id << '\n';
}  // ~unique_ptr then ~a
```

## Ví dụ 3 — Common Mistake

Predict — bug lifetime:

```cpp
#include <iostream>

int* danglingSetup() {
    int stack = 99;
    return &stack;
}

int main() {
    int* p = danglingSetup();
    std::cout << *p << '\n';  // UB — không predict ổn định
}
```

**Bài học:** predict **UB**, không cố in số “đúng”.

## Ví dụ 4 — Professional

Nested scopes + RAII guard:

```cpp
#include <iostream>
#include <memory>

struct ScopeLog {
    const char* n;
    ScopeLog(const char* s) : n{s} { std::cout << '[' << n << "+\n"; }
    ~ScopeLog() { std::cout << n << "-]\n"; }
};

void phase() {
    ScopeLog p{"phase"};
    auto buf = std::make_unique<int[]>(4);
    {
        ScopeLog inner{"block"};
        buf[0] = 1;
    }
}

int main() {
    ScopeLog m{"main"};
    phase();
}
```

**Output:** `[main+` → `[phase+` → `[block+` → `block-]` → `phase-]` → `main-]`

Heap `buf` freed khi `unique_ptr` destroy cuối `phase`.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Assume stack always grows down | Sai trên một số embedded — chỉ so sánh trong cùng build |
| Return address local in predict “works” | May mắn — teach UB |
| Nhầm copy elision với “no object on stack” | C++17 guaranteed RVO cases — object constructed in destination |
| In `&heap` vs `&stack` expect order fixed cross-run | ASLR — order có thể đổi giữa runs |

## Deep Dive

- **Call stack** trong debugger: LLDB `bt`, GDB `backtrace`, MSVC Call Stack window.
- **Placement** stack overflow — recursive vô hạn.
- **Heap fragmentation** — không predict địa chỉ; predict **leak/no leak**.

## Practice

### Level 1 — Basic (~5)

1. Predict ví dụ 1 — ghi output trước khi chạy.
2. Vẽ 3 frame: main → foo → bar với locals a,b,c.
3. Object heap destroy khi nào với `unique_ptr` local trong `main`?
4. Inner scope kết thúc — dtors chạy trước hay sau outer?
5. `return by value` local struct — storage ở đâu sau return?

### Level 2 — Understanding (~5)

6. Predict ví dụ 4 output đầy đủ.
7. `int* p = new int{1}; int* q = p;` — mấy heap block? mấy owner (bad)?
8. Array stack `int a[3]` — địa chỉ liên tiếp? (likely same frame)
9. NRVO — có copy không (C++17 guaranteed case)?
10. Sau `inner()` return, `Tag t{2}` storage còn không?

### Level 3 — Application (~3)

11. Viết snippet in ctor/dtor 3 classes nested — peer predict.
12. Trace: `unique_ptr` member trong class stack — khi nào heap free?
13. Fix ví dụ 3 — return by value.

### Level 4 — Challenge (~2)

14. Predict + explain UB:

```cpp
std::string* f() { std::string s = "x"; return &s; }
```

15. Vẽ diagram: main owns `vector<unique_ptr<Entity>>` — stack vs heap nodes.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Ex 1: `C1 C2 D2 D1`
- Ex 4: `[main+ [phase+ [block+ block-] phase-] main-]`
- heap int: one block; raw p,q — dual observer, need single owner.

### Level 3–4
- f() returns dangling — fix `return s;` by value.
- vector on stack; each Entity on heap; vector reallocate moves unique_ptrs.

</details>

## Debugging Challenge

Predict rồi giải thích:

```cpp
#include <iostream>

void g(int& r) { r = 5; }

void f() {
    int x = 1;
    g(x);
    std::cout << x << '\n';
}

int main() { f(); }
```

Thêm `int& h()` return ref to local — predict UB case.

<details>
<summary>SPOILER — Debugging</summary>

First: prints `5` — ref binds to stack `x` in f, valid during call. `h()` return local ref → dangling for caller use.

</details>

## Quiz

1. Stack frame pop khi nào?
2. Heap object sống qua scope hàm tạo — điều kiện?
3. Dtor order nested locals?
4. Predict output nên focus gì thay vì hex address?
5. RVO liên quan stack layout thế nào?

## Homework

1. Viết 2 predict-output bài ctor/dtor — đổi với bạn.
2. Debug in VS Code: quan sát stack vs heap trong Variables.
3. Vẽ diagram homework Bài 15 challenge.

## Điều cần nhớ

- **Stack = scope-bound**; **heap = until owner releases**.
- **Predict order** (ctor/dtor, value flow) — không cố predict ASLR addresses.
- **Return address of local** → dangling — always UB for use.
- **unique_ptr** nối heap lifetime với scope C++ rõ ràng.

## Bài tiếp theo

**Bài 8 — Alignment & padding: sizeof không phải tổng members**
