# Phase 4 Review — The Standard Template Library

> **STL Checkpoint** · Sau Bài 1–9 · **Không có đáp án** — hỏi khi cần SPOILER solutions

---

## Tóm tắt phase

Phase 4 chuyển bạn từ “tự viết vòng lặp + mảng thô” sang **STL containers + algorithms + Modern C++20 ranges** — với lý do **complexity, memory layout, iterator invalidation**.

| Chủ đề | Bài | Mental model cốt lõi |
|--------|-----|----------------------|
| Iterators | 1 | Cầu nối container ↔ algorithm; `[begin,end)`; invalidation |
| vector | 2 | Contiguous heap buffer; size/capacity; reallocate kills iterators |
| Sequence containers | 3 | vector default; deque two-ended; list stable iterators, cache poor |
| Associative | 4 | map/set tree sorted; unordered hash avg O(1); `[]` inserts |
| Adaptors | 5 | stack LIFO, queue FIFO, priority_queue heap — no iterators |
| Algorithms | 6 | sort, find_if, transform, accumulate; erase-remove two-step |
| Binary search | 7 | Sorted only; lower ≥, upper >; equal_range for duplicates |
| string / string_view | 8 | string owns; view borrows — không extend lifetime |
| Ranges C++20 | 9 | Lazy views, pipe pipelines; materialize when storing |

---

## Mental models recap

### Iterator half-open range

```
container:  [ a ][ b ][ c ]
             ↑              ↑
          begin()          end()  (past-the-last, do NOT dereference)
algorithm:  sort/find/... (first, last)
```

### vector reallocate

```
push_back when size == capacity
    → new heap block (often ×2 capacity)
    → move/copy elements
    → ALL iterators / pointers / references INVALID
```

### Chọn container (decision tree)

```
Need key lookup?
  ├─ Yes, need sorted order / range query → map / set (tree)
  └─ Yes, speed only, hash OK            → unordered_map / unordered_set

Need sequence?
  ├─ Default                               → vector
  ├─ push/pop BOTH ends hot                → deque
  ├─ Fixed compile-time size               → array
  └─ Stable iterator on insert/erase mid   → list (rare; justify with profiling)

Need interface pattern?
  └─ stack / queue / priority_queue (adaptors)
```

### erase-remove idiom

```
remove / remove_if  →  shifts kept elements, returns new logical end
erase(new_end, end) →  shrinks container size
(C++20: std::erase / std::erase_if on vector)
```

### string lifetime

```
std::string     ── owns buffer
std::string_view ── borrows {ptr,len}; invalid if owner reallocates/frees
```

### Ranges pipeline

```
vector | views::filter | views::transform | views::take
         lazy views — evaluate on iteration; container must outlive views
```

---

## Key syntax recap

```cpp
#include <vector>
#include <map>
#include <unordered_map>
#include <algorithm>
#include <numeric>
#include <queue>
#include <string>
#include <string_view>
#include <ranges>

// Iterators
for (auto it = v.begin(); it != v.end(); ++it) { /* *it */ }
for (const auto& x : v) { }

// vector
v.reserve(n);
v.push_back(x);
v.emplace_back(args...);

// Associative
std::map<std::string, int> m;
m.try_emplace("key", 42);
if (auto it = m.find("k"); it != m.end()) { }
std::unordered_map<int, std::string> um;
um.reserve(1024);

// Adaptors
std::stack<int> st;
std::queue<int> q;
std::priority_queue<int> max_pq;
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;

// Algorithms
std::sort(v.begin(), v.end());
std::find_if(v.begin(), v.end(), pred);
std::transform(in.begin(), in.end(), out.begin(), fn);
std::accumulate(v.begin(), v.end(), 0);
v.erase(std::remove(v.begin(), v.end(), val), v.end());

// Binary search (sorted!)
std::lower_bound(v.begin(), v.end(), x);
std::upper_bound(v.begin(), v.end(), x);
std::binary_search(v.begin(), v.end(), x);

// String
void read(std::string_view sv);
std::string owned(sv);

// Ranges C++20
namespace rv = std::views;
auto pipe = v | rv::filter(pred) | rv::transform(fn) | rv::take(10);
std::ranges::sort(v);
```

Build (cross-platform, C++20 for ranges):

```bash
# macOS / Linux
clang++ -std=c++20 -Wall -Wextra -o app main.cpp

# Windows (Developer Command Prompt or VS Code terminal)
cl /std:c++20 /W4 /EHsc main.cpp
# hoặc MinGW:
g++ -std=c++20 -Wall -Wextra -o app.exe main.cpp
```

CMake:

```cmake
cmake_minimum_required(VERSION 3.16)
project(stl_review CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(app main.cpp)
```

---

## Common mistakes recap

| Mistake | Hậu quả | Fix |
|---------|---------|-----|
| Dereference `end()` | UB | Dùng `back()` hoặc `*(end()-1)` sau check empty |
| Iterator qua `vector::push_back` | UB | Re-query hoặc index |
| `remove` without `erase` | size unchanged | erase-remove idiom |
| `binary_search` unsorted | Wrong answer | sort first, same comparator |
| `map::operator[]` read-only intent | Silent insert | `find` / `at` |
| Return `string_view` to local `string` | Dangling | Return `string` |
| Store range view past container | Dangling | Materialize |
| `list` “because O(1) insert” | Slower overall | Profile; prefer vector |
| Empty `priority_queue::top()` | UB | Check `empty()` |
| Compare iterators from different containers | UB | Same container only |

---

## 20 câu hỏi lý thuyết (Concept Questions)

1. Giải thích half-open range `[begin, end)` và vì sao STL thiết kế như vậy.
2. Iterator categories — kể 4 loại và container ví dụ cho mỗi loại.
3. Khi nào `vector::iterator` invalidate? Liệt kê ít nhất 4 thao tác.
4. Phân biệt `size` và `capacity` của vector.
5. Amortized O(1) `push_back` nghĩa là gì? Một lần push có thể chậm không?
6. Vì sao vector thường thắng `list` trong thực tế dù insert giữa list là O(1)?
7. `deque` phù hợp use case nào hơn `vector`?
8. `map` vs `unordered_map` — backend, ordering, complexity find.
9. `operator[]` trên `std::map` có side effect gì?
10. `priority_queue` default lấy phần tử lớn nhất hay nhỏ nhất? Min-heap cấu hình thế nào?
11. erase-remove idiom — tại sao cần hai bước?
12. `stable_sort` vs `sort` — khi nào cần stable?
13. `lower_bound` vs `upper_bound` — định nghĩa chính xác trên sorted range.
14. `binary_search` trả về gì? Khi cần vị trí dùng gì?
15. `string_view` vs `const std::string&` — trade-off API design.
16. Khi nào `string_view` dangling? Cho 2 ví dụ.
17. Range view lazy evaluation — lợi và hạn chế.
18. Container adaptor có iterator không? Vì sao?
19. Rehash `unordered_map` ảnh hưởng iterator thế nào?
20. Structured bindings `for (auto& [k,v] : map)` — thứ tự iteration trên `map`?

---

## 10 bài tập coding (Coding Exercises)

1. **`vector_stats`** — Nhập N số, `reserve`, tính min/max/sum/avg bằng algorithms (`min_element`, `max_element`, `accumulate`).

2. **`dedupe_sorted`** — Vector đã sort; xóa duplicate in-place (unique + erase) — in kích thước mới.

3. **`inventory`** — `unordered_map<string,int>` đếm item; API `add(item)`, `count(item)`, `top_n(n)` (gợi ý: vector + partial_sort).

4. **`task_queue_sim`** — `queue` events `{priority, id}`; mỗi tick xử lý tối đa K events FIFO; in số còn lại.

5. **`leaderboard`** — Vector `ScoreEntry{name, score}`; sort giảm dần score, tie name alphabet; `rank_of(name)` bằng binary search hoặc linear tùy thiết kế — **justify**.

6. **`parse_tokens`** — Hàm `vector<string_view> tokenize(string_view line, char delim)` không copy substring (chỉ view); document lifetime requirements.

7. **`erase_if_compat`** — Template `remove_inactive(vector<Entity>&)` với `Entity{bool active}` — C++17 erase-remove; `#if` C++20 dùng `erase_if`.

8. **`range_pipeline`** — C++20: từ vector int, pipeline filter even → multiply 3 → take 5 → in; không dùng intermediate vector.

9. **`merge_sorted`** — Hai `vector<int>` sorted; merge thành sorted (classic two-pointer); không dùng `std::merge` nếu muốn luyện tay — hoặc dùng và giải thích complexity.

10. **`container_pick`** — Cho 3 mô tả ngắn (session lookup by id, undo stack, sorted leaderboard by score), chọn container + viết skeleton API (không cần full impl) — **1 đoạn comment justify** mỗi case.

---

## 5 bài debug (Debugging Exercises)

### Debug 1 — Iterator invalidation

```cpp
std::vector<int> v{1, 2, 3};
auto it = v.begin() + 1;
v.push_back(4);
std::cout << *it;
```

- Output mong đợi của author bug?
- UB type?
- Fix tối thiểu?

### Debug 2 — erase trong loop

```cpp
std::vector<int> v{1,2,3,4};
for (auto it = v.begin(); it != v.end(); ++it)
    if (*it % 2 == 0) v.erase(it);
```

- Vector sau loop (nếu “may mắn”)?
- Pattern đúng?

### Debug 3 — map read

```cpp
void print(const std::map<std::string,int>& m) {
    std::cout << m["ghost"];
}
```

- Compile error? Giải thích.
- Sửa?

### Debug 4 — string_view lifetime

```cpp
std::string_view make() {
    std::string s = "temp";
    return s;
}
```

- Vấn đề?
- ASan/lifetime có bắt không?

### Debug 5 — binary search unsorted

```cpp
std::vector<int> v{3,1,4};
if (std::binary_search(v.begin(), v.end(), 3))
    std::cout << "yes\n";
```

- Có in "yes" reliably?
- Fix?

---

## 3 bài thách thức (Challenge Exercises)

### Challenge 1 — `FrequencyTable` class

- Owns `unordered_map<string, size_t>`.
- Methods: `add(word)`, `count(word)`, `most_common(k)`.
- Requirements: `reserve` hợp lý; `most_common` efficiency discussion (heap vs sort).
- Bonus: expose read-only view of keys sorted (`vector<string>` on demand).

### Challenge 2 — Mini query engine

Vector `Record{id, category, value}` sorted by `id`.

- `insert(record)` giữ sorted (hint: lower_bound + vector insert).
- `find(id)` O(log n).
- `range_by_category(cat)` trả về vector view hoặc copy records matching — discuss tradeoff.

### Challenge 3 — C++20 log pipeline

Đọc vector `LogLine{level, message}`:

```
lines
  | filter level >= Warning
  | transform to uppercase message (copy)
  | take 10
  → print
```

Viết full; giải thích lazy vs eager; chứng minh container lifetime an toàn.

---

## Final test — Phase 4 Checkpoint

**Thời gian gợi ý:** 90 phút · **Pass gợi ý:** ≥ 70% mỗi phần

### Phần A — Trắc nghiệm nhanh (15 câu, ~15 phút)

Chọn đúng nhất (không có đáp án ở đây — tự làm hoặc hỏi SPOILER):

1. Container default cho sequence?
2. `list::iterator + 5` compile?
3. `unordered_set` iteration order?
4. `pop()` on `stack` returns?
5. Header `accumulate`?
6. `remove` changes `vector::size`?
7. `lower_bound` needs sorted?
8. `string_view::data()` always null-terminated?
9. `priority_queue` underlying default?
10. View owns elements?
11. `map[key]` on missing key?
12. `deque::push_front` complexity?
13. `equal_range` returns?
14. C++20 erase vector all even numbers one call?
15. Iterator invalidated on `list::insert` (other iterators)?

### Phần B — Đọc code (~20 phút)

Cho 4 đoạn snippet (tự viết khi ôn hoặc từ bài debug trên):

- Xác định compile error vs UB vs logic bug.
- Vẽ trạng thái vector sau từng bước (ít nhất 1 bài).

### Phần C — Viết code (~55 phút)

Implement **2 trong 3** (chọn để demo strength):

1. **`WordIndex`**: `add_doc(id, text)`, `search(word)` trả doc ids — container choice + justify.
2. **`TickScheduler`**: `push_task(deadline, fn_id)`, `run_due(current_time)` — `priority_queue`.
3. **`SortedBag`**: multiset behavior với `vector` + sort hoặc `map` — API `insert`, `count`, `erase_one`.

Tiêu chí chấm (tự đánh hoặc paste để grader):

| Tiêu chí | Mô tả |
|----------|--------|
| Correctness | Đúng spec, edge cases empty/single |
| Container choice | Có comment Big-O + lý do |
| Modern C++ | RAII, no naked new, algorithms/ranges where fit |
| Invalidation safety | Không giữ iterator/pointer qua mutate bừa bãi |
| Memory | reserve / try_emplace / string_view read paths |

---

## Ôn tập nhanh trước Phase 5

Phase 5 (**Copy/Move Semantics**) sẽ giải thích **vì sao** `vector` reallocate move elements, `emplace` khác `push`, và khi nào copy xảy ra trong STL.

Trước khi sang Phase 5, bạn nên tự tin:

- [ ] Viết được erase-remove không tra cứu
- [ ] Giải thích được vector invalidation cho người khác
- [ ] Chọn map vs unordered_map trong 30 giây cho scenario cho trước
- [ ] API read-only nhận `string_view`
- [ ] Build được `-std=c++20` project nhỏ với một range pipeline

---

## Tài liệu tham khảo

- [cppreference — Containers](https://en.cppreference.com/w/cpp/container)
- [cppreference — Algorithms](https://en.cppreference.com/w/cpp/algorithm)
- [cppreference — Ranges](https://en.cppreference.com/w/cpp/ranges)
- *Effective STL* (Scott Meyers) — Items 13–17 vẫn relevant
- Compiler explorer: so sánh `vector` loop vs `list` loop assembly (optional)

---

## Sau khi hoàn thành

- Tự đối chiếu đáp án bằng cách đọc lại lesson liên quan tới từng câu/exercise.
- Sẵn sàng Phase 5: **Bài 1 — Value categories** (`phase05-move-semantics/lesson01-value-categories.md`).
- Checkpoint gate formal: xem `ROADMAP.md` mục Assessment — Phase 4 output: *picks the right container/algorithm and justifies via complexity and memory behavior*.
