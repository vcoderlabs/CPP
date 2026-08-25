# Bài 1 — Iterators: khái niệm, phân loại, invalidation

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Giải thích iterator là **giao diện trừu tượng** giữa container và algorithm.
2. Phân biệt iterator categories: input, forward, bidirectional, random access.
3. So sánh iterator vs pointer — khi nào tương đương, khi nào khác.
4. Nhận biết **iterator invalidation** và hậu quả UB nếu dùng iterator đã hỏng.
5. Dùng `begin()`/`end()`, range-based for, và `std::distance` an toàn.

## Điều kiện tiên quyết

- Phase 3 (RAII, smart pointers cơ bản).
- Phase 1: pointer, reference, range-based for.
- Toolchain: C++17 trở lên (`-std=c++17`); VS Code + CMake như các phase trước.

## Khái niệm

STL tách **container** (lưu dữ liệu) khỏi **algorithm** (xử lý dữ liệu) bằng **iterator** — object mô phỏng con trỏ nhưng không nhất thiết là địa chỉ bộ nhớ thật.

```
Container          Iterator              Algorithm
┌─────────┐        ┌──────┐              ┌─────────────┐
│ [a][b][c]│ ◄──── │ it   │ ───────────► │ std::find   │
└─────────┘        └──────┘              └─────────────┘
     ▲                  │
     └── *it, ++it ──────┘
```

**Half-open range `[begin, end)`:** `end()` trỏ **sau** phần tử cuối — không dereference `end()`.

**Iterator categories** (tăng dần khả năng):

| Category | `++` | `--` | `+ n` | `[]` | Ví dụ |
|----------|------|------|-------|------|-------|
| Input | ✓ | ✗ | ✗ | ✗ | `istream_iterator` |
| Forward | ✓ | ✗ | ✗ | ✗ | `forward_list` |
| Bidirectional | ✓ | ✓ | ✗ | ✗ | `list`, `set` |
| Random access | ✓ | ✓ | ✓ | ✓ | `vector`, `deque` |

**Invalidation:** thao tác thay đổi cấu trúc container (insert, erase, reallocate…) có thể làm iterator **không còn hợp lệ**. Dùng iterator invalid → **UB** (crash, dữ liệu sai).

## Mental Model

```
vector trước push_back (capacity đầy):

  [10][20][30][?][?]     begin() ──► [10]
   ▲                    end()   ──► sau [30]
   data buffer (heap)

push_back(40) → reallocate → buffer MỚI:

  [10][20][30][40]       iterator cũ trỏ buffer CŨ → INVALID
```

Iterator **không sở hữu** phần tử — chỉ "chỉ tay". Container sở hữu; khi container đổi layout, "chỉ tay" có thể trỏ vào không gian.

## Cú pháp

```cpp
#include <vector>
#include <algorithm>
#include <iterator>

std::vector<int> v{1, 2, 3};
auto it = v.begin();       // iterator to first
auto end_it = v.end();     // past-the-end

for (auto it = v.begin(); it != v.end(); ++it)
    std::cout << *it;

for (const auto& x : v)    // range-for = sugar cho begin/end
    std::cout << x;

std::size_t n = std::distance(v.begin(), v.end());
```

Const iterator: `v.cbegin()`, `v.cend()` — không sửa qua iterator.

## Ví dụ 1 — Beginner

Duyệt vector bằng iterator:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> scores{90, 85, 72};
    for (auto it = scores.begin(); it != scores.end(); ++it)
        std::cout << *it << ' ';
    std::cout << '\n';
    return 0;
}
```

Compile (mọi OS): `clang++ -std=c++17 -Wall -Wextra -o iter_demo iter_demo.cpp`

## Ví dụ 2 — Real World

Tìm player ID đầu tiên > threshold trong game lobby:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> player_ids{101, 205, 310, 88};
    constexpr int threshold{200};

    auto it = std::find_if(player_ids.begin(), player_ids.end(),
        [threshold](int id) { return id > threshold; });

    if (it != player_ids.end())
        std::cout << "First high ID: " << *it << '\n';
    else
        std::cout << "None found\n";
    return 0;
}
```

Algorithm nhận **cặp iterator** — không cần biết `vector` hay `deque`.

## Ví dụ 3 — Common Mistake

```cpp
std::vector<int> v{1, 2, 3};
auto it = v.begin();
v.push_back(4);          // có thể reallocate
std::cout << *it;        // UB nếu reallocate xảy ra
```

- **Compiler:** không báo lỗi.
- **Runtime:** crash hoặc in số ngẫu nhiên.
- **Fix:** lấy lại iterator sau thao tác thay đổi cấu trúc, hoặc dùng index.

## Ví dụ 4 — Professional

Const iterator + algorithm không mutate:

```cpp
#include <algorithm>
#include <numeric>
#include <vector>

double average(const std::vector<int>& v) {
    if (v.empty()) return 0.0;
    return static_cast<double>(
        std::accumulate(v.cbegin(), v.cend(), 0)) / v.size();
}
```

`cbegin`/`cend` — API read-only an toàn cho caller.

## Common Mistakes

| Lỗi | Hậu quả |
|-----|---------|
| Dereference `end()` | UB |
| Giữ iterator qua `push_back`/`insert` trên vector | UB sau reallocate |
| So sánh iterator từ **hai container khác nhau** | UB (trừ `end()` cùng container) |
| Dùng `it + 5` trên `list` | Compile error — không random access |

## Deep Dive

**Iterator vs pointer:** `vector<int>::iterator` thường là pointer hoặc gần pointer; `list<int>::iterator` là node handle — vẫn hỗ trợ `*`, `++` nhưng không phải địa chỉ liên tục.

**`std::iterator` (deprecated C++17):** đừng kế thừa — custom iterator implement trực tiếp hoặc dùng `std::ranges` (Bài 9).

**Sentinel:** C++20 cho phép `begin()` + sentinel khác kiểu (`std::ranges::find`).

## Practice

Làm **trước**, đừng mở SPOILER.

### Level 1 — Basic (~5)

1. `[begin, end)` nghĩa là gì? Có dereference `end()` không?
2. Container nào có random access iterator?
3. `*it` làm gì?
4. Range-based for dùng iterator nào?
5. Invalidation là gì?

### Level 2 — Understanding (~5)

6. Vì sao `list::iterator` không có `operator+`?
7. Sau `v.clear()`, iterator cũ còn hợp lệ không?
8. `const auto& x : v` vs `auto& x : v` — khác gì?
9. `std::distance(it1, it2)` trên `list` — độ phức tạp?
10. Algorithm cần input iterator — forward iterator có dùng được không?

### Level 3 — Application (~3)

11. Viết vòng lặp in phần tử chẵn của `vector<int>` bằng iterator (không range-for).
12. Dự đoán output nếu dereference `end()` — giải thích UB.
13. Vẽ ASCII: iterator trước/sau `erase` một phần tử giữa vector.

### Level 4 — Challenge (~2)

14. Viết hàm `print_reverse(const std::vector<int>&)` dùng `rbegin`/`rend`.
15. Tìm bug: giữ `auto it = v.begin()` rồi `v.insert(v.begin(), 0)` — tại sao nguy hiểm?

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- **Expected:** Half-open = từ begin đến trước end; không dereference end; vector/deque/array/string = random access; `*it` đọc/ghi phần tử; range-for = begin→end; invalidation = iterator trỏ sai sau mutate.
- **Why:** Chuẩn STL half-open range; categories quyết định operator khả dụng.

### Bài 6
- **Expected:** `list` = bidirectional, không random access.
- **Why:** Linked list — không contiguous memory.

### Bài 7
- **Expected:** Không hợp lệ (trừ implementation-defined edge cases — coi như invalid).
- **Why:** Container rỗng, không còn phần tử tương ứng.

### Bài 8
- **Expected:** `const auto&` read-only alias; `auto&` có thể sửa phần tử.
- **Why:** Const propagation qua reference.

### Bài 9
- **Expected:** O(n) trên list — phải walk từng bước.
- **Why:** Không `it + k`.

### Bài 10
- **Expected:** Có — forward ⊇ input requirements.
- **Why:** Category hierarchy — mạnh hơn thỏa yêu cầu yếu hơn.

### Bài 11 — Solution

```cpp
for (auto it = v.begin(); it != v.end(); ++it)
    if (*it % 2 == 0) std::cout << *it << ' ';
```

### Bài 12
- **Expected:** UB — không có object tại `end()`.
- **Sanitizer:** có thể không bắt; valgrind/ASan tùy case.

### Bài 13
- **Expected:** Iterator trỏ phần tử bị xóa invalid; iterator sau erase (return của erase) valid.

### Bài 14 — Solution

```cpp
void print_reverse(const std::vector<int>& v) {
    for (auto it = v.rbegin(); it != v.rend(); ++it)
        std::cout << *it << ' ';
}
```

### Bài 15
- **Expected:** `insert` at begin có thể reallocate toàn bộ → `it` invalid.
- **Fix:** `it = v.begin() + offset` sau insert, hoặc dùng index.

</details>

## Debugging Challenge

```cpp
std::vector<int> v{1, 2, 3};
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it == 2)
        v.erase(it);
}
// Kỳ vọng: {1, 3} — thực tế: ???
```

1. **Find:** Output thực tế?
2. **Explain:** Iterator invalidation + skip element.
3. **Fix:** Dùng return của `erase` hoặc erase-remove idiom.
4. **Sanitizer:** ASan có thể bắt use-after-invalidation.

<details>
<summary>SPOILER — Debugging</summary>

1. Thường `{1}` hoặc crash — sau erase, `++it` trên iterator invalid.
2. Erase invalidates `it`; skip phần tử kế (3).
3. `it = v.erase(it);` (không `++it` thêm) hoặc `std::remove` + `erase`.
4. ASan/UBSan có thể phát hiện tùy implementation.

</details>

## Quiz

1. `end()` trỏ vào phần tử cuối hay sau phần tử cuối?
2. Iterator category của `std::set`?
3. Dùng iterator sau `vector::push_back` — an toàn không?
4. `cbegin()` khác `begin()` thế nào?
5. Algorithm nhận gì thay vì cả container?

## Homework

1. In vector bằng 3 cách: index, iterator, range-for — so sánh readability.
2. Đọc cppreference `vector::iterator` — ghi 3 quy tắc invalidation.
3. Thử compile `list::iterator + 2` — đọc error message.

## What You Should Remember

- Iterator = cầu nối container ↔ algorithm; range = `[begin, end)`.
- Category quyết định `++`, `--`, `+ n`, `[]`.
- **Invalidation** là nguồn bug tinh vi — luôn hỏi "container vừa đổi layout chưa?"
- Range-for là sugar — hiểu iterator bên dưới mới debug được STL.

## Next Lesson

**Bài 2 — `std::vector`:** growth strategy, amortized O(1), invalidation chi tiết.

