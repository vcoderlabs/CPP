# Review Phase 8 — Modern C++ Deep Dive

> Phase 8 · Modern C++ Deep Dive (17/20/23) · Intermediate Checkpoint Gate

## Mục tiêu review

Review này dùng để kiểm tra xem bạn đã thật sự:

- đọc/viết được code C++17/20 hiện đại mà không hoảng vì cú pháp mới
- hiểu lifetime/copy/reference ẩn dưới “syntax sugar”
- dùng lambdas có ý thức về capture và storage
- hiểu compile-time spectrum đủ để chọn đúng công cụ
- đọc được concepts/ranges code thực dụng
- nắm modules và coroutines ở mức practical, không thần tượng hóa

**Không có lời giải trong file này.** Chỉ mở solutions khi bạn yêu cầu riêng sau.

## Intermediate Checkpoint Gate

Theo `ROADMAP.md`, đây là **Intermediate Checkpoint** sau Phase 8.

Rubric áp dụng:

```text
90–100% -> Continue to next phase
75–89%  -> Review flagged weak topics, then continue
60–74%  -> Stop and remediate weak topics before advancing
<60%    -> Repeat the phase
```

Khuyến nghị tự chấm theo 5 nhóm năng lực:

1. Cú pháp hiện đại nhưng không mất mental model (`enum class`, structured bindings, init-statement)
2. Lambda/lifetime/capture
3. Compile-time reasoning (`constexpr`/`consteval`/`constinit`)
4. Concepts/ranges practical use
5. Ecosystem judgment (modules/coroutines practical maturity và usage boundaries)

## Tóm tắt kiến thức

### 1. `enum class`, structured bindings, `if`/`switch` init

- `enum class` cho kiểu domain an toàn hơn enum cũ.
- Structured bindings làm code đọc tốt hơn nhưng mặc định có thể là copy.
- Init-statement giúp biến tạm sống trong scope nhỏ, sát nhu cầu.

### 2. Lambdas

- Lambda là callable object.
- Capture by value vs by reference là quyết định lifetime/ownership logic.
- `mutable` chỉ sửa bản sao capture trong object lambda.
- `std::function` là wrapper runtime linh hoạt nhưng có thể tốn overhead.

### 3. Compile-time spectrum

- `constexpr`: có thể compile-time.
- `consteval`: bắt buộc compile-time.
- `constinit`: đảm bảo constant initialization cho biến static/global.

### 4. Concepts & Ranges

- Concepts đặt contract rõ ở biên API template.
- Views/ranges mô tả pipeline dữ liệu rõ và lazy.
- Lifetime của range gốc vẫn rất quan trọng.

### 5. Modules

- Giải quyết pain của header/include model.
- Đáng học, đáng thử nghiệm, nhưng cần thái độ pilot/verify/toolchain-aware.

### 6. Coroutines

- Coroutine là suspend/resume structured control flow.
- Không đồng nghĩa thread.
- Generator là ví dụ tối thiểu tốt để hiểu frame/promise/handle/RAII.

## Mental models cần nhớ

### `enum class`

```text
enum class = domain type riêng
không phải int có nhãn đẹp
```

### Structured bindings

```text
auto [a, b]   -> thường là copy
auto& [a, b]  -> alias/reference tới object gốc
```

### Lambda capture

```text
[x]   -> snapshot/value copy
[&x]  -> dùng object bên ngoài
```

### `constexpr` / `consteval`

```text
constexpr -> maybe compile-time
consteval -> must compile-time
```

### Views

```text
view thường không sở hữu dữ liệu
=> lifetime range gốc rất quan trọng
```

### Coroutine

```text
function thường: chạy hết rồi xong
coroutine: suspend -> giữ state -> resume
```

## Tóm tắt cú pháp quan trọng

```cpp
enum class State : std::uint8_t { Idle, Running };

auto [x, y] = pair_value;
const auto& [id, name] = record;

if (auto it = map.find(key); it != map.end()) {
    // ...
}

switch (auto state = read_state(); state) {
    case State::Idle:
        break;
    case State::Running:
        break;
}

auto f = [x, &y](int z) { return x + y + z; };
auto g = [](const auto& value) { return value; };

constexpr int square(int x) { return x * x; }
consteval int bytes(int n) { return n * 256; }
constinit int g_counter = 0;

template <std::ranges::input_range R>
requires std::integral<std::ranges::range_value_t<R>>
auto process(R&& range) {
    return std::forward<R>(range)
         | std::views::filter([](auto x) { return x % 2 == 0; });
}

export module math;
import math;

co_yield 42;
co_return;
```

## Những lỗi hay gặp nhất

1. Tưởng structured binding mặc định là reference.
2. Trả lambda capture-by-reference ra ngoài scope tạo nó.
3. Nhầm `constinit` với `const`.
4. Trả view bám vào container local đã chết.
5. Nghĩ modules đã production-ready như nhau trên mọi toolchain.
6. Nghĩ coroutines = multithreading.
7. Quên quản lý lifetime/cleanup của coroutine handle khi tự viết wrapper.

## 20 câu hỏi khái niệm

1. Vì sao `enum class` an toàn hơn enum cũ cho public API?
2. Khi nào bạn chọn `enum class : std::uint8_t` thay vì không chỉ rõ underlying type?
3. `auto [a, b] = p;` khác gì `auto& [a, b] = p;`?
4. Vì sao `if (auto it = map.find(k); it != map.end())` tốt hơn khai báo iterator sớm hơn mức cần thiết?
5. Lambda trong C++ thực chất gần với khái niệm gì ở mức compiler?
6. Khi nào capture by value tốt hơn capture by reference?
7. `mutable` sửa object nào trong lambda?
8. Vì sao `std::function` có thể tiện nhưng không luôn là lựa chọn tốt nhất?
9. `constexpr` khác `consteval` ở điểm contract nào?
10. `constinit` bảo vệ kiểu bug gì ở static/global state?
11. Tại sao một `constexpr` function vẫn có thể chạy ở runtime?
12. Concepts cải thiện trải nghiệm đọc lỗi template như thế nào?
13. View khác container ở điểm nào về ownership?
14. Vì sao views thường kéo theo câu hỏi lifetime?
15. Khi nào loop thường tốt hơn ranges pipeline?
16. Modules giải quyết pain nào của `#include` model?
17. Vì sao support của compiler chưa đủ, mà build system/IDE cũng phải được tính tới khi quyết định dùng modules?
18. Coroutine khác function thường ở đâu về state/lifetime?
19. Vì sao coroutine không đồng nghĩa thread?
20. Tại sao hiểu generator coroutine tối thiểu lại giúp bạn dùng framework async tốt hơn sau này?

## 10 bài coding

1. Viết `enum class ConnectionState` cho một server mini và hàm `to_string`.
2. Viết chương trình duyệt `std::map<int, std::string>` bằng structured bindings và in `id => name`.
3. Viết hàm lookup session bằng `if` init-statement.
4. Viết lambda comparator để sort vector `std::pair<std::string, int>` theo điểm giảm dần.
5. Viết factory trả về lambda counter đúng cách, không bị dangling reference.
6. Viết `constexpr` hàm tính số byte từ số entity và size mỗi entity, rồi dùng cả ở compile-time lẫn runtime.
7. Viết `consteval` hàm sinh packet buffer size và dùng trong `std::array`.
8. Viết một concept giới hạn kiểu số nguyên, rồi dùng nó cho hàm cộng/tổng.
9. Viết pipeline ranges: lọc số dương chẵn rồi nhân 3.
10. Viết generator coroutine tối thiểu sinh các số từ `1` đến `n` (có thể bắt đầu từ mẫu đã học).

## 5 bài debugging

1. Structured binding bug: dùng `auto [a, b]` rồi tưởng sửa được object gốc.
2. Lambda lifetime bug: trả lambda capture-by-reference tới biến local.
3. `consteval` bug: gọi bằng runtime value rồi không hiểu vì sao compile fail.
4. Ranges lifetime bug: trả view dựa trên container local trong hàm.
5. Coroutine wrapper bug: quên `destroy()` trong destructor.

## 3 bài challenge

1. Refactor một đoạn code cũ dùng `.first/.second`, comparator object, và lookup thủ công sang style C++17/20 hiện đại hơn; sau đó giải thích từng thay đổi có giúp correctness/readability/lifetime hay chỉ là cosmetic.
2. Thiết kế một internal utility library nhỏ và viết memo nên/không nên pilot modules trên toolchain Windows/macOS/Linux của bạn.
3. Viết một mini data pipeline vừa dùng concept constraint vừa dùng ranges, rồi so sánh với phiên bản loop thường về readability, debug-ability, và lifetime risk.

## Final Test

### Phần A — Lý thuyết ngắn

1. Giải thích sự khác nhau giữa `constexpr`, `consteval`, và `constinit` chỉ trong 6–10 dòng.
2. Giải thích tại sao `std::function` không nên mặc định thay thế mọi lambda/functor trong hot path.
3. Giải thích vì sao views/ranges buộc bạn nghĩ về lifetime dù code nhìn rất “sạch”.
4. Giải thích thái độ thực dụng đúng với modules ở thời điểm ecosystem hiện nay.
5. Giải thích coroutine giải quyết bài toán gì tốt hơn callback/state-machine viết tay.

### Phần B — Code reading

Đọc và giải thích bug/risk/lifetime của đoạn code sau:

```cpp
#include <functional>
#include <ranges>
#include <vector>

std::function<int()> make_bad() {
    int base = 10;
    return [&base]() {
        return base + 1;
    };
}

auto bad_view() {
    std::vector<int> values{1, 2, 3, 4};
    return values | std::views::filter([](int x) { return x % 2 == 0; });
}
```

Yêu cầu:

- Chỉ ra ít nhất 2 lỗi/rủi ro độc lập.
- Phân loại compile-time / runtime / UB / resource bug.
- Sửa lại theo hướng an toàn hơn.

### Phần C — Coding practical

Viết chương trình nhỏ gồm 3 phần:

1. `enum class PacketType` + `switch` dispatch.
2. Một lambda/algorithm xử lý danh sách packet size.
3. Một `constexpr` utility dùng để tính một hằng số cấu hình.

Yêu cầu thêm:

- Dùng ít nhất một `if` init-statement hoặc structured binding.
- Viết 3–5 dòng giải thích về copy/reference/lifetime của những biến quan trọng nhất.

### Phần D — Intermediate Gate reflection

Tự trả lời:

1. Tôi có thể tự tin đọc code C++20 hiện đại đến mức nào?
2. Tôi còn yếu nhất ở phần nào: syntax, lambda lifetime, compile-time reasoning, ranges lifetime, modules judgment, hay coroutine mental model?
3. Tôi cần ôn lại bài nào trước khi vào Concurrency & Parallelism?

## Điều kiện qua gate

Bạn chỉ nên sang Phase 9 khi:

- hiểu chắc lambda capture/lifetime
- không nhầm `constexpr`/`consteval`/`constinit`
- không còn mơ hồ về ownership/lifetime của views
- hiểu coroutine không phải thread
- có thái độ thực dụng với modules/tooling

Nếu tự chấm dưới 75%, hãy quay lại các bài yếu trước khi học concurrency. Phase 9 sẽ làm mọi lỗi lifetime và reasoning trở nên đắt giá hơn nhiều.
