# Bài 3 — Template Specialization

> Phase 7 · Templates & Generic Programming · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu specialization là cách viết ngoại lệ cho template generic.
2. Phân biệt full specialization và partial specialization.
3. Biết vì sao function template không có partial specialization như class template.
4. Đọc được nhiều pattern trong thư viện chuẩn và code generic thực chiến.
5. Tránh lạm dụng specialization khi overload hoặc helper type đơn giản hơn.

## Điều kiện tiên quyết

- Đã học function template và class template.
- Đã học overloading và compile-time polymorphism.
- Đã quen với `std::vector`, `std::string`, và `const`.

## Khái niệm

Generic template là “đường mặc định”. Specialization là “ngoại lệ có chủ đích”.

```text
Template chung:        xử lý mọi T
Specialization riêng:  xử lý một T hoặc một nhóm T đặc biệt
```

Ví dụ tinh thần:

- Mặc định in “kiểu bất kỳ”.
- Riêng `bool` muốn in `true/false` thay vì `1/0`.

## Mental Model

### Chọn specialization

```text
compiler thấy use-site
   ↓
liệt kê template chính + các specialization hợp lệ
   ↓
chọn bản khớp nhất
   ↓
instantiate / compile bản đó
```

### Full vs Partial

```text
full specialization:
  Printer<bool>

partial specialization:
  Storage<T*>
```

- Full specialization: thay hẳn cho một kiểu cụ thể.
- Partial specialization: thay cho một pattern kiểu, ví dụ “mọi con trỏ `T*`”.

## Syntax

### Full specialization cho class template

```cpp
template <typename T>
struct Printer {
    static void print(const T&) {}
};

template <>
struct Printer<bool> {
    static void print(bool value) {}
};
```

### Partial specialization cho class template

```cpp
template <typename T>
struct Storage;

template <typename T>
struct Storage<T*> {};
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

template <typename T>
struct PrettyPrint {
    static void print(const T& value) {
        std::cout << value << '\n';
    }
};

template <>
struct PrettyPrint<bool> {
    static void print(bool value) {
        std::cout << (value ? "true" : "false") << '\n';
    }
};
```

Phân tích:

- Bản generic in mọi thứ bằng `operator<<`.
- Riêng `bool` có bản đặc biệt dễ đọc hơn.
- Không có object đặc biệt nào ở runtime ngoài tham số truyền vào.

## Ví dụ 2 — Real World

```cpp
template <typename T>
struct TypeName {
    static const char* get() {
        return "unknown";
    }
};

template <>
struct TypeName<int> {
    static const char* get() {
        return "int";
    }
};

template <>
struct TypeName<double> {
    static const char* get() {
        return "double";
    }
};
```

Ứng dụng:

- Logging debug của engine.
- Reflection cực đơn giản do tự xây.
- Mapping type sang metadata ở compile-time.

## Ví dụ 3 — Common Mistake

```cpp
template <typename T>
T parse();

template <typename T>
T* parse<T*>();
```

Sai ở đâu?

- Function template **không hỗ trợ partial specialization** theo cú pháp như class template.
- Compiler báo lỗi compile-time.
- Cách thay thế thường là overload hoặc helper class template.

Ví dụ đúng hơn bằng overload:

```cpp
template <typename T>
T parse();

template <typename T>
T* parse_pointer();
```

## Ví dụ 4 — Professional

```cpp
template <typename T>
struct RemovePointer {
    using type = T;
};

template <typename T>
struct RemovePointer<T*> {
    using type = T;
};
```

Đây là một pattern type trait cổ điển:

- Generic case: kiểu giữ nguyên.
- Partial specialization: nếu là `T*` thì bỏ dấu `*`.
- Compiler chọn specialization phù hợp hoàn toàn ở compile-time.

## Common Mistakes

- Dùng specialization khi overload đơn giản hơn.
- Cố partial-specialize function template.
- Quên rằng bản specialized phải thật sự “khớp hơn” bản generic.
- Viết specialization ở namespace sai.
- Tạo nhiều specialization chồng chéo khó đoán.
- Quên kiểm tra bản generic còn compile được cho các kiểu khác.

## Deep Dive

### Tại sao class template partial specialization có ích hơn function template?

Vì class template thường dùng để biểu diễn **kiểu** và **metadata kiểu**. Những pattern như `is_pointer<T>`, `remove_reference<T>`, `storage<T*>` cực hợp với partial specialization.

Function template đã có overload resolution mạnh sẵn, nên C++ không thêm partial specialization cho function template để tránh hệ chọn quá rối.

### Alias helper hiện đại

```cpp
template <typename T>
using remove_pointer_t = typename RemovePointer<T>::type;
```

Cách này giúp code đọc dễ hơn khi dùng trait.

## Practice

### Level 1 — Basic (~5)

1. Viết `Printer<T>` generic và specialization cho `bool`.
2. Viết `TypeCode<T>` trả số mặc định `0`, riêng `int` trả `1`.
3. Viết `Describe<T*>` riêng cho con trỏ.
4. Giải thích full specialization khác partial specialization.
5. Tìm một ví dụ trong `<type_traits>` có dùng specialization.

### Level 2 — Understanding (~5)

1. Compiler chọn specialization theo nguyên tắc nào ở mức khái niệm?
2. Vì sao function template không partial-specialize như class template?
3. Khi nào overload tốt hơn specialization?
4. `RemovePointer<T*>` có tác dụng gì?
5. Full specialization có phải là type hoàn toàn khác bản generic không?

### Level 3 — Application (~3)

1. Viết `IsPointer<T>` trả `false`, riêng `T*` trả `true`.
2. Viết `Storage<T>` generic và partial specialization `Storage<T*>` lưu con trỏ mà chỉ in địa chỉ.
3. Viết `TypeCategory<T>` nhận biết `const T*` và `T*` bằng hai specialization.

### Level 4 — Challenge (~2)

1. Viết `RemoveConst<T>` và specialization cho `const T`.
2. Viết `IsArray<T>` và partial specialization cho `T[N]`.

### Level 5 — Expert Challenge

1. Tạo mini trait `ParameterKind<T>` phân loại value, pointer, array rồi giải thích thứ tự ưu tiên specialization nào thắng khi có nhiều pattern gần đúng.

## SPOILER — Solutions

### Bài 1 — `Printer<bool>`

- Problem: in `bool` đẹp hơn.
- Hint: full-specialize cho `bool`.
- Expected Result: `true/false` thay vì `1/0`.
- Solution:

```cpp
template <typename T>
struct Printer {
    static void print(const T& value) {
        std::cout << value << '\n';
    }
};

template <>
struct Printer<bool> {
    static void print(bool value) {
        std::cout << (value ? "true" : "false") << '\n';
    }
};
```

- Step-by-step: compiler dùng bản bool khi `T = bool`.
- Why this solution: minh hoạ full specialization rõ nhất.
- Alternative: xử lý bằng `if constexpr` trong bản generic.
- Complexity: O(1).
- Common Mistakes: quên `template <>`.
- Better Version: dùng formatter chuyên biệt.

### Bài 2 — `TypeCode<T>`

- Problem: map type sang số mã.
- Hint: generic mặc định 0.
- Expected Result: `TypeCode<int>::value == 1`.
- Solution:

```cpp
template <typename T>
struct TypeCode {
    static constexpr int value = 0;
};

template <>
struct TypeCode<int> {
    static constexpr int value = 1;
};
```

- Step-by-step: chọn specialization ở compile-time.
- Why this solution: pattern metadata type điển hình.
- Alternative: variable template ở C++14+.
- Complexity: O(1).
- Common Mistakes: đặt `value` không phải `constexpr`.
- Better Version: mở rộng cho nhiều kiểu.

### Bài 3 — `Describe<T*>`

- Problem: nhận biết pointer.
- Hint: partial specialization cho pattern `T*`.
- Expected Result: type con trỏ có mô tả riêng.
- Solution:

```cpp
template <typename T>
struct Describe {
    static constexpr const char* text = "value";
};

template <typename T>
struct Describe<T*> {
    static constexpr const char* text = "pointer";
};
```

- Step-by-step: `int*` khớp pattern `T*`, với `T = int`.
- Why this solution: dễ thấy partial specialization hoạt động.
- Alternative: `std::is_pointer_v<T>` ở bài sau.
- Complexity: O(1).
- Common Mistakes: nhầm giữa `T*` và `const T*`.
- Better Version: thêm specialization cho `const T*`.

### Bài 4 — full vs partial

- Problem: giải thích khác nhau.
- Hint: một cái cho kiểu cụ thể, một cái cho pattern.
- Expected Result: nêu được `bool` vs `T*`.
- Solution: full specialization thay cho đúng một type như `bool`; partial specialization thay cho một họ type như mọi `T*`.
- Step-by-step: nghĩ theo mức độ khớp của pattern.
- Why this solution: đúng bản chất ngôn ngữ.
- Alternative: minh hoạ bằng bảng ví dụ.
- Complexity: không áp dụng.
- Common Mistakes: gọi `T*` là full specialization.
- Better Version: thêm `T[N]` làm ví dụ.

### Bài 5 — ví dụ `<type_traits>`

- Problem: tìm trait dùng specialization.
- Hint: `std::is_pointer`, `std::remove_reference`.
- Expected Result: chỉ ra trait và pattern.
- Solution: `std::is_pointer<T>` về bản chất có generic false và specialization cho `T*` thành true.
- Step-by-step: đọc theo mental model trait class template.
- Why this solution: gắn với thư viện chuẩn.
- Alternative: `std::remove_const`.
- Complexity: không áp dụng.
- Common Mistakes: tưởng trait là compiler magic hoàn toàn.
- Better Version: tự cài mini trait tương đương.

## Debugging Challenge

Code lỗi:

```cpp
template <typename T>
struct IsPointer {
    static constexpr bool value = false;
};

template <typename T>
struct IsPointer<T&> {
    static constexpr bool value = true;
};
```

Câu hỏi:

1. Bug logic là gì?
2. Compiler có build được không?
3. Test nào lộ bug ngay?
4. Sửa lại thành nhận biết pointer đúng.
5. Có cần specialization cho `T* const` ở mức này không?

## Quiz

1. Specialization dùng để làm gì?
2. Full specialization khác partial specialization thế nào?
3. `T*` là pattern gì?
4. Function template có partial specialization trực tiếp không?
5. Khi nào overload tốt hơn specialization?
6. Trait là gì ở mức khái niệm?
7. Compiler chọn bản “khớp nhất” nghĩa là gì?
8. `RemovePointer<T*>` trả kiểu gì?
9. Vì sao specialization hữu ích trong thư viện chuẩn?
10. Rủi ro của việc có quá nhiều specialization chồng chéo là gì?

## Homework

1. Tự viết `IsConst<T>`.
2. Tự viết `AddPointer<T>`.
3. So sánh giải pháp specialization với `if constexpr` cho một bài toán nhỏ.
4. Đọc `cppreference` của `std::is_pointer` và mô tả lại theo ngôn ngữ của bạn.

## What You Should Remember

- Specialization là ngoại lệ cho template generic.
- Full specialization cho một kiểu cụ thể; partial specialization cho một pattern kiểu.
- Class template hỗ trợ partial specialization; function template thì không theo cách đó.
- Rất nhiều type traits dựa trên specialization.
- Đừng lạm dụng specialization khi overload hoặc thiết kế khác rõ hơn.

## Next Lesson

Bài tiếp theo: `lesson04-variadic.md` — variadic templates và parameter packs, nền tảng cho tuple, forwarding helpers, và API generic linh hoạt.
