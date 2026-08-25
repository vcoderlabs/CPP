# Review Phase 6 — Data Structures & Algorithms

> Review mode · Không kèm lời giải · Có bộ timed challenge set

## Mục tiêu review

Sau review này bạn phải:

1. Chọn đúng data structure theo workload.
2. Giải thích được complexity của structure/algorithm chính trong phase.
3. Viết được code cơ bản cho stack, queue, heap, graph traversal, DP nền.
4. Phát hiện bug ownership, invalidation, off-by-one, visited logic.
5. Đủ nền để đi tiếp sang Phase 7 và project custom container.

## Tóm tắt phase

Phase 6 dạy bạn thứ STL đã che lại:

- dynamic array tăng trưởng thế nào,
- linked list thật sự đổi cái gì lấy cái gì,
- hash table vì sao nhanh trung bình nhưng không có order,
- tree-based container vì sao tồn tại,
- heap/priority queue phục vụ "lấy tốt nhất tiếp theo",
- graph representation quyết định cả thuật toán,
- recursion/backtracking/DP là ba tầng tư duy khác nhau.

Nếu chỉ nhớ một ý:

> Không có data structure mạnh nhất. Chỉ có structure phù hợp workload nhất.

## Mental Models Recap

### 1. Dynamic Array

- contiguous memory
- `size` vs `capacity`
- reallocation -> move/copy -> invalidation

### 2. Linked List

- node rời rạc trên heap
- insert/xóa cục bộ rẻ
- locality kém, pointer chasing

### 3. Hash Table

- `hash -> bucket -> collision handling`
- average nhanh, worst-case xấu

### 4. Tree

- BST giữ thứ tự
- balanced tree giữ chiều cao

### 5. Heap

- cha ưu tiên hơn con
- root là phần tử tốt nhất hiện tại

### 6. Graph

- adjacency list cho graph thưa
- adjacency matrix cho graph dày / query cạnh `O(1)`

### 7. Recursion / Backtracking / DP

- recursion: chia nhỏ
- backtracking: choose -> recurse -> undo
- DP: cache state lặp

## Key Syntax Recap

```cpp
std::vector<int> v;
std::deque<int> dq;
std::stack<int> st;
std::queue<int> q;
std::priority_queue<int> pq;
std::unordered_map<std::string, int> um;
std::map<std::string, int> om;
std::vector<std::vector<int>> graph;
```

Weighted graph:

```cpp
std::vector<std::vector<std::pair<int, int>>> g;
```

Min-heap cho Dijkstra:

```cpp
using State = std::pair<int, int>;
std::priority_queue<State, std::vector<State>, std::greater<State>> pq;
```

## Common Mistakes Recap

1. Nhầm `size` với `capacity`.
2. Giữ iterator/reference sau reallocation.
3. Dùng linked list vì Big-O đẹp mà quên locality.
4. Tin `unordered_map` luôn thắng `map`.
5. Nghĩ BST ngây thơ luôn `O(log n)`.
6. Nghĩ heap là mảng đã sort.
7. Chọn adjacency matrix cho graph thưa khổng lồ.
8. Dùng BFS cho weighted graph.
9. Quên `visited` trong graph traversal.
10. Thiếu `pop_back()` undo trong backtracking.
11. Viết DP mà không xác định state rõ ràng.

## 20 Concept Questions

1. Vì sao `vector::push_back` là amortized `O(1)` chứ không phải luôn `O(1)`?
2. Khi nào `std::deque` hợp hơn `std::vector`?
3. Vì sao `std::list` thường không phải lựa chọn mặc định?
4. `std::map` khác `std::unordered_map` ở đặc tính nào quan trọng nhất?
5. Collision trong hash table là gì?
6. Load factor cao ảnh hưởng gì?
7. BST ngây thơ có thể tệ đi ra sao?
8. Balanced tree giải quyết vấn đề gì?
9. Heap khác BST ở invariant nào?
10. Priority queue khác queue thường ra sao?
11. Khi nào adjacency matrix hợp lý?
12. Complexity của BFS theo adjacency list là gì và vì sao?
13. Dijkstra cần precondition nào về trọng số?
14. Topological sort chỉ hợp với loại graph nào?
15. Trie mạnh hơn hash table ở loại query nào?
16. Stable sort nghĩa là gì?
17. Backtracking khác recursion thường ở bước nào?
18. Dấu hiệu nào cho thấy bài toán có thể là DP?
19. Khi nào `vector` đã sort + binary search đáng cân nhắc hơn tree/hash?
20. Vì sao benchmark thực tế vẫn quan trọng bên cạnh Big-O?

## 10 Coding Exercises

1. Tự cài `IntVector` với `push_back`, `pop_back`, `reserve`, `operator[]`, `size`, `capacity`.
2. Tự cài singly linked list với `push_front`, `push_back`, `pop_front`, `contains`, `clear`.
3. Tự cài stack bằng `std::vector` và queue bằng circular buffer.
4. Tự cài hash map tối giản `string -> int` bằng separate chaining.
5. Tự cài BST với `insert`, `find`, `inorder`, `clear`.
6. Tự cài max-heap với `push`, `pop`, `top`, `empty`.
7. Viết BFS và DFS cho adjacency list.
8. Viết Dijkstra cho weighted graph không âm.
9. Viết `starts_with` cho trie chữ thường.
10. Viết `climbing_stairs` bằng cả memoization và tabulation.

## 5 Debugging Exercises

1. Sửa `vector` tự cài bị double free do copy mặc định chứa raw pointer.
2. Sửa linked list bị use-after-free trong `pop_front`.
3. Sửa BFS push một đỉnh nhiều lần vì đặt `visited` sai chỗ.
4. Sửa Dijkstra dùng max-heap mặc định nên cho kết quả sai.
5. Sửa DP Fibonacci truy cập `dp[1]` khi `n == 0`.

## 3 Challenge Exercises

1. So sánh 3 cách giải bài top-k: sort toàn bộ, min-heap size `k`, balanced tree; chọn theo workload.
2. Thiết kế data structure cho leaderboard cần:
   - tra cứu player theo id nhanh,
   - duyệt top điểm cao,
   - cập nhật điểm thường xuyên.
3. Thiết kế hệ mini-autocomplete cho 50k từ; so sánh trie, sorted vector, `unordered_set`.

## Final Test

### Part A — Lý thuyết nhanh

1. Nêu complexity của:
   - `vector::push_back`
   - `deque::push_front`
   - `list` index access
   - `unordered_map::find`
   - `map::find`
2. Giải thích vì sao balanced tree tồn tại dù hash table đã rất nhanh.
3. Nêu 2 trường hợp `std::sort` chưa đủ, cần công cụ khác.
4. Giải thích BFS vs Dijkstra bằng ngôn ngữ bài toán.
5. Giải thích backtracking vs DP bằng khái niệm "state lặp".

### Part B — Code Writing

1. Viết hàm kiểm tra dãy ngoặc hợp lệ bằng stack.
2. Viết hàm BFS trả về distance theo số cạnh từ một đỉnh nguồn.
3. Viết hàm dùng `priority_queue` tìm phần tử lớn thứ `k`.
4. Viết hàm `contains_prefix` cho trie.

### Part C — Code Reading / Design

1. Cho workload: 95% đọc theo id, 5% ghi, không cần thứ tự. Chọn container.
2. Cho workload: cần `lower_bound` và duyệt sorted thường xuyên. Chọn container.
3. Cho graph `V` rất lớn, `E` gần `V`. Chọn representation.
4. Cho bài toán sinh mọi subset nhưng có nhiều trạng thái lặp. Hướng tư duy nào tiếp theo?

## Timed Challenge Set

Làm liên tục, không tra cứu, tổng thời gian gợi ý: **90 phút**.

### Block 1 — 15 phút

1. Viết `IntStack` tối giản.
2. Nêu complexity của 8 thao tác STL container phổ biến.

### Block 2 — 20 phút

1. Viết BFS cho graph vô hướng.
2. Viết hàm phát hiện đường đi từ `s` tới `t`.

### Block 3 — 20 phút

1. Cài `MaxHeap::push` và `MaxHeap::pop`.
2. Giải thích vì sao heap không phải cấu trúc đã sort.

### Block 4 — 20 phút

1. Viết `climbing_stairs` bằng tabulation.
2. Chuyển sang bản `O(1)` space.

### Block 5 — 15 phút

1. Chọn structure cho 5 tình huống thực tế ngắn.
2. Mỗi tình huống giải thích tối đa 2 câu.

## Gating Rubric

Áp dụng theo `ROADMAP.md`:

- `90–100%`: qua phase, tiếp tục mạnh.
- `75–89%`: tiếp tục nhưng phải ôn mục yếu.
- `60–74%`: nên học lại các lesson yếu trước khi sang Phase 7.
- `<60%`: nên lặp lại Phase 6.

## Tự đánh giá trước khi qua phase

Bạn nên trả lời "có" cho phần lớn câu sau:

- Tôi giải thích được vì sao `vector` thường nhanh hơn `list` ngoài Big-O.
- Tôi biết khi nào dùng `map` thay vì `unordered_map`.
- Tôi tự viết được BFS/DFS mà không nhìn tài liệu.
- Tôi hiểu Dijkstra không dùng cho cạnh âm.
- Tôi phân biệt được recursion, backtracking, DP.
- Tôi tự cài được ít nhất 3 structure từ scratch ở mức sạch, không UB rõ ràng.

## Gợi ý ôn tập lại theo cụm yếu

- Yếu về container nền: ôn `lesson02` đến `lesson06`.
- Yếu về tree/heap: ôn `lesson07` đến `lesson09`.
- Yếu về graph: ôn `lesson10` và `lesson11`.
- Yếu về tư duy bài toán: ôn `lesson13` đến `lesson15`.

## Bước tiếp theo

Sau khi làm review:

1. Chấm lại phần yếu.
2. Nếu ổn, sang Phase 7 — Templates & Generic Programming.
3. Hoặc mở mini-project custom container để nối DSA với Rule of 5 và iterator.
