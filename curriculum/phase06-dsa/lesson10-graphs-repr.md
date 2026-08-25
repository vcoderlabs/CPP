# Bài 10 — Biểu diễn đồ thị: adjacency list và adjacency matrix

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu graph gồm vertex và edge.
2. Phân biệt directed/undirected, weighted/unweighted.
3. Cài được adjacency list và hiểu adjacency matrix.
4. Chọn representation đúng theo mật độ cạnh và loại truy vấn.
5. Chuẩn bị nền cho BFS/DFS/Dijkstra/topological sort.

## Điều kiện tiên quyết

- Vector, queue, stack, Big-O.
- Chỉ số mảng và cặp giá trị.
- VS Code, C++20, cross-platform.

## Khái niệm

Graph mô tả quan hệ tổng quát hơn cây:

- vertex (đỉnh),
- edge (cạnh).

Có thể là:

- directed / undirected,
- weighted / unweighted,
- cyclic / acyclic.

Hai cách biểu diễn kinh điển:

1. **Adjacency list**
2. **Adjacency matrix**

## Mental Model

Ví dụ directed graph:

```text
0 -> 1
0 -> 2
1 -> 3
2 -> 3
```

Adjacency list:

```text
0: 1, 2
1: 3
2: 3
3:
```

Adjacency matrix:

```text
    0 1 2 3
0 [ 0 1 1 0 ]
1 [ 0 0 0 1 ]
2 [ 0 0 0 1 ]
3 [ 0 0 0 0 ]
```

## Syntax

Adjacency list trong C++:

```cpp
std::vector<std::vector<int>> graph(n);
graph[0].push_back(1);
graph[0].push_back(2);
graph[1].push_back(3);
graph[2].push_back(3);
```

Weighted list:

```cpp
std::vector<std::vector<std::pair<int, int>>> graph(n);
graph[u].push_back({v, weight});
```

Adjacency matrix:

```cpp
std::vector<std::vector<int>> matrix(n, std::vector<int>(n, 0));
matrix[u][v] = 1;
```

## Ví dụ 1 — Beginner

Undirected graph bằng adjacency list:

```cpp
void add_edge(std::vector<std::vector<int>>& g, int u, int v) {
    g[u].push_back(v);
    g[v].push_back(u);
}
```

Giải thích:

- Với graph vô hướng, mỗi cạnh được lưu hai chiều.
- Complexity thêm cạnh là amortized `O(1)` vào từng danh sách kề.

## Ví dụ 2 — Real World

Các use case:

- social graph,
- map đường đi,
- dependency graph của module/build,
- scene graph hoặc nav graph trong game.

Graph thường **thưa cạnh** hơn ta tưởng.
Vì vậy adjacency list rất phổ biến trong thực tế.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Adjacency matrix luôn đơn giản hơn nên cứ dùng."

Sai vì:

- matrix tốn `O(V^2)` bộ nhớ,
- với graph thưa, lãng phí rất lớn,
- duyệt hàng xóm của một đỉnh thành `O(V)` dù đỉnh đó có ít cạnh.

## Ví dụ 4 — Professional

Khi nào matrix sáng:

- graph dày,
- cần kiểm tra nhanh "có cạnh u->v không?" với `O(1)`,
- số đỉnh không quá lớn.

Khi nào list sáng:

- graph thưa,
- cần duyệt hàng xóm thật sự tồn tại,
- cần tiết kiệm bộ nhớ.

## From Scratch + STL Equivalent

From scratch ở Phase 6 thường dùng:

- `std::vector<std::vector<int>>`
- hoặc `std::vector<std::vector<std::pair<int,int>>>`

Không có một container STL "graph" chính thức.
Ta ghép từ `vector`, `pair`, `queue`, `stack`, `priority_queue`.

## Complexity

| Tác vụ | Adjacency List | Adjacency Matrix |
|---|---|---|
| Bộ nhớ | `O(V + E)` | `O(V^2)` |
| Duyệt hàng xóm của `u` | `O(deg(u))` | `O(V)` |
| Kiểm tra cạnh `u -> v` | `O(deg(u))` | `O(1)` |
| Thêm cạnh | amortized `O(1)` | `O(1)` |

## Common Mistakes

1. Quên thêm hai chiều cho graph vô hướng.
2. Chọn matrix cho graph thưa khổng lồ.
3. Quên lưu weight khi thuật toán cần trọng số.
4. Dùng recursion/DFS mà quên `visited`.
5. Nhầm số cạnh `E` với số đỉnh `V`.

## Deep Dive

### 1. Vertex indexing

Trong code DSA, ta thường map đỉnh về `0..n-1` để dùng vector hiệu quả.

### 2. Directed vs undirected

Một cạnh vô hướng `{u,v}` thường được lưu hai entry trong adjacency list.
Đây là chỗ nhiều bạn đếm complexity sai nếu quên điều này.

### 3. Weighted graph

Adjacency list thường lưu:

```cpp
pair<neighbor, weight>
```

hoặc struct đặt tên rõ hơn.

## Practice

### Level 1 — Basic (~5)

1. Graph gồm những thành phần nào?
2. Directed graph khác undirected graph ra sao?
3. Representation nào tốn `O(V^2)`?
4. Representation nào hợp graph thưa?
5. Weighted edge cần lưu thêm gì?

### Level 2 — Understanding (~5)

1. Vì sao adjacency list hợp cho BFS/DFS?
2. Khi nào adjacency matrix hợp lý?
3. Với graph vô hướng, vì sao add edge phải thêm hai lần?
4. `deg(u)` nghĩa là gì?
5. Vì sao không có `std::graph` trong STL chuẩn?

### Level 3 — Application (~3)

1. Tạo graph 5 đỉnh bằng adjacency list.
2. Viết `add_directed_edge` và `add_undirected_edge`.
3. Chuyển một graph nhỏ từ list sang matrix.

### Level 4 — Challenge (~2)

1. Chọn representation cho 100000 đỉnh, 200000 cạnh; giải thích.
2. Chọn representation cho 5000 đỉnh, gần như mọi cặp đều có cạnh; giải thích.

### Level 5 — Expert Challenge

1. Thiết kế format graph cho bản đồ game với trọng số di chuyển; giải thích vì sao chọn weighted adjacency list.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Graph thưa lớn gần như luôn nghiêng về adjacency list.
- Matrix mạnh ở kiểm tra cạnh tức thì và graph dày.
- Weighted graph nên lưu `pair<int,int>` hoặc struct rõ tên trường.

</details>

## Debugging Challenge

```cpp
void add_undirected_edge(std::vector<std::vector<int>>& g, int u, int v) {
    g[u].push_back(v);
}
```

Bug:

- thiếu chiều ngược `g[v].push_back(u)`.
- Thuật toán về sau có thể cho kết quả sai mà không crash.

## Quiz

1. Graph thưa thường chọn representation nào?
2. Matrix kiểm tra cạnh có độ phức tạp gì?
3. List duyệt hàng xóm có độ phức tạp gì?
4. Graph vô hướng có cần lưu hai chiều không?
5. Bài học lớn nhất khi chọn representation là gì?

## Homework

1. Tạo 3 graph nhỏ: directed, undirected, weighted.
2. Viết cùng một graph dưới cả list và matrix.
3. Ghi chú memory trade-off của hai cách biểu diễn.
4. Chuẩn bị cho BFS/DFS ở bài sau.

## What You Should Remember

- Representation đúng quyết định hiệu quả của mọi thuật toán graph sau đó.
- Adjacency list là lựa chọn mặc định cho graph thưa.
- Adjacency matrix hợp cho graph dày hoặc cần query cạnh `O(1)`.
- Graph trong C++ thường được ghép từ container STL có sẵn.

## Next Lesson

Bài tiếp theo: `lesson11-graph-algorithms.md` — BFS, DFS, Dijkstra, và topological sort.
