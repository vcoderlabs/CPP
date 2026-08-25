# Bài 9 — Perfect Forwarding & Factory Functions

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Kết nối value categories từ Phase 5 với variadic templates của Phase 7.
2. Hiểu forwarding reference là gì trong ngữ cảnh template.
3. Biết vì sao `std::forward` khác `std::move`.
4. Viết được generic factory function không phá hỏng lvalue/rvalue của caller.
5. Đọc được các API như `make_unique`, `emplace_back`, `make_shared` với mental model đúng.

## Điều kiện tiên quyết

- Đã học move semantics, `std::move`, `std::forward` ở Phase 5.
- Đã học variadic templates và fold expressions.
- Đã học class templates, constructors, RAII.

## Khái niệm

Factory function generic thường nhận mọi đối số để dựng object `T`.

Vấn đề:

- Nếu nhận by value, có thể tạo copy thừa.
- Nếu nhận `const T&`, mất khả năng move từ rvalue.
- Nếu nhận `Args&&...` và dùng `std::forward<Args>(args)...`, ta giữ đúng category của từng đối số.

## Mental Model

### Forwarding reference

```cpp
template <typename T>
void f(T&& x);
```

Trong template deduction, `T&&` ở đây có thể là:

- Nhận lvalue `int a; f(a);`  → `T = int&`, nên tham số thành `int& &&` rồi collapse thành `int&`.
- Nhận rvalue `f(10);`        → `T = int`, tham số là `int&&`.

### Vì sao phải `std::forward`

```text
Trong thân hàm, tên biến `args` luôn là lvalue expression.

Nếu chỉ viết:
  T(args...)
=> mọi args bị truyền như lvalue

Nếu viết:
  T(std::forward<Args>(args)...)
=> lvalue giữ nguyên lvalue, rvalue giữ nguyên rvalue
```

## Syntax

```cpp
#include <utility>

template <typename T, typename... Args>
T make_value(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

Giải thích ngắn:

- `Args&&...` trong template deduction là forwarding references.
- `std::forward<Args>(args)...` bung pack và cast có điều kiện theo `Args`.
- `std::move` luôn cast sang rvalue; `std::forward` thì giữ đúng category gốc.

## Ví dụ 1 — Beginner

```cpp
#include <string>
#include <utility>

struct User {
    std::string name;
    int level;

    User(std::string n, int l) : name(std::move(n)), level(l) {}
};

template <typename... Args>
User make_user(Args&&... args) {
    return User(std::forward<Args>(args)...);
}
```

Phân tích:

- `make_user("Alice", 10)` forward literal và integer vào constructor.
- Nếu truyền `std::string name`, lvalue vẫn là lvalue.
- Nếu truyền temporary string, constructor có thể move từ nó.

## Ví dụ 2 — Real World

```cpp
#include <memory>
#include <utility>

template <typename T, typename... Args>
std::unique_ptr<T> make_owned(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

Đây là tinh thần của `std::make_unique`.

Memory model:

- `new T(...)` tạo object `T` trên heap.
- `std::unique_ptr<T>` local ở stack nắm quyền sở hữu heap object.
- Nếu constructor của `T` ném exception ở giữa, bản `new` thủ công có thể dễ lỗi hơn các helper chuẩn; vì vậy ngoài đời nên dùng `std::make_unique` nếu có thể.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T, typename... Args>
T make_bad(Args&&... args) {
    return T(args...);
}
```

Sai ở đâu?

- `args` là tên biến, nên mỗi `args` là lvalue expression trong thân hàm.
- Rvalue từ caller bị mất; constructor nhận như lvalue.
- Dễ phát sinh copy không cần thiết hoặc thậm chí fail nếu type chỉ move được.

Bản đúng:

```cpp
template <typename T, typename... Args>
T make_good(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

## Ví dụ 4 — Professional

```cpp
#include <concepts>
#include <memory>
#include <utility>

template <typename T, typename... Args>
requires std::constructible_from<T, Args...>
std::unique_ptr<T> make_factory(Args&&... args) {
    return std::make_unique<T>(std::forward<Args>(args)...);
}
```

Đây là bản hiện đại đẹp:

- Concepts mô tả rõ `T` phải dựng được từ `Args...`.
- `std::make_unique` xử lý allocation an toàn hơn `new` trần.
- Perfect forwarding giữ hiệu năng và đúng semantics.

## Common Mistakes

- Dùng `std::move(args)...` thay vì `std::forward<Args>(args)...` trong forwarding function.
- Không hiểu rằng tên biến `args` luôn là lvalue expression.
- Nhận `const Args&...` rồi mất move.
- Viết factory nhưng không ràng buộc `constructible_from` hoặc ít nhất kiểm tra compile-time.
- Lạm dụng forwarding cho API đơn giản không cần generic.

## Deep Dive

### Reference collapsing recap

Bốn luật chính:

- `&  &`  → `&`
- `& &&`  → `&`
- `&& &`  → `&`
- `&& &&` → `&&`

Chính luật này khiến forwarding reference hoạt động.

### `std::move` vs `std::forward`

- `std::move(x)`: luôn cast `x` thành xvalue.
- `std::forward<T>(x)`: nếu `T` là lvalue reference thì giữ lvalue; nếu `T` không phải lvalue reference thì cast thành xvalue.

## Practice

### Level 1 — Basic (~5)

1. Viết `make_value<T>(Args&&...)` trả object by value.
2. Viết `make_owned<T>(Args&&...)` trả `std::unique_ptr<T>`.
3. Sửa một factory dùng `args...` thành `std::forward<Args>(args)...`.
4. Giải thích vì sao `args` là lvalue trong thân hàm.
5. So sánh `std::move` và `std::forward` bằng lời.

### Level 2 — Understanding (~5)

1. Forwarding reference khác rvalue reference thuần ở đâu?
2. Reference collapsing có vai trò gì?
3. Vì sao `const Args&...` làm mất khả năng move?
4. Khi nào return by value là ổn trong factory?
5. Vì sao `std::make_unique` thường tốt hơn `new` trần?

### Level 3 — Application (~3)

1. Viết `make_event<T>(Args&&...)` cho một `struct Event` có string và vector.
2. Viết `emplace_one(vec, Args&&...)` gọi `vec.emplace_back(...)`.
3. Thêm concept `constructible_from` cho factory của bạn.

### Level 4 — Challenge (~2)

1. Tạo một type chỉ move được rồi chứng minh `make_bad` fail nhưng `make_good` chạy.
2. Viết factory log lại loại đối số được truyền vào bằng `if constexpr` + traits đơn giản.

### Level 5 — Expert Challenge

1. Thiết kế một `create_component<T>(Args&&...)` cho engine-style ECS nhỏ: ràng buộc `constructible_from`, trả object hoặc smart pointer tùy chiến lược, rồi phân tích rõ allocation ở đâu, lifetime bắt đầu/kết thúc khi nào, và forwarding ảnh hưởng gì tới copy/move chain.

## SPOILER — Solutions

### Bài 1 — `make_value`

- Problem: dựng object generic by value.
- Hint: forwarding references + `std::forward`.
- Expected Result: dựng được type từ nhiều đối số constructor.
- Solution:

```cpp
#include <utility>

template <typename T, typename... Args>
T make_value(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

- Step-by-step: deduction `Args...`; forward từng đối số vào constructor.
- Why this solution: đúng pattern factory tối thiểu.
- Alternative: thêm `requires std::constructible_from<T, Args...>`.
- Complexity: O(cost dựng T).
- Common Mistakes: quên include `<utility>`.
- Better Version: constrain bằng concepts.

### Bài 2 — `make_owned`

- Problem: trả ownership bằng smart pointer.
- Hint: ưu tiên `std::make_unique`.
- Expected Result: object sống trên heap, ownership rõ ràng.
- Solution:

```cpp
#include <memory>
#include <utility>

template <typename T, typename... Args>
std::unique_ptr<T> make_owned(Args&&... args) {
    return std::make_unique<T>(std::forward<Args>(args)...);
}
```

- Step-by-step: forward vào constructor của `T`; unique_ptr quản lý lifetime.
- Why this solution: RAII chuẩn.
- Alternative: trả by value nếu không cần heap.
- Complexity: O(cost allocation + dựng T).
- Common Mistakes: dùng `new` trực tiếp mà không cần thiết.
- Better Version: thêm concept `constructible_from`.

### Bài 3 — sửa `args...`

- Problem: rvalue bị biến thành lvalue.
- Hint: tên biến luôn là lvalue expression.
- Expected Result: factory preserve category.
- Solution:

```cpp
template <typename T, typename... Args>
T make_good(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

- Step-by-step: `forward` dựa trên `Args` đã được suy ra.
- Why this solution: đây là cốt lõi của perfect forwarding.
- Alternative: không có cách ngắn gọn đúng hơn cho pattern này.
- Complexity: O(cost dựng T).
- Common Mistakes: thay bằng `std::move(args)...` làm hỏng lvalue caller.
- Better Version: thêm constraint compile-time.

### Bài 4 — vì sao `args` là lvalue

- Problem: hiểu expression category trong thân hàm.
- Hint: tên biến luôn là expression có địa chỉ được.
- Expected Result: nêu được dù kiểu khai báo là `T&&`, expression `args` vẫn là lvalue.
- Solution: trong C++, một named variable là lvalue expression; vì vậy phải dùng cast như `std::move` hoặc `std::forward` để truyền tiếp category mong muốn.
- Step-by-step: tách “type của biến” khỏi “value category của expression”.
- Why this solution: chặn nhầm lẫn kinh điển.
- Alternative: demo bằng overload nhận `int&`/`int&&`.
- Complexity: không áp dụng.
- Common Mistakes: nghĩ `&&` trên khai báo tự động duy trì rvalue mãi mãi.
- Better Version: test bằng overload set thực tế.

### Bài 5 — `move` vs `forward`

- Problem: phân biệt đúng ngữ cảnh.
- Hint: một cái luôn cast, một cái cast có điều kiện.
- Expected Result: mô tả đúng bằng ví dụ caller lvalue/rvalue.
- Solution: `std::move` dùng khi bạn chủ động coi object như nguồn có thể move; `std::forward<T>` dùng trong forwarding function để bảo tồn category gốc suy từ template parameter `T`.
- Step-by-step: map từng hàm vào ý định thiết kế API.
- Why this solution: kỹ năng cốt lõi khi đọc code thư viện hiện đại.
- Alternative: viết hai overload minh họa.
- Complexity: không áp dụng.
- Common Mistakes: dùng `move` ở chỗ cần `forward`.
- Better Version: so cùng một case với type move-only.

## Debugging Challenge

Code lỗi:

```cpp
#include <memory>
#include <utility>

struct MoveOnly {
    MoveOnly() = default;
    MoveOnly(const MoveOnly&) = delete;
    MoveOnly(MoveOnly&&) = default;
};

template <typename T, typename... Args>
std::unique_ptr<T> build(Args&&... args) {
    return std::make_unique<T>(args...);
}
```

Nhiệm vụ:

1. Giải thích vì sao `build<MoveOnly>(MoveOnly{})` có thể fail.
2. Chỉ ra chính xác chỗ làm mất rvalue.
3. Sửa code.
4. Viết thêm test với lvalue để chứng minh `forward` không ép move bừa.
5. Nếu thêm `constructible_from`, thông báo lỗi cải thiện thế nào?

## Quiz

1. Forwarding reference là gì?
2. `Args&&...` trong template có luôn là rvalue reference thuần không?
3. Reference collapsing dùng để làm gì?
4. Vì sao `args` là lvalue trong thân hàm?
5. `std::forward` khác `std::move` thế nào?
6. Perfect forwarding phục vụ pattern nào rất thường gặp?
7. `std::make_unique` giúp gì về RAII?
8. Khi nào return by value tốt hơn trả smart pointer?
9. Concepts nào hợp để ràng buộc factory?
10. Sai lầm phổ biến nhất khi viết forwarding factory là gì?

## Homework

1. Tự viết `make_shared_like` trả `std::shared_ptr<T>` rồi nêu vì sao shared ownership không phải default tốt nhất.
2. Viết một type move-only và test ba factory khác nhau: by value, `args...`, `forward(args)...`.
3. Dùng `Compiler Explorer` để xem số lần copy/move khi thêm log constructor.
4. Tìm một API STL dùng perfect forwarding và giải thích lại theo mental model của bài.

## What You Should Remember

- Forwarding factory là nơi Phase 5 và Phase 7 gặp nhau rõ nhất.
- `Args&&...` + `std::forward<Args>(args)...` là pattern cốt lõi.
- `std::move` không thay thế được `std::forward` trong forwarding function.
- Named variable luôn là lvalue expression.
- Ưu tiên helper chuẩn như `std::make_unique` và concepts hiện đại khi có thể.

## Next Lesson

Bài tiếp theo trong phase là `review.md` — ôn tập toàn bộ templates, specialization, variadics, fold expressions, traits, SFINAE, concepts, và perfect forwarding trước checkpoint.
