# Bài 3 — Compile-time spectrum: `constexpr`, `consteval`, `constinit`

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt được `const`, `constexpr`, `consteval`, `constinit`.
2. Hiểu compile-time computation giúp gì và không giúp gì.
3. Dùng `constexpr` cho hàm/biến/hằng số cấu hình một cách hợp lý.
4. Biết khi nào `consteval` bắt buộc tính ở compile time.
5. Hiểu `constinit` giải quyết vấn đề khởi tạo static storage, không phải “const mạnh hơn”.

## Điều kiện tiên quyết

- Đã học `const`, storage duration, static/global variables.
- Hiểu basic templates và overload.
- Có compiler hỗ trợ C++20 cho `consteval` và `constinit`.

## Khái niệm

Ba từ khóa này cùng nằm trên trục “làm việc sớm hơn”:

```text
runtime  ------------------>  compile time
          constexpr    consteval

static storage safety:
          constinit
```

Nhưng mỗi công cụ có nhiệm vụ khác nhau:

- `constexpr`: **có thể** chạy ở compile time nếu đầu vào cho phép.
- `consteval`: **bắt buộc** phải sinh kết quả ở compile time.
- `constinit`: bảo đảm biến static storage được khởi tạo tĩnh, tránh dynamic initialization mơ hồ.

Đừng gộp tất cả thành “tối ưu”.
Đây trước hết là công cụ về **tính đúng**, **rõ ý định**, và **an toàn khởi tạo**.

## Mental Model

### 1) `constexpr` = khả năng tính sớm

```text
constexpr int square(int x) {
    return x * x;
}

square(4)          -> có thể tính lúc compile
square(user_input) -> chạy lúc runtime
```

Cùng một hàm, hai ngữ cảnh khác nhau.

### 2) `consteval` = compile-time only

```text
consteval int f(int x) { return x * 2; }

f(10)        -> hợp lệ nếu đối số là constant expression
f(runtime_x) -> lỗi compile
```

### 3) `constinit` = đảm bảo khởi tạo biến static storage đúng kiểu

```text
static / global / namespace-scope variable
        │
        ├─ constant initialization  -> an toàn, sớm
        └─ dynamic initialization   -> có thể phụ thuộc thứ tự giữa translation units
```

`constinit` giúp bạn ép compiler kiểm tra “biến này phải được constant-initialized”.

## Cú pháp

### `constexpr` biến và hàm

```cpp
constexpr int kMaxPlayers = 128;

constexpr int square(int x) {
    return x * x;
}
```

### `consteval`

```cpp
consteval int buffer_size(int packets) {
    return packets * 64;
}
```

### `constinit`

```cpp
constinit int g_counter = 0;
```

Lưu ý: `constinit` **không** làm biến thành bất biến.

```cpp
constinit int g_counter = 0;
// sau đó vẫn có thể tăng g_counter ở runtime
```

## Ví dụ 1 — Beginner

**Giải thích ngắn:** `constexpr` phù hợp cho hàm nhỏ có thể dùng cả lúc compile lẫn runtime.

```cpp
#include <iostream>

constexpr int square(int x) {
    return x * x;
}

int main() {
    constexpr int a = square(5);
    int b = 7;

    std::cout << a << '\n';
    std::cout << square(b) << '\n';
}
```

Phân tích:

- `a` được tính ở compile time.
- `b` là biến runtime trên stack của `main`.
- Lời gọi `square(b)` chạy như hàm thường ở runtime.

## Ví dụ 2 — Real World

**Giải thích ngắn:** `consteval` hữu ích khi bạn muốn API cấu hình bắt buộc hợp lệ ngay từ lúc biên dịch.

```cpp
#include <array>

consteval std::size_t packet_buffer_size(std::size_t packets) {
    return packets * 256;
}

int main() {
    std::array<char, packet_buffer_size(4)> buffer{};
}
```

Phân tích:

- Compiler phải biết kích thước mảng tại compile time.
- `consteval` đảm bảo không ai gọi bằng dữ liệu runtime.
- Nếu cố truyền biến runtime vào, code sẽ không compile.

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Rất nhiều người nhầm `constinit` với `const`.

```cpp
constinit int g_connections = 0;

int main() {
    ++g_connections;
}
```

Điều gì sai trong suy nghĩ?

- Nhiều người tưởng `constinit` nghĩa là “không đổi được”.
- Sai. `constinit` chỉ ràng buộc **cách khởi tạo**, không ràng buộc bất biến runtime.

Compiler có bắt lỗi không?

- Không, vì tăng `g_connections` là hợp lệ.

Runtime UB không?

- Không. Đây là hiểu nhầm khái niệm.

## Ví dụ 4 — Professional

**Giải thích ngắn:** `constinit` có giá trị thực ở codebase lớn khi bạn muốn tránh static initialization fiasco kiểu “khởi tạo động giữa nhiều translation unit”.

```cpp
#include <array>
#include <cstddef>

constexpr std::size_t kTableSize = 256;
constinit std::array<int, kTableSize> g_lookup{};

int main() {
    g_lookup[0] = 42;
}
```

Tại sao thực dụng?

- `g_lookup` có static storage duration.
- Nó được zero/constant initialize rõ ràng ngay từ đầu.
- Bạn giảm rủi ro phụ thuộc khởi tạo động bí ẩn ở code đa file.

## Những lỗi thường gặp

1. Dùng `constexpr` rồi tưởng chắc chắn luôn chạy lúc compile time.
2. Dùng `consteval` quá mức làm API cứng nhắc không cần thiết.
3. Nghĩ `constinit` = bất biến.
4. Trộn `const`, `constexpr`, `constinit` như một nhóm tương đương.
5. Dùng compile-time machinery khi không đem lại độ rõ hay an toàn nào.

## Deep Dive

### `const` vs `constexpr`

```cpp
const int x = 10;
constexpr int y = 20;
```

Ở mức beginner/intermediate, nhớ thế này:

- `const`: object không được sửa qua tên đó sau khi khởi tạo.
- `constexpr`: object/hàm hướng tới constant expression, có thể dùng trong ngữ cảnh compile-time.

Một `const` chưa chắc dùng được mọi chỗ cần constant expression.

### `constexpr` function không đồng nghĩa “chỉ compile-time”

Đây là điểm quan trọng nhất của bài.

```cpp
constexpr int add(int a, int b) {
    return a + b;
}
```

- Gọi với constant expression -> compiler có thể tính trước.
- Gọi với dữ liệu nhập từ bàn phím -> chạy runtime.

### `consteval` hữu ích ở đâu?

- Tính mã băm compile-time cho literal cấu hình.
- Tạo ID/bảng tra cứu từ constant input.
- API buộc dữ liệu cấu hình phải có từ lúc build.

Đừng vội lạm dụng `consteval` cho business logic thường ngày.

### `constinit` và static storage duration

Biến `namespace scope`, `global`, `static` local, `static` data member đều là vùng đáng chú ý.

`constinit` đặc biệt hữu ích khi:

- bạn muốn khẳng định biến đó không được rơi vào dynamic initialization bất ngờ
- codebase nhiều file dễ gặp dependency init order khó đoán

## Thực hành

### Level 1 — Basic (~5)

1. Viết `constexpr` hàm nhân hai số.
2. Tạo `constexpr` hằng số `kMaxEnemies`.
3. Viết `consteval` hàm đổi KB -> bytes.
4. Tạo `constinit` biến toàn cục đếm số khung hình bắt đầu ở 0.
5. Thử gọi `consteval` bằng biến runtime và quan sát lỗi.

### Level 2 — Understanding (~5)

1. Vì sao `constexpr` không đồng nghĩa compile-time tuyệt đối?
2. `consteval` khác `constexpr` ở đâu về mặt contract?
3. `constinit` bảo vệ điều gì?
4. Vì sao `constinit` không làm biến thành read-only?
5. Kể một tình huống static/global variable nên dùng `constinit`.

### Level 3 — Application (~3)

1. Viết `constexpr` hàm tính số byte từ số entity và kích thước mỗi entity.
2. Viết `consteval` hàm trả kích thước buffer cố định từ số packet.
3. Tạo một bảng lookup `constinit` đơn giản ở namespace scope.

### Level 4 — Challenge (~2)

1. Thiết kế mini config compile-time cho server: max clients, tick rate, packet buffer size; chọn cái nào là `constexpr`, cái nào có thể là `consteval`, cái nào nên là `constinit`.
2. Viết ví dụ minh họa cùng một `constexpr` function được gọi cả ở compile time và runtime, rồi giải thích từng đường đi.

### Level 5 — Expert Challenge

1. Viết utility `consteval` sinh mask bit từ danh sách tham số constant đơn giản, rồi giải thích vì sao utility này nên/không nên dùng `consteval` trong code production thực tế.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — `constexpr` nhân hai số

**Problem:** Viết `constexpr` hàm nhân hai số.

**Hint:** Hàm thân ngắn, thuần, không side effect.

**Expected Result:** Dùng được cả compile-time và runtime.

**Solution:**

```cpp
constexpr int multiply(int a, int b) {
    return a * b;
}
```

**Step-by-step:** Hàm chỉ tính toán trên tham số, nên hợp cho constant expression.

**Why this solution:** Đơn giản, đúng bản chất `constexpr`.

**Alternative:** Function thường nếu bạn không cần compile-time contexts.

**Complexity:** `O(1)`.

**Common Mistakes:** Tưởng mọi lời gọi đều compile-time.

**Better Version:** Dùng kiểu rộng hơn nếu lo overflow domain thực tế.

### Bài 2 — `kMaxEnemies`

**Problem:** Tạo `constexpr` hằng số `kMaxEnemies`.

**Hint:** Namespace scope hoặc local đều được.

**Expected Result:** Dùng được ở chỗ cần constant expression.

**Solution:**

```cpp
constexpr int kMaxEnemies = 256;
```

**Step-by-step:** Đây là hằng compile-time rõ ý định.

**Why this solution:** Tự mô tả tốt hơn magic number.

**Alternative:** `const int` đôi khi đủ, nhưng `constexpr` rõ hơn khi intended for compile-time use.

**Complexity:** `O(1)`.

**Common Mistakes:** Dùng macro.

**Better Version:** Gom các config liên quan vào namespace `config`.

### Bài 3 — `consteval` KB -> bytes

**Problem:** Viết `consteval` hàm đổi KB sang bytes.

**Hint:** `1024`.

**Expected Result:** Chỉ nhận đầu vào compile-time.

**Solution:**

```cpp
consteval std::size_t kb_to_bytes(std::size_t kb) {
    return kb * 1024;
}
```

**Step-by-step:** Contract của hàm yêu cầu compiler phải evaluate ngay.

**Why this solution:** Rõ ý định compile-time config.

**Alternative:** `constexpr` nếu bạn muốn cho phép cả runtime.

**Complexity:** `O(1)`.

**Common Mistakes:** Gọi bằng biến runtime.

**Better Version:** Thêm check giới hạn nếu bài toán cần.

### Bài 4 — `constinit` global counter

**Problem:** Tạo biến toàn cục đếm số khung hình bắt đầu ở 0.

**Hint:** Namespace scope.

**Expected Result:** Khởi tạo tĩnh an toàn và vẫn tăng được ở runtime.

**Solution:**

```cpp
constinit int g_frame_count = 0;
```

**Step-by-step:** `g_frame_count` có static storage, được constant initialize.

**Why this solution:** Rõ ràng hơn global dynamic init mơ hồ.

**Alternative:** `static int` thường nếu bạn không cần contract rõ.

**Complexity:** `O(1)`.

**Common Mistakes:** Tưởng không tăng được sau này.

**Better Version:** Cân nhắc encapsulate thay vì global mutable state trôi nổi.

### Bài 5 — Gọi `consteval` bằng runtime value

**Problem:** Quan sát lỗi khi truyền runtime value vào `consteval`.

**Hint:** Đọc kỹ compiler diagnostic.

**Expected Result:** Compile error.

**Solution:**

```cpp
#include <cstddef>

consteval std::size_t packet_bytes(std::size_t n) {
    return n * 128;
}

int main() {
    std::size_t runtime_n = 4;
    // auto x = packet_bytes(runtime_n); // lỗi compile
}
```

**Step-by-step:** `runtime_n` chưa biết tại compile time.

**Why this solution:** Minh họa rõ contract cứng của `consteval`.

**Alternative:** Đổi sang `constexpr` nếu cần hỗ trợ runtime.

**Complexity:** `O(1)`.

**Common Mistakes:** Nghĩ compiler sẽ “cố gắng đoán”.

**Better Version:** Viết song song một runtime API nếu workflow cần cả hai chế độ.

### Bài 6 — `constexpr` bytes from entity count

**Problem:** Tính số byte từ số entity và kích thước mỗi entity.

**Hint:** Hàm thuần.

**Expected Result:** Trả tích của hai tham số.

**Solution:**

```cpp
constexpr std::size_t total_bytes(std::size_t count, std::size_t size_each) {
    return count * size_each;
}
```

**Step-by-step:** Có thể dùng ở compile-time config hoặc runtime stats.

**Why this solution:** Linh hoạt đúng tinh thần `constexpr`.

**Alternative:** `consteval` nếu input luôn phải constant.

**Complexity:** `O(1)`.

**Common Mistakes:** Không nghĩ đến overflow domain lớn.

**Better Version:** Thêm validation hoặc kiểu rộng tùy ngữ cảnh production.

### Bài 7 — `consteval` packet buffer

**Problem:** Trả kích thước buffer cố định từ số packet.

**Hint:** Nhân với packet size cố định.

**Expected Result:** Dùng được trong `std::array` size.

**Solution:**

```cpp
consteval std::size_t packet_buffer_size(std::size_t packets) {
    return packets * 256;
}
```

**Step-by-step:** Kích thước buffer compile-time rõ ràng.

**Why this solution:** Không cho caller “lỡ” đưa runtime value.

**Alternative:** `constexpr` nếu API cần linh hoạt hơn.

**Complexity:** `O(1)`.

**Common Mistakes:** Đưa `packet_size` biến runtime vào logic này.

**Better Version:** Tách named constants cho `256`.

### Bài 8 — Bảng lookup `constinit`

**Problem:** Tạo bảng lookup ở namespace scope.

**Hint:** Có thể dùng `std::array` zero-initialize.

**Expected Result:** Bảng sẵn sàng từ đầu chương trình.

**Solution:**

```cpp
#include <array>

constinit std::array<int, 8> g_table{};
```

**Step-by-step:** `g_table` có static storage và được khởi tạo tĩnh.

**Why this solution:** Đơn giản, không lệ thuộc init động.

**Alternative:** `constexpr` nếu bảng hoàn toàn bất biến và không cần mutate.

**Complexity:** `O(1)` khởi tạo theo ngữ nghĩa constant init.

**Common Mistakes:** Dùng global mutable state mà không có lý do.

**Better Version:** Bao vào namespace/module cấu hình rõ mục đích.

## Debugging Challenge

Đoạn code lỗi:

```cpp
consteval int make_id(int x) {
    return x * 10;
}

int main() {
    int user_input = 7;
    int id = make_id(user_input);
}
```

Yêu cầu:

1. Giải thích vì sao compile lỗi.
2. Nếu yêu cầu business là “hỗ trợ cả compile-time lẫn runtime”, sửa như thế nào?
3. Nếu yêu cầu là “bắt buộc cấu hình build-time”, giữ `consteval` như thế nào?
4. Phân loại lỗi.
5. Sanitizer có vai trò gì ở đây không?

Phân tích nhanh:

- `user_input` là runtime value.
- `consteval` yêu cầu evaluate ở compile time.
- Đây là compile-time contract violation.
- Sửa bằng `constexpr` nếu cần runtime.
- Sanitizer không liên quan vì lỗi ở giai đoạn biên dịch.

## Quiz

1. `constexpr` khác `const` ở đâu?
2. `constexpr` function có luôn compile-time không?
3. `consteval` phù hợp cho loại API nào?
4. `constinit` giải quyết vấn đề nào với biến static/global?
5. `constinit` có làm biến bất biến không?
6. Khi nào bạn nên tránh lạm dụng `consteval`?
7. Vì sao compile-time computation không phải lúc nào cũng là tối ưu cần thiết?
8. Cái nào trong ba từ khóa này liên quan trực tiếp nhất đến static initialization safety?
9. Một `constexpr` function có thể được dùng ở runtime không?
10. Nếu muốn cấu hình server size compile-time rõ ràng, bạn chọn công cụ nào trước?

## Homework

1. Viết 5 ví dụ ngắn, mỗi ví dụ giải thích vì sao chọn `const`, `constexpr`, `consteval`, hoặc `constinit`.
2. Tự refactor một file config nhỏ: thay magic numbers bằng compile-time constants hợp lý.
3. Viết một bảng global nhỏ với `constinit` rồi ghi chú vì sao nó vẫn mutable.
4. Tạo một ví dụ fail compile với `consteval`, chụp lại diagnostic và tự diễn giải bằng lời của mình.

## Điều bạn phải nhớ

- `constexpr` = có thể compile-time, không phải luôn compile-time.
- `consteval` = bắt buộc compile-time.
- `constinit` = ép static/global variable được constant-initialized.
- `constinit` không có nghĩa là read-only.
- Dùng đúng công cụ để làm rõ contract và tránh bug khởi tạo/lifetime, không phải chỉ để “trông hiện đại”.

## Bài tiếp theo

Bài 4 ghép **Concepts + Ranges** vào cùng một bài recap thực dụng để đọc/viết code C++20 hiện đại tự nhiên hơn.
