# Bài 2 — Lambdas deep dive: captures, generic lambdas, `mutable`, `std::function`

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu lambda thực chất là một object có `operator()`.
2. Phân biệt capture by value, by reference, init-capture, và `this` capture.
3. Dùng generic lambdas với `auto` parameter.
4. Hiểu `mutable` thay đổi cái gì và không thay đổi cái gì.
5. Biết lúc nào nên dùng template/lambda trực tiếp, lúc nào mới nên dùng `std::function`.

## Điều kiện tiên quyết

- Đã học function object, templates cơ bản, references, `const`.
- Biết `std::vector`, `std::sort`, `std::find_if`.
- Compiler hỗ trợ C++17 trở lên; một số ví dụ generic lambda là C++14+, init-capture là C++14+.

## Khái niệm

Lambda không phải “hàm vô danh theo kiểu scripting”. Trong C++, lambda thường được compiler biến thành:

```text
một kiểu class vô danh
+ các field giữ capture
+ một operator() để gọi như hàm
```

Ví dụ trực giác:

```cpp
int limit = 10;
auto pred = [limit](int x) { return x > limit; };
```

Hãy tưởng tượng compiler sinh ra thứ gần giống:

```cpp
struct SomeUniqueCompilerType {
    int limit;
    bool operator()(int x) const {
        return x > limit;
    }
};
```

Đó là lý do:

- capture by value -> object lambda giữ bản sao
- capture by reference -> object lambda giữ reference/alias logic tới object ngoài
- mỗi lambda có kiểu riêng
- lambda không tự động bằng `std::function`

## Mental Model

### 1) Lambda = object

```text
[ captures ] ( params ) { body }
   │             │          │
   │             │          └─ code của operator()
   │             └──────────── danh sách tham số khi gọi
   └────────────────────────── field dữ liệu bên trong object lambda
```

### 2) Capture quyết định ownership/lifetime logic

```text
int hp = 100;

[a] by value      -> lambda giữ BẢN SAO của hp
[&a] by reference -> lambda dùng object hp bên ngoài
```

Nếu lambda sống lâu hơn object được capture by reference -> rất nguy hiểm.

### 3) `std::function` = wrapper kiểu runtime

```text
lambda trực tiếp / template:
  nhanh, compile-time polymorphism, không type erasure

std::function:
  linh hoạt hơn ở runtime, đổi được nhiều callable khác kiểu,
  nhưng có thể tốn overhead và đôi khi heap allocation
```

## Cú pháp

### Lambda cơ bản

```cpp
auto add = [](int a, int b) {
    return a + b;
};
```

### Capture

```cpp
int x = 10;
int y = 20;

auto by_value = [x]() { return x; };
auto by_ref = [&y]() { return y; };
auto mixed = [x, &y]() { return x + y; };
auto all_value = [=]() { return x + y; };
auto all_ref = [&]() { return x + y; };
auto init_capture = [z = x + y]() { return z; };
```

### Generic lambda

```cpp
auto print_twice = [](const auto& value) {
    std::cout << value << ' ' << value << '\n';
};
```

### `mutable`

```cpp
int counter = 0;
auto f = [counter]() mutable {
    ++counter;
    return counter;
};
```

`mutable` cho phép sửa **bản sao capture trong lambda object**, không phải sửa biến gốc bên ngoài.

### `std::function`

```cpp
#include <functional>

std::function<int(int, int)> op = [](int a, int b) {
    return a + b;
};
```

## Ví dụ 1 — Beginner

**Giải thích ngắn:** Ví dụ này cho thấy lambda có thể dùng như comparator ngắn gọn cho STL algorithm.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values{5, 1, 4, 2, 3};

    std::sort(values.begin(), values.end(), [](int a, int b) {
        return a < b;
    });

    for (int v : values) {
        std::cout << v << ' ';
    }
    std::cout << '\n';
}
```

Phân tích:

- Lambda ở đây không capture gì: `[]`.
- Compiler có thể tối ưu rất mạnh vì kiểu callable cụ thể đã biết tại compile time.
- Không có heap allocation mặc định chỉ vì dùng lambda.

## Ví dụ 2 — Real World

**Giải thích ngắn:** Capture by value rất hữu ích khi bạn muốn predicate ổn định theo trạng thái chụp lúc tạo lambda.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> damage{12, 30, 7, 42, 15};
    int threshold = 20;

    auto it = std::find_if(damage.begin(), damage.end(), [threshold](int value) {
        return value >= threshold;
    });

    if (it != damage.end()) {
        std::cout << *it << '\n';
    }
}
```

Phân tích:

- `threshold` nằm ngoài lambda, trên stack của `main`.
- Lambda object giữ **bản sao** `threshold` bên trong chính nó.
- Dù sau đó biến ngoài có đổi, lambda này vẫn dùng snapshot cũ.

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Capture by reference rồi trả lambda ra ngoài rất dễ tạo dangling reference.

```cpp
#include <functional>

std::function<int()> make_bad_counter() {
    int value = 0;
    return [&value]() {
        return ++value;
    };
}
```

Điều gì sai?

- `value` là biến cục bộ của hàm `make_bad_counter`, nằm trên stack frame của hàm đó.
- Hàm trả về, `value` chết.
- Lambda giữ reference tới object đã chết.

Compiler có bắt lỗi không?

- Thường không.

Runtime UB không?

- Có. Đây là **dangling reference** -> undefined behavior.

Cách đúng:

```cpp
std::function<int()> make_good_counter() {
    int value = 0;
    return [value]() mutable {
        return ++value;
    };
}
```

Ở đây lambda giữ bản sao riêng của `value`.

## Ví dụ 4 — Professional

**Giải thích ngắn:** Generic lambda rất hợp để viết utility nhỏ có thể áp cho nhiều kiểu mà không cần định nghĩa template function riêng.

```cpp
#include <iostream>
#include <string>
#include <vector>

int main() {
    auto log_size = [](const auto& container, const auto& name) {
        std::cout << name << ": " << container.size() << '\n';
    };

    std::vector<int> nums{1, 2, 3};
    std::string text = "hello";

    log_size(nums, "nums");
    log_size(text, "text");
}
```

Phân tích:

- `operator()` của lambda này thực chất là template.
- Compiler sinh instantiation phù hợp cho từng lần gọi.
- Không có type erasure như `std::function`.

## Những lỗi thường gặp

1. Capture `[&]` quá rộng rồi vô tình giữ reference nguy hiểm.
2. Dùng `[=]` mà không để ý đang copy object nặng.
3. Tưởng `mutable` sửa biến gốc bên ngoài.
4. Trả lambda capture-by-reference ra ngoài scope tạo nó.
5. Dùng `std::function` ở hot path chỉ vì “cho tiện”.
6. Quên rằng mỗi lambda có kiểu riêng.

## Deep Dive

### `mutable` thật sự làm gì?

Mặc định `operator()` của lambda thường là `const`.
Nên nếu capture by value:

```cpp
int x = 1;
auto f = [x]() {
    // ++x; // lỗi
};
```

Thêm `mutable`:

```cpp
auto f = [x]() mutable {
    ++x; // sửa bản sao bên trong lambda object
};
```

Biến `x` ngoài lambda **không đổi**.

### Init-capture

```cpp
auto ptr = std::make_unique<int>(42);
auto f = [p = std::move(ptr)]() {
    return *p;
};
```

Đây là cách quan trọng để chuyển ownership vào lambda.

```text
ptr ngoài lambda  --move-->  field p trong lambda object
```

Rất hữu ích cho async/task systems về sau.

### `std::function` và type erasure

`std::function<R(Args...)>` cho phép giữ bất kỳ callable nào có cùng signature:

- function pointer
- lambda
- functor object
- `std::bind` result

Cái giá là:

- không còn biết kiểu concrete tại call site
- có thể phát sinh indirection
- có thể có heap allocation tùy kích thước object và implementation

Nguyên tắc thực dụng:

- Tham số generic/hot path: ưu tiên template hoặc `auto` callable.
- Cần lưu callable linh hoạt trong container/API runtime: dùng `std::function`.

## Thực hành

### Level 1 — Basic (~5)

1. Viết lambda cộng hai số nguyên.
2. Dùng lambda làm comparator để sort giảm dần.
3. Capture một số nguyên by value và in ra.
4. Capture một số nguyên by reference rồi tăng nó.
5. Viết generic lambda in một giá trị bất kỳ.

### Level 2 — Understanding (~5)

1. Giải thích lambda khác function pointer ở điểm nào.
2. Khi nào capture by value an toàn hơn by reference?
3. `mutable` sửa cái gì?
4. Vì sao generic lambda không giống `std::function`?
5. Kể một ví dụ `[&]` nguy hiểm.

### Level 3 — Application (~3)

1. Dùng `std::find_if` với lambda để tìm người chơi có score >= target.
2. Viết hàm trả về lambda counter đúng cách.
3. Viết vector `std::function<void()>` chứa vài task in log khác nhau.

### Level 4 — Challenge (~2)

1. Viết hàm nhận `std::vector<int>` và trả về một lambda tính xem một số có vượt trung bình ban đầu của vector hay không.
2. Viết generic lambda `clamp_to_zero_if_negative` hoạt động với `int`, `long`, `double`.

### Level 5 — Expert Challenge

1. Mô phỏng mini event queue bằng `std::vector<std::function<void()>>`; thêm 3 task capture trạng thái khác nhau và giải thích task nào copy, task nào reference, task nào nguy hiểm nếu queue sống lâu hơn dữ liệu ngoài.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — Lambda cộng hai số

**Problem:** Viết lambda cộng hai số nguyên.

**Hint:** `[](int a, int b) { ... }`

**Expected Result:** In tổng đúng.

**Solution:**

```cpp
#include <iostream>

int main() {
    auto add = [](int a, int b) {
        return a + b;
    };

    std::cout << add(3, 4) << '\n';
}
```

**Step-by-step:** Lambda không capture gì; compiler tạo callable object không state.

**Why this solution:** Rõ nghĩa và tối giản.

**Alternative:** Function thường nếu cần tái sử dụng rộng hơn.

**Complexity:** `O(1)`.

**Common Mistakes:** Quên `return` với lambda nhiều dòng.

**Better Version:** Dùng generic lambda nếu muốn hỗ trợ nhiều kiểu số.

### Bài 2 — Sort giảm dần

**Problem:** Dùng lambda làm comparator để sort giảm dần.

**Hint:** `return a > b;`

**Expected Result:** Vector theo thứ tự lớn -> nhỏ.

**Solution:**

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{4, 1, 7, 2};
    std::sort(v.begin(), v.end(), [](int a, int b) {
        return a > b;
    });

    for (int x : v) {
        std::cout << x << ' ';
    }
}
```

**Step-by-step:** Comparator trả `true` khi `a` nên đứng trước `b`.

**Why this solution:** Lambda ngắn gọn tại chỗ dùng.

**Alternative:** Functor named nếu comparator phức tạp.

**Complexity:** `O(n log n)`.

**Common Mistakes:** Viết comparator không tạo strict weak ordering.

**Better Version:** Dùng `std::greater<>` nếu chỉ cần giảm dần đơn giản.

### Bài 3 — Capture by value

**Problem:** Capture số nguyên by value và in ra.

**Hint:** `[x]`.

**Expected Result:** In snapshot của giá trị tại lúc tạo lambda.

**Solution:**

```cpp
#include <iostream>

int main() {
    int x = 10;
    auto show = [x]() {
        std::cout << x << '\n';
    };

    x = 99;
    show();
}
```

**Step-by-step:** Lambda giữ bản sao `10`, không bị ảnh hưởng bởi `x = 99` sau đó.

**Why this solution:** Minh họa snapshot rõ nhất.

**Alternative:** Capture `[=]` nếu cần nhiều biến nhưng nên dùng tiết chế.

**Complexity:** `O(1)`.

**Common Mistakes:** Tưởng sẽ in `99`.

**Better Version:** Dùng tên lambda mô tả intent thay vì `show` khi code thật.

### Bài 4 — Capture by reference

**Problem:** Capture by reference rồi tăng biến gốc.

**Hint:** `[&x]`.

**Expected Result:** Biến ngoài thay đổi thật.

**Solution:**

```cpp
#include <iostream>

int main() {
    int x = 10;
    auto inc = [&x]() {
        ++x;
    };

    inc();
    std::cout << x << '\n';
}
```

**Step-by-step:** Lambda dùng trực tiếp object `x` ngoài scope.

**Why this solution:** Thể hiện hiệu ứng side effect rõ ràng.

**Alternative:** Trả giá trị mới thay vì mutate nếu muốn style function thuần hơn.

**Complexity:** `O(1)`.

**Common Mistakes:** Giữ lambda quá lâu sau khi `x` hết lifetime.

**Better Version:** Bao side effect trong scope nhỏ và vòng đời rõ.

### Bài 5 — Generic lambda

**Problem:** Viết generic lambda in giá trị bất kỳ.

**Hint:** `const auto&`.

**Expected Result:** Dùng được cho nhiều kiểu.

**Solution:**

```cpp
#include <iostream>
#include <string>

int main() {
    auto print = [](const auto& value) {
        std::cout << value << '\n';
    };

    print(42);
    print(3.14);
    print(std::string{"hello"});
}
```

**Step-by-step:** Mỗi lần gọi, compiler instantiate `operator()` tương ứng.

**Why this solution:** Gọn hơn template function riêng trong utility nhỏ.

**Alternative:** Template function named khi cần reuse qua nhiều file.

**Complexity:** `O(1)` cho mỗi lời gọi.

**Common Mistakes:** Capture object không cần thiết trong generic lambda.

**Better Version:** Thêm constraint/concept ở Phase 8 Bài 4 khi cần giới hạn kiểu.

### Bài 6 — `find_if` với score target

**Problem:** Tìm người chơi có score >= target.

**Hint:** Lambda nhận `const auto& player` hoặc structured binding ngoài vòng lặp thủ công.

**Expected Result:** Tìm đúng phần tử đầu tiên thỏa điều kiện.

**Solution:**

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <utility>
#include <vector>

int main() {
    std::vector<std::pair<std::string, int>> players{{"A", 10}, {"B", 25}, {"C", 18}};
    int target = 20;

    auto it = std::find_if(players.begin(), players.end(), [target](const auto& player) {
        return player.second >= target;
    });

    if (it != players.end()) {
        std::cout << it->first << '\n';
    }
}
```

**Step-by-step:** Capture `target` by value; predicate đọc từng phần tử.

**Why this solution:** An toàn và đủ ngắn.

**Alternative:** Dùng range algorithm ở bài sau.

**Complexity:** `O(n)`.

**Common Mistakes:** Capture `target` by reference khi lambda có thể dùng muộn hơn.

**Better Version:** Tách `struct Player` thay vì dùng `pair` trong code thật.

### Bài 7 — Trả về counter đúng cách

**Problem:** Trả về lambda counter đúng cách.

**Hint:** Capture by value + `mutable`.

**Expected Result:** Mỗi lần gọi tăng trạng thái nội bộ riêng.

**Solution:**

```cpp
#include <functional>

std::function<int()> make_counter() {
    int value = 0;
    return [value]() mutable {
        return ++value;
    };
}
```

**Step-by-step:** Bản sao `value` trở thành field trong lambda object.

**Why this solution:** Tránh dangling reference.

**Alternative:** Trả lambda kiểu `auto` thay vì `std::function` nếu caller không cần type erasure.

**Complexity:** `O(1)`.

**Common Mistakes:** Quên `mutable` rồi không tăng được.

**Better Version:** `auto make_counter()` thường hiệu quả hơn nếu API cho phép.

### Bài 8 — Vector `std::function<void()>`

**Problem:** Tạo một danh sách task in log khác nhau.

**Hint:** Mỗi lambda cùng signature `void()`.

**Expected Result:** Chạy được tất cả task trong vòng lặp.

**Solution:**

```cpp
#include <functional>
#include <iostream>
#include <vector>

int main() {
    std::vector<std::function<void()>> tasks;
    int player_id = 7;

    tasks.push_back([]() {
        std::cout << "startup\n";
    });

    tasks.push_back([player_id]() {
        std::cout << "player id snapshot: " << player_id << '\n';
    });

    tasks.push_back([]() {
        std::cout << "shutdown\n";
    });

    for (const auto& task : tasks) {
        task();
    }
}
```

**Step-by-step:** `std::function<void()>` bọc các lambda khác kiểu concrete nhưng cùng signature.

**Why this solution:** Dễ xây mini event queue.

**Alternative:** Template container đồng kiểu callable không khả thi khi lambda khác kiểu.

**Complexity:** `O(n)` để chạy hết task.

**Common Mistakes:** Capture by reference dữ liệu không còn sống lúc queue chạy.

**Better Version:** Với hot path, cân nhắc container task specialized thay vì `std::function`.

## Debugging Challenge

Đoạn code lỗi:

```cpp
#include <functional>
#include <iostream>

std::function<void()> make_task() {
    std::string message = "hello";
    return [&message]() {
        std::cout << message << '\n';
    };
}
```

Yêu cầu:

1. Chỉ ra bug lifetime.
2. Giải thích vì sao compiler có thể không báo lỗi.
3. Sửa bằng ít nhất 2 cách.
4. Xếp loại bug: logic, runtime, hay UB.
5. Sanitizer nào có thể giúp bắt trường hợp tương tự.

Gợi ý phân tích:

- `message` chết khi `make_task()` kết thúc.
- Lambda giữ reference treo.
- Đây là UB.
- Có thể sửa bằng `[message]` hoặc init-capture `[msg = std::move(message)]`.
- AddressSanitizer đôi khi giúp bắt use-after-scope trong vài build/toolchain, nhưng không đảm bảo mọi trường hợp.

## Quiz

1. Lambda là hàm hay object?
2. Capture by value khác by reference ở chỗ nào?
3. `mutable` sửa object nào?
4. Generic lambda được compile như thế nào ở mức khái niệm?
5. Vì sao `std::function` có thể chậm hơn gọi lambda trực tiếp?
6. Khi nào `std::function` vẫn đáng dùng?
7. Init-capture giải quyết vấn đề gì?
8. Vì sao `[&]` tiện nhưng nguy hiểm?
9. Lambda không capture có thể dùng như comparator STL vì sao?
10. Bug nào hay xảy ra nhất khi trả lambda từ hàm?

## Homework

1. Viết 3 lambda: một không capture, một capture by value, một capture by reference; giải thích lifetime từng biến liên quan.
2. Refactor một đoạn code comparator cũ sang lambda.
3. Viết một factory trả về lambda đếm số lần gọi.
4. Tạo mini task queue dùng `std::vector<std::function<void()>>` và tự phân tích overhead/benefit.

## Điều bạn phải nhớ

- Lambda trong C++ là **object callable**, không phải “ma thuật”.
- Capture quyết định dữ liệu nào được giữ và lifetime risk ở đâu.
- `mutable` chỉ sửa bản sao bên trong lambda object.
- Generic lambda thường là compile-time polymorphism.
- `std::function` hữu ích cho runtime flexibility, nhưng không phải mặc định tối ưu nhất.

## Bài tiếp theo

Bài 3 đi vào **compile-time computation spectrum**: `constexpr`, `consteval`, `constinit` và lúc nào mỗi công cụ thực sự phù hợp.
