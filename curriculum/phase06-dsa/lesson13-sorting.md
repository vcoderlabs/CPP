# Bài 13 — Sorting: quicksort, mergesort, heapsort, và vì sao `std::sort` thường tốt hơn

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Phân biệt các họ sorting quan trọng.
2. Ghi đúng complexity, extra space, stability cơ bản.
3. Biết khi nào nên dùng `std::sort` và `std::stable_sort`.
4. Nhận ra pivot xấu, merge buffer, heap property ảnh hưởng thế nào.
5. Tránh tự cài sort production khi chưa có lý do rõ.

## Điều kiện tiên quyết

- Heap, recursion, vector, Big-O.
- So sánh phần tử và comparator.
- VS Code, C++20, cross-platform.

## Khái niệm

Ba sort kinh điển cần nắm:

1. **Quicksort**
2. **Mergesort**
3. **Heapsort**

Mỗi thuật toán đánh đổi khác nhau giữa:

- average/worst-case,
- extra memory,
- stability,
- locality,
- constant factor.

Trong C++ production, thường dùng:

- `std::sort`
- `std::stable_sort`

## Mental Model

```text
Quicksort:
chọn pivot -> chia < pivot | > pivot -> sort đệ quy

Mergesort:
chia đôi -> sort hai nửa -> merge

Heapsort:
build heap -> liên tục lấy max/min ra đúng vị trí
```

## Syntax

STL:

```cpp
std::sort(values.begin(), values.end());
std::stable_sort(values.begin(), values.end());
```

Comparator:

```cpp
std::sort(players.begin(), players.end(),
          [](const Player& a, const Player& b) {
              return a.score > b.score;
          });
```

## Ví dụ 1 — Beginner

Quicksort conceptual:

```cpp
void quicksort(std::vector<int>& a, int left, int right);
```

Ý tưởng:

1. chọn pivot,
2. partition,
3. sort hai phía.

Average: `O(n log n)`, worst: `O(n^2)`.

## Ví dụ 2 — Real World

Mergesort khi cần stability:

- nếu hai record có key bằng nhau,
- thứ tự tương đối ban đầu được giữ.

Điều này quan trọng trong:

- sort nhiều tiêu chí,
- pipeline xử lý dữ liệu,
- một số logic ranking ổn định.

STL cung cấp:

- `std::stable_sort`

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Cứ tự cài quicksort là nhanh nhất."

Sai vì:

- pivot xấu có thể rơi `O(n^2)`,
- cài tay dễ bug partition,
- thư viện chuẩn đã tối ưu cực nhiều,
- introsort của `std::sort` thực dụng hơn textbook quicksort thuần.

## Ví dụ 4 — Professional

`std::sort` trong STL thường là **introsort** ở mức conceptual:

- bắt đầu kiểu quicksort,
- nếu recursion depth xấu thì fallback,
- tận dụng insertion sort cho đoạn nhỏ.

Đây là lý do code thật gần như luôn bắt đầu bằng:

```cpp
std::sort(begin, end);
```

rồi chỉ benchmark/chứng minh khi muốn thay.

## From Scratch + STL Equivalent

From scratch nên hiểu:

- quicksort: partition-driven
- mergesort: merge-driven
- heapsort: heap-driven

STL equivalent:

- `std::sort`
- `std::stable_sort`
- các heap algorithm như `std::make_heap`, `std::push_heap`, `std::pop_heap`

## Complexity

| Thuật toán | Time | Extra space | Stable |
|---|---|---|---|
| Quicksort | average `O(n log n)`, worst `O(n^2)` | `O(log n)` stack điển hình | không |
| Mergesort | `O(n log n)` | `O(n)` | có |
| Heapsort | `O(n log n)` | `O(1)` extra | không |
| `std::sort` | thường `O(n log n)` practical | implementation-defined | không |

## Common Mistakes

1. Không hiểu stable sort là gì.
2. Dùng quicksort tự cài khi `std::sort` đã đủ.
3. Quên comparator phải tạo strict weak ordering hợp lệ.
4. Nghĩ heapsort luôn nhanh hơn vì `O(1)` extra space.
5. Không để ý cost copy/move của object nặng khi sort.

## Deep Dive

### 1. Stability

Nếu hai phần tử có key bằng nhau:

- stable sort giữ thứ tự cũ,
- unstable sort có thể đổi.

### 2. Pivot

Pivot quá tệ làm partition lệch nặng.
Đó là nguồn gốc worst-case `O(n^2)` của quicksort.

### 3. Sort object lớn

Trong C++, sort không chỉ là so sánh.
Còn có:

- swap,
- move/copy,
- cache,
- comparator cost.

## Practice

### Level 1 — Basic (~5)

1. Thuật toán nào cần buffer phụ `O(n)`?
2. Thuật toán nào có worst-case `O(n^2)`?
3. Thuật toán nào dựa trên heap?
4. Stable sort nghĩa là gì?
5. STL API sort cơ bản là gì?

### Level 2 — Understanding (~5)

1. Vì sao `std::sort` thường tốt hơn quicksort tự cài?
2. Khi nào cần `std::stable_sort`?
3. Heapsort mạnh ở điểm nào?
4. Mergesort đổi gì để lấy stability?
5. Comparator sai có thể gây gì?

### Level 3 — Application (~3)

1. Sort vector giảm dần bằng comparator lambda.
2. Sort danh sách player theo score rồi theo name.
3. Chọn `sort` hay `stable_sort` cho log records; giải thích.

### Level 4 — Challenge (~2)

1. Viết partition cho quicksort.
2. Giải thích vì sao heapsort không cần buffer phụ lớn.

### Level 5 — Expert Challenge

1. So sánh sort toàn bộ với dùng heap cho bài toán top-k.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Mergesort cần buffer phụ `O(n)`.
- Quicksort có worst-case `O(n^2)`.
- `std::stable_sort` dùng khi cần giữ thứ tự tương đối của phần tử bằng key.
- Với top-k nhỏ hơn nhiều `n`, heap thường hợp hơn sort toàn bộ.

</details>

## Debugging Challenge

```cpp
std::sort(values.begin(), values.end(),
          [](int a, int b) { return a <= b; });
```

Bug:

- comparator nên là quan hệ "nhỏ hơn" chặt, không phải `<=`.
- Comparator sai có thể làm hành vi sort không hợp lệ.

## Quiz

1. `std::sort` có stable không?
2. `std::stable_sort` dùng khi nào?
3. Quicksort phụ thuộc mạnh vào gì?
4. Heapsort dùng structure nào?
5. Vì sao không nên tự cài sort nếu chưa cần?

## Homework

1. Tự viết quicksort và mergesort cho `vector<int>`.
2. So sánh output của `sort` và `stable_sort` với dữ liệu có key trùng.
3. Viết bảng so sánh quicksort/mergesort/heapsort.
4. Benchmark nhỏ giữa sort toàn bộ và top-k bằng heap.

## What You Should Remember

- Không có một sort thắng mọi tiêu chí.
- `std::sort` là lựa chọn mặc định rất mạnh trong C++.
- `std::stable_sort` tồn tại vì stability thật sự quan trọng ở nhiều pipeline.
- Complexity chỉ là một phần; comparator, move/copy, cache cũng rất đáng kể.

## Next Lesson

Bài tiếp theo: `lesson14-recursion-backtracking.md` — từ chia để trị sang tư duy state space và quay lui.
