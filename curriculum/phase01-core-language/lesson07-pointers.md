# Bài 7 — Con trỏ, pointer arithmetic, `nullptr`

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Giải thích pointer = **địa chỉ** + **kiểu** (biết stride khi cộng).
2. Dùng `&`, `*`, `->` đúng ngữ cảnh.
3. **Pointer arithmetic** trên array — bounds vẫn là trách nhiệm lập trình viên.
4. Thay `NULL`/`0` bằng **`nullptr`** (type-safe).
5. Phân biệt pointer **không sở hữu** vs owning (Phase 3).

## Điều kiện tiên quyết

- Bài 5–6 (heap, array, string).

## Khái niệm

**Pointer** lưu địa chỉ object kiểu `T`. Dereference `*p` truy cập object tại đó — nếu invalid → **UB**.

```
int x = 42;
int* p = &x;

  STACK
  ┌────────┐
  │ x: 42  │ ◄── p holds address of x
  └────────┘
```

**Pointer arithmetic:** `p + 1` nhảy `sizeof(T)` byte — không phải +1 byte (trừ `char*`).

**`nullptr`:** literal pointer null kiểu `std::nullptr_t` — overload resolution đúng.

## Mental Model

```
int arr[3]{10, 20, 30};
int* p = arr;     // trỏ phần tử 0

  arr:  [10][20][30]
         ▲   ▲   ▲
         p  p+1 p+2
```

Out-of-bounds `*(p+3)` → UB dù “có vẻ chạy”.

## Cú pháp

```cpp
int x{5};
int* px = &x;
*px = 7;

int* nullp = nullptr;
if (nullp == nullptr) { /* ... */ }

struct Node { int v; Node* next; };
Node n{1, nullptr};
n.v = 2;
```

Không dùng:

```cpp
int* bad = NULL;   // legacy
int* worse = 0;    // legacy
```

## Ví dụ 1 — Beginner

Address và value:

```cpp
#include <iostream>

int main() {
    int age{25};
    int* p = &age;

    std::cout << "value=" << *p << " addr=" << p << '\n';
    *p = 26;
    std::cout << age << '\n';
    return 0;
}
```

In `addr` là implementation-defined format — dùng debug cho memory trace.

## Ví dụ 2 — Real World

Duyệt buffer raw (protocol) — pointer + length:

```cpp
#include <cstdint>
#include <iostream>

void print_bytes(const std::uint8_t* data, std::size_t len) {
    for (std::size_t i = 0; i < len; ++i)
        std::cout << static_cast<int>(data[i]) << ' ';
}

int main() {
    std::uint8_t packet[]{0x01, 0x02, 0xFF};
    print_bytes(packet, 3);
    return 0;
}
```

API nhận **pointer + size** — pattern C/C++ systems.

## Ví dụ 3 — Common Mistake

Dereference null / dangling:

```cpp
int* p = nullptr;
// std::cout << *p;   // UB

int* wild;            // uninitialized pointer
// *wild = 1;         // UB
```

| Bug | Compiler | Runtime |
|-----|----------|---------|
| `*nullptr` | OK compile | UB/crash |
| Wild pointer | Maybe warn | UB |

## Ví dụ 4 — Professional

Không arithmetic mù — iterator/index:

```cpp
#include <iostream>
#include <vector>

int sum(const std::vector<int>& v) {
    int total{0};
    for (int x : v)
        total += x;
    return total;
}

int main() {
    std::vector<int> v{1, 2, 3};
    std::cout << sum(v) << '\n';
    return 0;
}
```

Raw pointer arithmetic giữ cho **interop**; logic business dùng abstractions.

## Common Mistakes

1. Nhầm `&` address-of với `&&` logical (Phase sau).
2. `int**` chưa hiểu ownership — double indirection dễ leak.
3. Return pointer tới local stack (Bài 4).
4. So sánh pointer khác type không related.
5. `delete` pointer không phải từ `new`.

## Deep Dive

### Strict aliasing (preview)

`*reinterpret_cast` giữa unrelated types — UB rules Phase 11.

### `void*`

Generic address — cast về `T*` trước dereference; mất type info.

### Function pointer

Callback C API — prefer `std::function`/lambda Phase sau.

## Practice

### Level 1 — Basic (~5)

1. `int a{3}; int* p=&a;` in `*p`.
2. Gán `nullptr`, check trước dereference.
3. `arr[1]` tương đương `*(arr+1)`?
4. `sizeof(int*)` vs `sizeof(int)`?
5. `const int* p` — sửa được `*p`?

### Level 2 — Understanding (~5)

6. `p++` tăng mấy byte (typical `int*`)?
7. Subtract two pointers cùng array?
8. `nullptr` vs `0` overload?
9. Pointer to pointer — khi nào?
10. Heap pointer sau `delete` — dùng lại?

### Level 3 — Application (~3)

11. Hàm swap hai `int` qua pointer.
12. Reverse array in-place qua index hoặc two pointers.
13. Linked list 3 node (raw) — preview; nhớ delete all Phase 3.

### Level 4 — Challenge (~2)

14. Off-by-one với `for (int* q=p; q<p+len; ++q)` — viết đúng bounds.
15. Giải thích vì sao `delete nullptr` safe.

### Level 5 — Expert Challenge

16. `std::span` (C++20) — non-owning view — thay pointer+length.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 3
- **Yes** — equivalent if in bounds.

### Bài 6
- Thường +4 bytes trên int32.

### Bài 7
- `end - begin` = element count (same array only).

### Bài 11
```cpp
void swap_int(int* a, int* b) {
    int t = *a; *a = *b; *b = t;
}
```

### Bài 15
- Standard says `delete nullptr` no-op.

</details>

## Debugging Challenge

```cpp
void zero(int* p) { *p = 0; }
int main() {
    int* x = nullptr;
    zero(x);
}
```

Fix call site vs callee?

<details>
<summary>SPOILER — Debugging</summary>

Check `if (p) *p = 0;` or don't pass null — design optional as `optional<int&>` later.

</details>

## Quiz

1. Pointer stores?
2. `nullptr` type?
3. OOB pointer deref?
4. `&` unary meaning?
5. Owning pointer default in curriculum?

## Homework

1. Vẽ memory: 3 int array + pointer walk.
2. Implement `swap` via pointer.
3. List 3 bugs pointer từ ví dụ 3.

## What You Should Remember

- Pointer = **address + type**; arithmetic theo `sizeof(T)`.
- **`nullptr`**, không `NULL`.
- Dereference invalid = **UB** — check null, check lifetime.
- API systems: **pointer + size**.
- Owning → RAII/smart pointers (Phase 3).

## Next Lesson

**Bài 8 — Reference vs pointer** → `lesson08-references.md`

