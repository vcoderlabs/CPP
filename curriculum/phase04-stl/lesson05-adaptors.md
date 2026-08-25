# Bài 5 — Container adaptors: stack, queue, priority_queue

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Hiểu **container adaptor** — wrapper giới hạn interface container gốc.
2. Dùng `stack`, `queue`, `priority_queue` đúng LIFO / FIFO / max-heap semantics.
3. Chọn underlying container (default `deque` vs `vector`).
4. Implement BFS/DFS/Dijkstra preview với queue và priority_queue.
5. Biết adaptor **không phải container** — không iterate trực tiếp.

## Điều kiện tiên quyết

- Bài 2–3 (vector, deque).
- Heap concept (Phase 6 sẽ build from scratch).

## Khái niệm

**Adaptor** = interface hẹp hơn built on top of container:

```
stack<T, Container=deque<T>>
  └── chỉ: push, pop, top, empty, size

queue<T, Container=deque<T>>
  └── push back, pop front, front, back

priority_queue<T, Container=vector<T>, Compare=less<T>>
  └── push, pop, top (max element by default)
  └── underlying = heap on vector (binary heap)
```

**Default underlying:**
| Adaptor | Default container | Lý do |
|---------|-------------------|-------|
| `stack` | `deque` | O(1) both ends (though stack only uses one) |
| `queue` | `deque` | O(1) push back + pop front |
| `priority_queue` | `vector` | Random access cho heapify |

**Không có iterator** trên adaptors — by design.

## Mental Model

```
stack (LIFO):          queue (FIFO):         priority_queue (max-heap):

 push → ┌───┐          front → out          top → max priority
        │ 3 │          ┌─┬─┬─┐
        │ 2 │          │1│2│3│ → back
        │ 1 │          └─┴─┴─┘
 pop ←  └───┘          pop front

        priority_queue with int + less:
        top() = largest int
```

## Cú pháp

```cpp
#include <queue>
#include <stack>
#include <vector>

std::stack<int> st;
st.push(1);
st.push(2);
int top = st.top();
st.pop();

std::queue<int> q;
q.push(1);
q.push(2);
int front = q.front();
q.pop();

std::priority_queue<int> pq;           // max-heap
pq.push(3);
pq.push(1);
pq.top();   // 3

// min-heap:
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;

// Custom underlying:
std::stack<int, std::vector<int>> st_on_vector;
```

## Ví dụ 1 — Beginner

Kiểm tra palindrome bằng stack:

```cpp
#include <iostream>
#include <stack>
#include <string>

bool is_palindrome(std::string_view s) {
    std::stack<char> st;
    for (char c : s) st.push(c);
    for (char c : s) {
        if (c != st.top()) return false;
        st.pop();
    }
    return true;
}

int main() {
    std::cout << std::boolalpha << is_palindrome("aba") << '\n';
    return 0;
}
```

## Ví dụ 2 — Real World

Event queue game server tick — FIFO:

```cpp
#include <queue>
#include <vector>

struct GameEvent { int type; int entity_id; };

void process_tick(std::queue<GameEvent>& events) {
    constexpr int max_per_tick = 64;
    int processed = 0;
    while (!events.empty() && processed++ < max_per_tick) {
        GameEvent e = events.front();
        events.pop();
        // dispatch(e);
        (void)e;
    }
}
```

Bounded work per tick — tránh spiral lag.

## Ví dụ 3 — Common Mistake

```cpp
std::priority_queue<int> pq;
pq.push(1);
pq.push(5);
pq.push(3);
// for (auto x : pq) ...  // ERROR — no iterators

int x = pq.top();
pq.pop();
// x still 5? top changed — pq.top() now 3
```

Không duyệt priority_queue trực tiếp — copy ra vector rồi pop nếu cần sorted drain.

## Ví dụ 4 — Professional

Min-heap deadline scheduler:

```cpp
#include <queue>

struct Task { int deadline; int id; };
struct ByDeadline {
    bool operator()(const Task& a, const Task& b) const {
        return a.deadline > b.deadline;  // smallest deadline on top
    }
};
std::priority_queue<Task, std::vector<Task>, ByDeadline> sched;
```

Compare trong `priority_queue` = “ai **kém ưu tiên hơn**” — ngược trực giác so với `sort`.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Nhầm `priority_queue` default = min | Dùng `greater<T>` cho min |
| `pop()` return value | `top()` rồi `pop()` — pop void |
| Empty `top()`/`pop()` | Check `empty()` first |
| Stack on vector vs list | vector OK — only push/pop end |

## Deep Dive

**`priority_queue::push`:** O(log n); built on `push_heap`/`pop_heap`.

**Thread safety:** không — external sync nếu shared.

**`std::stack` adapter + mutex** = base cho lock-free alternatives (Phase 9).

**Alternative C++17:** có thể dùng vector + push_heap thủ công cho control.

## Practice

### Level 1 — Basic (~5)

1. stack = LIFO hay FIFO?
2. Default container của queue?
3. `priority_queue` lấy phần tử nào ở `top()`?
4. Adaptor có iterator không?
5. `pop()` trả về gì?

### Level 2 — Understanding (~5)

6. Min-heap với priority_queue?
7. queue trên vector — vấn đề gì?
8. Complexity push/pop priority_queue?
9. DFS dùng stack hay queue?
10. BFS dùng stack hay queue?

### Level 3 — Application (~3)

11. Undo/redo — stack pair design sketch.
12. Task scheduler: priority = deadline — struct + pq.
13. Simulate 5 push/pop stack — vẽ trạng thái.

### Level 4 — Challenge (~2)

14. Merge K sorted lists preview — pq of heads.
15. Implement `queue` bằng two stacks (Amortized O(1)).

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- LIFO; deque; max element (largest with less<T>); no iterators; pop returns void.

### Bài 6
- `priority_queue<T, vector<T>, greater<T>>`.

### Bài 7
- pop_front O(n) — need deque.

### Bài 8
- O(log n) both.

### Bài 9–10
- DFS stack; BFS queue.

### Bài 11
- undo_stack, redo_stack — push state on action.

### Bài 12

```cpp
struct Task { int deadline; int id; };
struct Cmp { bool operator()(const Task& a, const Task& b) const {
    return a.deadline > b.deadline; }};
std::priority_queue<Task, std::vector<Task>, Cmp> sched;
```

### Bài 13
- Trace push 1,2,3 pop → 3, push 4 top 4...

### Bài 14
- pq stores {value, list_id}; pop min, push next from that list.

### Bài 15
- in_stack + out_stack — pour in to out when out empty.

</details>

## Debugging Challenge

```cpp
std::priority_queue<int> pq;
pq.push(10);
pq.push(20);
int a = pq.top();
pq.pop();
int b = pq.top();
std::cout << a << ' ' << b;  // expected 20 10?
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** Output `20 10` — correct.
2. **Common mistake:** expect pop returns value — must save top before pop.
3. After first pop, heap reorders — top is next max (10).

</details>

## Quiz

1. Adaptor khác container ở điểm nào?
2. queue pop từ đầu hay cuối?
3. Default Compare priority_queue<int>?
4. underlying của priority_queue?
5. Khi nào dùng stack thay recursion?

## Homework

1. BFS maze trên grid — queue of `{x,y}`.
2. Top-K frequent elements — pq size K.
3. Vẽ binary heap array [10,8,9,4,7] — chỉ index parent/child.

## What You Should Remember

- stack/queue/priority_queue = **pattern interfaces**, not full containers.
- priority_queue default = **max**; min = `greater<T>`.
- Game/server: event queue (FIFO), schedulers (PQ), undo (stack).

## Next Lesson

**Bài 6 — Core algorithms:** sort, find_if, transform, accumulate, erase-remove.

