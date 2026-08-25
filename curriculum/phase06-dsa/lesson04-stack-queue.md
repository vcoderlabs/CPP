# Bài 4 — Stack và Queue

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Hiểu stack là LIFO, queue là FIFO.
2. Tự cài stack/queue bằng array-based và list-based approach.
3. Biết STL adaptor tương đương và container nền phổ biến.
4. Ghi đúng complexity của `push`, `pop`, `top/front/back`.
5. Nhận ra bài toán nào tự nhiên map vào stack/queue.

## Điều kiện tiên quyết

- Dynamic array và linked list.
- Big-O, ownership, lifetime, UB cơ bản.
- VS Code + C++20 portable trên Windows/macOS/Linux.

## Khái niệm

Stack và queue là **abstract data type**.
Chúng không nhất thiết quyết định layout bộ nhớ; layout phụ thuộc cấu trúc nền.

Stack:

- Last In, First Out.
- Phần tử vào sau ra trước.

Queue:

- First In, First Out.
- Phần tử vào trước ra trước.

Ta có thể cài bằng:

- dynamic array / circular buffer,
- linked list,
- hoặc tận dụng STL container adaptor.

## Mental Model

```text
Stack:
push 1,2,3
[1][2][3(top)]
pop -> lấy 3 trước

Queue:
push 1,2,3
front -> 1, back -> 3
[1][2][3]
pop -> lấy 1 trước
```

Ứng dụng điển hình:

- Stack: call stack, undo, parse dấu ngoặc, DFS iterative.
- Queue: BFS, job processing, packet buffering, task scheduling.

## Syntax

STL:

```cpp
std::stack<int> st;
st.push(10);
st.push(20);
int x = st.top();
st.pop();

std::queue<int> q;
q.push(10);
q.push(20);
int y = q.front();
q.pop();
```

Lưu ý:

- `std::stack` và `std::queue` là adaptor, không phải container nền độc lập.
- Mặc định chúng thường dùng `std::deque`.

## Ví dụ 1 — Beginner

Stack bằng vector:

```cpp
class IntStack {
public:
    void push(int value) { data_.push_back(value); }
    void pop() { data_.pop_back(); }
    int& top() { return data_.back(); }
    bool empty() const { return data_.empty(); }

private:
    std::vector<int> data_;
};
```

Complexity:

- `push`: amortized `O(1)`
- `pop`: `O(1)`
- `top`: `O(1)`

## Ví dụ 2 — Real World

Queue bằng linked list với `head_` và `tail_`:

- enqueue vào cuối: `O(1)`
- dequeue đầu: `O(1)`

Nhưng trong code hiện đại, thường thích:

- `std::queue<T>`
- hoặc tự cài circular buffer / ring buffer cho workload realtime

vì ít allocation hơn linked list.

## Ví dụ 3 — Common Mistake

```cpp
int IntStack::top() {
    return data_[data_.size()];
}
```

Sai:

- Chỉ số cuối hợp lệ là `size() - 1`.
- `data_[size()]` là out-of-bounds, UB.
- Compiler không chặn.

Tương tự với `front()` / `pop()` trên queue rỗng: đều cần precondition rõ ràng.

## Ví dụ 4 — Professional

Bracket matching bằng stack:

```cpp
bool is_balanced(const std::string& s) {
    std::stack<char> st;
    for (char ch : s) {
        if (ch == '(') {
            st.push(ch);
        } else if (ch == ')') {
            if (st.empty()) return false;
            st.pop();
        }
    }
    return st.empty();
}
```

Đây là ví dụ "shape của dữ liệu" quyết định structure:

- cần nhớ phần mở gần nhất chưa đóng,
- nên LIFO rất tự nhiên.

## From Scratch + STL Equivalent

Stack:

- from scratch: dynamic array là lựa chọn rất hợp.
- STL equivalent: `std::stack<T>`.

Queue:

- from scratch: linked list hoặc circular buffer.
- STL equivalent: `std::queue<T>`.

Production note:

- queue realtime thường thích ring buffer hơn linked list vì locality và số allocation.

## Complexity

| Structure | Thao tác | Complexity |
|---|---|---|
| Stack | `push` | amortized `O(1)` nếu nền là vector |
| Stack | `pop` | `O(1)` |
| Stack | `top` | `O(1)` |
| Queue | `push` | `O(1)` |
| Queue | `pop` | `O(1)` |
| Queue | `front/back` | `O(1)` |

## Common Mistakes

1. Dùng `top`, `front`, `pop` khi rỗng.
2. Chọn linked list vô thức cho queue dù workload cần locality.
3. Quên cập nhật `tail_` khi queue trở thành rỗng.
4. Nhầm stack với call stack của ngôn ngữ; hai khái niệm liên quan nhưng không trùng.
5. Nghĩ queue luôn phải là linked list.

## Deep Dive

### 1. Circular buffer cho queue

Nếu dùng mảng thường mà `pop_front` bằng cách dời toàn bộ phần tử thì sẽ thành `O(n)`.
Circular buffer tránh việc đó bằng cách di chuyển chỉ số `head`/`tail`.

### 2. Container adaptor

`std::stack` và `std::queue` cố ý ẩn iterator:

- vì mục tiêu là ép bạn dùng đúng interface abstraction,
- không "duyệt toàn bộ stack" như vector thông thường.

### 3. Stack và recursion

Recursive DFS dùng call stack của chương trình.
Iterative DFS dùng stack do bạn tự quản lý.

## Practice

### Level 1 — Basic (~5)

1. Stack là LIFO hay FIFO?
2. Queue là LIFO hay FIFO?
3. `top()` của stack lấy phần tử nào?
4. `front()` của queue lấy phần tử nào?
5. Vì sao `vector` hợp để làm stack?

### Level 2 — Understanding (~5)

1. Vì sao `pop_front` trên vector không hợp để cài queue?
2. Queue bằng circular buffer giải quyết vấn đề gì?
3. `std::stack` thường dùng container nền nào?
4. Bài toán dấu ngoặc dùng stack hay queue? Vì sao?
5. BFS dùng stack hay queue? Vì sao?

### Level 3 — Application (~3)

1. Tự cài stack bằng `IntVector`.
2. Tự cài queue bằng linked list.
3. Viết hàm mô phỏng in thứ tự dequeue sau chuỗi thao tác.

### Level 4 — Challenge (~2)

1. Tự cài queue bằng circular buffer.
2. Viết bài toán "sliding window" nhỏ và giải thích vì sao queue thường chưa đủ, cần deque.

### Level 5 — Expert Challenge

1. Thiết kế bounded queue cho producer/consumer đơn luồng trước, rồi nêu điều gì sẽ thay đổi khi đa luồng.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Stack phù hợp với `vector` vì chỉ thao tác ở cuối.
- Queue bằng vector thường cần circular buffer để giữ `O(1)` cho push/pop.
- BFS dùng queue vì cần xử lý theo lớp vào trước ra trước.
- DFS iterative dùng stack vì cần đi sâu trước.

</details>

## Debugging Challenge

```cpp
void Queue::pop() {
    if (head_ == nullptr) return;
    Node* old = head_;
    head_ = head_->next;
    delete old;
}
```

Tìm bug thiết kế:

- Nếu xóa node cuối cùng, `tail_` cũng phải về `nullptr`.
- Không sửa sẽ để queue ở trạng thái sai dù có thể chưa crash ngay.

## Quiz

1. Stack dùng cho undo hay BFS?
2. Queue dùng cho BFS hay bracket matching?
3. Tại sao `std::queue` là adaptor?
4. `pop()` có trả về giá trị không trong STL adaptor không?
5. Khi queue rỗng, `front()` có an toàn không?

## Homework

1. Cài `IntStack` và `IntQueue` từ đầu.
2. Giải 2 bài: bracket matching và BFS mini.
3. So sánh queue linked list với queue circular buffer bằng lời.
4. Ghi chú 5 tình huống chọn stack/queue trong game/server.

## What You Should Remember

- Stack = LIFO, queue = FIFO.
- Chúng là abstraction; có nhiều cách cài bên dưới.
- `std::stack` và `std::queue` thường đủ tốt cho phần lớn code.
- Workload quyết định cấu trúc nền, không phải tên structure.

## Next Lesson

Bài tiếp theo: `lesson05-deque.md` — cấu trúc lai giúp push/pop ở cả hai đầu mà vẫn truy cập index nhanh hơn list.
