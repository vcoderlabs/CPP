# Bài 9 — Control flow: if/switch/loops Modern C++

> Phase 1 · Core Language Foundations · Độ khó ★★☆☆☆

## Mục tiêu học tập

1. Viết **`if`/`else`**, **`switch`**, vòng **`for`/`while`/`do-while`** rõ ràng, không bug off-by-one.
2. Dùng **range-based for** làm default duyệt container/array.
3. Hiểu **scope trong `if` init-statement** (C++17) và **`[[fallthrough]]`**.
4. Preview **`if constexpr`** — nhánh compile-time (Phase 7–8).
5. Tránh `switch` thiếu `break` và loop vô hạn vô tình.

## Điều kiện tiên quyết

- Bài 1–8.

## Khái niệm

Control flow điều hướng **thứ tự thực thi** lệnh CPU — branch và jump.

**Modern habits:**
- Prefer **range-for** over index khi không cần index.
- **`switch`** trên integral/enum — không `switch` on `string` trực tiếp.
- Init trong `if`: `if (auto it = find(...); it != end)`.

**`if constexpr`:** điều kiện **compile-time** — nhánh false không được instantiate (template context).

## Mental Model

```
if (cond) { A } else { B }
     │
     ├─ true  → A
     └─ false → B

for (init; check; step) { body }
  init once → loop: check → body → step → check ...
```

## Cú pháp

```cpp
if (int x = compute(); x > 0)
    use(x);

switch (cmd) {
case 1: action(); break;
case 2: [[fallthrough]];  // intentional
case 3: other(); break;
default: break;
}

for (int n : values)
    process(n);

if constexpr (sizeof(int) == 4) {
    // compiled only if true
}
```

## Ví dụ 1 — Beginner

Range-based for:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> scores{90, 75, 88};

    for (int s : scores)
        std::cout << s << ' ';
    std::cout << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Dispatch packet type — `switch`:

```cpp
#include <iostream>
#include <cstdint>

enum class Opcode : std::uint8_t { Ping = 1, Pong = 2, Chat = 3 };

void handle(Opcode op) {
    switch (op) {
    case Opcode::Ping:
        std::cout << "ping\n";
        break;
    case Opcode::Pong:
        std::cout << "pong\n";
        break;
    case Opcode::Chat:
        std::cout << "chat\n";
        break;
    }
}

int main() {
    handle(Opcode::Ping);
    return 0;
}
```

`enum class` — không implicit convert to int (Modern).

## Ví dụ 3 — Common Mistake

Switch fallthrough bug:

```cpp
switch (x) {
case 1:
    do_a();
    // missing break → falls into case 2
case 2:
    do_b();
    break;
}
```

| Fix | |
|-----|--|
| Thêm `break` | Mỗi case độc lập |
| `[[fallthrough]]` | Document chủ ý |

Off-by-one:

```cpp
for (int i = 0; i <= n; ++i)  // often should be i < n
```

## Ví dụ 4 — Professional

`if` init + const — giới hạn scope:

```cpp
#include <iostream>
#include <optional>
#include <string_view>

std::optional<int> parse_int(std::string_view s) {
    if (s == "42") return 42;
    return std::nullopt;
}

int main() {
    if (auto v = parse_int("42"); v.has_value())
        std::cout << *v << '\n';
    // v không visible ở đây
    return 0;
}
```

## Common Mistakes

1. Gán `=` trong `if (x = 5)` thay vì `==`.
2. Loop `while (true)` không break/return.
3. `switch` on float — illegal.
4. Dùng index for khi range-for đủ — verbose + bounds risk.
5. `if constexpr` trong non-template (C++17 rules) — context hạn chế; demo trong template Phase 7.

## Deep Dive

### Short-circuit

`a && b` — nếu `a` false, không evaluate `b`. Quan trọng `if (ptr && *ptr)`.

### Loop unrolling

Compiler tối ưu — bạn viết rõ ràng trước.

### `for (;;)` vs `while(true)`

Tương đương — game loop thường `while (running)`.

## Practice

### Level 1 — Basic (~5)

1. In số 1–10 `for`.
2. `while` đọc đến điều kiện giả lập.
3. `switch` 3 case enum.
4. Range-for `string` in từng char.
5. `if-else` chain grade A/B/C.

### Level 2 — Understanding (~5)

6. `do-while` khác `while`?
7. Scope biến trong `for (int i...)`?
8. `if constexpr` vs `if` runtime?
9. Khi nào cần index loop?
10. `break` vs `continue`?

### Level 3 — Application (~3)

11. FizzBuzz 1–100.
12. Menu CLI `switch` quit/play/settings.
13. Tìm phần tử trong `vector` — `if` init optional.

### Level 4 — Challenge (~2)

14. Deduplicate switch cases bằng `enum class` + map (preview).
15. Viết template `print_type()` dùng `if constexpr` sizeof.

### Level 5 — Expert Challenge

16. Structured binding in range-for (Phase 4) — `for (auto& [k,v] : map)`.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 6
- `do-while` body runs at least once.

### Bài 11 — FizzBuzz sketch
```cpp
for (int i = 1; i <= 100; ++i) {
    if (i % 15 == 0) std::cout << "FizzBuzz\n";
    else if (i % 3 == 0) std::cout << "Fizz\n";
    else if (i % 5 == 0) std::cout << "Buzz\n";
    else std::cout << i << '\n';
}
```

</details>

## Debugging Challenge

```cpp
int i = 0;
while (i < 10) {
    if (i % 2 == 0) continue;
    std::cout << i;
    ++i;
}
// infinite loop when i even?
```

Find and fix.

<details>
<summary>SPOILER — Debugging</summary>

`continue` skips `++i` when i even — infinite. Move increment or use for-loop.

</details>

## Quiz

1. Range-for on array?
2. Switch requires?
3. `if constexpr` evaluated when?
4. Fallthrough default in switch?
5. `==` vs `=` in condition?

## Homework

1. Game loop pseudo `while(running)` + switch input.
2. Refactor index loop → range-for where safe.
3. One `if` with init-statement (C++17).

## What You Should Remember

- **Range-for** first for collections.
- **`switch` + break** or documented fallthrough.
- **`if` init** giữ scope chặt.
- Off-by-one và `continue` skip increment — hay gặp.
- **`if constexpr`** = compile-time branch in templates.

## Next Lesson

**Bài 10 — Hàm: tham số, return, overload** → `lesson10-functions.md`

