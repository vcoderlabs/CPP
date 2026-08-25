# Bài 5 — Stack vs heap; `new`/`delete` rồi vì sao bỏ

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Vẽ **stack vs heap** trong address space của process.
2. Dùng **`new`/`delete`** và **`new[]`/`delete[]`** đúng cặp (biết cơ chế).
3. Giải thích vì sao Modern C++ **ưu tiên RAII** và smart pointer (Phase 3) thay raw `new`.
4. Nhận leak, double-free, mismatch `delete[]`.
5. So sánh chi phí allocate: stack (O(1) pointer bump) vs heap (allocator phức tạp hơn).

## Điều kiện tiên quyết

- Bài 4 (storage duration, lifetime).

## Khái niệm

**Stack:** vùng nhớ cho automatic variables — LIFO theo call stack. Compiler biết kích thước frame → allocate/deallocate cực nhanh khi vào/ra hàm.

**Heap (free store):** vùng dynamic — `new` xin OS/allocator; object sống đến **`delete`** (hoặc leak). Kích thước runtime, sống qua scope nếu giữ pointer.

```
Process memory (khái niệm)
┌─────────────────────────────┐
│ code (text)                 │
│ static/global data          │
│ heap  ↑ grows               │
│   ... │                     │
│ stack ↓ grows               │
│ main frame, foo frame...    │
└─────────────────────────────┘
```

**Quy tắc curriculum:** học `new`/`delete` để **đọc legacy** và hiểu Phase 3; code mới **tránh** raw owning pointer.

## Mental Model

```cpp
void demo() {
    int a{1};                    // stack — auto free at }
    int* p = new int{2};         // heap — lives until delete
    delete p;
    p = nullptr;                 // good habit — non-owning null
}
```

Quên `delete` → **memory leak**. `delete` hai lần → **UB**. `new[]` + `delete` → **UB**.

## Cú pháp

```cpp
int* one = new int{42};
delete one;

int* arr = new int[100]{};
delete[] arr;   // MUST be delete[]

// Modern C++ — prefer (Phase 3/4):
// auto p = std::make_unique<int>(42);
// std::vector<int> v(100);
```

VS Code terminal build giống các bài trước; thêm `-g` khi debug leak sau này (Valgrind macOS/Linux; MSVC CRT debug trên Windows).

## Ví dụ 1 — Beginner

Stack vs heap cùng giá trị:

```cpp
#include <iostream>

int main() {
    int stack_val{10};
    int* heap_val = new int{10};

    std::cout << stack_val << ' ' << *heap_val << '\n';

    delete heap_val;
    heap_val = nullptr;
    return 0;
}
```

Sau `main`, `stack_val` destroyed tự động; heap đã `delete` thủ công.

## Ví dụ 2 — Real World

Buffer tạm kích thước runtime (anti-pattern nếu lặp — dùng `vector` sau):

```cpp
#include <iostream>

int main() {
    std::size_t n{1024};
    char* buffer = new char[n]{};

    buffer[0] = 'P';
    std::cout << buffer[0] << '\n';

    delete[] buffer;
    return 0;
}
```

Game server: pattern này → **`std::vector<char>`** hoặc pool allocator (Phase 13).

## Ví dụ 3 — Common Mistake

Sai cặp `new[]` / `delete`:

```cpp
int* a = new int[10];
delete a;        // UB — phải delete[]
// delete[] a;   // FIX
```

| Bug | Hậu quả |
|-----|---------|
| Quên delete | Leak |
| double delete | UB / crash |
| delete vs delete[] | UB |

## Ví dụ 4 — Professional

Không trả raw owning pointer — trả value hoặc smart pointer (preview):

```cpp
#include <iostream>
#include <memory>
#include <vector>

std::vector<int> make_scores(std::size_t n) {
    std::vector<int> v(n);   // RAII — no manual delete
    for (std::size_t i = 0; i < n; ++i)
        v[i] = static_cast<int>(i);
    return v;
}

int main() {
    auto scores = make_scores(5);   // no leak by default
    for (int s : scores)
        std::cout << s << ' ';
    return 0;
}
```

`vector` destructor gọi deallocate — **Rule of thumb: no naked new**.

## Common Mistakes

1. `new` trong loop không `delete` — leak tích lũy.
2. Exception giữa `new` và `delete` — skip delete (RAII fix — Phase 3).
3. Dùng pointer sau `delete` — **dangling**, UB.
4. Nghĩ stack "nhỏ" nên mọi thứ `new` — stack đủ cho hầu hết local; heap khi **cần** lifetime/ size runtime + ownership rõ.
5. `return new T` — caller quên delete → leak.

## Deep Dive

### Allocator

`new` → `operator new` → có thể gọi `malloc`. Overhead + fragmentation trên heap.

### Stack overflow

Đệ quy vô hạn / array local khổng lồ → stack overflow (crash), không phải heap leak.

### Placement new (preview)

Construct object vào buffer có sẵn — engine/embedded; không phải `new` thông thường.

## Practice

### Level 1 — Basic (~5)

1. `new int{7}`, in, `delete`.
2. `new int[3]{1,2,3}`, `delete[]`.
3. Vẽ stack frame + heap node cho ví dụ 1.
4. Quên `delete` — gọi tên bug?
5. `nullptr` sau delete — vì sao?

### Level 2 — Understanding (~5)

6. Object heap sống qua scope nào?
7. `new (std::nothrow)` khác gì? (noexcept allocation)
8. Stack allocate có thể fail không?
9. `sizeof(*p)` khi `p` trỏ heap int?
10. Vì sao `vector` tốt hơn `new[]`?

### Level 3 — Application (~3)

11. Đổi buffer `new[]` → `std::vector`.
12. Hàm nhận ownership `unique_ptr` thay `T*`.
13. Trace leak: loop 1000 lần `new int` không delete.

### Level 4 — Challenge (~2)

14. Exception sau `new`, trước `delete` — điều gì xảy ra?
15. So sánh chi phí 1M stack int (local trong loop) vs 1M heap.

### Level 5 — Expert Challenge

16. Viết ½ trang: RAII preview — destructor = `delete` tự động.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 4
- **Memory leak.**

### Bài 14
- Leak nếu không RAII; stack unwind Phase 3/13.

### Bài 11
```cpp
std::vector<int> v(n);
```

</details>

## Debugging Challenge

```cpp
void process() {
    int* data = new int[1000];
    if (some_condition) return;  // early exit
    delete[] data;
}
```

Fix leak without duplicating delete?

<details>
<summary>SPOILER — Debugging</summary>

- `std::vector<int> data(1000);` hoặc `unique_ptr<int[]>` — RAII.

</details>

## Quiz

1. Stack pop khi nào?
2. `delete` vs `delete[]`?
3. Dangling after delete?
4. Heap object automatic free?
5. Curriculum khuyên raw `new`?

## Homework

1. Vẽ diagram stack+heap cho 2 hàm gọi nhau.
2. Sửa 3 bug `new`/`delete`.
3. Viết cùng logic bằng `vector`.

## What You Should Remember

- **Stack** = automatic, nhanh, gắn scope.
- **Heap** = dynamic, manual lifetime (cho đến RAII).
- **`new[]` ↔ `delete[]`** — cặp đúng.
- Leak/double-free/dangling = class bug server/engine.
- **Default: không naked `new`** — RAII Phase 3.

## Next Lesson

**Bài 6 — Mảng, C-string vs `std::string`** → `lesson06-arrays-strings.md`

