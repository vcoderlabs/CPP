# Bài 6 — Type Traits

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu type traits là metadata compile-time về kiểu.
2. Dùng được một số trait quan trọng trong `<type_traits>`.
3. Phân biệt trait kiểm tra (`is_*`) và trait biến đổi kiểu (`remove_*`, `decay`, ...).
4. Đọc generic code thư viện chuẩn với sự tự tin cao hơn.
5. Kết nối trait với specialization, SFINAE, và concepts.

## Điều kiện tiên quyết

- Đã học specialization.
- Đã quen `constexpr`, `using`, `typename` trong mức độ vừa đủ.
- Đã có mental model về pointer, reference, const, value category.

## Khái niệm

Type trait là cách “hỏi compiler về kiểu” tại compile-time.

Ví dụ:

- `std::is_pointer_v<T>`: `T` có phải pointer không?
- `std::is_same_v<T, U>`: hai kiểu có giống hệt không?
- `std::remove_reference_t<T>`: bỏ `&` hoặc `&&` khỏi kiểu.

Type traits không kiểm tra object runtime. Chúng kiểm tra **type information** tại compile-time.

## Mental Model

```text
source template code
  ↓
compiler biết type T
  ↓
trait đọc pattern của T
  ↓
trả về hằng compile-time hoặc kiểu mới
```

Ví dụ:

```text
T = int&
std::remove_reference_t<T>
  ↓
int
```

Không có object nào được tạo ra chỉ vì bạn dùng trait.

## Syntax

```cpp
#include <type_traits>

static_assert(std::is_integral_v<int>);
using Base = std::remove_const_t<const int>;
```

Giải thích ngắn:

- `_v` là variable template tiện lợi cho giá trị bool.
- `_t` là alias helper tiện lợi cho `typename trait<T>::type`.
- `static_assert` giúp kiểm tra ngay lúc compile.

## Ví dụ 1 — Beginner

```cpp
#include <type_traits>

static_assert(std::is_same_v<int, int>);
static_assert(!std::is_same_v<int, double>);
```

Phân tích:

- Đây là kiểm tra compile-time.
- Nếu điều kiện sai, compiler dừng với thông báo lỗi.
- Không có runtime cost.

## Ví dụ 2 — Real World

```cpp
#include <type_traits>

template <typename T>
void inspect_type() {
    static_assert(!std::is_pointer_v<T>, "Khong nhan pointer");
}
```

Ứng dụng:

- Chặn API generic nhận kiểu không mong muốn.
- Tăng chất lượng lỗi compile-time.
- Rất hữu ích trước khi có concepts hoặc khi đọc code legacy.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
void f(const T& value) {
    if (std::is_integral_v<T>) {
    }
}
```

Có gì chưa đúng mental model?

- `std::is_integral_v<T>` là hằng compile-time.
- `if` thường vẫn yêu cầu cả hai nhánh hợp lệ khi compile.
- Nếu mục tiêu là branch compile-time, hãy dùng `if constexpr`.

Bản tốt hơn:

```cpp
template <typename T>
void f(const T& value) {
    if constexpr (std::is_integral_v<T>) {
    } else {
    }
}
```

## Ví dụ 4 — Professional

```cpp
#include <type_traits>
#include <utility>

template <typename T>
void forward_demo(T&& value) {
    using Raw = std::remove_reference_t<T>;
    static_assert(!std::is_const_v<Raw> || std::is_copy_constructible_v<Raw>);
}
```

Ý nghĩa:

- Trait giúp tách logic type-level khỏi value-level.
- `remove_reference_t` rất hay dùng khi phân tích forwarding reference.
- Đây là nền cho factory generic, SFINAE, concepts, serialization framework.

## Common Mistakes

- Dùng trait như thể nó kiểm tra giá trị runtime.
- Quên `if constexpr` khi branch theo trait.
- Quên `_v` và `_t`, làm code dài khó đọc.
- Nhầm giữa `is_same<T, U>` và `same_as` concept.
- Dùng trait đúng nhưng thông báo lỗi quá tệ vì `static_assert` không có message rõ.

## Deep Dive

### Hai nhóm trait chính

1. Trait kiểm tra:
   - `is_same`
   - `is_pointer`
   - `is_integral`
   - `is_reference`
   - `is_trivially_copyable`

2. Trait biến đổi kiểu:
   - `remove_const`
   - `remove_reference`
   - `decay`
   - `add_pointer`

### `decay`

`std::decay_t<T>` gần với cách kiểu bị “chuẩn hóa” khi truyền by value.

Ví dụ:

- `int&` → `int`
- `const int` → `int`
- mảng có thể decay thành con trỏ

## Practice

### Level 1 — Basic (~5)

1. Viết `static_assert` kiểm tra `int` là integral.
2. Kiểm tra `double*` là pointer.
3. Dùng `remove_const_t<const int>`.
4. Dùng `remove_reference_t<int&>`.
5. So sánh `is_same_v<int, int>` và `is_same_v<int, const int>`.

### Level 2 — Understanding (~5)

1. Trait hoạt động ở compile-time hay runtime?
2. Vì sao `static_assert` hữu ích trong generic code?
3. `remove_reference_t<T>` dùng tốt ở đâu?
4. Khi nào nên dùng `if constexpr` với trait?
5. `decay_t<T>` khác `remove_reference_t<T>` ở mức khái niệm thế nào?

### Level 3 — Application (~3)

1. Viết `print_kind<T>()` in thông báo khác nhau bằng `if constexpr` cho integral và floating point.
2. Viết `reject_pointer<T>()` bằng `static_assert`.
3. Viết alias `raw_type_t<T>` dùng `remove_cvref` nếu compiler hỗ trợ, hoặc ghép `remove_const` + `remove_reference`.

### Level 4 — Challenge (~2)

1. Viết mini trait `IsLValueReference<T>` bằng specialization.
2. Viết `normalize_type_t<T>` bỏ const và reference.

### Level 5 — Expert Challenge

1. Phân tích chữ ký một generic factory có dùng `remove_reference_t`, `is_constructible_v`, `decay_t`, rồi mô tả vai trò từng trait trong quá trình compiler kiểm tra lời gọi.

## SPOILER — Solutions

### Bài 1 — integral check

- Problem: kiểm tra `int` có phải integral không.
- Hint: `std::is_integral_v<int>`.
- Expected Result: compile thành công.
- Solution:

```cpp
static_assert(std::is_integral_v<int>);
```

- Step-by-step: trait trả `true`; `static_assert` pass.
- Why this solution: tối giản.
- Alternative: `std::is_integral<int>::value`.
- Complexity: O(1) compile-time.
- Common Mistakes: quên include `<type_traits>`.
- Better Version: thêm message lỗi.

### Bài 2 — pointer check

- Problem: `double*` là pointer?
- Hint: trait `is_pointer`.
- Expected Result: true.
- Solution:

```cpp
static_assert(std::is_pointer_v<double*>);
```

- Step-by-step: pattern `T*` khớp.
- Why this solution: gắn với specialization mentality.
- Alternative: tự viết `IsPointer<T>`.
- Complexity: O(1) compile-time.
- Common Mistakes: nhầm `double&` là pointer.
- Better Version: thêm case phủ định.

### Bài 3 — `remove_const_t`

- Problem: bỏ const top-level.
- Hint: `_t` helper.
- Expected Result: kiểu còn lại là `int`.
- Solution:

```cpp
using A = std::remove_const_t<const int>;
static_assert(std::is_same_v<A, int>);
```

- Step-by-step: trait trả kiểu mới chứ không tạo object.
- Why this solution: minh họa trait biến đổi kiểu.
- Alternative: `typename std::remove_const<const int>::type`.
- Complexity: O(1).
- Common Mistakes: tưởng object const hiện có sẽ bị thay đổi.
- Better Version: thử thêm với `const int*` để thấy top-level const khác pointee const.

### Bài 4 — `remove_reference_t`

- Problem: bỏ reference.
- Hint: test với `int&` và `int&&`.
- Expected Result: đều thành `int`.
- Solution:

```cpp
using B = std::remove_reference_t<int&>;
using C = std::remove_reference_t<int&&>;
static_assert(std::is_same_v<B, int>);
static_assert(std::is_same_v<C, int>);
```

- Step-by-step: trait tách ký hiệu reference ở level type.
- Why this solution: rất quan trọng cho forwarding.
- Alternative: tự viết trait bằng specialization.
- Complexity: O(1).
- Common Mistakes: nhầm với bỏ reference khỏi object runtime.
- Better Version: ghép với `remove_const_t`.

### Bài 5 — `is_same`

- Problem: so sánh type chính xác.
- Hint: `const int` khác `int`.
- Expected Result: một true, một false.
- Solution:

```cpp
static_assert(std::is_same_v<int, int>);
static_assert(!std::is_same_v<int, const int>);
```

- Step-by-step: trait so type identity tuyệt đối.
- Why this solution: giúp cẩn thận với cv-qualifiers.
- Alternative: normalize trước rồi so.
- Complexity: O(1).
- Common Mistakes: tưởng const không ảnh hưởng type identity.
- Better Version: dùng `std::remove_const_t` trước khi so nếu đó là mục tiêu.

## Debugging Challenge

Code lỗi:

```cpp
#include <type_traits>

template <typename T>
void only_number(T value) {
    static_assert(std::is_integral<T>, "T phai la so nguyen");
}
```

Nhiệm vụ:

1. Tìm lỗi cú pháp/semantic ở `static_assert`.
2. Viết lại bản đúng hiện đại hơn.
3. Test với `int` và `double`.
4. Nếu nhận `const int&` thì trait nào nên normalize trước?
5. Giải thích vì sao error message compile-time tốt hơn fail runtime trong case này.

## Quiz

1. Type trait là gì?
2. Trait kiểm tra và trait biến đổi kiểu khác gì?
3. `_v` và `_t` dùng để làm gì?
4. `static_assert` chạy lúc nào?
5. `if constexpr` liên quan gì tới trait?
6. `remove_reference_t<int&>` là gì?
7. `is_same_v<int, const int>` cho kết quả gì?
8. `decay_t` gần với thao tác nào trong ngôn ngữ?
9. Trait có tạo object runtime không?
10. Vì sao traits là nền cho SFINAE và concepts?

## Homework

1. Tự cài `IsPointer<T>` và so với `std::is_pointer_v<T>`.
2. Tự cài `RemoveReference<T>` bằng specialization.
3. Viết `print_category<T>()` cho 3 nhóm: integral, floating point, other.
4. Tìm 5 traits nữa trên `cppreference` và ghi lại tác dụng.

## What You Should Remember

- Type traits là metadata compile-time về kiểu.
- `_v` và `_t` giúp generic code ngắn, dễ đọc hơn.
- Trait không kiểm tra giá trị runtime, chỉ kiểm tra type.
- `static_assert` và `if constexpr` là cặp rất mạnh với traits.
- Traits là cầu nối từ specialization sang SFINAE và concepts.

## Next Lesson

Bài tiếp theo: `lesson07-sfinae.md` — đủ SFINAE để đọc code legacy và hiểu vì sao C++20 concepts là bước tiến lớn về khả năng đọc hiểu.
