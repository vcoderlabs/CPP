# Bài 6 — Coroutines: bài toán được giải quyết và generator tối thiểu ở mức practical

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu coroutine giải quyết loại bài toán nào tốt hơn callback/state-machine viết tay.
2. Nhìn được mental model “hàm có thể tạm dừng rồi tiếp tục” mà không thần bí hóa nó.
3. Đọc được một ví dụ generator coroutine tối thiểu dùng `co_yield`.
4. Hiểu coroutine liên quan thế nào đến frame, promise type, và lifetime ở mức vừa đủ.
5. Biết vì sao coroutine là feature mạnh nhưng practical production cần thư viện/framework đi kèm.

## Điều kiện tiên quyết

- Đã học RAII, move semantics, lambdas, basic templates.
- Hiểu function call stack và lifetime cơ bản.
- Có compiler hỗ trợ C++20 coroutines.

## Khái niệm

Coroutine hữu ích khi bạn muốn code trông tuần tự nhưng thực chất **tạm dừng và tiếp tục** theo từng bước.

Các bài toán hay gặp:

- generator sinh dần nhiều giá trị
- async I/O flow
- state machine có nhiều điểm chờ
- pipeline incremental không muốn giữ callback hell

Bài này chỉ tập trung vào loại nhỏ nhất, dễ hiểu nhất:

```text
generator<int>
co_yield 1
co_yield 2
co_yield 3
```

## Mental Model

### 1) Function thường

```text
call function
  -> chạy từ đầu tới cuối
  -> return
  -> stack frame biến mất
```

### 2) Coroutine

```text
call coroutine
  -> tạo coroutine frame
  -> chạy tới điểm suspend / co_yield
  -> tạm dừng, giữ state lại
  -> resume sau đó
  -> cuối cùng hoàn tất và giải phóng frame
```

### 3) Coroutine frame

Hãy tưởng tượng compiler tách function thành một state machine ngầm:

```text
state 0: start
state 1: after first co_yield
state 2: after second co_yield
state 3: done
```

Dữ liệu cần sống qua các lần tạm dừng sẽ được giữ trong coroutine frame, không còn đơn giản là stack frame của lời gọi hàm bình thường.

## Cú pháp

Từ khóa quan trọng:

- `co_return`
- `co_yield`
- `co_await`

Bài này dùng `co_yield` cho generator.

Một coroutine tối thiểu cần:

- kiểu trả về tùy biến
- `promise_type`
- `std::coroutine_handle`
- logic resume/destroy

## Ví dụ 1 — Beginner

**Giải thích ngắn:** Trước khi xem code, hãy nhìn ý tưởng: thay vì trả cả container, generator cho bạn từng giá trị một theo lượt.

```text
normal function:
  build vector {1,2,3,4,5}
  return cả vector

generator coroutine:
  yield 1
  yield 2
  yield 3
  ...
```

Điều này có thể tiết kiệm bộ nhớ và mô tả luồng dữ liệu tự nhiên hơn trong vài bài toán.

## Ví dụ 2 — Real World

**Giải thích ngắn:** Đây là generator coroutine tối thiểu ở mức học thuật-thực dụng. Mục tiêu là hiểu cơ chế, không phải nhớ từng dòng by heart.

```cpp
#include <coroutine>
#include <exception>
#include <iostream>

struct Generator {
    struct promise_type {
        int current_value{};

        Generator get_return_object() {
            return Generator{
                std::coroutine_handle<promise_type>::from_promise(*this)
            };
        }

        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(int value) {
            current_value = value;
            return {};
        }
        void return_void() {}
        void unhandled_exception() { throw; }
    };

    std::coroutine_handle<promise_type> handle;

    explicit Generator(std::coroutine_handle<promise_type> h) : handle(h) {}
    Generator(const Generator&) = delete;
    Generator(Generator&& other) noexcept : handle(other.handle) {
        other.handle = nullptr;
    }
    ~Generator() {
        if (handle) {
            handle.destroy();
        }
    }

    bool next() {
        if (!handle || handle.done()) {
            return false;
        }
        handle.resume();
        return !handle.done();
    }

    int value() const {
        return handle.promise().current_value;
    }
};

Generator count_to_three() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}

int main() {
    auto gen = count_to_three();
    while (gen.next()) {
        std::cout << gen.value() << '\n';
    }
}
```

Phân tích mức practical:

- `count_to_three()` không chạy xong ngay như function thường.
- Nó tạo coroutine state; `co_yield` đặt `current_value` rồi suspend.
- `gen.next()` resume coroutine từng bước.
- Destructor của `Generator` gọi `destroy()` -> RAII cho coroutine frame.

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Sai lầm nguy hiểm là quên giải phóng coroutine handle.

Ý tưởng sai:

```cpp
struct BadGenerator {
    std::coroutine_handle<promise_type> handle;
    ~BadGenerator() {
        // quên handle.destroy();
    }
};
```

Điều gì sai?

- Coroutine frame thường được quản lý qua handle.
- Nếu không `destroy()`, bạn có thể leak tài nguyên/bộ nhớ mà frame giữ.

Compiler có bắt lỗi không?

- Không.

Runtime UB không?

- Thường không phải UB ngay lập tức, nhưng là resource leak nghiêm trọng.

Bài học:

```text
coroutine handle cũng là resource -> phải RAII như tài nguyên khác
```

## Ví dụ 4 — Professional

**Giải thích ngắn:** Trong production, coroutine hiếm khi dùng “trần” như ví dụ học thuật này; chúng thường nằm dưới thư viện async/runtime.

Ví dụ practical mindset:

- Dùng coroutine để biểu diễn flow async đọc packet, parse, xử lý, ghi phản hồi.
- Nhưng bạn thường dựa trên library/runtime đã cung cấp `task`, `awaitable`, scheduler.
- Biết generator tối thiểu giúp bạn không mù mờ trước magic của framework.

Nói cách khác:

```text
học coroutine trần để hiểu cơ chế
production thường dùng abstraction cao hơn để đỡ tự viết plumbing
```

## Những lỗi thường gặp

1. Nghĩ coroutine tự động = multithreading. Không đúng.
2. Quên rằng coroutine frame có lifetime riêng.
3. Quên `destroy()` cho handle khi tự viết wrapper.
4. Tưởng `co_yield`/`co_await` là “function call bình thường”.
5. Lạc quá sâu vào machinery trước khi hiểu bài toán nó giải quyết.

## Deep Dive

### Coroutine không đồng nghĩa thread

Coroutine là cách **tổ chức control flow** và **suspend/resume**.
Nó có thể chạy trên một thread duy nhất.

### `promise_type` là gì ở mức khái niệm?

Hãy nghĩ `promise_type` là object mà compiler dùng để phối hợp với coroutine machinery:

- tạo return object
- xử lý yield
- xử lý suspend đầu/cuối
- xử lý exception

Bạn chưa cần nhớ toàn bộ protocol, nhưng cần hiểu rằng coroutine return type không phải “tự nhiên chạy được”. Nó cần một contract giữa compiler và type đó.

### `initial_suspend` và `final_suspend`

Trong ví dụ:

- `initial_suspend()` quyết định coroutine có bắt đầu chạy ngay không.
- `final_suspend()` quyết định trạng thái suspend ở cuối trước khi destroy.

Đây là vùng thiết kế API/lifetime rất quan trọng trong library thật.

### Cross-platform/toolchain note

Coroutines là C++20 feature mạnh, nhưng practical success phụ thuộc:

- compiler version
- standard library implementation
- build flags (`-std=c++20`, `/std:c++20`)
- framework/runtime bạn đặt lên trên

Trong VS Code, editor chỉ hỗ trợ một phần trải nghiệm; compiler thật mới quyết định code có build/run ổn không.

## Thực hành

### Level 1 — Basic (~5)

1. Đọc generator mẫu và gạch chân nơi `co_yield` xuất hiện.
2. Giải thích `next()` làm gì trong wrapper.
3. Giải thích `value()` đọc dữ liệu từ đâu.
4. Chỉ ra nơi RAII giải phóng coroutine frame.
5. Trả lời: coroutine có đồng nghĩa thread không?

### Level 2 — Understanding (~5)

1. Coroutine khác function thường ở điểm nào về lifetime state?
2. Vì sao coroutine cần frame riêng?
3. `yield_value()` làm gì trong generator mẫu?
4. Vì sao quên `destroy()` là bug thiết kế nghiêm trọng?
5. Vì sao production thường dùng coroutine qua abstraction cao hơn?

### Level 3 — Application (~3)

1. Sửa generator để yield `10, 20, 30`.
2. Viết generator đếm từ `start` đến `end`.
3. Thêm log cho `initial_suspend`, `yield_value`, `final_suspend` để tự quan sát flow.

### Level 4 — Challenge (~2)

1. Viết generator tạo dãy bình phương từ `1` đến `n`.
2. Viết note giải thích vì sao coroutine phù hợp cho stream packet/parser incremental hơn là “trả cả vector lớn một lần”.

### Level 5 — Expert Challenge

1. Thiết kế ý tưởng mini packet stream generator: mỗi lần `next()` sinh packet ID kế tiếp từ dữ liệu nguồn; không cần code async thật, nhưng phải mô tả lifetime, ownership, và nơi coroutine frame giữ state gì.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — `co_yield` ở đâu?

**Problem:** Xác định nơi generator tạm dừng và sinh giá trị.

**Hint:** Tìm `co_yield` trong coroutine body.

**Expected Result:** Hiểu mỗi `co_yield` vừa đặt giá trị vừa suspend.

**Solution:**

```cpp
Generator count_to_three() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}
```

**Step-by-step:** Mỗi `co_yield` chuyển giá trị qua `yield_value`, rồi coroutine tạm dừng.

**Why this solution:** Đây là lõi của generator.

**Alternative:** `co_return` để kết thúc, nhưng không thay vai trò tạo chuỗi giá trị.

**Complexity:** `O(1)` cho mỗi lần yield ở mức ý tưởng.

**Common Mistakes:** Tưởng `co_yield` chỉ là `return` nhiều lần.

**Better Version:** Tự log mỗi lần `yield_value` được gọi để quan sát.

### Bài 2 — `next()` làm gì?

**Problem:** Giải thích wrapper `next()`.

**Hint:** Nhìn `resume()` và `done()`.

**Expected Result:** Thấy nó điều khiển tiến trình coroutine.

**Solution:**

```cpp
bool next() {
    if (!handle || handle.done()) {
        return false;
    }
    handle.resume();
    return !handle.done();
}
```

**Step-by-step:**

1. Kiểm tra handle hợp lệ và chưa xong.
2. Resume coroutine tới điểm suspend kế tiếp.
3. Báo còn dữ liệu hay đã hoàn tất.

**Why this solution:** Đây là API tối thiểu để consumer kéo từng giá trị.

**Alternative:** Iterator-based generator interface ở thư viện hoàn chỉnh hơn.

**Complexity:** `O(1)` mỗi resume ở mức wrapper logic.

**Common Mistakes:** Resume khi handle đã `done()`.

**Better Version:** Tách state machine rõ hơn hoặc cung cấp interface iterator.

### Bài 3 — `value()` đọc từ đâu?

**Problem:** Giải thích `value()`.

**Hint:** `handle.promise().current_value`.

**Expected Result:** Hiểu dữ liệu nằm trong promise/frame.

**Solution:**

```cpp
int value() const {
    return handle.promise().current_value;
}
```

**Step-by-step:** `yield_value` đặt `current_value`; `value()` đọc lại từ promise.

**Why this solution:** Đơn giản, sát cơ chế generator tối thiểu.

**Alternative:** Trả `const int&` nếu phù hợp, nhưng `int` copy là đủ nhỏ và an toàn.

**Complexity:** `O(1)`.

**Common Mistakes:** Gọi `value()` trước khi resume lần đầu mà không xác định contract.

**Better Version:** Tài liệu hóa rõ precondition của `value()`.

### Bài 4 — RAII giải phóng frame

**Problem:** Chỉ ra nơi giải phóng coroutine frame.

**Hint:** Destructor wrapper.

**Expected Result:** Nhận ra handle là resource cần destroy.

**Solution:**

```cpp
~Generator() {
    if (handle) {
        handle.destroy();
    }
}
```

**Step-by-step:** Wrapper sở hữu handle; destructor dọn frame khi object chết.

**Why this solution:** Đúng tinh thần RAII đã học từ Phase 3.

**Alternative:** Smart wrapper/library có ownership semantics chặt hơn.

**Complexity:** `O(1)` ở mức API.

**Common Mistakes:** Quên `destroy()` -> leak frame.

**Better Version:** Thêm move assignment/ownership rule đầy đủ nếu biến thành type production.

### Bài 5 — Coroutine có phải thread không?

**Problem:** Trả lời câu hỏi khái niệm.

**Hint:** Tập trung vào suspend/resume thay vì CPU song song.

**Expected Result:** Khẳng định coroutine != thread.

**Solution:**

```text
Không. Coroutine là cơ chế tổ chức control flow và giữ state qua các điểm tạm dừng.
Nó có thể chạy hoàn toàn trên một thread duy nhất.
```

**Step-by-step:** Thread nói về thực thi đồng thời; coroutine nói về khả năng tạm dừng/tiếp tục có cấu trúc.

**Why this solution:** Tránh hiểu lầm phổ biến nhất.

**Alternative:** So sánh coroutine với state machine thủ công.

**Complexity:** Không áp dụng.

**Common Mistakes:** Đồng nhất coroutine với async multithread.

**Better Version:** Tự viết bảng so sánh thread vs coroutine vs callback.

### Bài 6 — Yield `10, 20, 30`

**Problem:** Sửa generator để sinh `10, 20, 30`.

**Hint:** Đổi body coroutine.

**Expected Result:** `next()`/`value()` cho ra 10, 20, 30.

**Solution:**

```cpp
Generator tens() {
    co_yield 10;
    co_yield 20;
    co_yield 30;
}
```

**Step-by-step:** Mỗi `co_yield` là một điểm suspend riêng.

**Why this solution:** Dễ kiểm tra bằng wrapper hiện có.

**Alternative:** Dùng loop.

**Complexity:** `O(1)` mỗi lần sinh giá trị.

**Common Mistakes:** Quên resume nhiều lần nên chỉ thấy giá trị đầu.

**Better Version:** Thêm generator tham số hóa để tái sử dụng.

### Bài 7 — Generator đếm từ `start` đến `end`

**Problem:** Viết generator tổng quát hơn.

**Hint:** Dùng vòng `for` + `co_yield`.

**Expected Result:** Sinh tuần tự mọi giá trị trong đoạn.

**Solution:**

```cpp
Generator range(int start, int end) {
    for (int i = start; i <= end; ++i) {
        co_yield i;
    }
}
```

**Step-by-step:** Biến `i` và state vòng lặp trở thành một phần state mà coroutine phải giữ qua các lần suspend/resume.

**Why this solution:** Minh họa rõ coroutine frame phải lưu những gì.

**Alternative:** Trả vector nếu dữ liệu nhỏ và không cần incremental.

**Complexity:** `O(1)` mỗi bước, `O(n)` tổng số phần tử.

**Common Mistakes:** Không hiểu vì sao `i` vẫn nhớ giá trị sau mỗi lần resume.

**Better Version:** Thêm validation `start <= end` theo contract mong muốn.

### Bài 8 — Log suspend flow

**Problem:** Thêm log cho `initial_suspend`, `yield_value`, `final_suspend`.

**Hint:** In trong promise methods.

**Expected Result:** Quan sát được lifecycle coroutine.

**Solution:**

```cpp
std::suspend_always initial_suspend() {
    std::cout << "initial_suspend\n";
    return {};
}

std::suspend_always final_suspend() noexcept {
    std::cout << "final_suspend\n";
    return {};
}

std::suspend_always yield_value(int value) {
    std::cout << "yield_value: " << value << '\n';
    current_value = value;
    return {};
}
```

**Step-by-step:** Log giúp biến cơ chế ngầm thành flow quan sát được.

**Why this solution:** Cực tốt cho học coroutine.

**Alternative:** Debugger stepping nếu compiler/tooling hỗ trợ ổn.

**Complexity:** `O(1)` mỗi điểm log.

**Common Mistakes:** Quên include `<iostream>` trong demo log.

**Better Version:** Ghi lại cả `resume` từ wrapper để thấy hai phía caller/coroutine tương tác.

## Debugging Challenge

Đoạn code lỗi ý tưởng:

```cpp
struct Generator {
    std::coroutine_handle<promise_type> handle;
    ~Generator() {}
};
```

Yêu cầu:

1. Chỉ ra tài nguyên nào đang bị quản lý sai.
2. Giải thích vì sao bug này dễ bị bỏ qua khi chương trình nhỏ vẫn “chạy được”.
3. Sửa theo RAII.
4. Phân loại bug.
5. Sanitizer/tool nào có thể giúp phát hiện leak.

Phân tích nhanh:

- `handle` sở hữu quyền truy cập coroutine frame.
- Không `destroy()` -> leak resource/frame.
- Đây là resource-management bug.
- LeakSanitizer/AddressSanitizer (tùy cấu hình) có thể giúp phát hiện memory leak tương tự.

## Quiz

1. Coroutine khác function thường ở điểm nào quan trọng nhất?
2. Coroutine có đồng nghĩa multithreading không?
3. `co_yield` làm gì trong generator?
4. Coroutine frame giữ những gì?
5. Vì sao wrapper destructor cần `destroy()`?
6. `promise_type` có vai trò gì ở mức khái niệm?
7. Vì sao production thường dùng coroutine qua library abstraction?
8. `next()` trong generator mẫu điều khiển cái gì?
9. Khi nào generator tốt hơn trả cả `std::vector`?
10. Rủi ro lớn nhất khi tự viết coroutine wrapper là gì?

## Homework

1. Chép generator mẫu và chú thích từng thành phần bằng lời của bạn.
2. Viết phiên bản `range(start, end)` và test với vài input.
3. Tự vẽ state machine cho `co_yield 1; co_yield 2; co_yield 3;`.
4. Viết một đoạn giải thích ngắn: “Coroutine giúp code tuần tự hóa async/state-machine như thế nào?”

## Điều bạn phải nhớ

- Coroutine = suspend/resume có cấu trúc, không phải tự động có nhiều thread.
- Compiler thường biến coroutine thành state machine + coroutine frame.
- `co_yield` sinh giá trị rồi tạm dừng.
- Coroutine handle là resource, phải quản lý bằng RAII.
- Trong production, thường dùng coroutine thông qua framework/task abstraction thay vì viết plumbing trần.

## Bài tiếp theo

Tiếp theo là `review.md` của Phase 8, nơi bạn phải vượt **Intermediate Checkpoint** trước khi sang Concurrency & Parallelism.
