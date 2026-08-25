# Bài 4 — Concepts & Ranges recap: ghép constraint + pipeline vào code thực dụng

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Ôn lại `concept` như một cách viết constraint dễ đọc hơn SFINAE.
2. Ôn lại `ranges`/`views` như pipeline thao tác dữ liệu lười (lazy).
3. Kết hợp được concepts và ranges trong cùng một API.
4. Hiểu lợi ích thực dụng và các giới hạn phổ biến khi debug/readability/performance.
5. Đọc code C++20 hiện đại bớt “choáng” khi thấy `requires`, `views::filter`, `views::transform` đứng chung.

## Điều kiện tiên quyết

- Đã học Phase 4 về algorithms/ranges intro.
- Đã học Phase 7 về concepts cơ bản.
- Hiểu templates, `auto`, lambda, STL containers.

## Khái niệm

Ở Phase 7, bạn đã biết:

- Concepts giúp nói rõ “kiểu này phải hỗ trợ cái gì”.
- Ranges giúp nói rõ “dòng dữ liệu này được biến đổi ra sao”.

Bài này ghép hai thứ lại:

```text
Concepts  -> ràng buộc API đầu vào hợp lệ
Ranges    -> diễn tả luồng xử lý dữ liệu bên trong rõ hơn
```

Một API hiện đại thường trông như sau:

```cpp
template <std::ranges::input_range R>
auto process(R&& range) {
    return range
         | std::views::filter(...)
         | std::views::transform(...);
}
```

Điểm mấu chốt:

- concept làm compile error dễ đọc hơn
- ranges làm intent xử lý collection rõ hơn vòng lặp thủ công
- không có nghĩa mọi chỗ đều phải dùng pipeline

## Mental Model

### 1) Concepts = cửa kiểm tra ở biên API

```text
caller ---> [ concept check ] ---> function body
              fail here?      -> compile error rõ hơn
```

### 2) Ranges = ống xử lý dữ liệu

```text
vector<int>
   │
   ├─ filter (giữ phần tử hợp lệ)
   │
   ├─ transform (biến đổi)
   │
   └─ consume / materialize / iterate
```

### 3) Views thường lazy

```text
view không nhất thiết tạo container mới ngay
nó mô tả cách nhìn/chảy của dữ liệu gốc
```

Điều đó tốt cho hiệu năng và composition, nhưng cũng nghĩa là:

- lifetime của range gốc vẫn quan trọng
- debug từng bước có thể khó hơn loop tay

## Cú pháp

### Concept đơn giản

```cpp
#include <concepts>

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;
```

### Function constrained

```cpp
template <Number T>
T add(T a, T b) {
    return a + b;
}
```

### Ranges pipeline

```cpp
#include <ranges>
#include <vector>

auto result = values
            | std::views::filter([](int x) { return x % 2 == 0; })
            | std::views::transform([](int x) { return x * 10; });
```

## Ví dụ 1 — Beginner

**Giải thích ngắn:** Bắt đầu bằng một concept rất nhỏ để giới hạn hàm cộng chỉ nhận số.

```cpp
#include <concepts>

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T>
T add(T a, T b) {
    return a + b;
}
```

Phân tích:

- Nếu caller truyền kiểu không phải số, lỗi xảy ra ngay ở tầng constraint.
- Intent của API rõ hơn template trần.
- Không tạo object mới ngoài tham số/hàm bình thường.

## Ví dụ 2 — Real World

**Giải thích ngắn:** Ranges làm việc lọc rồi nhân điểm rất tự nhiên cho pipeline game/server data.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> scores{5, 20, 7, 30, 12};

    auto boosted = scores
                 | std::views::filter([](int s) { return s >= 10; })
                 | std::views::transform([](int s) { return s * 2; });

    for (int s : boosted) {
        std::cout << s << ' ';
    }
    std::cout << '\n';
}
```

Phân tích:

- `scores` là vector thật trên stack, dữ liệu động trong heap.
- `boosted` thường là một view object nhỏ trên stack, tham chiếu logic tới dữ liệu nguồn.
- Phần tử chỉ được lọc/biến đổi khi vòng `for` tiêu thụ chúng.

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Một lỗi phổ biến là trả view trỏ vào dữ liệu cục bộ đã chết.

```cpp
#include <ranges>
#include <vector>

auto bad_view() {
    std::vector<int> values{1, 2, 3, 4};
    return values | std::views::filter([](int x) { return x % 2 == 0; });
}
```

Điều gì sai?

- `values` là biến cục bộ của hàm.
- Hàm trả về thì `values` chết.
- View trả ra vẫn phụ thuộc dữ liệu gốc đã chết.

Compiler có bắt lỗi không?

- Có thể không, tùy tình huống và constraints.

Runtime UB không?

- Có thể dẫn tới dangling/lifetime bug rất nguy hiểm.

Cách đúng:

- Trả container vật hóa (materialized) thật.
- Hoặc truyền range từ ngoài vào thay vì tạo local rồi trả view dựa lên nó.

## Ví dụ 4 — Professional

**Giải thích ngắn:** Concepts + ranges rất hợp để định nghĩa utility generic nhưng vẫn đọc được.

```cpp
#include <concepts>
#include <iostream>
#include <ranges>
#include <vector>

template <std::ranges::input_range R>
requires std::integral<std::ranges::range_value_t<R>>
auto even_doubled(R&& range) {
    return std::forward<R>(range)
         | std::views::filter([](auto x) { return x % 2 == 0; })
         | std::views::transform([](auto x) { return x * 2; });
}

int main() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};
    for (int x : even_doubled(values)) {
        std::cout << x << ' ';
    }
}
```

Tại sao hữu ích?

- API nói rõ cần một input range của phần tử integral.
- Bên trong body tập trung vào intent xử lý dữ liệu.
- Caller nhận compile error rõ hơn nếu truyền sai loại dữ liệu.

## Những lỗi thường gặp

1. Dùng concepts/ranges chỉ để “trông ngầu” cho hàm cực đơn giản.
2. Trả view bám vào dữ liệu local đã chết.
3. Quên rằng views thường lazy.
4. Constraint quá rườm rà làm code khó đọc hơn lợi ích thu được.
5. Không materialize khi thật sự cần container kết quả ổn định.

## Deep Dive

### Vì sao concepts tốt hơn lỗi template cũ?

Thay vì một chuỗi lỗi dài từ sâu trong body, bạn có contract gần chữ ký hàm:

```cpp
template <std::ranges::input_range R>
requires std::integral<std::ranges::range_value_t<R>>
```

Điều này không chỉ đẹp. Nó giảm thời gian debug API mismatch.

### Views vs containers

- Container sở hữu dữ liệu.
- View thường không sở hữu dữ liệu, chỉ mô tả cách nhìn/xử lý.

```text
vector<int>      -> owns memory
filter_view      -> usually does not own underlying elements
transform_view   -> usually computes on demand
```

Đây là lý do lifetime rất quan trọng.

### Khi nào không nên dùng ranges?

- Logic có nhiều nhánh side effect phức tạp.
- Team chưa quen, loop thường đọc rõ hơn.
- Bạn cần debug step-by-step rất chi tiết ngay lúc này.
- Pipeline quá dài khiến intent business bị chìm.

Nguyên tắc: ranges là công cụ, không phải tôn giáo.

## Thực hành

### Level 1 — Basic (~5)

1. Viết concept `PositiveNumberLike` hoặc concept số đơn giản hơn bằng `std::integral || std::floating_point`.
2. Viết hàm `multiply_by_two` constrained cho kiểu số.
3. Tạo vector số nguyên và lọc số chẵn bằng `views::filter`.
4. Thêm `views::transform` để nhân đôi các số chẵn.
5. In pipeline kết quả bằng range-based for.

### Level 2 — Understanding (~5)

1. Khác nhau giữa container và view là gì?
2. Vì sao views thường liên quan chặt tới lifetime của dữ liệu gốc?
3. Concepts giúp thông báo lỗi tốt hơn ở đâu?
4. Vì sao lazy evaluation vừa tốt vừa nguy hiểm?
5. Kể một trường hợp loop thường tốt hơn ranges.

### Level 3 — Application (~3)

1. Viết hàm nhận một range số nguyên và in các giá trị > 100 sau khi chia đôi.
2. Viết utility constrained chỉ nhận range phần tử integral rồi tính tổng số chẵn.
3. Viết pipeline xử lý danh sách điểm: lọc score hợp lệ, transform thành grade bucket đơn giản.

### Level 4 — Challenge (~2)

1. Viết hàm trả về container `std::vector<int>` materialized từ một pipeline ranges và giải thích vì sao bạn chọn trả container thay vì view.
2. Thiết kế API `active_player_ids(...)` bằng concepts + ranges cho danh sách session giả lập.

### Level 5 — Expert Challenge

1. Viết hai phiên bản của cùng một tác vụ: một bằng loop thường, một bằng ranges pipeline; so sánh readability, lifetime risk, debug-ability, và khả năng code review.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — Concept số đơn giản

**Problem:** Viết concept giới hạn kiểu số.

**Hint:** Dùng `<concepts>`.

**Expected Result:** Hợp lệ cho integral và floating-point.

**Solution:**

```cpp
#include <concepts>

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;
```

**Step-by-step:** Kết hợp hai standard concept có sẵn.

**Why this solution:** Gọn và đủ rõ.

**Alternative:** Tách `IntegralNumber` và `FloatingNumber` riêng.

**Complexity:** `O(1)` ở mức compile-time checking concept.

**Common Mistakes:** Quên include `<concepts>`.

**Better Version:** Đặt tên concept sát domain hơn nếu API đặc thù.

### Bài 2 — `multiply_by_two`

**Problem:** Viết hàm constrained cho kiểu số.

**Hint:** `template <Number T>`.

**Expected Result:** Nhân đôi giá trị số.

**Solution:**

```cpp
template <Number T>
T multiply_by_two(T value) {
    return value * 2;
}
```

**Step-by-step:** Constraint chặn kiểu không hỗ trợ phép nhân mong muốn.

**Why this solution:** Chữ ký hàm tự mô tả rõ.

**Alternative:** `requires Number<T>` sau chữ ký.

**Complexity:** `O(1)`.

**Common Mistakes:** Dùng template unconstrained rồi đợi lỗi sâu trong body.

**Better Version:** Constraint sát hơn nếu chỉ muốn integral.

### Bài 3 — Lọc số chẵn

**Problem:** Tạo `views::filter` cho số chẵn.

**Hint:** `x % 2 == 0`.

**Expected Result:** Chỉ còn số chẵn khi iterate.

**Solution:**

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};
    auto even = values | std::views::filter([](int x) { return x % 2 == 0; });

    for (int x : even) {
        std::cout << x << ' ';
    }
}
```

**Step-by-step:** View chưa tạo vector mới, chỉ lọc khi tiêu thụ.

**Why this solution:** Thấy rõ bản chất lazy.

**Alternative:** `std::copy_if` vào vector mới.

**Complexity:** `O(n)` khi iterate qua kết quả.

**Common Mistakes:** Tưởng `even` đã là vector thật.

**Better Version:** Dùng tên `even_view` cho rõ intent.

### Bài 4 — Nhân đôi số chẵn

**Problem:** Thêm `transform` sau `filter`.

**Hint:** Pipeline hai bước.

**Expected Result:** Các số chẵn sau khi nhân đôi.

**Solution:**

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};
    auto result = values
                | std::views::filter([](int x) { return x % 2 == 0; })
                | std::views::transform([](int x) { return x * 2; });

    for (int x : result) {
        std::cout << x << ' ';
    }
}
```

**Step-by-step:** Lọc trước, biến đổi sau.

**Why this solution:** Pipeline đọc như mô tả dữ liệu.

**Alternative:** Loop thường với `if` + `push_back`.

**Complexity:** `O(n)`.

**Common Mistakes:** Nhầm thứ tự filter/transform ảnh hưởng logic.

**Better Version:** Tách lambda named nếu business rule phức tạp.

### Bài 5 — In pipeline

**Problem:** In kết quả bằng range-based for.

**Hint:** Range-based for tiêu thụ view rất tự nhiên.

**Expected Result:** In ra đúng chuỗi phần tử.

**Solution:**

```cpp
for (int x : result) {
    std::cout << x << ' ';
}
```

**Step-by-step:** Mỗi iteration yêu cầu view sinh phần tử kế tiếp theo logic pipeline.

**Why this solution:** Đơn giản nhất để consume.

**Alternative:** Materialize sang vector nếu cần giữ kết quả ổn định lâu dài.

**Complexity:** `O(n)`.

**Common Mistakes:** Muốn truy cập random-access như vector mà view không cung cấp.

**Better Version:** Rõ tên `result_view` để tránh nhầm container.

### Bài 6 — Range số > 100 sau khi chia đôi

**Problem:** Nhận range số nguyên, in phần tử > 100 sau khi chia đôi.

**Hint:** `filter` có thể sau `transform` tùy ý nghĩa logic.

**Expected Result:** Chỉ in giá trị sau xử lý thỏa điều kiện.

**Solution:**

```cpp
#include <iostream>
#include <ranges>

template <std::ranges::input_range R>
requires std::integral<std::ranges::range_value_t<R>>
void print_halved_over_100(R&& range) {
    auto view = std::forward<R>(range)
              | std::views::transform([](auto x) { return x / 2; })
              | std::views::filter([](auto x) { return x > 100; });

    for (auto x : view) {
        std::cout << x << ' ';
    }
}
```

**Step-by-step:** Constraint đảm bảo phần tử hỗ trợ chia nguyên; pipeline mô tả xử lý rõ.

**Why this solution:** Kết hợp concepts + ranges thực dụng.

**Alternative:** Loop thường khi team chưa quen.

**Complexity:** `O(n)`.

**Common Mistakes:** Trả view dựa trên temporary range ngắn hạn.

**Better Version:** Tài liệu hóa lifetime expectation của `range` nếu API public.

### Bài 7 — Tổng số chẵn

**Problem:** Tính tổng số chẵn từ range integral.

**Hint:** Có thể loop trên filtered view.

**Expected Result:** Tổng chính xác.

**Solution:**

```cpp
#include <ranges>

template <std::ranges::input_range R>
requires std::integral<std::ranges::range_value_t<R>>
auto sum_even(R&& range) {
    auto even = std::forward<R>(range)
              | std::views::filter([](auto x) { return x % 2 == 0; });

    std::ranges::range_value_t<R> total{};
    for (auto x : even) {
        total += x;
    }
    return total;
}
```

**Step-by-step:** Constraint chặn kiểu không phù hợp, view lọc phần tử, loop cộng dồn.

**Why this solution:** Không ép ranges vào cả phép reduce nếu chưa cần.

**Alternative:** `std::accumulate` sau khi materialize hoặc dùng loop thường hoàn toàn.

**Complexity:** `O(n)`.

**Common Mistakes:** Dùng value type không zero-initialize.

**Better Version:** Với domain lớn, cân nhắc kiểu accumulator rộng hơn.

## Debugging Challenge

Đoạn code lỗi:

```cpp
#include <ranges>
#include <vector>

auto make_view() {
    std::vector<int> values{1, 2, 3, 4, 5};
    return values | std::views::transform([](int x) { return x * 10; });
}
```

Yêu cầu:

1. Tìm bug lifetime.
2. Nói vì sao code có thể vẫn compile.
3. Sửa bằng ít nhất 2 cách.
4. Phân loại bug.
5. Sanitizer có thể giúp gì?

Phân tích nhanh:

- View phụ thuộc `values` đã chết.
- Đây là bug lifetime/UB tiềm ẩn.
- Sửa bằng trả `std::vector<int>` đã materialize, hoặc nhận range từ caller.
- AddressSanitizer đôi khi giúp bắt use-after-scope/invalid access, nhưng không đảm bảo mọi tình huống lazy-view.

## Quiz

1. Concept giúp gì cho API template?
2. Range khác iterator pair cũ ở điểm nào về expressiveness?
3. View thường sở hữu dữ liệu không?
4. Vì sao lazy evaluation đáng quan tâm?
5. Khi nào trả container tốt hơn trả view?
6. Vì sao concepts + ranges thường đi chung tốt với nhau?
7. Constraint nào trong ví dụ professional chặn kiểu không phải integral?
8. Bug phổ biến nhất khi mới dùng views là gì?
9. Ranges có luôn nhanh hơn loop thường không?
10. Khi code review, bạn nên cảnh giác điểm gì ở pipeline quá dài?

## Homework

1. Viết lại một thuật toán loop cũ của bạn sang ranges pipeline.
2. Viết thêm phiên bản loop thường của cùng bài toán và tự so sánh.
3. Tạo một concept nhỏ cho domain riêng của bạn thay vì concept số tổng quát.
4. Cố tình tạo một view dangling trong project test nhỏ, rồi tự giải thích tại sao nó nguy hiểm.

## Điều bạn phải nhớ

- Concepts làm API template rõ contract hơn.
- Ranges làm luồng xử lý dữ liệu rõ hơn khi dùng đúng chỗ.
- Views thường lazy và thường không sở hữu dữ liệu gốc.
- Lifetime là rủi ro lớn nhất khi mới dùng ranges.
- Đừng biến mọi loop thành pipeline nếu readability giảm.

## Bài tiếp theo

Bài 5 nói về **Modules**: chúng giải quyết vấn đề gì của headers, và tại sao ecosystem hiện tại vẫn cần thái độ thực dụng thay vì “all-in ngay”.
