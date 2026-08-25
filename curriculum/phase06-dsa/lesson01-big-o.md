# Bài 1 — Big-O và phân tích độ phức tạp

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt được `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n^2)`.
2. Biết cách đếm phép toán ở mức đủ dùng cho kỹ sư C++.
3. Hiểu vì sao Big-O bỏ hằng số nhưng không bỏ tư duy cache, cấp phát, branch.
4. Đọc một đoạn code và ước lượng được time complexity, space complexity.
5. Nối được complexity với lựa chọn STL container/algorithm.

## Điều kiện tiên quyết

- Đã học Phase 1–5: biến, vòng lặp, hàm, con trỏ, RAII, STL cơ bản.
- Biết `std::vector`, `std::string`, `std::sort` tồn tại, dù chưa cần biết nội tạng đầy đủ.
- Editor mặc định: **VS Code**.
- Không cần dò máy; ví dụ dùng C++20 chuẩn, chạy được trên **Windows / macOS / Linux**.

## Khái niệm

Big-O là cách mô tả tốc độ tăng chi phí khi kích thước đầu vào `n` tăng lớn.

Ta thường hỏi hai câu:

1. **Time complexity**: số bước chạy tăng ra sao?
2. **Space complexity**: bộ nhớ phụ tăng ra sao?

Big-O không trả lời "mất chính xác bao nhiêu mili giây". Nó trả lời:

- Khi `n` tăng gấp 10, thuật toán phình chi phí kiểu gì?
- Hai cách giải khác nhau sẽ đuối ở quy mô nào?

Ví dụ:

- Duyệt một mảng một lần: `O(n)`.
- Tìm nhị phân trên mảng đã sort: `O(log n)`.
- Hai vòng lặp lồng nhau toàn phần: thường là `O(n^2)`.

Big-O là **upper bound theo tốc độ tăng**. Trong curriculum này, ta dùng nó như công cụ ra quyết định, không phải nghi lễ ký hiệu.

## Mental Model

Hãy tưởng tượng `n` là số hộp phải kiểm tra:

```text
O(1)      : luôn mở đúng 1 hộp
O(log n)  : mỗi lần bỏ nửa số hộp còn lại
O(n)      : mở lần lượt từng hộp
O(n log n): nhiều lần "chia đôi + xử lý"
O(n^2)    : với mỗi hộp, lại duyệt gần hết các hộp khác
```

Sơ đồ tăng trưởng:

```text
n = 8

O(1)      ~ 1
O(log n)  ~ 3
O(n)      ~ 8
O(n log n)~ 24
O(n^2)    ~ 64
```

Điểm quan trọng:

- `8n + 20` và `1000n + 7` đều là `O(n)`.
- Nhưng trong đời thực, hằng số vẫn ảnh hưởng benchmark nhỏ.
- Vì vậy: **Big-O để chọn họ giải pháp**, benchmark để chọn triển khai cuối.

## Syntax

Ta thường ghi complexity ngay cạnh API hoặc comment thiết kế:

```cpp
// push_back amortized O(1)
// insert at front O(n)
// binary_search O(log n)
```

Một hàm C++ không "khai báo Big-O" trong cú pháp ngôn ngữ; đây là tính chất do cách cài đặt tạo ra.

Ví dụ phân tích:

```cpp
int sum_vector(const std::vector<int>& values) {
    int sum = 0;
    for (int value : values) {
        sum += value;
    }
    return sum;
}
```

- `values` là tham chiếu `const`, không copy cả vector.
- Vòng lặp chạy `n` lần với `n = values.size()`.
- Time: `O(n)`, extra space: `O(1)`.

## Ví dụ 1 — Beginner

Tìm phần tử lớn nhất:

```cpp
int max_value(const std::vector<int>& values) {
    int best = values[0];
    for (std::size_t i = 1; i < values.size(); ++i) {
        if (values[i] > best) {
            best = values[i];
        }
    }
    return best;
}
```

Giải thích:

- `best` là biến local sống trên stack frame của hàm.
- Mỗi vòng lặp làm số phép toán gần như hằng số.
- Có `n - 1` vòng lặp.
- Time: `O(n)`, extra space: `O(1)`.

## Ví dụ 2 — Real World

Kiểm tra trùng lặp username:

```cpp
bool has_duplicate_sort(std::vector<std::string> names) {
    std::sort(names.begin(), names.end());
    for (std::size_t i = 1; i < names.size(); ++i) {
        if (names[i] == names[i - 1]) {
            return true;
        }
    }
    return false;
}
```

Phân tích:

- Tham số nhận **by value** nên copy vector đầu vào; đó là chi phí bộ nhớ/thời gian thực.
- `std::sort` thường `O(n log n)`.
- Duyệt sau sort là `O(n)`.
- Tổng vẫn là `O(n log n)`.

Đây là ví dụ nghề nghiệp: complexity lớn nhất thống trị tổng chi phí.

## Ví dụ 3 — Common Mistake

```cpp
bool contains(const std::vector<int>& values, int target) {
    for (int a : values) {
        for (int b : values) {
            if (a == target && b == target) {
                return true;
            }
        }
    }
    return false;
}
```

Sai ở đâu?

- Nhiều người nhìn thấy `return` sớm rồi tưởng `O(n)`.
- Trường hợp xấu nhất vẫn có thể duyệt gần `n * n`.
- Compiler không báo lỗi; đây là lỗi phân tích, không phải lỗi cú pháp.
- Runtime không UB, nhưng chọn sai thuật toán sẽ làm hệ thống chậm rất nhanh.

## Ví dụ 4 — Professional

Hai cách push vào đầu dãy:

```cpp
std::vector<int> v;
v.insert(v.begin(), 42);   // O(n)

std::deque<int> d;
d.push_front(42);          // amortized O(1) / practical O(1)
```

Bài học:

- Complexity gắn với **cấu trúc dữ liệu**, không chỉ với thao tác.
- Cùng là "thêm một phần tử", nhưng chi phí khác nhau rất nhiều.
- Đây là lý do Phase 6 đi từ Big-O sang từng structure cụ thể.

## Common Mistakes

1. Nhầm average case với worst case.
2. Bỏ qua chi phí copy tham số lớn.
3. Nghĩ `O(2n)` khác bản chất với `O(n)`.
4. Nhìn nested loop rồi kết luận vội `O(n^2)` dù inner loop không chạy đủ `n`.
5. Chỉ nhìn Big-O mà quên locality, cấp phát, cache miss.

## Deep Dive

### 1. Quy tắc đếm nhanh

- Câu lệnh đơn: `O(1)`.
- Nối tiếp: cộng complexity, rồi lấy bậc lớn nhất.
- Vòng lặp chạy `n` lần: `O(n)`.
- Hai vòng lặp lồng nhau độc lập: nhân lại.
- Chia đôi dữ liệu mỗi bước: `O(log n)`.

### 2. Amortized complexity

`std::vector::push_back` không phải lần nào cũng rẻ như nhau.

- Hầu hết lần thêm: ghi phần tử cuối, gần `O(1)`.
- Một số lần phải reallocate, move/copy toàn bộ phần tử cũ: `O(n)`.
- Trung bình dài hạn: **amortized `O(1)`**.

### 3. Space complexity

- Recursive DFS có thể `O(V)` stack.
- Merge sort cần buffer phụ `O(n)`.
- In-place heap sort là `O(1)` extra space.

### 4. Big-O không thay thế benchmark

Trong game engine/server:

- `O(n)` với memory contiguous có thể thắng `O(log n)` với pointer chasing.
- `std::vector` thường nhanh hơn `std::list` dù `list` có insert giữa danh nghĩa đẹp hơn.

## Practice

### Level 1 — Basic (~5)

1. Một vòng `for` từ `0` đến `n - 1` có complexity gì?
2. Hai câu lệnh độc lập `O(n)` và `O(log n)` ghép nối có complexity gì?
3. `while (n > 1) n /= 2;` có complexity gì?
4. Mảng 2 chiều `n x n` duyệt toàn bộ có complexity gì?
5. Tìm max của vector rỗng cần quan tâm bug gì ngoài complexity?

### Level 2 — Understanding (~5)

1. Giải thích vì sao `std::binary_search` cần dữ liệu đã sort.
2. Vì sao `push_back` của `vector` được gọi là amortized `O(1)`?
3. So sánh `std::set::find` và `std::unordered_set::find` ở mức Big-O.
4. Khi nào `O(n)` thực tế có thể tốt hơn `O(log n)`?
5. Hàm nhận `std::vector<int>` by value ảnh hưởng complexity ra sao?

### Level 3 — Application (~3)

1. Viết hàm kiểm tra trùng lặp theo 2 cách: nested loop và sort rồi quét; ghi complexity.
2. Với bài toán "top 10 điểm cao nhất", vì sao sort toàn bộ đôi khi lãng phí?
3. Chọn container cho hàng đợi xử lý packet: `vector`, `deque`, hay `list`? Giải thích bằng complexity.

### Level 4 — Challenge (~2)

1. Phân tích complexity của hai con trỏ trái/phải chạy vào giữa mảng.
2. Tự nghĩ một ví dụ có nested loop nhưng tổng complexity chỉ `O(n)`.

### Level 5 — Expert Challenge

1. So sánh cost model của `vector`, `deque`, `list` cho workload: đọc tuần tự nhiều, chèn đầu/cuối vừa phải, ít xóa giữa.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

1. Một vòng `for` thường là `O(n)`.
2. `O(n) + O(log n)` rút gọn thành `O(n)`.
3. Chia đôi liên tục là `O(log n)`.
4. Duyệt đủ `n * n` phần tử là `O(n^2)`.
5. Vector rỗng có thể gây đọc ngoài biên nếu truy cập `values[0]`.

Level 3 gợi ý:

- Nested loop: `O(n^2)`.
- Sort rồi quét: `O(n log n)`.
- Queue packet thường hợp `std::deque` hoặc `std::queue` trên `deque`.

Level 4:

- Hai con trỏ hội tụ thường chỉ đi tối đa `n` bước mỗi bên, nên nhiều bài là `O(n)`.
- Nested loop nhưng `j` không reset có thể tổng chỉ `O(n)`.

</details>

## Debugging Challenge

Đoạn code:

```cpp
int sum_pairs(const std::vector<int>& values) {
    int sum = 0;
    for (std::size_t i = 0; i < values.size(); ++i) {
        for (std::size_t j = i + 1; j < values.size(); ++j) {
            sum += values[i] + values[j];
        }
    }
    return sum;
}
```

Yêu cầu:

1. Complexity là gì?
2. Có bug cú pháp không?
3. Có overflow runtime không nếu dữ liệu lớn?
4. Sanitizer nào phát hiện được gì, và cái gì không?

Gợi ý:

- Time là `O(n^2)`.
- Không có UB chắc chắn nếu `int` chưa overflow, nhưng overflow signed có thể là UB.
- UBSan có thể giúp phát hiện signed overflow.

## Quiz

1. Big-O mô tả điều gì khi `n` lớn?
2. `O(n log n)` có luôn chậm hơn `O(n)` trên input nhỏ không?
3. `std::vector::push_back` vì sao không đơn giản chỉ là `O(n)`?
4. Khi nào cần nhìn cả time lẫn space complexity?
5. Tại sao chọn sai container có thể phá hiệu năng dù code "đúng"?

## Homework

1. Tự viết bảng complexity cho: `vector`, `deque`, `list`, `set`, `unordered_set`.
2. Lấy 5 API STL quen thuộc và ghi chú complexity ngay trên notebook học.
3. Trong VS Code, tạo file `big_o_notes.md` tóm tắt 10 quy tắc đếm nhanh.
4. Viết 3 hàm C++ rồi tự phân tích complexity của từng hàm.

## What You Should Remember

- Big-O là mô hình tăng trưởng, không phải số mili giây tuyệt đối.
- Complexity của thao tác phụ thuộc mạnh vào data structure.
- Worst-case, average-case, amortized-case là ba góc nhìn khác nhau.
- Trong C++, phải cộng thêm tư duy memory layout, copy/move, và locality.

## Next Lesson

Bài tiếp theo: `lesson02-dynamic-array.md` — tự xây một dynamic array kiểu `vector`, hiểu reallocation, capacity, move/copy, và vì sao `push_back` chỉ amortized `O(1)`.
