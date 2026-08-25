# Bài 4 — Variadic Templates

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu variadic template là template nhận số lượng tham số kiểu hoặc giá trị không cố định.
2. Biết `parameter pack` là gì và cách “bung pack” ở mức cơ bản.
3. Viết được đệ quy template đơn giản để xử lý nhiều đối số.
4. Đọc được hàm như `emplace_back`, `make_unique`, `std::tuple` với mental model đúng hơn.
5. Tránh nhầm giữa pack kiểu và pack giá trị.

## Điều kiện tiên quyết

- Đã học function templates và class templates.
- Đã biết move semantics và `std::forward` ở mức preview từ Phase 5.
- Đã quen recursion hàm thường từ các phase trước.

## Khái niệm

Variadic template cho phép một template nhận **0, 1, hoặc nhiều đối số**.

```cpp
template <typename... Ts>
void func(Ts... args);
```

Ở đây:

- `Ts...` là một **template parameter pack**.
- `args...` là một **function parameter pack**.
- Số phần tử trong hai pack này khớp nhau sau deduction.

## Mental Model

### Pack là “danh sách compile-time”

```text
call: print_all(10, 2.5, "abc")

compiler suy ra:
Ts...   = <int, double, const char*>
args... = (10, 2.5, "abc")
```

### Đệ quy cổ điển

```text
print_all(10, 20, 30)
  → in 10
  → gọi print_all(20, 30)
     → in 20
     → gọi print_all(30)
        → in 30
        → gọi base case
```

Runtime vẫn chỉ là chuỗi lời gọi hàm cụ thể đã được compiler sinh ra.

## Syntax

```cpp
void print_all() {
}

template <typename T, typename... Rest>
void print_all(const T& first, const Rest&... rest) {
    // dùng first
    print_all(rest...);
}
```

Giải thích ngắn:

- Base case chặn recursion.
- `Rest...` là phần còn lại của pack.
- `rest...` là syntax bung pack khi truyền tiếp.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

void print_all() {
    std::cout << "done\n";
}

template <typename T, typename... Rest>
void print_all(const T& first, const Rest&... rest) {
    std::cout << first << '\n';
    print_all(rest...);
}
```

Phân tích:

- `first` là object runtime bình thường.
- `rest...` đại diện cho phần còn lại của danh sách đối số.
- Mỗi bước recursion instantiate một phiên bản khác nhau.

## Ví dụ 2 — Real World

```cpp
#include <vector>

template <typename T, typename... Args>
void push_many(std::vector<T>& vec, Args&&... args) {
    (vec.push_back(std::forward<Args>(args)), ...);
}
```

Dù dùng fold expression ở đây, ý nghĩa variadic vẫn là chính:

- Nhận nhiều đối số để thêm vào vector.
- `Args&&...` là forwarding reference pack.
- Mỗi phần tử được forward giữ đúng lvalue/rvalue.

## Ví dụ 3 — Common Mistake

```cpp
template <typename... Ts>
void broken(Ts args) {
}
```

Sai ở đâu?

- `Ts` là pack, nên biến hàm tương ứng cũng phải là pack.
- `Ts args` không hợp lệ vì một pack không thể gắn vào một biến đơn lẻ.
- Compiler bắt lỗi compile-time.

Bản đúng:

```cpp
template <typename... Ts>
void fixed(Ts... args) {
}
```

## Ví dụ 4 — Professional

```cpp
#include <memory>
#include <utility>

template <typename T, typename... Args>
std::unique_ptr<T> make_object(Args&&... args) {
    return std::make_unique<T>(std::forward<Args>(args)...);
}
```

Đây là pattern lõi trong C++ hiện đại:

- Variadic template nhận mọi đối số constructor.
- Pack được bung vào constructor của `T`.
- `std::forward` giữ category để tránh copy không cần thiết.
- Object `T` được cấp phát trên heap; `unique_ptr<T>` local thì sống ở stack và quản lý lifetime tài nguyên heap bằng RAII.

## Common Mistakes

- Quên base case khi dùng recursion.
- Viết pack ở template nhưng không bung `...` khi truyền tiếp.
- Lẫn giữa `typename... Ts` và `Ts... args`.
- Dùng by value rồi vô tình copy hàng loạt object nặng.
- Quên `std::forward` khi muốn perfect forwarding.
- Đọc lỗi compiler rồi hoảng vì thông báo rất dài.

## Deep Dive

### Pack expansion là gì?

Pack expansion nghĩa là compiler thay một pattern chứa `...` thành nhiều phần tử tương ứng.

```cpp
foo(args...)
```

Nếu `args...` là `(a, b, c)` thì compiler nhìn như:

```cpp
foo(a, b, c)
```

### Nơi có thể bung pack

- Danh sách đối số hàm.
- Danh sách khởi tạo.
- Base class list.
- Fold expression.

Ở phase này, quan trọng nhất là danh sách đối số hàm.

## Practice

### Level 1 — Basic (~5)

1. Viết `count_args(Args...)` trả số lượng đối số.
2. Viết `print_all` bằng recursion với base case.
3. Gọi `print_all()` với 0, 1, 3 đối số.
4. Viết `first_arg(T first, Rest...)` trả phần tử đầu.
5. Phân biệt pack kiểu và pack giá trị bằng ví dụ.

### Level 2 — Understanding (~5)

1. Compiler suy ra `Ts...` như thế nào từ lời gọi?
2. Vì sao phải có base case trong recursion kiểu cũ?
3. `Args&&...` khác `const Args&...` ở đâu?
4. Khi nào variadic giúp giảm overload lặp lại?
5. Pack expansion nghĩa là gì?

### Level 3 — Application (~3)

1. Viết `sum_all` bằng recursion.
2. Viết `push_many` cho `std::vector<std::string>`.
3. Viết `make_box<T>(Args&&...)` trả `Box<T>` do bạn tự định nghĩa.

### Level 4 — Challenge (~2)

1. Viết `print_indexed` in `arg[0]`, `arg[1]`, ... bằng cách tự truyền thêm chỉ số.
2. Viết `all_non_zero` bằng recursion cho nhiều số nguyên.

### Level 5 — Expert Challenge

1. Tự mô phỏng một phần cực nhỏ của `std::tuple` bằng variadic class template và giải thích tại sao thư viện chuẩn cần nhiều helper metaprogramming hơn bạn đang viết ở đây.

## SPOILER — Solutions

### Bài 1 — `count_args`

- Problem: đếm số đối số.
- Hint: dùng `sizeof...`.
- Expected Result: `count_args(1, 2, 3) == 3`.
- Solution:

```cpp
template <typename... Args>
constexpr std::size_t count_args(Args...) {
    return sizeof...(Args);
}
```

- Step-by-step: `sizeof...(Args)` là toán tử compile-time đếm số phần tử trong pack.
- Why this solution: ngắn và idiomatic.
- Alternative: `sizeof...(args)` nếu dùng tên tham số pack.
- Complexity: O(1).
- Common Mistakes: quên include `<cstddef>` nếu cần `std::size_t`.
- Better Version: nhận `Args&&...` để tránh copy object nặng.

### Bài 2 — `print_all`

- Problem: in mọi đối số.
- Hint: cần base case rỗng.
- Expected Result: in tuần tự và kết thúc.
- Solution:

```cpp
void print_all() {}

template <typename T, typename... Rest>
void print_all(const T& first, const Rest&... rest) {
    std::cout << first << '\n';
    print_all(rest...);
}
```

- Step-by-step: tách đầu và phần còn lại, gọi đệ quy.
- Why this solution: bộc lộ rõ pack decomposition.
- Alternative: fold expression ở bài sau.
- Complexity: O(n) số đối số.
- Common Mistakes: thiếu base case.
- Better Version: in cùng một dòng với separator.

### Bài 3 — gọi với 0,1,3 đối số

- Problem: kiểm tra recursion dừng đúng.
- Hint: base case xử lý 0 đối số.
- Expected Result: mọi lời gọi đều build.
- Solution: `print_all();`, `print_all(42);`, `print_all(1, 2.5, "ok");`.
- Step-by-step: số lượng đối số khác nhau tạo instantiation khác nhau.
- Why this solution: xác nhận mental model variadic.
- Alternative: log số bước đệ quy.
- Complexity: O(n).
- Common Mistakes: tưởng 0 đối số sẽ tự “bỏ qua” nếu không có base case.
- Better Version: thêm overload rõ ràng cho một đối số cuối.

### Bài 4 — `first_arg`

- Problem: lấy phần tử đầu.
- Hint: chỉ cần tham số đầu tiên.
- Expected Result: trả đúng first.
- Solution:

```cpp
template <typename T, typename... Rest>
const T& first_arg(const T& first, const Rest&...) {
    return first;
}
```

- Step-by-step: phần `Rest...` chỉ để nhận các đối số còn lại.
- Why this solution: tối giản.
- Alternative: trả by value cho type nhỏ.
- Complexity: O(1).
- Common Mistakes: bỏ `...` trong `const Rest&...`.
- Better Version: thêm forwarding nếu cần giữ category.

### Bài 5 — phân biệt hai loại pack

- Problem: hiểu compile-time list vs runtime arguments.
- Hint: nhìn vào template line và parameter line.
- Expected Result: giải thích được `typename... Ts` là danh sách kiểu, `Ts... args` là danh sách đối số runtime tương ứng.
- Solution: pack kiểu mô tả type ở compile-time; pack giá trị là tham số hàm thật nhận lúc runtime.
- Step-by-step: deduction tạo danh sách kiểu trước, rồi function nhận object thật sau.
- Why this solution: chặn nhầm lẫn rất phổ biến.
- Alternative: minh hoạ bằng `int, double, const char*`.
- Complexity: không áp dụng.
- Common Mistakes: tưởng cả hai đều là object runtime.
- Better Version: nối với `sizeof...` cho từng loại.

## Debugging Challenge

Code lỗi:

```cpp
#include <iostream>

template <typename T, typename... Rest>
void show(const T& first, const Rest& rest) {
    std::cout << first << '\n';
    show(rest...);
}
```

Nhiệm vụ:

1. Tìm lỗi cú pháp template pack.
2. Nêu vì sao `rest` phải là pack.
3. Thêm base case.
4. Cho một bộ test 3 lời gọi khác nhau.
5. Giải thích số instantiation tương ứng.

## Quiz

1. Variadic template là gì?
2. Parameter pack là gì?
3. `typename... Ts` và `Ts... args` khác gì?
4. `sizeof...(Args)` làm gì?
5. Vì sao recursion variadic cần base case?
6. Pack expansion là gì?
7. `Args&&...` thường dùng khi nào?
8. `std::tuple` liên quan gì tới variadic templates?
9. Runtime có “pack object” đặc biệt không?
10. Variadic giúp giảm điều gì trong API design?

## Homework

1. Viết `sum_all` bằng recursion.
2. Viết `join_with_space` cho các đối số in được.
3. Tạo `LogEvent` nhỏ và viết `make_object<LogEvent>(...)`.
4. Đọc chữ ký của `std::make_unique` và giải thích lại bằng tiếng của bạn.

## What You Should Remember

- Variadic template nhận số lượng tham số không cố định.
- Pack là danh sách compile-time và được bung bằng `...`.
- Kiểu cũ thường dùng recursion + base case.
- Rất nhiều API hiện đại dùng variadic + forwarding.
- Nếu thấy lỗi compiler dài, hãy quay về mental model “pack có được bung đúng chỗ chưa?”.

## Next Lesson

Bài tiếp theo: `lesson05-fold-expressions.md` — fold expressions giúp thay thế recursion variadic kiểu cũ bằng cú pháp ngắn và rõ hơn từ C++17.
