# Bài 9 — Ranges & views (C++20): filter, transform, take, drop

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Hiểu **range** = `[begin, end)` abstraction; **view** = lazy, non-owning adapter.
2. Compose pipeline: `filter` → `transform` → `take` → `drop` với `|`.
3. So sánh ranges vs classic algorithms + iterators.
4. Biết khi nào **materialize** (`ranges::to`, vector constructor).
5. Build với `-std=c++20` và `<ranges>`.

## Điều kiện tiên quyết

- Bài 1, 6 (iterators, algorithms).
- Bài 8 (`string_view` — view lifetime tương tự).

## Khái niệm

**C++20 Ranges** mở rộng STL:

```cpp
#include <ranges>
#include <vector>
#include <algorithm>

namespace rv = std::views;

std::vector<int> v{1, 2, 3, 4, 5, 6};

auto pipeline = v
    | rv::filter([](int x) { return x % 2 == 0; })
    | rv::transform([](int x) { return x * 10; })
    | rv::take(2);

// Lazy — chưa chạy cho đến khi iterate
for (int x : pipeline)
    std::cout << x << ' ';  // 20 40
```

**Lazy evaluation:** view không copy container; mỗi phần tử tính khi dereference.

**Ownership:** views borrow — container gốc phải sống trong scope iteration.

```
vector v ──► filter_view ──► transform_view ──► take_view ──► consumer (for_each)
   own           borrow chain (no intermediate containers)
```

## Mental Model

Classic vs Ranges:

```
Classic:
  copy → temp vector → filter loop → another vector

Ranges:
  v | filter | transform | take  →  iterate once, fuse logic
```

**`drop(n)`:** skip n phần tử đầu. **`take(n)`:** lấy tối đa n phần tử.

**`ranges::sort(v)`** — algorithm range overload; **`views::reverse`** — lazy.

## Cú pháp

```cpp
#include <ranges>
#include <vector>
#include <iostream>

namespace rv = std::views;

std::vector<int> nums{5, 1, 4, 2, 8};

// Pipeline
auto evens_doubled = nums
    | rv::filter([](int n) { return n % 2 == 0; })
    | rv::transform([](int n) { return n * 2; });

// Materialize (C++23 ranges::to, hoặc constructor loop)
std::vector<int> result;
for (int x : evens_doubled)
    result.push_back(x);

// iota view
for (int i : rv::iota(0, 5))
    std::cout << i << ' ';

// drop + take slice
auto slice = nums | rv::drop(1) | rv::take(3);
```

Build: `-std=c++20` (Clang/GCC/MSVC). VS Code / CMake: `CXX_STANDARD 20`.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3, 4, 5};
    auto odds = v | std::views::filter([](int x) { return x % 2 != 0; });
    for (int x : odds)
        std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

Output: `1 3 5`

## Ví dụ 2 — Real World

Active entity IDs — filter + transform server snapshot:

```cpp
#include <ranges>
#include <vector>

struct Entity { int id; bool active; };

std::vector<int> active_ids(const std::vector<Entity>& entities) {
    std::vector<int> ids;
    for (int id : entities
            | std::views::filter([](const Entity& e) { return e.active; })
            | std::views::transform([](const Entity& e) { return e.id; }))
        ids.push_back(id);
    return ids;
}
```

Không container trung gian — một pass logic (lazy per element).

## Ví dụ 3 — Common Mistake

```cpp
auto make_pipeline(std::vector<int>& v) {
    return v | std::views::filter([](int x) { return x > 0; });
}
// v destroyed outside → dangling view if stored
```

Views **không** own — không return view referencing local vector.

Hoặc:

```cpp
auto& ref = (v | views::take(3));  // wrong — temporary range
```

## Ví dụ 4 — Professional

Top 5 scores pipeline:

```cpp
#include <algorithm>
#include <ranges>
#include <vector>

std::vector<int> top_five_scores(std::vector<int> scores) {
    std::ranges::sort(scores, std::greater{});
    scores.resize(std::min(scores.size(), std::size_t{5}));
    return scores;
}

// Lazy alternative for read-only display:
void print_top_five(const std::vector<int>& scores) {
    auto sorted_copy = scores;  // need owned copy for sort if const ref
    std::ranges::sort(sorted_copy, std::greater{});
    for (int s : sorted_copy | std::views::take(5))
        (void)s; // print
}
```

Sort mutate — views không sort in-place container unless `ranges::sort` on mutable lvalue.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Store view past container lifetime | Materialize to vector |
| Expect view size O(1) always | Some views = forward, count = O(n) |
| C++17 compiler | Need C++20 |
| Mutate container during view iteration | UB — like iterator invalidation |
| `views::split` lifetime (string) | Care with temporaries |

## Deep Dive

**Range concepts:** `range`, `sized_range`, `view` — Phase 7/8 deep hơn.

**`std::ranges::copy` / `copy_if`:** algorithm với range overload.

**C++23 `std::ranges::to<std::vector>()`:** materialize one-liner.

**Performance:** lazy fusion có thể **ít** alloc hơn; debug harder — balance readability.

**`views::keys` / `values`:** trên map (C++20).

## Practice

### Level 1 — Basic (~5)

1. View lazy nghĩa là gì?
2. Pipe operator kết nối gì?
3. `take(3)` làm gì?
4. Header chính?
5. `-std=c++20` vì sao?

### Level 2 — Understanding (~5)

6. Khác `filter` view vs `copy_if`?
7. `drop(2) | take(3)` trên 6 phần tử?
8. Iterate view while push_back vào vector gốc?
9. `views::iota(0,10)` type?
10. ranges::sort vs std::sort?

### Level 3 — Application (~3)

11. Pipeline: ints → positive → square → first 5 → sum.
12. Parse lines → non-empty → trim view sketch.
13. Refactor classic for-loop filter sang ranges.

### Level 4 — Challenge (~2)

14. Combine filter + transform + join (two vectors) preview.
15. When **not** to use ranges (team constraints)?

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- Compute on demand; view adapters; first n elements; `<ranges>`; features C++20.

### Bài 6
- copy_if writes container; filter view lazy no output yet.

### Bài 7
- Elements index 2,3,4 of original.

### Bài 8
- **UB** if reallocate — same as iterator invalidation.

### Bài 9
- View generating integers [0,10).

### Bài 10
- ranges::sort works on range; std::sort on pair iterators — often equivalent for vector.

### Bài 11

```cpp
int sum = 0, count = 0;
for (int x : nums | rv::filter([](int n){return n>0;})
                  | rv::transform([](int n){return n*n;})
                  | rv::take(5))
    sum += x;
```

### Bài 12–13
- Use remove_prefix, filter empty, etc.

### Bài 14
- concat C++23 `views::concat`; C++20 manual or two loops.

### Bài 15
- C++17 codebase, debug complexity, compile time, team unfamiliarity.

</details>

## Debugging Challenge

```cpp
std::vector<int> v{1,2,3};
auto view = v | std::views::filter([](int x){ return x > 1; });
v.push_back(4);
for (int x : view) std::cout << x;
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** May miss 4 or iterator invalid — push_back may invalidate if reallocate.
2. **Fix:** Materialize before mutate, or don't mutate during view use.
3. **Why:** View holds iterators into vector.

</details>

## Quiz

1. View owning container?
2. `drop` vs `take`?
3. Materialize nghĩa là gì?
4. C++23 helper convert range to vector?
5. Ranges thay thế hoàn toàn algorithms?

## Homework

1. Rewrite Bài 6 exercise 11 bằng ranges pipeline.
2. Benchmark lazy filter chain vs eager vector copy.
3. Enable C++20 trong CMake project curriculum.

## What You Should Remember

- Ranges = **lazy views + pipe composition** — Modern STL style.
- Views borrow — **lifetime** giống string_view/iterators.
- Materialize khi cần lưu hoặc mutate; lazy khi one-pass read.
- C++20 toolchain required — check CI/local compiler version.

## Next Lesson

**Phase 4 Review + Checkpoint** — mở `review.md`.
