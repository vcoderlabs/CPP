# Bài 2 — Class Templates

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu class template là khuôn sinh ra nhiều kiểu class khác nhau.
2. Phân biệt `Box<int>` và `Box<double>` như hai type tách biệt.
3. Giải thích được object của class template sống ở đâu và layout phụ thuộc vào `T` thế nào.
4. Biết viết member function, constructor, và static member cơ bản cho class template.
5. Đọc STL container với mental model đúng hơn.

## Điều kiện tiên quyết

- Đã xong bài function templates.
- Đã học class, constructor, destructor, invariant ở Phase 2.
- Đã học copy/move ở Phase 5.
- Dùng VS Code và compiler hỗ trợ C++17 trở lên.

## Khái niệm

Class template cho phép bạn mô tả **một họ kiểu dữ liệu** thay vì một kiểu cố định.

```text
Box<T>
  ↓ T = int      → Box<int>
  ↓ T = string   → Box<std::string>
```

Điểm cốt lõi:

- `Box<int>` và `Box<double>` là **hai type khác nhau**.
- Mỗi instantiation có layout, member function, và code riêng nếu cần.
- Object của `Box<int>` vẫn là object runtime bình thường, nằm ở stack/heap/static tùy nơi khai báo.

## Mental Model

### Template class và object runtime

```text
template <typename T>
struct Box { T value; };

Compile-time:
- compiler biết T = int
- sinh type Box<int>

Runtime:
Box<int> b{42};
- object `b` sống ở stack nếu khai báo local
- member `value` cũng là phần bên trong object `b`
```

### Layout thay đổi theo T

```text
Box<int>
+---------+
| int     |
+---------+

Box<double>
+------------+
| double     |
+------------+

Box<string>
+-------------------+
| std::string object|
+-------------------+
```

`std::string` object có thể giữ con trỏ/buffer nội bộ; bản thân member object vẫn nằm trong `Box<std::string>`.

## Syntax

Giải thích ngắn:

- `template <typename T>` đứng trước class.
- Khi định nghĩa member ngoài class, phải lặp lại cả phần template và tên đầy đủ `Box<T>::`.

```cpp
template <typename T>
class Box {
public:
    explicit Box(const T& value) : value_(value) {}

    const T& get() const { return value_; }
    void set(const T& value) { value_ = value; }

private:
    T value_;
};
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

template <typename T>
struct Pair {
    T first;
    T second;
};

int main() {
    Pair<int> p{10, 20};
    std::cout << p.first + p.second << '\n';
}
```

Phân tích:

- `Pair<int>` là type cụ thể sau instantiation.
- Hai member `first`, `second` là subobject bên trong object `p`.
- Vì `p` là biến local trong `main`, toàn bộ object nằm ở stack.

## Ví dụ 2 — Real World

```cpp
#include <vector>

template <typename T>
class Buffer {
public:
    void push(const T& value) {
        data_.push_back(value);
    }

    const T& back() const {
        return data_.back();
    }

    bool empty() const {
        return data_.empty();
    }

private:
    std::vector<T> data_;
};
```

Tư duy nghề nghiệp:

- `std::vector<T>` chính là class template thật ngoài đời.
- `Buffer<PlayerEvent>` và `Buffer<int>` dùng cùng logic nhưng dữ liệu khác.
- Object `Buffer<T>` có member `std::vector<T>`; bản thân vector object nằm trong buffer, còn vùng lưu phần tử thường ở heap.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
class Box {
public:
    Box(T value) {
        value_ = value;
    }

private:
    T value_;
};
```

Có gì chưa tốt?

- Đây là assignment trong thân constructor, không phải member initialization.
- Nếu `T` là object nặng, `value_` có thể bị default-construct rồi mới assign.
- Cách tốt hơn là initialization list.

Bản đúng:

```cpp
template <typename T>
class Box {
public:
    explicit Box(const T& value) : value_(value) {}

private:
    T value_;
};
```

## Ví dụ 4 — Professional

```cpp
#include <utility>

template <typename T>
class Holder {
public:
    Holder() = default;

    explicit Holder(T value) : value_(std::move(value)) {}

    const T& get() const { return value_; }
    T& get() { return value_; }

private:
    T value_{};
};
```

Phân tích:

- Constructor nhận by value rồi move vào member là pattern hợp lý cho nhiều type.
- `value_{};` value-initialize member nếu default constructor tồn tại.
- Overload `get()` const/non-const là const-correctness chuẩn.
- Nếu `T` không default-constructible, default constructor của `Holder<T>` có thể bị xóa.

## Common Mistakes

- Quên rằng mỗi instantiation là type khác nhau.
- Định nghĩa template class trong `.cpp` rồi bị linker issue.
- Dùng assignment thay vì initialization list.
- Giả định mọi `T` đều default-constructible.
- Trả reference không hợp lệ từ member function.
- Quên `const` cho accessor đọc dữ liệu.

## Deep Dive

### Vì sao `std::vector<int>` và `std::vector<std::string>` khác nhau?

Khác ở nhiều tầng:

- Kích thước phần tử khác nhau.
- Constructor/destructor của phần tử khác nhau.
- Copy/move policy khác nhau.
- Code sinh ra cho push_back, destroy, resize có thể khác.

### Static member trong class template

```cpp
template <typename T>
class Counter {
public:
    static inline int created = 0;

    Counter() {
        ++created;
    }
};
```

`Counter<int>::created` và `Counter<double>::created` là hai biến static khác nhau.

## Practice

### Level 1 — Basic (~5)

1. Viết `Box<T>` với `get()` và `set()`.
2. Viết `Pair<T>` có `sum()` cho kiểu số.
3. Viết `Wrapper<T>` in ra giá trị hiện tại.
4. Tạo `Box<int>` và `Box<std::string>` rồi mô tả object layout mức khái niệm.
5. Đổi constructor assignment thành initialization list.

### Level 2 — Understanding (~5)

1. Vì sao `Box<int>` và `Box<double>` không gán trực tiếp cho nhau?
2. Member `T value_` sống ở đâu khi object là local variable?
3. Khi `Buffer<T>` có `std::vector<T>`, dữ liệu nào ở stack, dữ liệu nào ở heap?
4. Vì sao definition của class template thường để trong header?
5. Static member của class template được tách theo `T` thế nào?

### Level 3 — Application (~3)

1. Viết `FixedPair<T>` với hàm `swap_members()`.
2. Viết `Storage<T>` có `has_value()` và `reset()`.
3. Viết `LoggerBox<T>` đếm số object được tạo bằng static member.

### Level 4 — Challenge (~2)

1. Viết `ArrayBox<T, N>` lưu `N` phần tử và `size()`.
2. Viết `ResourceHandle<T>` đơn giản rồi phân tích khi nào cần destructor tùy `T`.

### Level 5 — Expert Challenge

1. Thiết kế `SmallBuffer<T>` bọc `std::vector<T>` với invariant rõ ràng, mô tả copy/move/destructor của object khi `T` là kiểu nặng như `std::string`.

## SPOILER — Solutions

### Bài 1 — `Box<T>`

- Problem: lưu một giá trị generic.
- Hint: một member `T value_` là đủ.
- Expected Result: get/set hoạt động.
- Solution:

```cpp
template <typename T>
class Box {
public:
    explicit Box(const T& value) : value_(value) {}
    const T& get() const { return value_; }
    void set(const T& value) { value_ = value; }

private:
    T value_;
};
```

- Step-by-step: instantiate theo `T`; object chứa trực tiếp member `value_`.
- Why this solution: rõ layout, đúng const-correctness.
- Alternative: constructor by value + move.
- Complexity: O(1) cho get; set tùy cost copy của `T`.
- Common Mistakes: trả reference tới temporary.
- Better Version: thêm move-aware overload.

### Bài 2 — `Pair<T>::sum()`

- Problem: cộng hai phần tử.
- Hint: cần `operator+` hợp lệ.
- Expected Result: chạy với kiểu số.
- Solution:

```cpp
template <typename T>
struct Pair {
    T first;
    T second;

    T sum() const {
        return first + second;
    }
};
```

- Step-by-step: member function compile riêng cho từng `T`.
- Why this solution: đơn giản.
- Alternative: phase sau thêm concept number-like.
- Complexity: O(1).
- Common Mistakes: dùng với type không có `+`.
- Better Version: constraint bằng concept.

### Bài 3 — `Wrapper<T>`

- Problem: in giá trị generic.
- Hint: cần `operator<<`.
- Expected Result: in được `int`, `string`.
- Solution:

```cpp
#include <iostream>

template <typename T>
class Wrapper {
public:
    explicit Wrapper(const T& value) : value_(value) {}

    void print() const {
        std::cout << value_ << '\n';
    }

private:
    T value_;
};
```

- Step-by-step: object chứa `value_`; print chỉ đọc.
- Why this solution: bám đúng mental model class template.
- Alternative: nhận stream làm tham số.
- Complexity: O(1) theo logic wrapper.
- Common Mistakes: quên `const` cho `print`.
- Better Version: overload `operator<<` cho chính wrapper.

### Bài 4 — layout mô tả

- Problem: giải thích `Box<int>` và `Box<string>`.
- Hint: nghĩ theo subobject.
- Expected Result: nói được member nằm trong object, string có thể quản lý bộ nhớ riêng.
- Solution: `Box<int>` chứa trực tiếp một `int`; `Box<std::string>` chứa trực tiếp một object string; buffer ký tự của string thường ở heap nhưng string object vẫn là member của box.
- Step-by-step: phân biệt object với resource nội bộ.
- Why this solution: đúng RAII mental model.
- Alternative: xem `sizeof` để so sánh.
- Complexity: không áp dụng.
- Common Mistakes: nghĩ toàn bộ string nằm ở heap.
- Better Version: ghi log constructor/destructor của string wrapper.

### Bài 5 — initialization list

- Problem: sửa constructor tối ưu hơn.
- Hint: member nên được khởi tạo ngay.
- Expected Result: bỏ assignment trong thân hàm.
- Solution:

```cpp
explicit Box(const T& value) : value_(value) {}
```

- Step-by-step: initialization xảy ra trước thân constructor.
- Why this solution: tránh default construct + assign.
- Alternative: `: value_(std::move(value))` nếu nhận by value.
- Complexity: O(cost copy/move của T).
- Common Mistakes: nhầm initialization với assignment.
- Better Version: overload theo lvalue/rvalue nếu thật sự cần.

## Debugging Challenge

Code lỗi:

```cpp
template <typename T>
class Storage {
public:
    const T& get_default() const {
        T value{};
        return value;
    }
};
```

Nhiệm vụ:

1. Tìm bug lifetime.
2. Nêu compiler có bắt chắc không.
3. Mô tả UB khi caller giữ reference.
4. Sửa ít nhất hai cách.
5. Giải thích khi nào nên trả by value.

## Quiz

1. Class template là gì?
2. `Box<int>` có phải cùng type với `Box<double>` không?
3. Object `Box<int>` local sống ở đâu?
4. Member object nằm ở đâu so với object chứa nó?
5. Khi nào dữ liệu con có thể ở heap?
6. Vì sao initialization list quan trọng?
7. Static member của class template có dùng chung cho mọi `T` không?
8. Vì sao template class thường định nghĩa trong header?
9. `std::vector<T>` là ví dụ của cái gì?
10. `const` trên member function giúp gì?

## Homework

1. Viết `OptionalBox<T>` cực đơn giản bằng cờ `bool has_value_` và member `T value_`.
2. So sánh `Storage<int>` với `Storage<std::string>` bằng `sizeof`.
3. Viết `Counter<T>` đếm số instance còn sống.
4. Thử cố tình dùng một `T` không copy được rồi đọc lỗi compiler.

## What You Should Remember

- Class template tạo ra cả một họ type khác nhau.
- `Box<int>` và `Box<double>` là hai type riêng biệt.
- Object runtime vẫn theo quy luật stack/heap/lifetime như mọi class khác.
- Layout của class template phụ thuộc vào `T`.
- STL container là ví dụ sống động nhất của class template.

## Next Lesson

Bài tiếp theo: `lesson03-specialization.md` — specialization giúp thay đổi hành vi cho một số kiểu cụ thể thay vì một bản generic cho tất cả.
