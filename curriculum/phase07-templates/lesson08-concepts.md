# Bài 8 — Concepts (C++20)

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu concept là ràng buộc compile-time có tên cho template parameters.
2. So sánh concepts với SFINAE và thấy lợi ích rõ về độ đọc được.
3. Viết được `requires`, dùng concept chuẩn như `std::integral`, `std::floating_point`.
4. Biết tạo concept đơn giản của riêng mình.
5. Đọc modern library headers dễ hơn nhiều.

## Điều kiện tiên quyết

- Đã học type traits và SFINAE ở mức đọc hiểu.
- Compiler hỗ trợ C++20: GCC 10+, Clang 12+ khá ổn, MSVC mới.
- Build với `-std=c++20` hoặc `/std:c++20`.

## Khái niệm

Concept là một predicate compile-time có tên, mô tả yêu cầu lên kiểu hoặc biểu thức.

Ví dụ:

```cpp
template <std::integral T>
T add_one(T value) {
    return value + 1;
}
```

Đọc như tiếng người:

- “Hàm này chỉ nhận `T` là kiểu số nguyên.”

Đây chính là thứ SFINAE muốn làm, nhưng concepts biểu diễn thẳng và dễ đọc hơn.

## Mental Model

```text
compiler thấy lời gọi template
  ↓
deduction type T
  ↓
kiểm tra constraint / concept
  ↓
- thỏa: template tham gia overload
- không thỏa: bị loại, báo lỗi đẹp hơn
```

Concepts vẫn là compile-time, không phải kiểm tra runtime.

## Syntax

Ba cách hay gặp:

```cpp
template <std::integral T>
T f(T x);

template <typename T>
requires std::integral<T>
T g(T x);

auto h(std::integral auto x);
```

Tạo concept riêng:

```cpp
template <typename T>
concept Printable = requires(T value) {
    std::cout << value;
};
```

## Ví dụ 1 — Beginner

```cpp
#include <concepts>

template <std::integral T>
T increment(T value) {
    return value + 1;
}
```

Phân tích:

- `increment(10)` hợp lệ.
- `increment(3.14)` bị từ chối ở compile-time.
- Error message thường nói rõ rằng `double` không thỏa `integral`.

## Ví dụ 2 — Real World

```cpp
#include <concepts>
#include <iostream>

template <typename T>
concept Printable = requires(std::ostream& os, const T& value) {
    os << value;
};

template <Printable T>
void log_value(const T& value) {
    std::cout << value << '\n';
}
```

Ứng dụng:

- Logging generic nhưng có ràng buộc rõ ràng.
- API public của engine/server nói thẳng yêu cầu với người dùng.
- Dễ review hơn nhiều so với `enable_if_t` lồng nhau.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
concept Addable = requires(T a, T b) {
    a + b;
};
```

Có gì còn thiếu?

- Concept này chỉ kiểm tra biểu thức tồn tại, chưa kiểm tra kiểu kết quả hoặc semantics.
- Với bài học này nó vẫn ổn, nhưng đừng nghĩ concept = chứng minh logic hoàn hảo.
- Constraint tốt là constraint đủ rõ cho API, không phải đoán mọi ý nghĩa sâu xa.

## Ví dụ 4 — Professional

```cpp
#include <concepts>
#include <utility>

template <typename T, typename... Args>
requires std::constructible_from<T, Args...>
T make_value(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

Phân tích:

- Đây là generic factory hiện đại rất đẹp.
- Concept `constructible_from` diễn đạt đúng ý định.
- Nếu `T(args...)` không hợp lệ, lỗi compile-time rõ hơn SFINAE cũ.
- `Args&&...` vẫn là forwarding references; concepts không thay đổi luật lifetime/value category.

## Common Mistakes

- Nghĩ concepts là runtime validation.
- Tạo concept quá lỏng, tên nghe mạnh nhưng kiểm tra quá ít.
- Tạo concept quá chặt làm API khó dùng.
- Dùng trait/SFINAE cũ cho code mới dù compiler đã hỗ trợ C++20.
- Quên include `<concepts>`.

## Deep Dive

### `requires` expression

```cpp
template <typename T>
concept HasSize = requires(const T& value) {
    value.size();
};
```

Ở đây compiler chỉ kiểm tra rằng biểu thức `value.size()` hợp lệ về cú pháp/kiểu trong ngữ cảnh đó.

### Concepts và overload resolution

Ta có thể có nhiều overload constrained:

```cpp
template <std::integral T>
void f(T);

template <std::floating_point T>
void f(T);
```

Compiler chọn overload phù hợp theo constraint và deduction.

## Practice

### Level 1 — Basic (~5)

1. Viết hàm `square` chỉ nhận `std::integral`.
2. Viết hàm `half` chỉ nhận `std::floating_point`.
3. Tạo concept `Printable` đơn giản.
4. Dùng `auto` constrained với `std::integral`.
5. Build thử một lời gọi sai và đọc error message.

### Level 2 — Understanding (~5)

1. Concepts khác SFINAE ở điểm nào dễ thấy nhất?
2. `requires` expression kiểm tra cái gì?
3. Vì sao concept không thay đổi runtime model?
4. `constructible_from<T, Args...>` diễn đạt điều gì?
5. Khi nào nên tự tạo concept riêng thay vì ghép traits trực tiếp khắp nơi?

### Level 3 — Application (~3)

1. Viết `log_value` với `Printable`.
2. Viết `sum_two` với concept `Addable` đơn giản.
3. Viết `make_value` constrained bằng `constructible_from`.

### Level 4 — Challenge (~2)

1. Tạo concept `Indexable` kiểm tra `value[0]` hợp lệ.
2. Tạo hai overload `process` cho integral và Printable nhưng không integral.

### Level 5 — Expert Challenge

1. Chọn một API generic trong các bài trước, rewrite từ SFINAE sang concepts, rồi so sánh readability declaration, call-site, và chất lượng thông báo lỗi của compiler.

## SPOILER — Solutions

### Bài 1 — `square`

- Problem: bình phương số nguyên.
- Hint: dùng `std::integral`.
- Expected Result: `square(3)` hợp lệ, `square(3.5)` bị chặn.
- Solution:

```cpp
#include <concepts>

template <std::integral T>
T square(T value) {
    return value * value;
}
```

- Step-by-step: deduction `T`; kiểm tra concept; compile nếu thỏa.
- Why this solution: ngắn, rõ.
- Alternative: `requires std::integral<T>`.
- Complexity: O(1).
- Common Mistakes: quên bật C++20.
- Better Version: thêm kiểm tra overflow ở domain ứng dụng cụ thể.

### Bài 2 — `half`

- Problem: chia đôi số thực.
- Hint: `std::floating_point`.
- Expected Result: nhận `double`, từ chối `int`.
- Solution:

```cpp
template <std::floating_point T>
T half(T value) {
    return value / static_cast<T>(2);
}
```

- Step-by-step: concept chặn type không hợp.
- Why this solution: rõ ý nghĩa API.
- Alternative: overload riêng cho integral nếu muốn.
- Complexity: O(1).
- Common Mistakes: viết `2` rồi quên muốn giữ đúng type.
- Better Version: cho phép arithmetic rồi tách nhánh bằng `if constexpr`.

### Bài 3 — `Printable`

- Problem: định nghĩa concept in được.
- Hint: dùng `requires` expression.
- Expected Result: type có `operator<<` thỏa.
- Solution:

```cpp
#include <iostream>

template <typename T>
concept Printable = requires(std::ostream& os, const T& value) {
    os << value;
};
```

- Step-by-step: compiler kiểm tra biểu thức trong ngữ cảnh giả định.
- Why this solution: rất thực tế cho logging/debug.
- Alternative: kiểm tra kiểu trả về stream nữa.
- Complexity: O(1) compile-time reasoning.
- Common Mistakes: quên đưa `std::ostream& os` vào requires.
- Better Version: ràng buộc kết quả trả về đúng stream ref.

### Bài 4 — constrained auto

- Problem: dùng cú pháp ngắn.
- Hint: `std::integral auto`.
- Expected Result: declaration ngắn gọn.
- Solution:

```cpp
auto increment_one(std::integral auto value) {
    return value + 1;
}
```

- Step-by-step: compiler ngầm tạo template function có constraint.
- Why this solution: súc tích cho hàm nhỏ.
- Alternative: template parameter style truyền thống.
- Complexity: O(1).
- Common Mistakes: tưởng đây không còn là template.
- Better Version: dùng khi declaration đủ ngắn và rõ.

### Bài 5 — đọc lỗi compile

- Problem: hiểu lợi ích diagnostics.
- Hint: gọi sai với `double` vào hàm integral.
- Expected Result: compiler nêu rõ concept không thỏa.
- Solution: ví dụ `square(3.14)` sẽ báo `double` không thỏa `std::integral`.
- Step-by-step: so với thông báo `enable_if` khó đọc của legacy code.
- Why this solution: thấy rõ giá trị của concepts.
- Alternative: so trực tiếp hai file build logs.
- Complexity: không áp dụng.
- Common Mistakes: chỉ nhìn dòng cuối error message.
- Better Version: dùng compiler explorer để xem diagnostics gọn hơn.

## Debugging Challenge

Code lỗi:

```cpp
#include <concepts>

template <typename T>
concept HasPushBack = requires(T value) {
    value.push_back();
};
```

Nhiệm vụ:

1. Chỉ ra vì sao concept này quá yếu hoặc sai với `std::vector<int>`.
2. Sửa chữ ký biểu thức cho hợp lý hơn.
3. Thử yêu cầu `push_back(int)` và nhận ra nó chưa generic cho mọi container.
4. Đề xuất một bản concept đủ cho mục tiêu cụ thể của bạn.
5. Giải thích vì sao thiết kế concept cần bám API thật chứ không chỉ “có method tên giống”.

## Quiz

1. Concepts xuất hiện từ chuẩn nào?
2. Concepts giải quyết pain point nào của SFINAE?
3. `requires` expression kiểm tra điều gì?
4. `std::integral` là gì?
5. `constructible_from<T, Args...>` có ích cho pattern nào?
6. Concepts có tạo runtime cost không?
7. `Printable` là concept chuẩn hay tự tạo?
8. Constrained `auto` nghĩa là gì?
9. Vì sao concept tên đẹp nhưng kiểm tra yếu có thể nguy hiểm?
10. Code mới nên ưu tiên concepts hay SFINAE?

## Homework

1. Rewrite một hàm SFINAE ở bài trước sang concepts.
2. Tạo `HasSize` và `HasReserve` concepts.
3. Viết logger chỉ nhận `Printable`.
4. Thử build bằng GCC/Clang/MSVC để so thông báo lỗi.

## What You Should Remember

- Concepts là cách hiện đại để ràng buộc generic code.
- Chúng dễ đọc hơn và thường cho diagnostics tốt hơn SFINAE.
- `requires` expression giúp mô tả yêu cầu lên kiểu và biểu thức.
- Concepts không thay đổi runtime model; chúng chỉ lọc ở compile-time.
- Với code mới C++20, hãy ưu tiên concepts.

## Next Lesson

Bài tiếp theo: `lesson09-forwarding-factory.md` — perfect forwarding factory functions, nơi templates, variadics, traits, value categories và move semantics gặp nhau trong một pattern cực thực chiến.
