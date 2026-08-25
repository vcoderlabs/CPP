# Bài 5 — Deque: double-ended queue

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu deque hỗ trợ push/pop ở cả hai đầu.
2. Biết vì sao deque không đơn giản chỉ là vector hay list.
3. So sánh `std::deque` với `std::vector` và `std::list`.
4. Nhận ra use case tự nhiên của deque.
5. Ghi đúng complexity cốt lõi.

## Điều kiện tiên quyết

- Stack, queue, dynamic array, linked list.
- Big-O và locality.
- VS Code, C++20, cross-platform.

## Khái niệm

Deque = **double-ended queue**.

Mục tiêu:

- thêm/xóa đầu nhanh,
- thêm/xóa cuối nhanh,
- truy cập theo index vẫn khá tiện.

Một cách cài phổ biến:

- không phải một block contiguous duy nhất như vector,
- mà là nhiều block nhỏ + bảng chỉ mục tới các block đó.

Vì vậy deque là cấu trúc lai:

- linh hoạt ở hai đầu,
- locality thường kém hơn vector,
- nhưng tốt hơn linked list cho nhiều workload.

## Mental Model

```text
Vector:
[ block contiguous duy nhất ]

Deque:
[map] -> [block0] [block1] [block2] ...
          ^ phần tử logic nối tiếp nhau

List:
node -> node -> node -> node
```

Hình dung thao tác:

- `push_front`: nếu block đầu còn chỗ, điền vào đầu block; hết chỗ thì gắn thêm block mới.
- `push_back`: tương tự ở cuối.

## Syntax

STL:

```cpp
std::deque<int> dq;
dq.push_back(10);
dq.push_front(5);
int a = dq.front();
int b = dq.back();
int c = dq[1];
```

Tự cài từ scratch ở phase này chỉ cần mức conceptual:

- mảng block,
- chỉ số đầu/cuối,
- ánh xạ index logic -> block + offset.

## Ví dụ 1 — Beginner

Một deque concept tối giản:

```cpp
class MiniDeque {
private:
    static constexpr std::size_t block_size = 4;
    std::vector<std::vector<int>> blocks_;
    std::size_t front_index_ = 0;
    std::size_t size_ = 0;
};
```

Đây chưa phải deque production-grade, nhưng giúp hình dung rằng:

- dữ liệu có thể chia block,
- index logic không nhất thiết trùng địa chỉ vật lý liên tiếp hoàn toàn.

## Ví dụ 2 — Real World

Use case kinh điển: **sliding window maximum**.

Ta cần:

- thêm phần tử mới ở cuối,
- bỏ phần tử cũ ở đầu,
- đôi khi loại các ứng viên nhỏ hơn ở cuối.

Deque rất hợp vì cả hai đầu đều thao tác nhanh.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Deque chỉ là linked list có tên đẹp hơn."

Sai vì:

- deque thường hỗ trợ `operator[]` hiệu quả hơn list,
- layout bộ nhớ theo block, không phải mỗi phần tử một node,
- locality và cost model khác hẳn list.

## Ví dụ 4 — Professional

So sánh nhanh:

- `vector`: tốt nhất cho duyệt tuyến tính + `push_back`.
- `deque`: tốt cho push/pop cả hai đầu + vẫn index được.
- `list`: chỉ hợp khi thật sự cần node stability / splice / insert erase giữa với iterator đã có.

Trong STL:

- `std::queue` và `std::stack` mặc định hay dùng `std::deque` vì cân bằng tốt.

## From Scratch + STL Equivalent

From scratch:

1. giữ bảng block,
2. ánh xạ index logic,
3. quản lý đầu/cuối,
4. thêm block khi cần.

STL equivalent:

- `std::deque<T>`

Không giống vector:

- không đảm bảo toàn bộ phần tử là một mảng duy nhất.

## Complexity

| Thao tác | Deque |
|---|---|
| `push_front` | amortized `O(1)` |
| `push_back` | amortized `O(1)` |
| `pop_front` | `O(1)` |
| `pop_back` | `O(1)` |
| truy cập theo index | `O(1)` |
| chèn/xóa giữa | `O(n)` |

## Common Mistakes

1. Nghĩ deque contiguous như vector.
2. Chọn list thay vì deque cho queue hai đầu.
3. Bỏ qua invalidation rule riêng của deque.
4. Dùng deque cho thuật toán cần con trỏ thô vào buffer contiguous.
5. Lạm dụng `operator[]` rồi tưởng locality sẽ giống vector.

## Deep Dive

### 1. Vì sao deque hữu ích trong STL

Nó tránh điểm yếu của vector ở `push_front`, nhưng vẫn thực dụng hơn linked list.

### 2. Iterator invalidation

Deque có rule phức tạp hơn vector.
Một số thao tác thêm/xóa ở đầu/cuối có thể invalid iterator theo các cách khác nhau tùy implementation.
Khi code nghiêm túc, luôn kiểm tra tài liệu của STL container đang dùng.

### 3. Bộ nhớ theo block

Ưu điểm:

- ít phải dời toàn bộ dữ liệu hơn vector.

Nhược điểm:

- locality không đẹp bằng vector thuần.

## Practice

### Level 1 — Basic (~5)

1. Deque hỗ trợ thao tác nhanh ở mấy đầu?
2. API STL tương đương là gì?
3. Deque có `operator[]` không?
4. `push_front` trên deque tốt hơn vector ở điểm nào?
5. Deque có phải linked list không?

### Level 2 — Understanding (~5)

1. Vì sao deque thường được dùng làm nền cho `queue`?
2. Deque khác vector về layout bộ nhớ thế nào?
3. Khi nào vector vẫn tốt hơn deque?
4. Khi nào deque tốt hơn list?
5. Sliding window vì sao hay dùng deque?

### Level 3 — Application (~3)

1. Viết ví dụ dùng `std::deque` làm hàng đợi hai đầu.
2. Mô phỏng 10 thao tác `push_front/back` và ghi trạng thái logic.
3. So sánh bằng lời: `vector` vs `deque` cho packet buffer.

### Level 4 — Challenge (~2)

1. Tự thiết kế ánh xạ `index -> (block, offset)` cho deque block size 8.
2. Giải thích invalidation phức tạp hơn vector ở chỗ nào.

### Level 5 — Expert Challenge

1. Nếu phải tự cài deque generic, bạn sẽ chọn block size cố định hay động? Nêu trade-off.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Deque mạnh ở hai đầu.
- `std::deque` là STL equivalent.
- Vector vẫn thắng khi cần contiguous buffer, interoperability với API C, locality cao.
- Sliding window cần thêm cuối và bỏ đầu nhanh nên deque rất tự nhiên.

</details>

## Debugging Challenge

Bạn có code:

```cpp
std::deque<int> dq{1, 2, 3};
int* p = &dq[0];
dq.push_front(0);
std::cout << *p << '\n';
```

Câu hỏi:

1. Con trỏ `p` còn đáng tin không sau thao tác biến đổi deque?
2. Vì sao giữ raw pointer vào container có invalidation rule phức tạp là rủi ro?
3. Đây có thể không crash ngay, nhưng vẫn là thiết kế nguy hiểm.

## Quiz

1. Deque là viết tắt của gì?
2. Deque mạnh hơn vector ở thao tác nào?
3. Deque có contiguous hoàn toàn không?
4. `std::stack` mặc định có thể dựa trên container nào?
5. Use case kinh điển của deque là gì?

## Homework

1. Viết ghi chú so sánh `vector`, `deque`, `list`.
2. Cài bài toán sliding window size `k` bằng `std::deque`.
3. Tự mô tả deque bằng ASCII diagram.
4. Đọc tài liệu `std::deque` và ghi 5 khác biệt với `std::vector`.

## What You Should Remember

- Deque là cấu trúc thực dụng cho thao tác nhanh ở hai đầu.
- Nó không contiguous toàn khối như vector.
- Nó thường là điểm cân bằng tốt giữa vector và list.
- `std::deque` là structure rất đáng biết trong C++ STL.

## Next Lesson

Bài tiếp theo: `lesson06-hash-table.md` — cấu trúc tra cứu cực nhanh theo khóa, nền tảng cho `unordered_map` và `unordered_set`.
