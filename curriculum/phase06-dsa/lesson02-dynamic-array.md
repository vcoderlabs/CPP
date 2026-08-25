# Bài 2 — Dynamic Array: tự xây `vector` thu gọn

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu `size`, `capacity`, contiguous memory là gì.
2. Tự cài được dynamic array tối giản bằng Modern C++.
3. Giải thích được reallocation, copy/move phần tử, invalidation.
4. So sánh bản tự làm với `std::vector`.
5. Ghi đúng complexity của các thao tác chính.

## Điều kiện tiên quyết

- Đã nắm Big-O.
- Biết con trỏ, `new[]`/`delete[]`, constructor/destructor, move semantics.
- Biết vì sao code thật thường ưu tiên Rule of 0 và dùng STL.
- Dùng **VS Code** trên **Windows / macOS / Linux**; ví dụ là C++20 chuẩn.

## Khái niệm

Dynamic array là một mảng nằm trên heap có thể tăng dung lượng theo thời gian.

Ba biến cốt lõi:

- `data_`: con trỏ tới block nhớ liên tục.
- `size_`: số phần tử đang sống.
- `capacity_`: số phần tử block hiện tại chứa được trước khi phải cấp phát lại.

Khi `size_ == capacity_`, thao tác thêm cuối sẽ:

1. Cấp phát block mới lớn hơn.
2. Move/copy phần tử cũ sang block mới.
3. Hủy block cũ.
4. Đặt phần tử mới vào cuối.

Chính bước "thỉnh thoảng đắt đỏ" này tạo ra amortized `O(1)` cho `push_back`.

## Mental Model

```text
Ban đầu:
[ _ _ _ _ ]
size = 0, capacity = 4

Push 10, 20, 30:
[ 10 20 30 _ ]
size = 3, capacity = 4

Push 40:
[ 10 20 30 40 ]
size = 4, capacity = 4

Push 50 -> reallocate:
[ 10 20 30 40 50 _ _ _ ]
size = 5, capacity = 8
```

Điểm quan trọng:

- Phần tử nằm **liền nhau trong bộ nhớ**.
- Điều này tốt cho cache.
- Nhưng chèn đầu/giữa phải dời nhiều phần tử.

## Syntax

Khung lớp tối giản:

```cpp
class IntVector {
public:
    IntVector() = default;
    ~IntVector() { delete[] data_; }

    void push_back(int value);
    int& operator[](std::size_t index) { return data_[index]; }
    const int& operator[](std::size_t index) const { return data_[index]; }

    std::size_t size() const { return size_; }
    std::size_t capacity() const { return capacity_; }

private:
    void grow();

    int* data_ = nullptr;
    std::size_t size_ = 0;
    std::size_t capacity_ = 0;
};
```

Giải thích ngắn:

- `data_` sống trên stack như một con trỏ, nhưng block nhớ nó trỏ tới sống trên heap.
- Destructor giải phóng block heap khi object kết thúc lifetime.
- `operator[]` không kiểm tra biên; truy cập sai là UB.

## Ví dụ 1 — Beginner

Phiên bản `push_back` đơn giản:

```cpp
void IntVector::push_back(int value) {
    if (size_ == capacity_) {
        grow();
    }
    data_[size_] = value;
    ++size_;
}
```

`grow()`:

```cpp
void IntVector::grow() {
    std::size_t new_capacity = (capacity_ == 0) ? 1 : capacity_ * 2;
    int* new_data = new int[new_capacity];

    for (std::size_t i = 0; i < size_; ++i) {
        new_data[i] = data_[i];
    }

    delete[] data_;
    data_ = new_data;
    capacity_ = new_capacity;
}
```

Complexity:

- `operator[]`: `O(1)`
- `push_back`: amortized `O(1)`, worst case `O(n)`
- `grow`: `O(n)`

## Ví dụ 2 — Real World

Phiên bản generic thu gọn:

```cpp
template <typename T>
class SimpleVector {
public:
    void push_back(const T& value);
    void push_back(T&& value);
    // ...
};
```

Khi `T` là `std::string` hay object game nặng:

- Reallocation nên ưu tiên **move** nếu có thể.
- Nếu type không move rẻ, chi phí tăng rõ rệt.
- Đây là chỗ Phase 5 nối trực tiếp vào Phase 6.

STL equivalent:

- Tự làm: để học cơ chế.
- Production: ưu tiên `std::vector<T>`.

## Ví dụ 3 — Common Mistake

```cpp
int& IntVector::back() {
    return data_[size_ - 1];
}
```

Sai ở đâu?

- Nếu `size_ == 0`, biểu thức `size_ - 1` underflow vì `size_t` là unsigned.
- Sau đó truy cập sai bộ nhớ là UB.
- Compiler thường không chặn được.

Thói quen đúng:

- Hoặc assert.
- Hoặc cung cấp API kiểm tra trước.
- Hoặc dùng `at()` ném lỗi ở level cao hơn.

## Ví dụ 4 — Professional

Workload game/server thường ưu tiên `vector` khi:

- Duyệt tuần tự nhiều.
- Thêm cuối nhiều.
- Muốn locality tốt.

Ví dụ entity IDs:

```cpp
std::vector<EntityId> active_entities;
active_entities.push_back(id);
```

Dù `list` có insert giữa rẻ trên giấy, `vector` vẫn thường thắng thực tế nhờ cache và ít cấp phát phân tán.

## STL Equivalent

`std::vector<T>` cung cấp:

- quản lý lifetime chuẩn,
- allocator,
- exception safety tốt hơn,
- iterator,
- `reserve`, `resize`, `emplace_back`,
- hỗ trợ move/copy tinh vi hơn bản demo.

Bạn học bản tự làm để hiểu:

1. vì sao reallocation xảy ra,
2. vì sao iterator/reference có thể invalid,
3. vì sao `reserve()` đôi khi quan trọng.

## Complexity

| Thao tác | Dynamic array | Ghi chú |
|---|---|---|
| Truy cập theo index | `O(1)` | contiguous |
| `push_back` | amortized `O(1)` | đôi lúc reallocate |
| chèn đầu | `O(n)` | phải dời phần tử |
| chèn giữa | `O(n)` | dời đuôi |
| xóa cuối | `O(1)` | chỉ giảm size |
| tìm tuyến tính | `O(n)` | nếu chưa sort |

## Common Mistakes

1. Quên `delete[]`.
2. Copy object chứa raw pointer theo mặc định rồi double free.
3. Nhầm `size` với `capacity`.
4. Giữ con trỏ/reference cũ sau reallocation.
5. Nghĩ `push_back` luôn chính xác `O(1)`.

## Deep Dive

### 1. Invalidation

Sau reallocation:

- `data_` đổi địa chỉ.
- Mọi con trỏ, reference, iterator cũ vào phần tử đều có thể thành dangling.

### 2. `reserve()` vs `resize()`

- `reserve(n)`: tăng capacity, không tạo thêm phần tử logical.
- `resize(n)`: thay đổi `size`; có thể tạo/hủy phần tử.

### 3. Exception safety

Bản demo với `new[]` + copy tay chưa xử lý đầy đủ nếu copy phần tử ném exception.

`std::vector` thật phức tạp hơn nhiều vì phải:

- giữ invariant,
- không leak,
- rollback đúng khi move/copy thất bại.

### 4. Từ int-only tới template

Bản `IntVector` dễ học vì chưa đụng placement new và destructor từng phần tử.
Sau này project custom container sẽ mở rộng sang template đúng chuẩn hơn.

## Practice

### Level 1 — Basic (~5)

1. Phân biệt `size` và `capacity`.
2. Vì sao `push_back` cần gọi `grow()`?
3. `operator[]` có kiểm tra biên không?
4. Truy cập phần tử thứ `i` có complexity gì?
5. Sau `delete[] data_`, con trỏ cũ còn hợp lệ không?

### Level 2 — Understanding (~5)

1. Vì sao contiguous memory tốt cho cache?
2. Khi nào `push_back` tệ nhất là `O(n)`?
3. Vì sao chèn đầu là `O(n)`?
4. Reallocation ảnh hưởng iterator/reference ra sao?
5. Vai trò của move constructor khi vector tăng capacity?

### Level 3 — Application (~3)

1. Thêm `pop_back()` cho `IntVector`.
2. Thêm `reserve()` tối giản.
3. Viết hàm in toàn bộ phần tử bằng range `for` truyền thống qua index.

### Level 4 — Challenge (~2)

1. Thiết kế copy constructor và copy assignment an toàn cho `IntVector`.
2. Thiết kế move constructor để chuyển ownership block nhớ mà không copy dữ liệu.

### Level 5 — Expert Challenge

1. Giải thích vì sao `std::vector<T>` thật không thể chỉ dựa vào `new T[new_capacity]` cho mọi `T`.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- `size` = số phần tử đang sống; `capacity` = sức chứa đã cấp phát.
- `pop_back()` chỉ cần kiểm tra rỗng rồi giảm `size_`; với `int` không cần gọi destructor thủ công.
- `reserve()`:
  1. nếu `new_capacity <= capacity_` thì bỏ qua,
  2. cấp phát block mới,
  3. copy/move `size_` phần tử,
  4. `delete[]` block cũ,
  5. cập nhật `data_`, `capacity_`.
- Move constructor đúng ý tưởng:
  - lấy `data_`, `size_`, `capacity_` từ object nguồn,
  - đặt nguồn về `nullptr, 0, 0`.

</details>

## Debugging Challenge

```cpp
void IntVector::push_back(int value) {
    if (size_ == capacity_) {
        grow();
    }
    data_[size_] = value;
}
```

Tìm bug:

1. Quên `++size_` nên phần tử mới luôn ghi đè vị trí cũ.
2. Complexity không sai, nhưng logic sai.
3. Sanitizer có thể không báo gì vì không truy cập ngoài biên ngay.
4. Đây là bug trạng thái/invariant, không chỉ là bug bộ nhớ.

## Quiz

1. Dynamic array khác mảng tĩnh ở điểm nào?
2. Vì sao `vector` thường hợp cho duyệt tuyến tính?
3. `push_back` có luôn `O(1)` worst-case không?
4. Sau reallocation, reference cũ có thể dùng tiếp không?
5. API STL tương đương cấu trúc này là gì?

## Homework

1. Tự cài `IntVector` với `push_back`, `pop_back`, `reserve`, `clear`.
2. Viết bảng so sánh `IntVector` với `std::vector`.
3. Thử mô phỏng `capacity` khi push 20 phần tử với growth factor 2.
4. Ghi lại mọi invariant của lớp vào comment thiết kế.

## What You Should Remember

- Dynamic array = contiguous heap buffer + `size` + `capacity`.
- `push_back` amortized `O(1)` đến từ chiến lược tăng dung lượng theo lô.
- Reallocation làm invalid pointer/reference/iterator cũ.
- Trong code thật, gần như luôn ưu tiên `std::vector`.

## Next Lesson

Bài tiếp theo: `lesson03-linked-lists.md` — đổi từ contiguous memory sang node rời rạc để thấy trade-off giữa locality và thao tác chèn/xóa.
