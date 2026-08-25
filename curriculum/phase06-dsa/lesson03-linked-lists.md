# Bài 3 — Linked Lists: singly và doubly

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu linked list là tập node nối bằng con trỏ, không contiguous.
2. Tự cài được singly list và hình dung doubly list.
3. Biết thao tác nào thật sự rẻ và thao tác nào chỉ "nghe có vẻ rẻ".
4. So sánh `std::forward_list` và `std::list`.
5. Nhận ra cost ẩn: cấp phát nhiều node, locality kém, pointer chasing.

## Điều kiện tiên quyết

- Con trỏ, reference, lifetime, destructor.
- Dynamic allocation và rủi ro dangling pointer.
- Big-O, vector, move/copy cơ bản.
- Dùng **VS Code**; ví dụ portable trên **Windows / macOS / Linux**.

## Khái niệm

Linked list lưu dữ liệu trong các node tách rời:

```text
[value|next] -> [value|next] -> [value|null]
```

Mỗi node thường nằm ở một vùng nhớ heap riêng.

Điều này làm:

- chèn/xóa sau một node đã biết có thể `O(1)`,
- nhưng truy cập theo index là `O(n)`,
- và duyệt có locality kém hơn vector.

Singly list chỉ có `next`.
Doubly list có `prev` và `next`.

## Mental Model

```text
Vector:
[10][20][30][40]
 contiguous

Singly list:
[10|*] -> [20|*] -> [30|*] -> [40|null]
 mỗi node có thể nằm rải rác trong heap

Doubly list:
null <- [10] <-> [20] <-> [30] <-> [40] -> null
```

Stack/heap:

- Biến `head_` là member của object list.
- Các node được cấp phát trên heap.
- Lifetime của từng node phải được quản lý rõ ràng.

## Syntax

Khung singly list:

```cpp
struct Node {
    int value = 0;
    Node* next = nullptr;
};

class SinglyList {
public:
    ~SinglyList();
    void push_front(int value);
    void pop_front();
    bool contains(int value) const;

private:
    Node* head_ = nullptr;
};
```

`push_front`:

```cpp
void SinglyList::push_front(int value) {
    Node* node = new Node{value, head_};
    head_ = node;
}
```

## Ví dụ 1 — Beginner

Destructor:

```cpp
SinglyList::~SinglyList() {
    Node* current = head_;
    while (current != nullptr) {
        Node* next = current->next;
        delete current;
        current = next;
    }
}
```

Giải thích:

- `current` và `next` sống trên stack frame của destructor.
- Mỗi `delete` kết thúc lifetime của một node trên heap.
- Nếu sau `delete current` mà vẫn đọc `current->next` thì là UB.

## Ví dụ 2 — Real World

Queue bằng linked list:

- Giữ cả `head_` và `tail_`.
- `push_back` và `pop_front` đều `O(1)`.
- Nhưng mỗi phần tử thêm vào là thêm một allocation.

Trong server loop tốc độ cao, allocation dày và locality kém thường khiến linked list kém hấp dẫn hơn lý thuyết Big-O.

## Ví dụ 3 — Common Mistake

```cpp
void SinglyList::pop_front() {
    delete head_;
    head_ = head_->next;
}
```

Sai ở đâu?

- Sau `delete head_`, việc đọc `head_->next` là đọc qua con trỏ dangling.
- Compiler không chắc bắt được.
- Đây là use-after-free, có thể bị AddressSanitizer phát hiện.

Đúng ý tưởng phải là:

1. giữ `next = head_->next`,
2. `delete head_`,
3. `head_ = next`.

## Ví dụ 4 — Professional

STL equivalent:

- `std::forward_list<T>`: singly linked list.
- `std::list<T>`: doubly linked list.

Khi nào dùng?

- Khi cần splice/insert/remove ở vị trí đã có iterator và muốn giữ iterator ổn định.
- Không phải lựa chọn mặc định cho "dữ liệu động".

Trong phần lớn code ứng dụng hiện đại:

- `std::vector` hoặc `std::deque` thường hợp hơn.

## From Scratch + STL Equivalent

Tự xây giúp bạn hiểu:

1. node-based allocation,
2. vì sao index access tệ,
3. vì sao iterator list không giống pointer contiguous.

STL tương đương:

- `SinglyList` ↔ `std::forward_list`
- `DoublyList` ↔ `std::list`

## Complexity

| Thao tác | Singly | Doubly | Ghi chú |
|---|---|---|---|
| `push_front` | `O(1)` | `O(1)` | rất hợp |
| `pop_front` | `O(1)` | `O(1)` | nếu không rỗng |
| `push_back` | `O(n)` hoặc `O(1)` | `O(1)` với tail | tùy cài đặt |
| truy cập index | `O(n)` | `O(n)` | phải đi node |
| tìm phần tử | `O(n)` | `O(n)` | tuyến tính |
| xóa node đã biết trước | `O(1)` với prev | `O(1)` | cần con trỏ phù hợp |

## Common Mistakes

1. Quên destructor gây leak.
2. Dùng node sau khi `delete`.
3. Không cập nhật `tail_` khi list rỗng.
4. Dùng linked list chỉ vì "insert O(1)" mà quên cost traversal và cache.
5. Nhầm `std::list` là tối ưu mặc định.

## Deep Dive

### 1. Iterator stability

Linked list thường giữ iterator/reference ổn định hơn vector khi chèn node khác.
Nhưng nếu xóa đúng node đó thì iterator vào node đó vẫn chết.

### 2. Memory overhead

Mỗi node ngoài `value` còn có:

- `next`,
- có thể thêm `prev`,
- padding/alignment,
- metadata allocator ở mức runtime.

### 3. Cache locality

CPU thích dữ liệu liền nhau.
Linked list làm CPU nhảy theo con trỏ, dễ cache miss.

### 4. Khi nào list thật sự sáng

- splice danh sách,
- giữ iterator lâu dài,
- chèn/xóa thường xuyên ở giữa khi vị trí đã có sẵn.

## Practice

### Level 1 — Basic (~5)

1. Singly list khác doubly list ở đâu?
2. Vì sao truy cập phần tử thứ `i` là `O(n)`?
3. `push_front` vì sao `O(1)`?
4. Node thường nằm ở đâu trong bộ nhớ?
5. Sau `delete node`, con trỏ cũ có còn dùng được không?

### Level 2 — Understanding (~5)

1. Vì sao linked list locality kém hơn vector?
2. Khi thêm `tail_`, thao tác nào được cải thiện?
3. `std::forward_list` khác `std::list` ở điểm nào?
4. Vì sao list có thể tốn bộ nhớ hơn vector dù cùng số phần tử?
5. Khi nào iterator của list ổn định hơn vector?

### Level 3 — Application (~3)

1. Cài `push_back` cho singly list với `tail_`.
2. Cài `contains`.
3. Viết hàm đếm số node.

### Level 4 — Challenge (~2)

1. Đảo ngược singly list in-place.
2. Xóa node đầu tiên có giá trị `x`.

### Level 5 — Expert Challenge

1. Thiết kế list generic quản lý node bằng allocator hoặc smart pointer, rồi giải thích trade-off.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- `push_back` nhanh cần giữ `tail_`.
- Đảo ngược list in-place cần ba con trỏ: `prev`, `current`, `next`.
- Xóa node giá trị `x`:
  1. xử lý riêng head,
  2. giữ `prev/current`,
  3. nối `prev->next = current->next`,
  4. `delete current`.

</details>

## Debugging Challenge

```cpp
void SinglyList::clear() {
    Node* current = head_;
    while (current != nullptr) {
        delete current;
        current = current->next;
    }
    head_ = nullptr;
}
```

Bug:

- đọc `current->next` sau khi node đã bị `delete`.
- ASan thường bắt được use-after-free.
- Sửa bằng cách lưu `next` trước khi `delete`.

## Quiz

1. Linked list có contiguous memory không?
2. API STL tương đương singly list là gì?
3. Vì sao list thường chậm khi duyệt dù insert giữa rẻ?
4. `push_front` có cần dời các node khác không?
5. Bug điển hình nhất của linked list là gì?

## Homework

1. Tự cài singly list đầy đủ với `push_front`, `push_back`, `pop_front`, `clear`, `contains`.
2. Vẽ sơ đồ con trỏ cho thao tác đảo list.
3. So sánh bằng lời: vì sao nhiều engine tránh `std::list`.
4. Viết lại ví dụ bằng `std::forward_list` và `std::list`.

## What You Should Remember

- Linked list đổi contiguous memory lấy khả năng nối node linh hoạt.
- Big-O đẹp không đảm bảo chạy nhanh thực tế.
- Node-based structure rất dễ dính leak, dangling, use-after-free.
- Hãy mặc định nghi ngờ `list` cho đến khi workload thật sự cần nó.

## Next Lesson

Bài tiếp theo: `lesson04-stack-queue.md` — từ linked list và dynamic array, ta xây hai abstract data type rất hay gặp: stack và queue.
