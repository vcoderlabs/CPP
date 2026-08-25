# Bài 7 — SFINAE (vừa đủ để đọc code legacy)

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu ý tưởng cốt lõi của SFINAE mà không sa vào metaprogramming quá sâu.
2. Đọc được pattern `std::enable_if`, `decltype`, và overload bị bật/tắt theo trait.
3. Biết vì sao một substitution failure có thể làm overload “biến mất” thay vì làm chương trình lỗi ngay.
4. Nhận ra hạn chế lớn nhất của SFINAE: khó đọc, lỗi dài, khó bảo trì.
5. Thấy được tại sao concepts ở bài sau tốt hơn cho code mới.

## Điều kiện tiên quyết

- Đã học type traits.
- Đã biết overloading, template deduction, `decltype` ở mức vừa đủ.
- Mục tiêu bài này là **đọc legacy**, không phải thành ninja template metaprogramming.

## Khái niệm

SFINAE = **Substitution Failure Is Not An Error**.

Ý tưởng gần đúng:

- Compiler thử thay `T` vào một template.
- Nếu phần thay đó làm chữ ký không hợp lệ trong ngữ cảnh deduction, template đó bị loại khỏi overload set.
- Chương trình chỉ lỗi nếu sau cùng không còn lựa chọn hợp lệ nào.

## Mental Model

```text
call foo(x)
  ↓
compiler thử foo<T>(...) với các template ứng viên
  ↓
substitute T vào chữ ký
  ↓
- nếu hợp lệ: ứng viên còn sống
- nếu substitution fail: ứng viên bị loại im lặng
  ↓
overload resolution chọn trong số ứng viên còn lại
```

SFINAE không phải “bỏ qua mọi lỗi”. Nó chỉ áp dụng ở một số lỗi trong quá trình substitution của template parameters.

## Syntax

Pattern hay gặp:

```cpp
#include <type_traits>

template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
process(T value) {
}
```

Giải thích ngắn:

- Nếu `T` là integral, `enable_if_t<true, void>` thành `void`.
- Nếu `T` không phải integral, phần return type không tạo được type hợp lệ.
- Ứng viên này bị loại khỏi overload set.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
print_kind(T) {
    std::cout << "integral\n";
}

template <typename T>
std::enable_if_t<std::is_floating_point_v<T>, void>
print_kind(T) {
    std::cout << "floating\n";
}
```

Phân tích:

- `print_kind(42)` giữ overload integral, loại overload floating.
- `print_kind(3.14)` ngược lại.
- Không có runtime dispatch; mọi thứ quyết định ở compile-time.

## Ví dụ 2 — Real World

```cpp
#include <type_traits>
#include <vector>

template <typename T>
auto reserve_if_possible(T& container, std::size_t n)
    -> decltype(container.reserve(n), void()) {
    container.reserve(n);
}
```

Mental model:

- Nếu `container.reserve(n)` là biểu thức hợp lệ, overload tồn tại.
- Nếu không, substitution thất bại và overload biến mất.
- Đây là style detection/legacy rất hay gặp.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
void only_int(T value) {
    static_assert(std::is_integral_v<T>);
}
```

Đây **không phải** SFINAE.

- Nó là hard error khi instantiation xảy ra.
- Template không bị loại khỏi overload set một cách mềm.
- Cách này đôi khi tốt hơn cho thông báo lỗi, nhưng đừng nhầm khái niệm.

## Ví dụ 4 — Professional

```cpp
#include <type_traits>
#include <utility>

template <typename T, typename = std::enable_if_t<std::is_move_constructible_v<T>>>
T make_copy_or_move(T value) {
    return value;
}
```

Ý nghĩa:

- Dùng template parameter phụ mặc định để bật/tắt overload.
- Rất phổ biến trong code C++11/14/17 cũ.
- Đọc được pattern này là đủ để sống sót khi mở header legacy.

## Common Mistakes

- Tưởng mọi compile error trong template đều là SFINAE.
- Dùng `enable_if` làm code rất khó đọc dù `if constexpr` hoặc overload thường đã đủ.
- Nhét `enable_if` ở return type làm error message tệ.
- Không phân biệt hard error của `static_assert` với soft failure của SFINAE.
- Cố viết code mới hoàn toàn bằng SFINAE khi đã có concepts.

## Deep Dive

### Ba chỗ hay thấy `enable_if`

1. Return type.
2. Extra template parameter.
3. Extra function parameter mặc định.

Ví dụ template parameter phụ thường đọc dễ hơn:

```cpp
template <typename T, typename = std::enable_if_t<std::is_integral_v<T>>>
void f(T) {}
```

### Detection idiom mức tối giản

Ta có thể kiểm tra sự tồn tại của biểu thức bằng `decltype` trong ngữ cảnh trailing return type như ví dụ `reserve_if_possible`.

Bạn chưa cần đi sâu `void_t` ở đây; chỉ cần nhận ra mẫu này khi đọc code.

## Practice

### Level 1 — Basic (~5)

1. Viết hai overload `describe(T)` cho integral và floating bằng `enable_if_t`.
2. Chỉ ra dòng nào trong ví dụ thể hiện soft failure.
3. Phân biệt SFINAE với `static_assert`.
4. Đọc một chữ ký dùng `enable_if_t` và diễn giải bằng lời thường.
5. Nêu lý do SFINAE khó đọc hơn concepts.

### Level 2 — Understanding (~5)

1. “Substitution” ở đây là thay cái gì vào đâu?
2. Vì sao failure không luôn là hard error?
3. SFINAE áp dụng trước hay sau overload resolution hoàn tất?
4. `decltype(expr, void())` đang lợi dụng tính chất gì?
5. Khi nào `if constexpr` thay được SFINAE, khi nào không?

### Level 3 — Application (~3)

1. Viết `only_pointer(T)` chỉ bật cho pointer.
2. Viết `only_non_pointer(T)` cho non-pointer.
3. Viết một hàm `call_size(obj)` chỉ tồn tại nếu `obj.size()` hợp lệ.

### Level 4 — Challenge (~2)

1. Viết một cặp overload `serialize(T)` cho arithmetic và non-arithmetic bằng SFINAE.
2. Đọc một hàm từ thư viện chuẩn hoặc blog dùng `enable_if` rồi rewrite ý nghĩa bằng tiếng Việt đơn giản.

### Level 5 — Expert Challenge

1. So sánh ba cách ràng buộc cùng một API: `static_assert`, SFINAE, concepts. Với mỗi cách, mô tả chất lượng error message, khả năng overload, và độ dễ đọc khi review code.

## SPOILER — Solutions

### Bài 1 — hai overload `describe`

- Problem: tách integral và floating.
- Hint: mỗi overload dùng một `enable_if_t` khác nhau.
- Expected Result: gọi `describe(1)` và `describe(1.5)` ra hai nhánh khác nhau.
- Solution:

```cpp
template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
describe(T) {}

template <typename T>
std::enable_if_t<std::is_floating_point_v<T>, void>
describe(T) {}
```

- Step-by-step: substitution trên return type quyết định overload có tồn tại hay không.
- Why this solution: pattern legacy kinh điển.
- Alternative: `if constexpr` trong một hàm duy nhất.
- Complexity: O(1) compile-time selection.
- Common Mistakes: để điều kiện của hai overload chồng nhau.
- Better Version: concepts ở C++20.

### Bài 2 — soft failure ở đâu

- Problem: chỉ ra chỗ SFINAE thật sự xảy ra.
- Hint: nhìn vào `enable_if_t<condition, void>`.
- Expected Result: mô tả được khi condition false thì không tạo được type hợp lệ.
- Solution: soft failure xảy ra lúc compiler thay `T` vào `enable_if_t<...>`; nếu điều kiện false thì alias không sinh được type và ứng viên bị loại.
- Step-by-step: focus vào substitution, không phải thân hàm.
- Why this solution: đúng cốt lõi SFINAE.
- Alternative: minh hoạ bằng `decltype(expr, void())`.
- Complexity: không áp dụng.
- Common Mistakes: tưởng lỗi xảy ra ở runtime.
- Better Version: xem overload set từng bước.

### Bài 3 — phân biệt với `static_assert`

- Problem: tránh nhầm khái niệm.
- Hint: một cái soft, một cái hard.
- Expected Result: giải thích đúng ngữ cảnh.
- Solution: `static_assert` tạo hard error khi template đã được chọn và instantiation đi tới dòng assert; SFINAE loại ứng viên sớm khỏi overload set khi substitution thất bại.
- Step-by-step: đặt trong pipeline compile template.
- Why this solution: mấu chốt để đọc code legacy.
- Alternative: viết hai ví dụ song song.
- Complexity: không áp dụng.
- Common Mistakes: gọi mọi lỗi compile trong template là SFINAE.
- Better Version: thêm concept `requires` để so sánh.

### Bài 4 — diễn giải chữ ký

- Problem: đọc `enable_if_t` bằng lời người thường.
- Hint: bắt đầu câu bằng “hàm này chỉ tồn tại khi...”.
- Expected Result: translate đúng ý nghĩa.
- Solution: ví dụ `std::enable_if_t<std::is_integral_v<T>, void> f(T)` nghĩa là “hàm `f` chỉ tham gia overload nếu `T` là kiểu số nguyên”.
- Step-by-step: bỏ lớp alias, nhìn điều kiện bool.
- Why this solution: cải thiện kỹ năng source-reading.
- Alternative: viết comment một dòng.
- Complexity: không áp dụng.
- Common Mistakes: đọc từng token mà quên ý tổng thể.
- Better Version: rewrite bằng concepts.

### Bài 5 — vì sao concepts dễ đọc hơn

- Problem: nêu lợi ích thực tế.
- Hint: nhìn vào tên constraint ở call-site và declaration.
- Expected Result: chỉ ra readability và diagnostics tốt hơn.
- Solution: concepts cho phép viết constraint ngay chỗ khai báo theo dạng gần ngôn ngữ tự nhiên, error message tốt hơn, ít `enable_if_t` lồng nhau hơn.
- Step-by-step: so declaration cùng một hàm dưới hai phong cách.
- Why this solution: bắc cầu sang bài tiếp.
- Alternative: demo bằng `std::integral auto`.
- Complexity: không áp dụng.
- Common Mistakes: tưởng concepts chỉ là cú pháp sugar hoàn toàn.
- Better Version: compile cả hai và so lỗi thật.

## Debugging Challenge

Code lỗi:

```cpp
#include <type_traits>

template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
show(T value) {}

template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
show(T value) {}
```

Yêu cầu:

1. Tìm lỗi thiết kế overload.
2. Giải thích vì sao đây không phải do SFINAE “cứu” được.
3. Viết lại một overload thứ hai hợp lý hơn.
4. Nếu viết code mới, bạn sẽ thay bằng concepts thế nào?
5. Error message nào người mới dễ hiểu hơn?

## Quiz

1. SFINAE viết tắt của gì?
2. “Substitution” là thao tác nào?
3. Khi substitution fail, chuyện gì xảy ra với overload?
4. Vì sao `static_assert` không phải SFINAE?
5. `enable_if_t` thường xuất hiện ở đâu?
6. `decltype(expr, void())` giúp gì?
7. Vì sao SFINAE khó đọc?
8. Mục tiêu của bài này là viết mới thật nhiều SFINAE hay đọc hiểu legacy?
9. Khi nào concepts tốt hơn?
10. SFINAE có tạo runtime cost không?

## Homework

1. Rewrite một ví dụ SFINAE của bài bằng `if constexpr` nếu có thể.
2. Rewrite tiếp bằng concepts ở bài sau.
3. Tìm một chữ ký `enable_if` trên mạng hoặc thư viện và dịch nghĩa bằng tiếng Việt.
4. Tự ghi chú: dấu hiệu nào giúp bạn nhận ra “đây là legacy generic code”.

## What You Should Remember

- SFINAE là cơ chế loại template ứng viên khi substitution thất bại trong ngữ cảnh phù hợp.
- Nó rất quan trọng để đọc code C++11/14/17 cũ.
- `enable_if` và `decltype` là hai pattern legacy thường gặp.
- `static_assert` không phải SFINAE.
- Với code mới, hãy ưu tiên concepts khi có thể.

## Next Lesson

Bài tiếp theo: `lesson08-concepts.md` — C++20 concepts, cách viết ràng buộc generic code rõ hơn, đọc được hơn, và cho error message tử tế hơn nhiều.
