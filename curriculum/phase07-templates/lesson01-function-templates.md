# Bài 1 — Function Templates

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu vì sao function template là công cụ tạo hàm tổng quát theo kiểu dữ liệu.
2. Phân biệt được template parameter, function parameter, và đối số thật lúc gọi hàm.
3. Hiểu compiler làm gì khi suy luận kiểu và sinh instantiation.
4. Biết khi nào cần chỉ rõ template argument bằng tay.
5. Tránh các lỗi phổ biến như mơ hồ overload, ép kiểu ngoài ý muốn, và code bloat cơ bản.

## Điều kiện tiên quyết

- Đã xong Phase 4 về STL và Phase 5 về value categories.
- Đã quen `auto`, overload, reference, `const`, và lifetime của biến local.
- Dùng **VS Code** làm editor mặc định.
- Có compiler hỗ trợ ít nhất C++17: GCC, Clang, hoặc MSVC.

## Khái niệm

Function template không phải là “một hàm chạy được ngay”. Nó là **bản khuôn** để compiler tạo ra hàm thật khi biết kiểu cụ thể.

```text
max_value<T>(a, b)
    ↓ compiler thấy lời gọi
max_value<int>(1, 2)
    ↓ sinh hàm thật
int max_value(int a, int b)
```

Điểm quan trọng:

- Template tồn tại ở **compile-time**.
- Hàm được sinh ra tồn tại như mã máy sau khi biên dịch.
- Biến tham số `a`, `b` vẫn là object bình thường ở stack khi hàm chạy.
- Template deduction là compiler suy ra `T` từ đối số truyền vào.

## Mental Model

### Compiler nhìn template như thế nào

```text
source code
  ↓ parse template
function template declaration
  ↓ gặp lời gọi cụ thể
substitute T = int
  ↓ kiểm tra code sau thay thế có hợp lệ không
instantiate function
  ↓ compile bình thường
machine code cho phiên bản int
```

### Stack / lifetime

```text
int x = 10;
int y = 20;
auto z = max_value(x, y);

Runtime:
- `x`, `y`, `z` sống ở stack của `main`.
- Bản thân template không sống ở runtime.
- Hàm `max_value<int>` nhận tham số by value thì tạo bản sao local của `x`, `y`.
```

### Before / After

```text
SAI:  template tự "chạy" và tự quyết định kiểu ở runtime
ĐÚNG: compiler quyết định kiểu ở compile-time rồi sinh hàm cụ thể
```

## Syntax

Giải thích ngắn:

- `template <typename T>` khai báo một tham số kiểu tên `T`.
- `typename` và `class` trong ngữ cảnh này gần như tương đương.
- `T` chỉ là tên giữ chỗ; có thể đặt tên khác nhưng nên ngắn gọn.

```cpp
template <typename T>
T max_value(T a, T b) {
    return (a < b) ? b : a;
}
```

Build trong VS Code terminal:

```bash
# macOS / Linux
c++ -std=c++20 -Wall -Wextra -pedantic lesson.cpp -o lesson
./lesson

# Windows PowerShell với MinGW/Clang
c++ -std=c++20 -Wall -Wextra -pedantic lesson.cpp -o lesson.exe
.\lesson.exe

# Windows Developer PowerShell với MSVC
cl /std:c++20 /EHsc lesson.cpp
lesson.exe
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    std::cout << add(2, 3) << '\n';
    std::cout << add(1.5, 2.5) << '\n';
}
```

Phân tích:

- `add(2, 3)` làm compiler suy ra `T = int`.
- `add(1.5, 2.5)` làm compiler suy ra `T = double`.
- Vì truyền by value, mỗi lần gọi tạo local copy của đối số.
- Với `int`, `double` thì copy rẻ; với object lớn thì phải cân nhắc `const T&`.

## Ví dụ 2 — Real World

```cpp
#include <string>
#include <vector>

template <typename T>
const T& clamp_min(const T& value, const T& min_value) {
    return (value < min_value) ? min_value : value;
}
```

Ứng dụng nghề nghiệp:

- Clamp HP tối thiểu trong game server.
- Clamp delta time tối thiểu trong game loop.
- Dùng chung cho `int`, `float`, `std::string` nếu toán tử `<` có nghĩa.

Lưu ý lifetime:

- Hàm trả `const T&` nên object trả về phải còn sống sau lời gọi.
- Truyền vào temporary có thể nguy hiểm nếu giữ reference quá lâu ở caller.
- Compiler không cứu bạn khỏi mọi dangling reference ở mức dùng sai sau lời gọi.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    auto x = add(1, 2.5);
}
```

Có gì sai?

- Một đối số là `int`, một đối số là `double`.
- Compiler không suy ra được **một `T` duy nhất** theo cách đơn giản.
- Thường báo lỗi compile-time: no matching function / deduction failed.

Cách sửa:

```cpp
auto x = add<double>(1, 2.5);
```

Hoặc viết template hai kiểu nếu thật sự cần.

## Ví dụ 4 — Professional

```cpp
#include <utility>

template <typename T>
void swap_simple(T& a, T& b) {
    T temp = std::move(a);
    a = std::move(b);
    b = std::move(temp);
}
```

Ý nghĩa chuyên nghiệp:

- Template không chỉ dùng cho số; còn dùng cho type có move semantics.
- `T temp = std::move(a);` là initialization của `temp` từ xvalue.
- Nếu `T` có move constructor/assignment tốt, swap sẽ rẻ hơn copy.
- Đây là compile-time polymorphism: không có `virtual`, không có dispatch runtime.

## Common Mistakes

- Nghĩ `template` hoạt động như generic runtime của ngôn ngữ khác.
- Dùng by value cho type rất lớn khi đáng ra nên dùng `const T&`.
- Trả reference tới local variable trong template.
- Quên rằng operator như `<` hoặc `+` phải hợp lệ với `T`.
- Trộn nhiều kiểu rồi mong compiler tự đoán ý mình.
- Đặt toàn bộ định nghĩa template trong `.cpp` rồi gặp linker error.

## Deep Dive

### Vì sao template thường phải định nghĩa trong header?

Compiler cần thấy **toàn bộ định nghĩa** tại nơi instantiation diễn ra.

```text
caller.cpp gọi add(1, 2)
    ↓
compiler ở caller.cpp cần thấy thân hàm template
    ↓
mới sinh được add<int>
```

Nếu chỉ có declaration trong header, definition ở `.cpp`, compiler thường không đủ thông tin để sinh phiên bản cần dùng.

### Explicit instantiation

Ta có thể chủ động yêu cầu compiler sinh một phiên bản cụ thể:

```cpp
template int add<int>(int, int);
```

Cách này hữu ích khi muốn tách compile unit, nhưng ở mức phase này chỉ cần biết để đọc code thư viện.

## Practice

### Level 1 — Basic (~5)

1. Viết `multiply(T a, T b)` cho `int` và `double`.
2. Viết `minimum(T a, T b)` dùng toán tử `<`.
3. Viết `is_equal(T a, T b)` trả `bool`.
4. Sửa `add(1, 2.5)` theo hai cách khác nhau.
5. Giải thích tại sao `template` không có object runtime riêng.

### Level 2 — Understanding (~5)

1. So sánh `T a` với `const T& a` về copy và lifetime.
2. Vì sao template definition thường nằm trong header?
3. Compiler làm gì từ lúc thấy `add(2, 3)` đến lúc có binary?
4. Khi nào `add<T>` thất bại vì operator không tồn tại?
5. Phân biệt compile-time polymorphism với runtime polymorphism.

### Level 3 — Application (~3)

1. Viết `clamp_max(const T&, const T&)`.
2. Viết `print_twice(const T&)` cho mọi kiểu có `operator<<`.
3. Viết hàm `pick_first(bool, T, T)` rồi test với `std::string`.

### Level 4 — Challenge (~2)

1. Viết `add` nhận hai kiểu `T`, `U` và trả kiểu suy ra từ `a + b`.
2. Viết `max_ref(const T&, const T&)` rồi giải thích rủi ro lifetime với temporary.

### Level 5 — Expert Challenge

1. Tạo `compare_three(const T&, const T&, const T&)` trả phần tử lớn nhất và phân tích số lần so sánh, số lần copy, và khi nào nên trả reference.

## SPOILER — Solutions

### Bài 1 — `multiply`

- Problem: nhân hai giá trị cùng kiểu.
- Hint: copy lại cấu trúc của `add`.
- Expected Result: chạy được với `int`, `double`.
- Solution:

```cpp
template <typename T>
T multiply(T a, T b) {
    return a * b;
}
```

- Step-by-step: compiler suy ra `T`; thay thế vào thân hàm; compile như hàm thường.
- Why this solution: ngắn gọn, đủ cho type hỗ trợ `*`.
- Alternative: dùng `const T&` nếu type lớn.
- Complexity: O(1).
- Common Mistakes: gọi với hai kiểu khác nhau.
- Better Version: thêm constraint ở bài Concepts sau này.

### Bài 2 — `minimum`

- Problem: lấy giá trị nhỏ hơn.
- Hint: dùng toán tử `<`.
- Expected Result: hoạt động với mọi type có thứ tự.
- Solution:

```cpp
template <typename T>
T minimum(T a, T b) {
    return (a < b) ? a : b;
}
```

- Step-by-step: suy `T`; so sánh; trả kết quả by value.
- Why this solution: đúng mental model function template cơ bản.
- Alternative: `const T& minimum(const T&, const T&)` để tránh copy.
- Complexity: O(1).
- Common Mistakes: trả reference tới local.
- Better Version: trả reference nếu caller bảo đảm lifetime.

### Bài 3 — `is_equal`

- Problem: so sánh bằng nhau.
- Hint: dùng `==`.
- Expected Result: trả `true/false`.
- Solution:

```cpp
template <typename T>
bool is_equal(const T& a, const T& b) {
    return a == b;
}
```

- Step-by-step: không copy object lớn; chỉ đọc.
- Why this solution: phù hợp object nặng.
- Alternative: by value cho type nhỏ.
- Complexity: O(1), trừ khi `==` của `T` phức tạp hơn.
- Common Mistakes: thiếu `const`.
- Better Version: thêm concept `std::equality_comparable` ở Phase 8.

### Bài 4 — sửa `add(1, 2.5)`

- Problem: deduction thất bại.
- Hint: compiler cần một `T` thống nhất.
- Expected Result: build được.
- Solution:

```cpp
auto a = add<double>(1, 2.5);
auto b = add(1.0, 2.5);
```

- Step-by-step: hoặc chỉ rõ `T = double`, hoặc đổi literal để suy được cùng kiểu.
- Why this solution: rõ ràng ý định.
- Alternative: viết template hai tham số kiểu.
- Complexity: O(1).
- Common Mistakes: ép kiểu ngầm mà không nhận ra mất dữ liệu.
- Better Version: `template<typename T, typename U>`.

### Bài 5 — giải thích runtime

- Problem: mô tả template có “sống” ở runtime không.
- Hint: phân biệt source pattern với object runtime.
- Expected Result: nêu được compile-time vs runtime.
- Solution: template chỉ là khuôn ở compile-time; object runtime là tham số local, return value, và caller variables.
- Step-by-step: compiler parse, instantiate, codegen; runtime chỉ thực thi mã đã sinh.
- Why this solution: đúng bản chất ngôn ngữ.
- Alternative: minh hoạ bằng assembly trên Compiler Explorer.
- Complexity: không áp dụng.
- Common Mistakes: lẫn template với macro hoặc reflection runtime.
- Better Version: so sánh với `virtual` dispatch.

## Debugging Challenge

Code lỗi:

```cpp
#include <iostream>

template <typename T>
const T& bigger(const T& a, const T& b) {
    T result = (a < b) ? b : a;
    return result;
}
```

Yêu cầu:

1. Tìm bug.
2. Giải thích compiler có bắt được không.
3. Giải thích runtime UB nếu caller dùng kết quả.
4. Viết bản đúng.
5. Nêu sanitizer có chắc bắt được không.

Phân tích ngắn:

- `result` là local variable sống trên stack trong hàm.
- Trả `const T&` tới local gây dangling reference.
- Có thể có warning, nhưng không luôn bị chặn ở compile-time.
- Đây là UB ở runtime nếu dùng reference sau khi hàm kết thúc.

## Quiz

1. Function template là gì?
2. Compiler suy ra `T` từ đâu?
3. Vì sao `add(1, 2.5)` có thể lỗi?
4. Khi nào nên dùng `const T&`?
5. Template tồn tại ở compile-time hay runtime?
6. Vì sao template thường định nghĩa trong header?
7. Explicit instantiation là gì?
8. Template khác overload thường ở đâu?
9. Compile-time polymorphism là gì?
10. Rủi ro lớn nhất khi trả reference trong template là gì?

## Homework

1. Viết bộ hàm `min`, `max`, `clamp_min`, `clamp_max` cho cùng một kiểu.
2. Tự tạo một `struct Vec2` rồi dùng function template với nó.
3. Kiểm tra compiler error khi `Vec2` chưa có `operator<` hoặc `operator+`.
4. So sánh bản by value và `const&` bằng cách thêm log constructor/copy.

## What You Should Remember

- Function template là khuôn sinh hàm thật ở compile-time.
- Deduction giúp compiler suy kiểu nhưng không đọc được suy nghĩ của bạn.
- Runtime chỉ có object thật và mã máy đã được sinh.
- `const T&` thường tốt cho object lớn, nhưng phải nghĩ về lifetime.
- Template definition thường phải thấy được tại nơi sử dụng.

## Next Lesson

Bài tiếp theo: `lesson02-class-templates.md` — class template, object layout, và vì sao container STL là generic class chứ không chỉ generic function.
