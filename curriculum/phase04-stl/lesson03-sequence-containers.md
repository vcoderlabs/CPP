# Bài 3 — Sequence containers: array, deque, list, forward_list

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. So sánh **array / deque / list / forward_list / vector** theo layout bộ nhớ và Big-O.
2. Chọn container đúng: random access vs insert giữa vs fixed size.
3. Hiểu iterator category ảnh hưởng algorithm nào dùng được.
4. Nắm invalidation đặc thù của từng loại.
5. Tránh dùng `list` chỉ vì "linked list trong sách giáo khoa".

## Điều kiện tiên quyết

- Bài 1–2 (iterators, vector).

## Khái niệm

**Sequence container** = thứ tự phần tử có nghĩa (ordered sequence).

| Container | Memory | Random access | Insert middle | Iterator |
|-----------|--------|---------------|---------------|----------|
| `array<T,N>` | Stack/static, fixed N | O(1) | N/A (fixed) | Random |
| `vector<T>` | Heap contiguous | O(1) | O(n) | Random |
| `deque<T>` | Chunked blocks | O(1) | O(n) middle, O(1) ends* | Random |
| `list<T>` | Doubly linked nodes | O(n) | O(1) if iterator known | Bidirectional |
| `forward_list<T>` | Singly linked | O(n) | O(1) after position | Forward |

\* `deque` insert ở giữa vẫn O(n) shift logic; insert ở **đầu/cuối** O(1) amortized.

```
array (stack):     [a][b][c]     fixed size N

vector (heap):     [a][b][c][d]  contiguous

deque (chunks):    [chunk0][chunk1]...  không một khối liên tục

list:              node ↔ node ↔ node   + pointer overhead
```

## Mental Model

**Chọn container = chọn trade-off:**

```
Cần index[i] nhanh + duyệt cache-friendly?
    └── vector (default)

Cần push/pop CẢ hai đầu thường xuyên?
    └── deque

Size cố định compile-time, zero overhead?
    └── array

Insert/erase giữa NHIỀU, iterator ổn định quan trọng?
    └── list (hiếm khi thắng vector thực tế)

Chỉ duyệt một chiều, tiết kiệm pointer prev?
    └── forward_list
```

**Thực tế hiện đại:** vector thắng list hầu hết case nhờ cache — list chỉ khi **iterator stability** thật sự cần và n lớn với insert/erase giữa liên tục.

## Cú pháp

```cpp
#include <array>
#include <deque>
#include <list>
#include <forward_list>
#include <vector>

std::array<int, 3> a{1, 2, 3};
std::deque<int> dq{1, 2, 3};
dq.push_front(0);
dq.push_back(4);

std::list<int> lst{1, 2, 3};
auto it = lst.begin();
++it;
lst.insert(it, 99);          // O(1) với iterator sẵn

std::forward_list<int> flst{1, 2, 3};
flst.insert_after(flst.before_begin(), 0);
```

## Ví dụ 1 — Beginner

`array` — thay C array an toàn:

```cpp
#include <array>
#include <iostream>

int main() {
    std::array<int, 3> scores{90, 85, 72};
    std::cout << scores.size() << ' ' << scores[0] << '\n';
    return 0;
}
```

`size()` compile-time constant; không decay thành pointer.

## Ví dụ 2 — Real World

**deque** — job queue hai đầu (work stealing preview):

```cpp
#include <deque>
#include <iostream>

int main() {
    std::deque<int> jobs{10, 20, 30};
    jobs.push_front(5);     // priority job
    jobs.push_back(40);      // normal job

    while (!jobs.empty()) {
        std::cout << jobs.front() << ' ';
        jobs.pop_front();
    }
    std::cout << '\n';
    return 0;
}
```

Vector `pop_front` = O(n) shift — deque O(1).

## Ví dụ 3 — Common Mistake

Chọn `list` vì "insert O(1)" nhưng duyệt + tìm kiếm O(n) trên list chậm hơn vector rất nhiều:

```cpp
// BAD assumption: list always faster for "many inserts"
std::list<int> lst;
for (int i = 0; i < 100000; ++i)
    lst.push_back(i);   // node allocation mỗi phần tử — chậm

// Often better: vector + reserve
std::vector<int> v;
v.reserve(100000);
for (int i = 0; i < 100000; ++i)
    v.push_back(i);
```

## Ví dụ 4 — Professional

Fixed-size lookup table — `array`:

```cpp
#include <array>
#include <string_view>

constexpr std::array<std::string_view, 4> kDirections{
    "North", "East", "South", "West"
};

std::string_view direction_name(int idx) {
    return kDirections.at(static_cast<std::size_t>(idx));
}
```

Zero heap, constexpr-friendly (C++17+ với string_view).

## Common Mistakes

| Lỗi | Hậu quả |
|-----|---------|
| `array<int,n>` vs `vector<int>(n)` nhầm | array fixed, không push |
| `forward_list::size()` (C++20前) | O(n) hoặc không có |
| Giả định deque contiguous như vector | `data()` không span toàn bộ (C++17 deque không có data contiguous) |
| List vì lý do lý thuyết | Performance thua vector thực tế |

## Deep Dive

**deque invalidation:** insert/erase ở giữa invalidate all; push front/back chỉ invalidate iterators/references, không invalidate pointers to other elements (phức tạp — đọc cppreference trước khi rely).

**list invalidation:** insert/erase chỉ invalidate iterator bị erase; **other iterators stay valid** — điểm mạnh duy nhất thường gặp.

**forward_list:** không có `size()` trước C++20; dùng `before_begin()` cho insert đầu.

## Practice

### Level 1 — Basic (~5)

1. Container nào fixed size compile-time?
2. `push_front` O(1) trên vector?
3. Iterator category của `list`?
4. Khi nào dùng `forward_list` thay `list`?
5. Container mặc định cho sequence?

### Level 2 — Understanding (~5)

6. Vì sao vector thường nhanh hơn list dù insert giữa O(n)?
7. `deque[i]` O(1) — bộ nhớ có contiguous không?
8. `array` vs C array `int a[3]`?
9. Sau insert vào `list`, iterator cũ (khác vị trí) còn valid?
10. `pop_front` trên vector cost?

### Level 3 — Application (~3)

11. Thiết kế undo stack 100 bước — chọn container + lý do.
12. Ring buffer fixed 256 slot — `array` + index mod 256 vs deque?
13. Benchmark duyệt 1M int: vector vs list — dự đoán kết quả.

### Level 4 — Challenge (~2)

14. API cần stable iterator khi insert giữa — list hay vector + index?
15. Implement `rotate_front`: đưa phần tử đầu xuống cuối — deque vs vector.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- `array`; vector pop_front O(n); list bidirectional; forward_list tiết kiệm prev pointer / memory; vector default.

### Bài 6
- Cache locality, no pointer chase, SIMD-friendly, less allocation overhead.

### Bài 7
- Random access O(1) qua chunk map; **không** một block contiguous duy nhất.

### Bài 8
- array có `.size()`, `.at()`, assignable, STL algorithms — C array decay.

### Bài 9
- **Valid** — list không move other nodes.

### Bài 10
- O(n) — shift all elements.

### Bài 11
- `vector` hoặc `deque` of states; vector đơn giản nếu chỉ push/pop cuối (undo = pop back).

### Bài 12
- `array` + head/tail indices — zero alloc, cache fixed; deque overkill.

### Bài 13
- Vector nhanh hơn nhiều lần (often 10–50×).

### Bài 14
- List nếu thật sự cần stable iterator; else vector + careful erase idiom.

### Bài 15
- Deque: `push_back(pop_front())` O(1); vector: `rotate` hoặc `erase(begin())` O(n).

</details>

## Debugging Challenge

```cpp
std::deque<int> d{1, 2, 3};
int& r = d[1];
d.push_front(0);
std::cout << r;  // ???
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** `r` có thể invalid — deque rechunk khi push front.
2. **Fix:** Đọc lại `d[1]` sau mutate, hoặc dùng index.
3. **Why:** Reference stability không guarantee qua structural change.

</details>

## Quiz

1. `std::array` có thể `push_back`?
2. Container nào insert giữa O(1) với iterator?
3. Iterator random access — kể 3 container?
4. Vì sao curriculum đặt vector làm default?
5. `forward_list` thiếu iterator nào so với `list`?

## Homework

1. Bảng so sánh 5 container — 6 tiêu chí tự chọn.
2. Implement task queue: push back, pop front — đo deque vs vector.
3. Đọc "Myth: list is always better for insert" trên cppreference discussions.

## What You Should Remember

- **Vector first** — chứng minh cần container khác mới đổi.
- array = fixed, stack-friendly; deque = two-ended queue; list = stable iterators, cache poor.
- Big-O không phải toàn bộ câu chuyện — **constant factors + cache** quyết định thực tế.

## Next Lesson

**Bài 4 — Associative containers:** `map`/`set` vs `unordered_*`.

