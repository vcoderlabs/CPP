# Bài 6 — Core algorithms: sort, find_if, transform, accumulate, erase-remove

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Dùng STL algorithms thay vòng lặp tay — iterator range `[first, last)`.
2. Thành thạo `sort`, `find`/`find_if`, `transform`, `accumulate`, `copy`.
3. Áp dụng **erase-remove idiom** — hiểu tại sao cần hai bước.
4. Truyền lambda / function object làm predicate hoặc unary op.
5. Chọn complexity phù hợp và tránh invalidate iterator sai cách.

## Điều kiện tiên quyết

- Bài 1 (iterators), Bài 2 (vector).

## Khái niệm

Algorithms **không sở hữu** dữ liệu — chỉ thao tác qua iterators:

```cpp
template<class It, class Pred>
It std::find_if(It first, It last, Pred p);

// Gọi:
auto it = std::find_if(v.begin(), v.end(), [](int x){ return x > 10; });
```

**`std::sort`:** O(n log n), không stable — dùng `stable_sort` nếu giữ thứ tự equal.

**`std::transform`:** map range → output (cùng size hoặc back_inserter).

**`std::accumulate`:** fold range (+ init) — `#include <numeric>`.

**Erase-remove idiom:**

```cpp
v.erase(std::remove(v.begin(), v.end(), value), v.end());
// remove = shift "giữ lại" về đầu, trả iterator new_logical_end
// erase = thực sự xóa size container
```

`remove` / `remove_if` **không** thu nhỏ container — chỉ overwrite + return new end.

## Mental Model

```
remove_if (predicate false = remove):

  Before: [1][2][3][4][5]  remove even
  After:  [1][3][5][3][4][5]  size still 6!
           └── kept ──┘  garbage tail
  erase(new_end, end) → size 3
```

## Cú pháp

```cpp
#include <algorithm>
#include <numeric>
#include <vector>
#include <iterator>

std::vector<int> v{3, 1, 4, 1, 5};
std::sort(v.begin(), v.end());

int sum = std::accumulate(v.begin(), v.end(), 0);

std::vector<int> doubled(v.size());
std::transform(v.begin(), v.end(), doubled.begin(),
    [](int x) { return x * 2; });

v.erase(std::remove(v.begin(), v.end(), 1), v.end());
```

C++17 parallel (optional): `std::execution::par` — cần `<execution>` và lib support.

## Ví dụ 1 — Beginner

Sort + find:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{5, 2, 8, 2, 1};
    std::sort(v.begin(), v.end());
    auto it = std::find(v.begin(), v.end(), 8);
    if (it != v.end())
        std::cout << "Found at index " << std::distance(v.begin(), it) << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Normalize damage values server-side:

```cpp
#include <algorithm>
#include <numeric>
#include <vector>

void clamp_damage(std::vector<float>& damages, float min_d, float max_d) {
    std::transform(damages.begin(), damages.end(), damages.begin(),
        [=](float d) {
            return std::clamp(d, min_d, max_d);
        });
}

float total_damage(const std::vector<float>& damages) {
    return std::accumulate(damages.begin(), damages.end(), 0.f);
}
```

In-place transform tiết kiệm memory.

## Ví dụ 3 — Common Mistake

Chỉ gọi `remove` không `erase`:

```cpp
std::vector<int> v{1, 2, 3, 2, 1};
std::remove(v.begin(), v.end(), 2);
// v.size() still 5! v might print 1,3,1,2,1 garbage in tail
```

**Fix:** luôn pair với `erase`.

Hoặc C++20: `std::erase(v, 2);` / `std::erase_if(v, pred)` — container-specific helper.

## Ví dụ 4 — Professional

Remove disconnected entities — `erase_if` (C++20):

```cpp
#include <algorithm>
#include <vector>

struct Entity { int id; bool active; };

void purge_inactive(std::vector<Entity>& entities) {
#if __cplusplus >= 202002L
    std::erase_if(entities, [](const Entity& e) { return !e.active; });
#else
    entities.erase(
        std::remove_if(entities.begin(), entities.end(),
            [](const Entity& e) { return !e.active; }),
        entities.end());
#endif
}
```

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| `sort` on list | list::sort member — no random access |
| Output iterator size mismatch | `resize` dest hoặc `back_inserter` |
| Modify container trong `for` + erase | erase-remove hoặc erase return iterator |
| Quên `#include <numeric>` | accumulate ở numeric header |

## Deep Dive

**`remove` stability:** giữ relative order phần tử **kept**.

**Comparator sort:** `sort(v.begin(), v.end(), std::greater<>{});`

**`copy_if` + back_inserter:** filter sang vector mới không mutate gốc.

**Algorithm complexity table:** sort O(n log n); find O(n); binary search O(log n) on sorted (Bài 7).

## Practice

### Level 1 — Basic (~5)

1. Algorithm nhận range dạng gì?
2. `remove` có giảm `size()` không?
3. Header cho `accumulate`?
4. `find_if` vs `find`?
5. `sort` stable mặc định?

### Level 2 — Understanding (~5)

6. Viết erase-remove xóa số chẵn.
7. `transform` in-place khi nào an toàn?
8. `accumulate` với custom op?
9. Sort vector of struct by field?
10. Tại sao list không dùng `std::sort`?

### Level 3 — Application (~3)

11. Pipeline: read ints → filter >0 → square → sum.
12. Fix loop erase trong vector while iterating forward.
13. Count words length > 5 — find_if + count pattern.

### Level 4 — Challenge (~2)

14. Implement `stable_filter` giữ order — copy_if vs erase-remove tradeoff.
15. Sort players by score desc, tie-break by name — custom comparator.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- `[first,last)`; remove không shrink; `<numeric>`; find_if có predicate; sort không stable.

### Bài 6

```cpp
v.erase(std::remove_if(v.begin(), v.end(),
    [](int x){ return x % 2 == 0; }), v.end());
```

### Bài 7
- Input/output không overlap (trừ unary in-place được define).

### Bài 8
- `std::accumulate(v.begin(), v.end(), 1, std::multiplies<>{});`

### Bài 9

```cpp
std::sort(players.begin(), players.end(),
    [](const Player& a, const Player& b){ return a.score > b.score; });
```

### Bài 10
- Requires random access iterators.

### Bài 11
- filter copy_if; transform; accumulate — hoặc single loop for clarity.

### Bài 12
- Dùng erase-remove hoặc `for (it = v.begin(); it != v.end(); ) it = cond ? v.erase(it) : ++it;`

### Bài 13
- `std::count_if(words.begin(), words.end(), [](string_view w){ return w.size()>5; });`

### Bài 14
- copy_if = stable, extra alloc; erase-remove = in-place, faster.

### Bài 15

```cpp
std::sort(players.begin(), players.end(),
    [](const auto& a, const auto& b) {
        if (a.score != b.score) return a.score > b.score;
        return a.name < b.name;
    });
```

</details>

## Debugging Challenge

```cpp
std::vector<int> v{1,2,3,4,5};
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it % 2 == 0)
        v.erase(it);
}
std::cout << v.size();
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** size likely 2 or crash — skip elements after erase.
2. **Fix:** erase-remove idiom hoặc `it = v.erase(it)` without extra ++.
3. **Why:** erase invalidates `it`, ++ skips next element.

</details>

## Quiz

1. Erase-remove cần mấy bước?
2. `stable_sort` khác `sort`?
3. Lambda trong algorithm capture by ref — rủi ro?
4. C++20 erase vector element one-liner?
5. Algorithm có allocate memory?

## Homework

1. Sort file lines alphabetically — vector string + sort.
2. Implement running average với accumulate partial (window).
3. Refactor 3 vòng for tay → algorithms trong project cũ.

## What You Should Remember

- **Algorithms + iterators** = generic, container-agnostic logic.
- **remove ≠ erase** — idiom là chuẩn C++03–17; C++20 có `std::erase`.
- Custom comparator/lambda — Modern C++ style thay function pointer.

## Next Lesson

**Bài 7 — Binary search:** `lower_bound`, `upper_bound`, `binary_search`.

