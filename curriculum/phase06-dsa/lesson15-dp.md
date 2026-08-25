# Bài 15 — Dynamic Programming Fundamentals

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu DP là gì và nó cứu bài toán exponential ra sao.
2. Phân biệt recursion thuần, memoization, tabulation.
3. Nhận ra overlapping subproblems và optimal substructure.
4. Viết được DP 1 chiều cơ bản.
5. Chọn đúng state, transition, base case.

## Điều kiện tiên quyết

- Recursion, backtracking, Big-O.
- Vector, array, indexing.
- VS Code, C++20, cross-platform.

## Khái niệm

Dynamic Programming (DP) là kỹ thuật lưu lại lời giải của bài toán con để không tính lại.

Khi nào nghĩ tới DP:

1. Bài toán có **overlapping subproblems**.
2. Bài toán có **optimal substructure**.

Hai phong cách chính:

- **Memoization**: top-down recursion + cache.
- **Tabulation**: bottom-up điền bảng.

## Mental Model

Fibonacci là ví dụ kinh điển:

```text
fib(5)
├─ fib(4)
│  ├─ fib(3)
│  │  ├─ fib(2)
│  │  └─ fib(1)
│  └─ fib(2)
└─ fib(3)
```

`fib(3)` và `fib(2)` bị tính lặp lại.

DP nói:

- tính một lần,
- lưu kết quả,
- tái sử dụng.

## Syntax

Memoization:

```cpp
int fib(int n, std::vector<int>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
    return memo[n];
}
```

Tabulation:

```cpp
int fib(int n) {
    if (n <= 1) return n;
    std::vector<int> dp(n + 1, 0);
    dp[1] = 1;
    for (int i = 2; i <= n; ++i) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

## Ví dụ 1 — Beginner

Climbing stairs:

```text
ways[i] = ways[i - 1] + ways[i - 2]
```

Vì để tới bậc `i`, bước cuối cùng phải từ:

- `i - 1` đi 1 bước,
- hoặc `i - 2` đi 2 bước.

Đây là pattern DP nền:

- state,
- recurrence,
- base case.

## Ví dụ 2 — Real World

DP xuất hiện trong:

- đường đi tối ưu,
- scheduling,
- text processing,
- game decision nhẹ,
- knapsack,
- edit distance.

Không phải mọi bài khó đều là DP.
Nhưng rất nhiều bài exponential được cứu nhờ nhận ra state lặp.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "DP = học thuộc công thức."

Sai.

DP thật sự là:

1. chọn state,
2. xác định chuyển trạng thái,
3. đặt base case,
4. quyết định top-down hay bottom-up,
5. tối ưu bộ nhớ nếu cần.

## Ví dụ 4 — Professional

Từ backtracking sang DP:

- nếu cùng một state được hỏi đi hỏi lại,
- cache kết quả sẽ giảm complexity mạnh.

Ví dụ:

- subset/backtracking thuần có thể exponential,
- nhưng nếu state mô tả được bằng `(index, remaining_sum)` thì có thể memoize.

## From Scratch + STL Equivalent

DP không có container STL riêng.
Ta thường dùng:

- `std::vector`
- `std::array`
- đôi khi `std::unordered_map` cho sparse state

STL giúp chứa bảng trạng thái; tư duy DP nằm ở mô hình state, không nằm ở container.

## Complexity

DP thường biến:

- exponential -> polynomial,

nhưng complexity cụ thể phụ thuộc số state và cost transition.

Ví dụ:

- Fibonacci DP: `O(n)` time, `O(n)` space.
- Có thể tối ưu còn `O(1)` space nếu chỉ cần hai state gần nhất.

## Common Mistakes

1. Không xác định rõ state.
2. Base case sai.
3. Tính transition vượt biên.
4. Memoization nhưng key state không đủ thông tin.
5. Dùng DP khi greedy đơn giản hơn.

## Deep Dive

### 1. Memoization vs Tabulation

Memoization:

- gần với suy nghĩ recursion,
- chỉ tính state cần thiết.

Tabulation:

- tránh recursion depth,
- thường dễ tối ưu bộ nhớ và hằng số.

### 2. State compression

Nếu `dp[i]` chỉ phụ thuộc vài trạng thái trước:

- không cần giữ cả bảng,
- có thể nén bộ nhớ xuống `O(1)` hoặc `O(k)`.

### 3. Sparse state

Không phải DP nào cũng là mảng 1 chiều/2 chiều đẹp.
Một số bài cần `unordered_map` để lưu state thưa.

## Practice

### Level 1 — Basic (~5)

1. DP dùng để tránh điều gì?
2. Hai phong cách DP chính là gì?
3. Fibonacci recursion thuần lặp state nào?
4. Base case của `fib` là gì?
5. `climbing stairs` giống công thức nào?

### Level 2 — Understanding (~5)

1. Overlapping subproblems nghĩa là gì?
2. Optimal substructure nghĩa là gì?
3. Khi nào dùng memoization dễ hơn?
4. Khi nào tabulation dễ hơn?
5. Vì sao có thể tối ưu memory ở nhiều bài DP?

### Level 3 — Application (~3)

1. Viết DP cho climbing stairs.
2. Viết Fibonacci memoization.
3. Chuyển Fibonacci từ `O(n)` space về `O(1)` space.

### Level 4 — Challenge (~2)

1. Đặt state cho bài subset sum.
2. Đặt state cho bài min cost path trên lưới.

### Level 5 — Expert Challenge

1. So sánh backtracking + memoization với tabulation cho một bài bạn tự chọn.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- DP tránh tính lại cùng state.
- Memoization là top-down có cache; tabulation là bottom-up.
- Fibonacci có overlapping subproblems rõ ràng.
- Nếu trạng thái chỉ phụ thuộc 2 giá trị trước, có thể nén còn hai biến.

</details>

## Debugging Challenge

```cpp
std::vector<int> dp(n + 1, 0);
dp[1] = 1;
for (int i = 2; i <= n; ++i) {
    dp[i] = dp[i - 1] + dp[i - 2];
}
return dp[n];
```

Bug tiềm ẩn:

- Nếu `n == 0`, truy cập `dp[1]` là out-of-bounds.
- Base case phải xử lý trước khi gán `dp[1]`.

## Quiz

1. DP khác backtracking thuần ở điểm nào?
2. Khi nào bài toán gợi ý DP?
3. Memoization đi từ trên xuống hay từ dưới lên?
4. Tabulation có tránh recursion depth không?
5. State là phần quan trọng nhất hay chỉ là chi tiết nhỏ?

## Homework

1. Tự cài Fibonacci top-down và bottom-up.
2. Giải `climbing stairs`.
3. Viết note "cách nhận ra DP".
4. Chọn một bài backtracking và thử xem có state lặp để memoize không.

## What You Should Remember

- DP là kỹ thuật quản lý state, không phải danh sách công thức thần bí.
- Chìa khóa là nhận ra state lặp và viết transition đúng.
- Memoization và tabulation là hai góc nhìn của cùng ý tưởng.
- Bài toán exponential nhiều khi được cứu nhờ lưu lại kết quả trung gian.

## Next Lesson

Bước tiếp theo của phase là `review.md` — ôn tập, debugging set, coding set có tính giờ, và checkpoint Phase 6.
