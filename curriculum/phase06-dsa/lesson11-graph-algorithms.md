# Bài 11 — Thuật toán đồ thị: BFS, DFS, Dijkstra, Topological Sort

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Chọn đúng thuật toán graph cơ bản theo bài toán.
2. Hiểu BFS, DFS, Dijkstra, topo sort khác nhau về data structure nền.
3. Ghi đúng complexity theo `V` và `E`.
4. Biết precondition của từng thuật toán.
5. Tránh nhầm lẫn giữa "trông giống nhau" và "giải đúng bài".

## Điều kiện tiên quyết

- Graph representation.
- Stack, queue, priority queue.
- Big-O, visited array/vector.
- VS Code, C++20, cross-platform.

## Khái niệm

Bốn thuật toán nền:

1. **BFS**: đi theo lớp, hợp shortest path trên graph không trọng số.
2. **DFS**: đi sâu trước, hợp duyệt, kiểm tra liên thông, cycle, topo hỗ trợ.
3. **Dijkstra**: shortest path với trọng số không âm.
4. **Topological sort**: sắp thứ tự phụ thuộc trên DAG.

Mỗi thuật toán "mang hình dạng" của structure nền:

- BFS dùng queue.
- DFS dùng recursion hoặc stack.
- Dijkstra dùng priority queue.
- Kahn topo dùng queue + indegree.

## Mental Model

```text
BFS:
start
layer 0 -> layer 1 -> layer 2

DFS:
start -> đi sâu một nhánh hết mức -> quay lui

Dijkstra:
luôn lấy đỉnh có distance tạm thời nhỏ nhất hiện tại

Topo:
luôn lấy đỉnh có indegree 0
```

## Syntax

BFS khung:

```cpp
std::queue<int> q;
std::vector<bool> visited(n, false);
visited[start] = true;
q.push(start);
```

Dijkstra khung:

```cpp
using State = std::pair<int, int>; // {dist, node}
std::priority_queue<State, std::vector<State>, std::greater<State>> pq;
```

## Ví dụ 1 — Beginner

BFS:

```cpp
std::vector<int> bfs_order(const std::vector<std::vector<int>>& g, int start) {
    std::vector<int> order;
    std::vector<bool> visited(g.size(), false);
    std::queue<int> q;

    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int u = q.front();
        q.pop();
        order.push_back(u);

        for (int v : g[u]) {
            if (!visited[v]) {
                visited[v] = true;
                q.push(v);
            }
        }
    }
    return order;
}
```

Complexity:

- mỗi đỉnh vào queue tối đa 1 lần,
- mỗi cạnh được xem hữu hạn lần,
- tổng `O(V + E)`.

## Ví dụ 2 — Real World

Dijkstra cho đường đi ngắn nhất:

- map đường,
- chi phí mana,
- thời gian di chuyển trong game,
- routing trọng số không âm.

Nhưng nếu graph không trọng số:

- Dijkstra là overkill,
- BFS đúng hơn và rẻ hơn.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Có trọng số thì cứ BFS rồi cộng dồn."

Sai vì BFS chỉ đảm bảo ngắn nhất theo **số cạnh**, không phải tổng trọng số.
Với trọng số khác nhau, cần Dijkstra nếu các trọng số không âm.

## Ví dụ 4 — Professional

Topo sort với Kahn:

1. tính indegree cho mọi đỉnh,
2. đưa mọi đỉnh indegree 0 vào queue,
3. pop từng đỉnh, giảm indegree hàng xóm,
4. hàng xóm nào về 0 thì push vào queue.

Use case:

- dependency build,
- course schedule,
- task graph không chu trình.

Nếu không xử lý hết đủ `V` đỉnh, graph có cycle.

## STL Equivalent / Structures Used

- BFS ↔ `std::queue`
- DFS iterative ↔ `std::stack`
- Dijkstra ↔ `std::priority_queue`
- Topo Kahn ↔ `std::queue` + `std::vector<int>` indegree

## Complexity

| Thuật toán | Preconditions | Complexity |
|---|---|---|
| BFS | graph không trọng số cho shortest path | `O(V + E)` |
| DFS | duyệt/khám phá tổng quát | `O(V + E)` |
| Dijkstra | trọng số không âm | `O((V + E) log V)` thường gặp |
| Topological sort | DAG | `O(V + E)` |

## Common Mistakes

1. Quên `visited` trong BFS/DFS.
2. Dùng BFS cho weighted graph.
3. Dùng Dijkstra khi có cạnh âm.
4. Nhầm topo sort chạy được trên graph có cycle.
5. Viết DFS recursion sâu quá mà không để ý stack depth.

## Deep Dive

### 1. DFS recursive vs iterative

Recursive DFS:

- gọn,
- dùng call stack.

Iterative DFS:

- tự quản stack,
- kiểm soát rõ hơn trên graph rất sâu.

### 2. Dijkstra "lazy"

Cài STL thường push nhiều trạng thái vào priority queue.
Khi pop ra, nếu distance cũ hơn `dist[u]` thì bỏ qua.
Đây là cách thực dụng, dễ viết.

### 3. Topo sort và DAG

DAG = Directed Acyclic Graph.
Topo sort chỉ có nghĩa khi phụ thuộc không tạo vòng.

## Practice

### Level 1 — Basic (~5)

1. BFS dùng structure gì?
2. DFS iterative dùng structure gì?
3. Dijkstra dùng structure gì?
4. Topo sort áp dụng cho graph nào?
5. BFS shortest path đúng trên loại graph nào?

### Level 2 — Understanding (~5)

1. Vì sao BFS cho shortest path trên graph không trọng số?
2. Vì sao Dijkstra không dùng được với cạnh âm?
3. DFS hợp để làm gì ngoài duyệt?
4. Topo sort phát hiện cycle kiểu gì?
5. Complexity của BFS/DFS vì sao là `O(V + E)`?

### Level 3 — Application (~3)

1. Viết DFS recursive.
2. Viết BFS tính distance theo số cạnh từ `start`.
3. Cho DAG nhỏ, tự tính topo order.

### Level 4 — Challenge (~2)

1. Viết Dijkstra cho weighted adjacency list.
2. Dùng DFS phát hiện cycle trong directed graph ở mức ý tưởng.

### Level 5 — Expert Challenge

1. So sánh BFS, Dijkstra, A* ở mức use case, không cần cài A*.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- BFS phù hợp shortest path khi mọi cạnh có cost như nhau.
- Dijkstra cần trọng số không âm.
- DFS recursion dùng call stack; iterative dùng stack tự quản.
- Kahn topo nếu xử lý được ít hơn `V` đỉnh thì có cycle.

</details>

## Debugging Challenge

```cpp
for (int v : g[u]) {
    q.push(v);
    visited[v] = true;
}
```

Bug:

- thiếu `if (!visited[v])`.
- Một đỉnh có thể bị push nhiều lần, làm dư thừa hoặc sai logic.

## Quiz

1. Shortest path trên graph không trọng số dùng gì?
2. Weighted graph không âm dùng gì?
3. Topo sort cần điều kiện gì?
4. DFS đi theo lớp hay đi sâu?
5. `visited` dùng để tránh điều gì?

## Homework

1. Cài BFS, DFS, Dijkstra, topo cho cùng một project nhỏ.
2. Tự tạo 3 graph để kiểm thử từng thuật toán.
3. Ghi bảng "bài toán -> thuật toán graph phù hợp".
4. Viết note giải thích `O(V + E)` cho graph list.

## What You Should Remember

- Mỗi thuật toán graph gắn với một data structure nền khác nhau.
- BFS không thay thế Dijkstra.
- Topo sort không phải sort tổng quát; nó xử lý phụ thuộc trên DAG.
- Dùng đúng thuật toán quan trọng hơn tối ưu code sớm.

## Next Lesson

Bài tiếp theo: `lesson12-trie.md` — cấu trúc cây ký tự tối ưu cho prefix search.
