# Bài 4 — Scope, storage duration, lifetime

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Phân biệt **scope** (tên nhìn thấy ở đâu) vs **lifetime** (object sống bao lâu).
2. Nắm bốn **storage duration**: automatic, static, thread, dynamic.
3. Dự đoán thời điểm constructor/destructor chạy (preview Phase 2).
4. Tránh **dangling reference** — tham chiếu tới object đã chết.
5. Hiểu block scope `{}` và shadowing.

## Điều kiện tiên quyết

- Bài 1–3 (biến, const).

## Khái niệm

**Scope** = vùng mã nguồn mà **tên** hợp lệ (block, function, namespace, class…).

**Lifetime** = khoảng thời gian object **tồn tại trong memory** (từ init đến destroy).

**Storage duration** = quy tắc runtime giữ object sống bao lâu:

| Duration | Ví dụ | Vùng nhớ (typical) |
|----------|-------|---------------------|
| **Automatic** | Local trong block | Stack |
| **Static** | `static` local/global | Static/data segment |
| **Thread** | `thread_local` | Per-thread storage |
| **Dynamic** | `new` / `delete` | Heap (Bài 5) |

Scope hết **≠** lifetime hết (ví dụ: reference/pointer ra ngoài scope → dangling).

## Mental Model

```cpp
void foo() {
    int a{1};           // automatic: sinh khi vào foo, chết khi thoát foo
    static int calls{0}; // static: sống cả program; init 1 lần
    ++calls;
}  // a destroyed here; calls remains

int g{0};               // static duration, global scope
```

```
Program timeline:
|-- g init (before main) --|-- main runs --|-- g destroy (after main) --|
                              |-- foo: a --|
                              calls persists ─────────────────────────────►
```

## Cú pháp

```cpp
{
    int x{1};              // block scope, automatic
}   // x dead — không dùng tên x

static int counter{0};     // file scope static — internal linkage nếu trong .cpp

thread_local int tid_slot{0};  // Phase 9 preview

int* p = new int{42};      // dynamic — Bài 5
delete p;
```

Shadowing:

```cpp
int x{1};
{
    int x{2};   // inner x che outer x
    std::cout << x;  // 2
}
std::cout << x;  // 1
```

## Ví dụ 1 — Beginner

Scope block — tên biến:

```cpp
#include <iostream>

int main() {
    int score{100};
    {
        int bonus{10};
        score += bonus;
    }
    // std::cout << bonus;  // ERROR: bonus out of scope
    std::cout << score << '\n';
    return 0;
}
```

`bonus` automatic — lifetime kết thúc tại `}` trong.

## Ví dụ 2 — Real World

Đếm số lần gọi hàm log (static local):

```cpp
#include <iostream>

void log_event() {
    static int count{0};   // init once, persist
    ++count;
    std::cout << "event #" << count << '\n';
}

int main() {
    log_event();  // 1
    log_event();  // 2
    return 0;
}
```

Dùng cho ID generator nội bộ module — cẩn thận thread-safety (Phase 9).

## Ví dụ 3 — Common Mistake

Trả reference tới local — **dangling**:

```cpp
#include <iostream>

int& bad() {
    int local{42};
    return local;    // UB — reference to dead object
}

int main() {
    int& r = bad();
    std::cout << r << '\n';  // UB
    return 0;
}
```

| | |
|--|--|
| Compile? | Có thể chỉ **warning** |
| Runtime | UB — crash/garbage |

Fix: return **by value**, `static` (hiếm), hoặc heap + ownership (Phase 3).

## Ví dụ 4 — Professional

Lifetime rõ ràng — không lộ pointer ra ngoài scope stack object:

```cpp
#include <iostream>
#include <string>

std::string make_label(int id) {   // by value — copy/move (Phase 5)
    std::string s = "entity-" + std::to_string(id);
    return s;                      // NRVO / move — s vivacious until return completes
}

int main() {
    std::string label = make_label(7);
    std::cout << label << '\n';
    return 0;
}  // label destroyed
```

## Common Mistakes

1. Nghĩ scope hết thì "memory tự giải phóng" cho mọi thứ — **chỉ automatic** pop stack.
2. `static` local nghĩ thread-safe mặc định — **không** (Phase 9).
3. Global khởi tạo phức tạp — static initialization order fiasco (Phase 11 preview).
4. Shadowing che bug — `-Wshadow` (GCC/Clang).
5. Reference member bind tới temporary ngắn hạn — extend rules (Bài 8).

## Deep Dive

### Automatic storage

Fast allocate/deallocate = adjust stack pointer. Không fragment heap.

### Static zero-init vs dynamic-init

```cpp
int a;              // zero-init (static/global) then...
int b{5};           // dynamic-init with 5
```

Local automatic **không** zero-init mặc định.

### Lifetime vs scope của `for` (C++98 vs Modern)

```cpp
for (int i = 0; i < n; ++i) { }  // i scope trong for
```

## Practice

### Level 1 — Basic (~5)

1. Vẽ scope `{}` cho 2 biến lồng nhau.
2. `static int c;` trong hàm — in 3 lần gọi.
3. Automatic vs static — ai sống lâu hơn?
4. Global `int g;` init mặc định?
5. Local `int x;` init mặc định?

### Level 2 — Understanding (~5)

6. Return `int&` local — UB tại dòng nào?
7. `thread_local` khác `static`?
8. Dynamic duration bắt đầu/kết thúc khi nào?
9. Shadowing — outer `x` có đổi khi inner `x` đổi?
10. `string` local return by value — lifetime?

### Level 3 — Application (~3)

11. Refactor hàm trả `string&` thành an toàn.
12. Module counter `static` — API `get_count()`.
13. Vẽ timeline: global, main local, static local.

### Level 4 — Challenge (~2)

14. Giải thích "stack unwinding" khi exception (Bài 13 preview).
15. `const static int N{10};` trong class (preview Phase 2) — storage?

### Level 5 — Expert Challenge

16. Static init order across `.cpp` files — một ví dụ bug và fix (function-local static).

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 4–5
- **4:** Static/global → zero (0).
- **5:** Automatic local → **indeterminate** (UB if read).

### Bài 6
- UB khi `local` destroyed at `}` nhưng reference used in `main`.

### Bài 10
- Temporary/materialized return extends until `label` init complete; `label` owns copy.

### Bài 11
- Return `std::string` by value.

</details>

## Debugging Challenge

```cpp
const std::string& get_name() {
    std::string tmp = "player";
    return tmp;
}
```

Find / explain / fix / sanitizer?

<details>
<summary>SPOILER — Debugging</summary>

1. Reference to destroyed `tmp`.
2. Return by value `std::string`.
3. ASan có thể không bắt mọi dangling ref — design tránh pattern.

</details>

## Quiz

1. Scope vs lifetime?
2. Stack object duration?
3. `static` local init mấy lần?
4. Dangling reference?
5. Block `{}` tạo scope mới?

## Homework

1. Sketch 3 loại duration trên timeline ASCII.
2. Sửa 2 hàm trả reference/pointer tới local.
3. Bật `-Wshadow`, fix 1 warning.

## What You Should Remember

- **Scope** = tên; **lifetime** = object; **duration** = quy tắc runtime.
- Automatic = stack; static = cả program; dynamic = heap.
- **Never** return ref/pointer to local automatic.
- `static` local ≠ thread-safe.
- Block `{}` là công cụ kiểm soát tên và lifetime ngắn.

## Next Lesson

**Bài 5 — Stack vs heap; `new`/`delete`** → `lesson05-stack-heap.md`

