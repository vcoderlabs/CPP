# Review Phase 7 — Templates & Generic Programming

> Phase 7 · Review + Checkpoint · Không kèm lời giải

## Mục tiêu review

Sau bộ review này bạn phải tự kiểm tra được rằng mình:

1. Viết được function template và class template cơ bản.
2. Hiểu specialization dùng để tạo ngoại lệ cho generic code.
3. Dùng được variadic templates và fold expressions ở mức thực chiến.
4. Đọc được type traits, SFINAE legacy, và concepts hiện đại.
5. Giải thích được perfect forwarding factory mà không nói sai về lifetime hay value category.

## Mental Models Recap

### 1. Template không phải object runtime

```text
template = khuôn compile-time
instantiation = hàm / class cụ thể
runtime = object thật + code máy đã sinh
```

### 2. Compile-time polymorphism

```text
Template chọn code theo type ở compile-time
Virtual chọn function theo dynamic type ở runtime
```

### 3. Class template và object layout

```text
Box<int> khác Box<string>
member object nằm trong object chứa
resource nội bộ có thể nằm heap tùy type member
```

### 4. Specialization là ngoại lệ có chủ đích

```text
generic case cho đa số
specialized case cho kiểu/pattern đặc biệt
```

### 5. Variadic pack là danh sách compile-time

```text
Ts... = danh sách kiểu
args... = danh sách đối số tương ứng
```

### 6. Fold expression là expansion gọn hơn recursion

```text
(... + args)
((cout << args), ...)
(... && args)
```

### 7. Type traits hỏi compiler về kiểu

```text
is_same_v<T, U>
remove_reference_t<T>
is_pointer_v<T>
```

### 8. SFINAE là legacy overload filtering

```text
substitution fail
  → loại ứng viên mềm
  → không phải hard error ngay lập tức
```

### 9. Concepts là constraints hiện đại

```text
requires / std::integral / Printable
```

### 10. Perfect forwarding giữ đúng lvalue/rvalue

```text
Args&&... + std::forward<Args>(args)...
```

## Key Syntax Recap

### Function template

```cpp
template <typename T>
T add(T a, T b);
```

### Class template

```cpp
template <typename T>
class Box;
```

### Full specialization

```cpp
template <>
struct Printer<bool>;
```

### Partial specialization

```cpp
template <typename T>
struct Trait<T*>;
```

### Variadic template

```cpp
template <typename... Args>
void f(Args... args);
```

### Fold expression

```cpp
(... + args)
```

### Traits

```cpp
std::is_pointer_v<T>
std::remove_reference_t<T>
```

### SFINAE

```cpp
std::enable_if_t<std::is_integral_v<T>, void>
```

### Concepts

```cpp
template <std::integral T>
T f(T x);
```

### Forwarding factory

```cpp
template <typename T, typename... Args>
T make_value(Args&&... args) {
    return T(std::forward<Args>(args)...);
}
```

## Common Mistakes Recap

- Nghĩ template tồn tại như object runtime.
- Trộn kiểu trong function template rồi mong deduction tự xử lý đúng.
- Để template definition trong `.cpp` mà caller không thấy.
- Nhầm initialization với assignment trong class template.
- Cố partial-specialize function template.
- Quên base case ở variadic recursion cũ.
- Dùng fold expression nhưng chọn init value sai domain.
- Dùng traits như thể đang kiểm tra giá trị runtime.
- Gọi mọi template compile error là SFINAE.
- Dùng `std::move` thay cho `std::forward` trong forwarding function.

## 20 Câu hỏi khái niệm

1. Function template khác overload thường ở điểm cốt lõi nào?
2. Compiler làm gì khi gặp `add(1, 2)` với `template<typename T> T add(T, T)`?
3. Vì sao `add(1, 2.5)` có thể không compile?
4. `Box<int>` và `Box<double>` có phải cùng một type không?
5. Khi `Box<std::string>` là biến local, object nào ở stack, dữ liệu nào có thể ở heap?
6. Full specialization khác partial specialization ở đâu?
7. Vì sao class template có partial specialization còn function template thường dùng overload thay thế?
8. Parameter pack là gì?
9. `typename... Ts` và `Ts... args` khác nhau thế nào?
10. Fold expression giải quyết pain point nào của variadic recursion?
11. Khi nào unary fold có thể lỗi với pack rỗng?
12. Type trait là gì và nó chạy ở compile-time hay runtime?
13. `remove_reference_t<T>` có tác dụng gì trong generic code?
14. `static_assert` khác SFINAE như thế nào?
15. SFINAE có ý nghĩa gì khi overload templates?
16. Vì sao concepts dễ đọc hơn SFINAE?
17. `requires` expression đang kiểm tra điều gì?
18. Forwarding reference là gì?
19. Vì sao `args` là lvalue trong thân một forwarding function?
20. `std::move` và `std::forward` khác nhau ở ý định thiết kế API như thế nào?

## 10 Bài tập code

1. Viết `max_value(T a, T b)` và giải thích khi nào nên đổi sang `const T&`.
2. Viết `Box<T>` với constructor, `get()`, `set()`.
3. Viết mini trait `IsPointer<T>` bằng generic + partial specialization `T*`.
4. Viết `count_args(Args...)` bằng `sizeof...`.
5. Viết `print_all` bằng recursion variadic kiểu cũ.
6. Viết `sum_all` bằng fold expression.
7. Viết `print_kind(T)` dùng `if constexpr` + `std::is_integral_v` / `std::is_floating_point_v`.
8. Viết hai overload `describe(T)` bằng `enable_if_t` cho integral và floating point.
9. Viết concept `Printable` rồi dùng nó cho `log_value(const T&)`.
10. Viết `make_value<T>(Args&&...)` dùng perfect forwarding.

## 5 Bài tập debugging

1. Sửa hàm template trả reference tới local variable và giải thích UB.
2. Sửa một class template dùng assignment trong constructor body thay vì initialization list.
3. Sửa một variadic function thiếu base case hoặc thiếu `...` khi bung pack.
4. Sửa một factory dùng `args...` thay vì `std::forward<Args>(args)...`.
5. Sửa một concept `Printable` viết quá yếu hoặc sai biểu thức kiểm tra.

## 3 Bài tập challenge

1. Rewrite một API dùng SFINAE sang concepts và so sánh readability.
2. Tạo một type move-only rồi chứng minh vì sao factory forwarding đúng quan trọng.
3. Tạo một `SmallLogger` generic nhận nhiều trường dữ liệu và in ra bằng variadic + fold expression + constraints tối thiểu.

## Final Test

### Phần A — Viết và giải thích

1. Viết một function template `clamp_min` và giải thích lifetime của giá trị trả về nếu bạn chọn trả reference.
2. Viết một class template `Storage<T>` bọc `std::vector<T>` với `push`, `back`, `empty`.
3. Viết một partial specialization nhận biết pointer.
4. Viết `sum_all` bằng fold expression.
5. Viết một `make_owned<T>(Args&&...)` trả `std::unique_ptr<T>`.

### Phần B — Đọc code

1. Giải thích ý nghĩa của `std::remove_reference_t<T>` trong một forwarding function.
2. Giải thích một chữ ký `std::enable_if_t<std::is_integral_v<T>, void> f(T)` bằng tiếng Việt thường.
3. Giải thích `template <std::integral T>` bằng lời thường.
4. Cho biết object nào sống ở stack/heap trong một factory trả `std::unique_ptr<T>`.
5. Nêu rủi ro khi trả `const T&` từ hàm generic.

### Phần C — Debug nhanh

1. Tìm bug trong một factory dùng `std::move(args)...` thay vì `std::forward<Args>(args)...`.
2. Tìm bug trong một trait specialization phân loại nhầm reference thành pointer.
3. Tìm bug trong một fold expression có init value sai kiểu.
4. Tìm bug trong một concept `HasPushBack` kiểm tra sai chữ ký.
5. Tìm bug trong một class template giả định mọi `T` đều default-constructible.

## Gợi ý tự chấm theo checkpoint rubric

- 90–100%: có thể sang phase tiếp theo.
- 75–89%: ôn lại mục yếu rồi sang tiếp.
- 60–74%: nên học lại phase trước khi tiến.
- <60%: nên lặp lại phase với thêm bài code và debugging.

## Cách tự review hiệu quả

1. Đừng chỉ đọc lại syntax; hãy tự viết lại từ trí nhớ.
2. Với mỗi bài, luôn trả lời 5 câu:
   - Compiler làm gì?
   - Object nào tồn tại ở runtime?
   - Object nằm ở stack/heap/static ở đâu?
   - Lifetime bắt đầu/kết thúc khi nào?
   - Có implicit conversion hoặc UB tiềm ẩn không?
3. Nếu đọc lỗi template dài, hãy thu nhỏ về một câu hỏi: “compiler đang không suy ra được kiểu nào, hay constraint nào không thỏa?”
4. Ưu tiên build thật trên GCC/Clang/MSVC để thấy khác biệt diagnostics.

## Chuẩn bị sang Phase 8

Trước khi sang phase tiếp theo, bạn nên chắc rằng mình:

- Không còn sợ cú pháp template cơ bản.
- Đọc được trait, `enable_if`, `requires`, `constructible_from`.
- Giải thích được forwarding mà không nhầm `move` với `forward`.
- Viết được generic utility nhỏ, sạch, và đúng const/lifetime.

## Next Step

- Nếu còn yếu phần nào: quay lại lesson tương ứng và làm lại toàn bộ `Practice` + `Debugging Challenge`.
- Nếu đã ổn: chuyển sang Phase 8 để học sâu hơn Modern C++ 17/20/23, nơi concepts và ranges sẽ quay lại trong ngữ cảnh rộng hơn.
