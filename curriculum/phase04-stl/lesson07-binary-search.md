# Bài 7 — Binary search: lower_bound, upper_bound, binary_search

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Áp dụng binary search **chỉ trên range đã sorted** (theo cùng comparator).
2. Phân biệt `lower_bound`, `upper_bound`, `equal_range`, `binary_search`.
3. Hiểu half-open semantics cho **equal keys** (duplicate).
4. Dùng với `vector`, `map` iterators, và custom comparator.
5. Tránh off-by-one và nhầm O(log n) với unsorted linear find.

## Điều kiện tiên quyết

- Bài 6 (`sort`), Bài 4 (`map` sorted).

## Khái niệm

Binary search trên sorted range — O(log n) comparisons:

```
Sorted: [1][3][3][3][7][9]
         lower_bound(3) → first 3 (index 1)
         upper_bound(3) → first > 3 (index 4)
         equal_range(3) → [lower, upper)
         binary_search(3) → true
         binary_search(4) → false
```

| Function | Returns | Use |
|----------|---------|-----|
| `lower_bound` | First element **≥ value** | Insert position / first match |
| `upper_bound` | First element **> value** | End of equal run |
| `equal_range` | `{lower, upper}` pair | All equal keys |
| `binary_search` | `bool` exists | Chỉ cần yes/no |

**Precondition:** range sorted ascending theo `Compare` (default `operator<`).

## Mental Model

```
Value v = 3 on [1,3,3,3,7]:

  indices:  0  1  2  3  4
            1  3  3  3  7
               ^lower   ^upper
               |--- equal run ---|

Insert 3 keeping sort → lower_bound(3) position
Insert 4 → lower_bound(4) → before 7
```

## Cú pháp

```cpp
#include <algorithm>
#include <vector>

std::vector<int> v{1, 2, 2, 4, 5};
int x = 2;

auto lo = std::lower_bound(v.begin(), v.end(), x);
auto hi = std::upper_bound(v.begin(), v.end(), x);
bool found = std::binary_search(v.begin(), v.end(), x);

auto [eq_lo, eq_hi] = std::equal_range(v.begin(), v.end(), x);  // C++17

// Custom comparator (descending):
auto it = std::lower_bound(v.begin(), v.end(), x, std::greater<int>{});
```

## Ví dụ 1 — Beginner

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{10, 20, 30, 40, 50};
    int target = 30;
    if (std::binary_search(v.begin(), v.end(), target))
        std::cout << "Found\n";
    else
        std::cout << "Not found\n";
    return 0;
}
```

## Ví dụ 2 — Real World

Sorted player scores — tìm slot insert giữ rank:

```cpp
#include <algorithm>
#include <vector>

struct ScoreEntry { int score; int player_id; };

void insert_score(std::vector<ScoreEntry>& board, ScoreEntry entry) {
    auto it = std::lower_bound(board.begin(), board.end(), entry.score,
        [](const ScoreEntry& e, int s) { return e.score < s; });
    board.insert(it, entry);
}
```

Leaderboard sorted by score — insert O(n) shift nhưng find position O(log n).

## Ví dụ 3 — Common Mistake

Binary search trên **unsorted** data:

```cpp
std::vector<int> v{5, 1, 4, 2};
std::binary_search(v.begin(), v.end(), 4);  // undefined behavior / wrong answer
```

Không crash guaranteed — **wrong result** — bug cực khó.

Hoặc sorted ascending nhưng dùng `greater` comparator nhầm.

## Ví dụ 4 — Professional

Count occurrences với `equal_range`:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int count_value(const std::vector<int>& v, int x) {
    auto [lo, hi] = std::equal_range(v.begin(), v.end(), x);
    return static_cast<int>(std::distance(lo, hi));
}

int main() {
    std::vector<int> v{1, 2, 2, 2, 3};
    std::cout << count_value(v, 2) << '\n';  // 3
    return 0;
}
```

`map::equal_range(key)` tương tự — O(log n) trên tree.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Unsorted range | `sort` trước hoặc dùng `find` |
| Nhầm lower vs upper | lower = first ≥; upper = first > |
| Comparator không khớp sort | Cùng Compare object |
| `binary_search` cần iterator | Không trả vị trí — dùng lower_bound |

## Deep Dive

**`map::lower_bound(k)`:** iterator to first element with key ≥ k — không cần vector.

**Homogeneous vs heterogeneous compare (C++14):** `lower_bound(it, it, key, transparent_comp)`.

**`std::set` + binary_search algorithms:** dùng set iterators như vector — vẫn random? No — set bidirectional; `lower_bound` on set is member O(log n).

Actually for associative containers, prefer member `find` / `lower_bound` — O(log n) native.

## Practice

### Level 1 — Basic (~5)

1. Precondition của binary_search?
2. `lower_bound` trả về phần tử nào liên quan value?
3. `upper_bound(5)` trên [1,3,5,5,7] trỏ đâu?
4. `binary_search` trả về gì?
5. Complexity?

### Level 2 — Understanding (~5)

6. Đếm số lần xuất hiện x trong sorted vector.
7. Insert sorted — dùng hàm nào tìm vị trí?
8. Khác `find` vs `binary_search`?
9. `equal_range` vs gọi lower + upper riêng?
10. map đã sorted — cần std::sort trước lower_bound?

### Level 3 — Application (~3)

11. Range query: count scores in [lo, hi] on sorted array.
12. Implement `contains_sorted(v, x)` returning bool.
13. Vẽ lower/upper for value 5 in [1,5,5,5,5,9].

### Level 4 — Challenge (~2)

14. Lower bound on sorted `vector<string>` with prefix "ab".
15. Merge two sorted vectors — two-pointer vs binary search insert.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- Sorted ascending (same comp); first ≥ value; index after last 5 (at 7); bool; O(log n).

### Bài 6
- `distance(equal_range(v.begin(), v.end(), x))`.

### Bài 7
- `lower_bound` then `vector::insert`.

### Bài 8
- find O(n) any container; binary_search O(log n) sorted only, bool only.

### Bài 9
- equal_range one pass, equivalent pair.

### Bài 10
- map always sorted — use `m.lower_bound(k)` member, no sort.

### Bài 11

```cpp
auto lo = std::lower_bound(v.begin(), v.end(), low);
auto hi = std::upper_bound(v.begin(), v.end(), high);
return std::distance(lo, hi);
```

### Bài 12
- `return std::binary_search(v.begin(), v.end(), x);`

### Bài 13
- lower → index 1; upper → index 5 (first 9).

### Bài 14
- Custom comp comparing string prefix — or lower_bound with string "ab" and comp `less<>` for transparent.

### Bài 15
- Two-pointer merge O(n+m); repeated lower_bound insert O(n log n) — merge wins.

</details>

## Debugging Challenge

```cpp
std::vector<int> v{3, 1, 2};
std::sort(v.begin(), v.end());
auto it = std::lower_bound(v.begin(), v.end(), 2);
std::sort(v.begin(), v.end(), std::greater{});  // re-sort desc
std::cout << *it;  // still use old it
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** `it` invalid after sort reorder — wrong value or UB.
2. **Fix:** Recompute lower_bound after resort with matching comparator.
3. **Why:** Iterator may point to wrong element after order change; if reallocate, worse.

</details>

## Quiz

1. lower_bound vs upper_bound one-liner?
2. binary_search gives iterator?
3. equal_range return type C++17?
4. Worst mistake with binary search?
5. map::find vs std::binary_search on map iterators?

## Homework

1. Implement frequency table từ sorted array duplicates — equal_range loop.
2. Insert N keys vào sorted vector — đo insert vs vector push + sort cuối.
3. Practice cppreference examples on paper — 5 values trace.

## What You Should Remember

- **Sorted first** — same ordering as comparator.
- lower = first ≥ ; upper = first > ; gap = equal range.
- Cần vị trí → `lower_bound`; chỉ cần bool → `binary_search`.

## Next Lesson

**Bài 8 — `std::string` và `std::string_view`.**

