# Bài 14 — Recursion và Backtracking

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu recursion dùng call stack thế nào.
2. Phân biệt recursion thường với backtracking.
3. Truy vết state, choice, undo.
4. Biết complexity của backtracking thường bùng nổ ra sao.
5. Viết được bài generate tổ hợp/hoán vị cơ bản.

## Điều kiện tiên quyết

- Hàm, call stack, vector, tree/graph cơ bản.
- Big-O và mental model về lifetime local variable.
- VS Code, C++20, cross-platform.

## Khái niệm

Recursion là hàm gọi lại chính nó trên bài toán nhỏ hơn.

Backtracking là recursion có thêm:

1. chọn một bước,
2. đi sâu,
3. quay lui (undo),
4. thử lựa chọn khác.

Nó rất hợp cho:

- sinh tổ hợp/hoán vị,
- giải mê cung,
- N-Queens,
- subset sum,
- tìm kiếm trong state space.

## Mental Model

Call stack:

```text
main
  solve(0)
    solve(1)
      solve(2)
      return
    return
  return
```

Backtracking:

```text
choose
  recurse
unchoose
choose next
  recurse
unchoose next
```

Nếu quên bước undo, state sẽ rò giữa các nhánh.

## Syntax

Khung backtracking:

```cpp
void dfs(int start,
         const std::vector<int>& nums,
         std::vector<int>& path,
         std::vector<std::vector<int>>& answer) {
    answer.push_back(path);
    for (int i = start; i < static_cast<int>(nums.size()); ++i) {
        path.push_back(nums[i]);
        dfs(i + 1, nums, path, answer);
        path.pop_back();
    }
}
```

## Ví dụ 1 — Beginner

Tính giai thừa:

```cpp
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

Giải thích:

- mỗi call tạo stack frame mới,
- biến `n` của mỗi frame là riêng,
- base case ngăn recursion vô hạn.

## Ví dụ 2 — Real World

Sinh mọi subset:

```cpp
// path chứa lựa chọn hiện tại
// answer chứa mọi lời giải
```

Đây là pattern nền cho rất nhiều bài:

- combinations,
- subsets,
- decision tree,
- brute force có cắt nhánh.

## Ví dụ 3 — Common Mistake

```cpp
path.push_back(nums[i]);
dfs(i + 1, nums, path, answer);
```

Sai nếu thiếu:

```cpp
path.pop_back();
```

Vì:

- state `path` bị giữ lại cho nhánh kế tiếp,
- kết quả sai logic,
- compiler không báo.

## Ví dụ 4 — Professional

Backtracking là brute force có tổ chức.
Nó không "xấu" nếu:

- input nhỏ,
- có pruning tốt,
- không gian trạng thái bị ràng buộc mạnh.

Ngược lại, nhiều bài backtracking nếu scale lớn sẽ cần:

- DP,
- greedy,
- graph search,
- heuristic.

## From Scratch + STL Equivalent

Recursion/backtracking không có container STL tương đương trực tiếp.

Ta thường dùng:

- `std::vector` làm `path`,
- call stack của ngôn ngữ,
- đôi khi `std::stack` nếu chuyển sang iterative.

## Complexity

Không có một complexity cố định cho mọi backtracking.
Thường gặp:

- subset: `O(2^n)`
- permutation: `O(n! * n)` nếu tính luôn cost copy kết quả

Space:

- theo độ sâu recursion và cấu trúc lưu kết quả.

## Common Mistakes

1. Thiếu base case.
2. Quên undo state.
3. Copy quá nhiều vector không cần thiết.
4. Không hiểu complexity bùng nổ.
5. Dùng recursion rất sâu mà quên stack depth.

## Deep Dive

### 1. State, choice, constraint

Một bài backtracking tốt luôn nên mô tả bằng:

- state hiện tại là gì,
- lựa chọn hợp lệ tiếp theo là gì,
- điều kiện dừng là gì,
- khi nào prune.

### 2. Pass by reference

`path` thường nên truyền tham chiếu rồi push/pop.
Nếu truyền by value mỗi nhánh sẽ copy nhiều hơn.

### 3. Pruning

Pruning = cắt sớm nhánh không thể tạo lời giải tốt/hợp lệ.
Đây là kỹ năng quan trọng hơn việc học thuộc bài cụ thể.

## Practice

### Level 1 — Basic (~5)

1. Base case là gì?
2. Recursion dùng loại stack nào?
3. Backtracking thêm bước gì so với recursion thường?
4. Vì sao cần undo?
5. Sinh mọi subset có complexity cỡ gì?

### Level 2 — Understanding (~5)

1. Vì sao thiếu base case gây lỗi nặng?
2. `path` nên truyền tham chiếu hay giá trị?
3. Pruning là gì?
4. Hoán vị vì sao thường rất đắt?
5. Khi nào recursion có thể chuyển sang iterative?

### Level 3 — Application (~3)

1. Sinh mọi subset của vector số.
2. Sinh mọi hoán vị của 3 phần tử.
3. Viết bài toán tìm đường trong maze nhỏ bằng DFS/backtracking.

### Level 4 — Challenge (~2)

1. Giải N-Queens ở mức ý tưởng state/constraint.
2. Thêm pruning cho subset sum.

### Level 5 — Expert Challenge

1. So sánh khi nào bài backtracking có thể biến thành DP nhờ state lặp lại.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Base case là điểm dừng để recursion không đi vô hạn.
- Backtracking = choose, recurse, undo.
- `path` thường truyền tham chiếu để tránh copy quá nhiều.
- Subset thường `O(2^n)`, permutation thường gần `O(n!)`.

</details>

## Debugging Challenge

```cpp
void generate(int n) {
    generate(n - 1);
}
```

Bug:

- không có base case,
- recursion vô hạn cho đến stack overflow,
- sanitizer thông thường không "chữa" logic này; bạn phải đọc flow.

## Quiz

1. Recursion khác loop ở chỗ nào về bộ nhớ?
2. Backtracking có luôn nhanh không?
3. Undo state để làm gì?
4. Call stack có vô hạn không?
5. Subset generation thường có complexity gì?

## Homework

1. Tự cài subset và permutation generator.
2. Vẽ call tree cho `n = 3`.
3. Viết note "state / choice / constraint / base case / prune".
4. Tìm 3 bài LeetCode-style map đúng sang backtracking.

## What You Should Remember

- Recursion là công cụ mô hình hóa bài toán chia nhỏ.
- Backtracking là recursion có thử-lựa-chọn và quay lui.
- Call stack là bộ nhớ thật; recursion không miễn phí.
- Mấu chốt là mô tả state và prune, không phải thuộc lòng template.

## Next Lesson

Bài tiếp theo: `lesson15-dp.md` — khi backtracking có nhiều state lặp, ta chuyển sang dynamic programming.
