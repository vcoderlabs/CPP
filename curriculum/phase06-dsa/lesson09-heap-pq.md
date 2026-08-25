# Bài 9 — Heap và Priority Queue

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu heap là binary tree đặc biệt thường lưu trên array.
2. Tự cài max-heap tối giản.
3. Biết priority queue khác queue thường ở đâu.
4. Nối từ-scratch sang `std::priority_queue`.
5. Ghi đúng complexity của push/pop/top.

## Điều kiện tiên quyết

- Dynamic array, BST, Big-O.
- Index arithmetic trong array.
- VS Code, C++20, Windows/macOS/Linux.

## Khái niệm

Heap không phải BST.
Heap chỉ giữ luật ưu tiên:

- max-heap: cha >= con,
- min-heap: cha <= con.

Nhờ đó:

- phần tử ưu tiên nhất luôn ở gốc,
- nhưng toàn bộ dữ liệu không hề được sort hoàn chỉnh.

Heap thường được lưu trong array:

- node `i`
- con trái `2*i + 1`
- con phải `2*i + 2`
- cha `(i - 1) / 2`

## Mental Model

```text
Max-heap:
        90
      /    \
    70      50
   /  \    /  \
 20  60  10  30

Lưu trong array:
[90, 70, 50, 20, 60, 10, 30]
```

Điểm rất hay:

- tree shape hoàn chỉnh,
- array lưu cực gọn, không cần con trỏ node.

## Syntax

STL:

```cpp
std::priority_queue<int> pq;
pq.push(10);
pq.push(50);
pq.push(20);
int best = pq.top(); // 50
pq.pop();
```

From scratch:

```cpp
class MaxHeap {
public:
    void push(int value);
    void pop();
    int top() const { return data_.front(); }

private:
    void sift_up(std::size_t index);
    void sift_down(std::size_t index);
    std::vector<int> data_;
};
```

## Ví dụ 1 — Beginner

`push`:

```cpp
void MaxHeap::push(int value) {
    data_.push_back(value);
    sift_up(data_.size() - 1);
}
```

`sift_up`:

```cpp
void MaxHeap::sift_up(std::size_t index) {
    while (index > 0) {
        std::size_t parent = (index - 1) / 2;
        if (data_[parent] >= data_[index]) break;
        std::swap(data_[parent], data_[index]);
        index = parent;
    }
}
```

## Ví dụ 2 — Real World

Use case:

- job scheduler lấy task priority cao nhất,
- A* search / Dijkstra cần lấy node có cost nhỏ nhất,
- top-k phần tử.

Priority queue rất hợp khi:

- liên tục thêm phần tử mới,
- liên tục lấy phần tử tốt nhất hiện tại,
- không cần toàn bộ dữ liệu sort ngay lập tức.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Heap sau cùng là mảng đã sort."

Sai.

Ví dụ max-heap hợp lệ:

```text
[90, 70, 50, 20, 60, 10, 30]
```

Dãy này không tăng/giảm hoàn toàn.
Heap chỉ đảm bảo quan hệ cha-con.

## Ví dụ 4 — Professional

So sánh:

- sort toàn bộ rồi lấy phần tử đầu: tốn `O(n log n)` trước.
- heap:
  - build heap `O(n)` nếu từ mảng sẵn,
  - mỗi lần lấy tốt nhất `O(log n)`,
  - thêm mới `O(log n)`.

Đó là lý do priority queue là abstraction riêng, không chỉ là "vector + sort cho có".

## From Scratch + STL Equivalent

From scratch:

1. lưu trên vector,
2. `push` + `sift_up`,
3. `pop` + đưa phần tử cuối lên gốc rồi `sift_down`.

STL equivalent:

- `std::priority_queue<T>`

Mặc định là max-heap.
Muốn min-heap, đổi comparator.

## Complexity

| Thao tác | Heap / PQ |
|---|---|
| `top` | `O(1)` |
| `push` | `O(log n)` |
| `pop` | `O(log n)` |
| build heap từ mảng | `O(n)` |

## Common Mistakes

1. Nhầm heap với BST.
2. Nghĩ heap cho phép tìm arbitrary value nhanh.
3. Quên kiểm tra rỗng trước `top`.
4. Viết sai công thức parent/child index.
5. Dùng heap khi thật ra cần ordered iteration đầy đủ.

## Deep Dive

### 1. `sift_down`

Sau khi bỏ gốc:

1. chuyển phần tử cuối lên đầu,
2. so với hai con,
3. đổi chỗ với con lớn hơn (max-heap),
4. lặp đến khi heap property phục hồi.

### 2. Build heap `O(n)`

Nếu có sẵn mảng:

- không cần `n` lần `push`,
- có thể heapify từ node non-leaf cuối cùng đi ngược lên.

### 3. Khi nào priority queue không đủ

Nếu bạn cần:

- xóa phần tử bất kỳ,
- update priority tùy ý,
- iterate theo sorted order trực tiếp,

thì có thể cần cấu trúc khác hoặc thêm metadata.

## Practice

### Level 1 — Basic (~5)

1. Max-heap giữ invariant gì?
2. `top()` của max-heap trả về gì?
3. Heap thường lưu bằng con trỏ node hay vector?
4. Priority queue khác queue thường ở điểm nào?
5. `push` có complexity gì?

### Level 2 — Understanding (~5)

1. Vì sao `top` là `O(1)`?
2. Vì sao `push/pop` là `O(log n)`?
3. Vì sao heap không phải mảng đã sort?
4. Build heap từ mảng vì sao có thể `O(n)`?
5. Min-heap khác max-heap ở đâu?

### Level 3 — Application (~3)

1. Tự cài `pop`.
2. Viết min-heap bằng comparator STL.
3. Dùng `priority_queue` để lấy top 3 số lớn nhất.

### Level 4 — Challenge (~2)

1. Dùng priority queue giải bài toán merge k sorted streams ở mức ý tưởng.
2. Giải thích vì sao Dijkstra cần priority queue.

### Level 5 — Expert Challenge

1. So sánh heap với balanced tree cho bài toán "liên tục lấy min và chèn mới".

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Max-heap: cha luôn >= con.
- `top` là `O(1)` vì phần tử tốt nhất luôn ở gốc.
- `pop`:
  1. swap đầu-cuối,
  2. bỏ phần tử cuối,
  3. `sift_down(0)`.
- Dijkstra dùng priority queue để luôn mở rộng node có distance tốt nhất hiện tại.

</details>

## Debugging Challenge

```cpp
std::size_t parent = index / 2;
```

Bug:

- với array 0-based, cha đúng là `(index - 1) / 2`.
- Viết sai làm heap property hỏng lặng lẽ.

## Quiz

1. Heap có giữ order toàn cục không?
2. `std::priority_queue` mặc định là max hay min?
3. `top` của heap là `O(1)` hay `O(log n)`?
4. Heap và BST khác nhau ở mục tiêu nào?
5. Bài toán top-k hợp tự nhiên với gì?

## Homework

1. Tự cài `MaxHeap`.
2. Dùng `priority_queue` giải bài toán tìm phần tử lớn thứ k.
3. Viết bảng so sánh `heap`, `BST`, `sorted vector`.
4. Tự heapify một mảng trên giấy.

## What You Should Remember

- Heap tối ưu cho thao tác lấy phần tử ưu tiên nhất tiếp theo.
- Nó thường được cài rất gọn bằng array/vector.
- Priority queue không thay thế tree hay hash table; nó phục vụ nhu cầu khác.
- "Có thứ tự ưu tiên" không đồng nghĩa "đã sort toàn bộ".

## Next Lesson

Bài tiếp theo: `lesson10-graphs-repr.md` — chuyển từ cấu trúc tuyến tính/cây sang mô hình quan hệ tổng quát: đồ thị.
