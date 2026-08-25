# Bài 5 — Fold Expressions

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu fold expression là cách rút gọn xử lý parameter pack trong C++17.
2. Biết các dạng unary/binary fold cơ bản.
3. Viết được các hàm như cộng dồn, in nhiều giá trị, kiểm tra all/any.
4. So sánh fold expression với recursion variadic kiểu cũ.
5. Tránh lỗi chọn toán tử không an toàn hoặc không có identity phù hợp.

## Điều kiện tiên quyết

- Đã học variadic templates và pack expansion.
- Đã biết toán tử dấu phẩy, `&&`, `||`, `+` ở mức thông thường.
- Compiler hỗ trợ C++17 trở lên.

## Khái niệm

Fold expression cho phép “gập” cả pack bằng một toán tử.

Ví dụ:

```cpp
(... + args)
```

Nếu `args...` là `(1, 2, 3)` thì ý nghĩa gần như:

```cpp
((1 + 2) + 3)
```

Lợi ích:

- Bỏ base case thủ công trong nhiều bài toán.
- Code ngắn hơn và ít chỗ sai hơn.
- Đọc pattern `all_of`, `sum`, `print_many` dễ hơn.

## Mental Model

### Recursion cũ vs fold mới

```text
sum_all(1,2,3)

Cũ:
  1 + sum_all(2,3)
    2 + sum_all(3)
      3

Mới:
  (... + args)
  => ((1 + 2) + 3)
```

### Fold vẫn là compile-time expansion

Compiler vẫn bung pack tại compile-time. Fold không phải loop runtime thần kỳ; nó chỉ là cú pháp tốt hơn cho pattern expansion.

## Syntax

Bốn dạng phổ biến:

```cpp
(... op pack)          // unary left fold
(pack op ...)          // unary right fold
(init op ... op pack)  // binary left fold
(pack op ... op init)  // binary right fold
```

Ví dụ:

```cpp
template <typename... Args>
auto sum_all(Args... args) {
    return (... + args);
}
```

## Ví dụ 1 — Beginner

```cpp
template <typename... Args>
auto sum_all(Args... args) {
    return (... + args);
}
```

Phân tích:

- Nếu gọi `sum_all(1, 2, 3)`, compiler sinh biểu thức cộng lồng nhau.
- Nếu `Args...` rỗng, unary fold này không hợp lệ với `+`.
- Với by value, mỗi đối số là object local của lời gọi hàm.

## Ví dụ 2 — Real World

```cpp
#include <iostream>

template <typename... Args>
void print_line(const Args&... args) {
    ((std::cout << args << ' '), ...);
    std::cout << '\n';
}
```

Tại sao dùng dấu phẩy?

- Mỗi expansion thực hiện thao tác in.
- Toán tử `,` đảm bảo các biểu thức được đánh giá tuần tự từ trái sang phải trong pattern này.
- Đây là pattern logging/debug rất hay thấy.

## Ví dụ 3 — Common Mistake

```cpp
template <typename... Args>
auto sum_all(Args... args) {
    return (args + ... + 0);
}
```

Có gì cần cẩn thận?

- Cú pháp này hợp lệ, nhưng `0` có thể là identity tệ cho một số kiểu không cộng được với `int`.
- Ví dụ `std::string + 0` là sai compile-time.
- Chọn init value phải hợp với domain của `T`.

Bản an toàn hơn cho số nguyên:

```cpp
template <typename... Args>
auto sum_all(Args... args) {
    return (0 + ... + args);
}
```

Nhưng vẫn chỉ hợp khi các kiểu cộng được với `0`.

## Ví dụ 4 — Professional

```cpp
template <typename... Args>
bool all_true(Args... args) {
    return (... && args);
}
```

Ứng dụng:

- Kiểm tra nhiều điều kiện validate input.
- Kiểm tra nhiều flag trạng thái trong engine/server.
- Không cần recursion, không cần base case thủ công.

Lưu ý:

- `&&` có short-circuit ở mức biểu thức sinh ra.
- Các `args` vẫn được đánh giá theo luật ngôn ngữ của biểu thức đã bung.

## Common Mistakes

- Dùng unary fold với pack rỗng mà không có identity hợp lệ.
- Chọn init value sai kiểu.
- Quên rằng toán tử phải hợp lệ cho mọi phần tử trong pack.
- Lạm dụng fold làm code khó đọc hơn cần thiết.
- Không phân biệt được mục tiêu là “trả giá trị” hay “thực hiện side effect”.

## Deep Dive

### Khi nào nên dùng binary fold?

Khi bạn muốn hỗ trợ pack rỗng bằng một giá trị khởi đầu rõ ràng.

Ví dụ:

```cpp
template <typename... Args>
auto sum_or_zero(Args... args) {
    return (0 + ... + args);
}
```

Nếu không có đối số nào, kết quả là `0`.

### Fold với dấu phẩy

```cpp
((do_something(args)), ...)
```

Đây là pattern side-effect phổ biến nhất, đặc biệt khi log hoặc gọi một hàm cho từng phần tử.

## Practice

### Level 1 — Basic (~5)

1. Viết `sum_all` bằng fold expression.
2. Viết `all_true` bằng `&&`.
3. Viết `any_true` bằng `||`.
4. Viết `print_line` dùng dấu phẩy.
5. So sánh `sum_all` bản recursion và fold.

### Level 2 — Understanding (~5)

1. Unary fold khác binary fold ở đâu?
2. Vì sao pack rỗng là vấn đề với một số toán tử?
3. Khi nào cần init value?
4. Vì sao `0` không hợp cho mọi type?
5. Fold expression có thay đổi runtime model không?

### Level 3 — Application (~3)

1. Viết `multiply_all` cho số.
2. Viết `push_many` bằng fold expression cho vector.
3. Viết `validate_all(pred(args)...)` với `&&`.

### Level 4 — Challenge (~2)

1. Viết `max_of` cho ít nhất 1 đối số bằng fold + helper.
2. Viết `count_true` bằng cách fold trên ép `bool` sang `int`.

### Level 5 — Expert Challenge

1. Viết logger nhận nhiều cặp `key=value` rồi in trong một dòng bằng fold; sau đó phân tích giới hạn của cách làm này so với formatter thực thụ.

## SPOILER — Solutions

### Bài 1 — `sum_all`

- Problem: cộng tất cả đối số.
- Hint: dùng `(... + args)`.
- Expected Result: `sum_all(1,2,3) == 6`.
- Solution:

```cpp
template <typename... Args>
auto sum_all(Args... args) {
    return (... + args);
}
```

- Step-by-step: pack bung thành chuỗi cộng.
- Why this solution: ngắn, đúng tinh thần C++17.
- Alternative: recursion variadic.
- Complexity: O(n).
- Common Mistakes: gọi với 0 đối số.
- Better Version: thêm binary fold có identity rõ ràng.

### Bài 2 — `all_true`

- Problem: mọi điều kiện đều đúng?
- Hint: dùng `&&`.
- Expected Result: chỉ true khi tất cả true.
- Solution:

```cpp
template <typename... Args>
bool all_true(Args... args) {
    return (... && args);
}
```

- Step-by-step: sinh chuỗi `((a && b) && c)`.
- Why this solution: trực tiếp.
- Alternative: binary fold với `true` nếu muốn pack rỗng trả true rõ ràng.
- Complexity: O(n).
- Common Mistakes: truyền type không convert hợp lệ sang bool.
- Better Version: `return (true && ... && static_cast<bool>(args));`

### Bài 3 — `any_true`

- Problem: có ít nhất một đúng?
- Hint: dùng `||`.
- Expected Result: true nếu một phần tử true.
- Solution:

```cpp
template <typename... Args>
bool any_true(Args... args) {
    return (... || args);
}
```

- Step-by-step: chuỗi OR lồng nhau.
- Why this solution: dễ đọc.
- Alternative: binary fold với `false`.
- Complexity: O(n), có short-circuit logic.
- Common Mistakes: nhầm với bitwise `|`.
- Better Version: ép `bool` rõ ràng.

### Bài 4 — `print_line`

- Problem: in nhiều đối số.
- Hint: dùng comma fold.
- Expected Result: in tất cả theo thứ tự.
- Solution:

```cpp
template <typename... Args>
void print_line(const Args&... args) {
    ((std::cout << args << ' '), ...);
    std::cout << '\n';
}
```

- Step-by-step: mỗi phần tử mở rộng thành một lần in.
- Why this solution: pattern side-effect rất phổ biến.
- Alternative: recursion variadic.
- Complexity: O(n).
- Common Mistakes: quên dấu ngoặc đôi quanh biểu thức.
- Better Version: xử lý separator không dư ở cuối.

### Bài 5 — so sánh recursion và fold

- Problem: nêu khác biệt.
- Hint: focus vào base case và độ rõ.
- Expected Result: fold ngắn hơn, ít lỗi base case.
- Solution: recursion cần base case và nhiều instantiation theo kiểu cấu trúc đệ quy; fold dùng cú pháp ngôn ngữ để biểu diễn trực tiếp chuỗi toán tử trên pack.
- Step-by-step: map hai cách về cùng một biểu thức logic.
- Why this solution: giúp thấy fold chỉ là cú pháp tốt hơn.
- Alternative: dùng ví dụ `print_all`.
- Complexity: tương đương về bản chất xử lý n phần tử.
- Common Mistakes: tưởng fold là loop runtime.
- Better Version: minh họa bằng một hàm benchmark nhỏ.

## Debugging Challenge

Code lỗi:

```cpp
template <typename... Args>
auto product_or_one(Args... args) {
    return (... * args * 1);
}
```

Yêu cầu:

1. Tìm lỗi cú pháp fold.
2. Viết lại bản đúng.
3. Giải thích vì sao `1` là identity ổn cho nhân số nhưng không ổn cho mọi type.
4. Test với 0, 1, 3 đối số.
5. So sánh unary vs binary fold ở bài này.

## Quiz

1. Fold expression xuất hiện từ chuẩn nào?
2. Fold expression giải quyết vấn đề gì của variadic recursion?
3. Unary fold và binary fold khác gì?
4. Khi nào pack rỗng gây lỗi?
5. Vì sao cần chọn init value cẩn thận?
6. Dấu phẩy trong fold thường dùng để làm gì?
7. `&&` fold hữu ích cho pattern nào?
8. Fold có phải loop runtime không?
9. Vì sao `std::string` không hợp với init `0`?
10. Khi nào recursion cũ vẫn có thể đọc dễ hơn?

## Homework

1. Viết `min_all` cho kiểu số bằng helper + fold.
2. Viết `call_all(f, args...)` gọi `f(arg)` cho từng đối số.
3. Thử thay toán tử fold và quan sát compiler error khi operator không hợp lệ.
4. Tìm trong code chuẩn một ví dụ dùng comma fold.

## What You Should Remember

- Fold expression là cách hiện đại để xử lý parameter pack.
- Nó rút gọn recursion variadic trong nhiều trường hợp.
- Chọn toán tử và init value phải đúng domain kiểu dữ liệu.
- Fold chỉ là compile-time expansion theo cú pháp đẹp hơn.
- `&&`, `||`, `,`, và `+` là các case dùng rất thường gặp.

## Next Lesson

Bài tiếp theo: `lesson06-type-traits.md` — type traits và `<type_traits>`, nền để hỏi compiler về kiểu dữ liệu trước khi viết generic code thông minh hơn.
