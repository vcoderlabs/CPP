# Bài 2 — `std::vector`: growth, amortized, invalidation

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Mô tả bộ nhớ nội bộ vector: **size**, **capacity**, buffer liên tục trên heap.
2. Giải thích chiến lược **growth** (thường ×1.5 hoặc ×2) và **amortized O(1)** cho `push_back`.
3. Liệt kê quy tắc **iterator invalidation** đầy đủ cho vector.
4. Dùng `reserve`, `shrink_to_fit`, `emplace_back` đúng chỗ.
5. Chọn vector làm container mặc định trừ khi có lý do rõ ràng.

## Điều kiện tiên quyết

- Bài 1 (iterators).
- Phase 3: RAII — vector tự quản lý heap buffer.

## Khái niệm

`std::vector<T>` = dynamic array: phần tử **contiguous** (cache-friendly), random access O(1).

```
vector<int> v;  // empty

  STACK          HEAP
  ┌─────┐        (none yet)
  │ v   │──► size=0, capacity=0
  └─────┘

sau push_back x3 (giả sử growth ×2):

  HEAP buffer
  [x0][x1][x2][?][?]
   ▲           ▲
 begin()      capacity=5, size=3
              end() ──► sau x2
```

**Size vs capacity:**
- `size()` — số phần tử đang dùng.
- `capacity()` — chỗ đã cấp phát (có thể lớn hơn size).
- `push_back` khi `size == capacity` → **reallocate** buffer mới lớn hơn → copy/move toàn bộ.

**Amortized analysis:** n lần `push_back` → tổng O(n) vì reallocate hiếm (log factor). Trung bình mỗi push ≈ O(1).

**Invalidation (vector):**
| Thao tác | Iterator/pointer/reference |
|----------|---------------------------|
| `push_back`/`emplace_back` (reallocate) | **All invalidated** |
| `push_back` (no reallocate) | Chỉ `end()` đổi |
| `insert`/`erase` | Từ điểm chèn/xóa trở đi |
| `reserve` (tăng capacity) | **All invalidated** |
| `clear` | All invalidated |
| `resize` (tăng, reallocate) | All invalidated |

## Mental Model

```
push_back khi capacity đầy:

  OLD heap [a][b][c][d]     NEW heap [a][b][c][d][ ][ ]
           ▲ all iterators die          ▲ fresh begin()
  delete OLD after move/copy
```

**Rule of thumb:** coi mọi `push_back` trên vector **có thể** invalidate mọi iterator — an toàn nhất.

## Cú pháp

```cpp
#include <vector>

std::vector<int> v;
v.reserve(1000);           // tránh reallocate nhiều lần
v.push_back(42);
v.emplace_back(43);        // construct in-place

v.size();
v.capacity();
v.shrink_to_fit();         // request giảm capacity (non-binding)

v[0];                      // không check bounds
v.at(0);                   // throws std::out_of_range

v.data();                  // pointer to contiguous buffer (C API)
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v;
    v.push_back(10);
    v.push_back(20);
    std::cout << v[0] << ' ' << v[1] << '\n';
    std::cout << "size=" << v.size() << " cap=" << v.capacity() << '\n';
    return 0;
}
```

Quan sát `capacity >= size` sau vài lần push.

## Ví dụ 2 — Real World

Pre-allocate entity list trong game tick (tránh allocate giữa frame):

```cpp
#include <vector>

struct Entity { int id; float x, y; };

void simulate_tick(std::vector<Entity>& entities, int expected_count) {
    entities.clear();                    // giữ capacity
    entities.reserve(static_cast<std::size_t>(expected_count));
    for (int i = 0; i < expected_count; ++i)
        entities.push_back(Entity{i, 0.f, 0.f});
}
```

`clear()` không giảm capacity — tái dùng buffer frame sau.

## Ví dụ 3 — Common Mistake

```cpp
std::vector<int> v{1, 2, 3};
int* p = &v[0];
v.push_back(4);              // có thể reallocate
std::cout << *p;             // UB
```

Cả **pointer** lẫn **reference** (`int& r = v[0]`) invalidate giống iterator.

## Ví dụ 4 — Professional

Pass buffer sang C API / GPU upload:

```cpp
#include <vector>
#include <cstdint>

void upload_mesh(const std::vector<float>& vertices) {
    const float* raw = vertices.data();
    std::size_t byte_count = vertices.size() * sizeof(float);
    // glBufferData(..., raw, ...) — contiguous bắt buộc
    (void)raw; (void)byte_count;
}
```

`data()` valid kể cả `empty()` (C++11+) — không dereference nếu empty.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| `reserve` quá nhỏ, vẫn reallocate nhiều | Đo peak size thực tế |
| Giữ reference vào phần tử khi push | Lấy lại sau push, hoặc index |
| `shrink_to_fit` mỗi frame | Chỉ khi cần trả RAM |
| Dùng `vector<bool>` như vector thật | Proxy reference — chủ đề riêng |

## Deep Dive

**Growth factor:** libstdc++ ~×2, libc++ ~×2, MSVC ~×1.5 — **không portable**, chỉ cần biết "tăng theo hệ số".

**`emplace_back` vs `push_back`:** emplace construct tại chỗ — tiết kiệm copy/move với type phức tạp.

**Exception safety:** `push_back` strong guarantee nếu copy/move không throw (hoặc move-only).

**Small buffer optimization:** vector **không** có SBO — mọi phần tử trên heap (trừ empty).

## Practice

### Level 1 — Basic (~5)

1. `size` vs `capacity`?
2. `push_back` amortized complexity?
3. Vì sao vector cache-friendly?
4. `reserve(100)` làm gì?
5. `clear()` có giải phóng capacity không?

### Level 2 — Understanding (~5)

6. Khi nào `push_back` không invalidate iterator cũ?
7. `emplace_back(Args...)` lợi gì với `push_back(T(...))`?
8. `at(i)` vs `operator[]`?
9. Sau `reserve` lớn hơn, iterator cũ còn valid?
10. `shrink_to_fit` có guarantee giảm capacity?

### Level 3 — Application (~3)

11. Viết loop push 1..1'000'000, in capacity mỗi 100'000 lần — mô tả pattern.
12. Thiết kế API nhận `const vector<int>&` vs `span<const int>` (C++20 preview).
13. Fix bug giữ `&v[0]` qua nhiều `push_back`.

### Level 4 — Challenge (~2)

14. Implement `append_range(vector& dst, const vector& src)` không invalidate reference bên ngoài vào `dst`.
15. So sánh vector vs `deque` cho hot loop random access 1M phần tử.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- Size = phần tử dùng; capacity = slot cấp phát; amortized O(1); contiguous → cache line; reserve prealloc; clear giữ capacity.

### Bài 6
- Khi `size < capacity` trước push — **nhưng** không biết trước → assume invalid.

### Bài 7
- Tránh temporary object — construct in-place.

### Bài 8
- `at` bounds check + throw; `[]` UB nếu OOB.

### Bài 9
- **Invalidated** — reallocate sang buffer mới.

### Bài 10
- Non-binding request — implementation có thể bỏ qua.

### Bài 11
- Capacity nhảy theo bậc (×2): ít lần tăng, size tăng tuyến tính.

### Bài 12
- `const vector&` copy cost nếu callee lưu; span = view không sở hữu (Phase 8).

### Bài 13
- Không giữ pointer qua push; dùng index hoặc `reserve` trước hết rồi mới lấy `data()`.

### Bài 14

```cpp
void append_range(std::vector<int>& dst, const std::vector<int>& src) {
    dst.reserve(dst.size() + src.size());
    dst.insert(dst.end(), src.begin(), src.end());
}
```

### Bài 15
- Vector thắng random access — contiguous, prefetch; deque chunk scattered hơn.

</details>

## Debugging Challenge

```cpp
std::vector<std::string> names;
names.emplace_back("Alice");
std::string& ref = names[0];
names.emplace_back("Bob");  // có thể reallocate
ref += "!";                 // crash hoặc corrupt?
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** `ref` có thể dangling sau reallocate string buffer trong vector reallocate.
2. **Fix:** `names[0] += "!";` sau mọi push, hoặc `reserve(2)` trước.
3. **Why:** Reference vào phần tử vector invalidate khi reallocate.
4. ASan: use-after-free có thể bắt.

</details>

## Quiz

1. Vector lưu phần tử ở stack hay heap?
2. `data()` trả về gì khi empty?
3. Iterator invalidate khi `insert` ở giữa?
4. Growth strategy ảnh hưởng gì đến số lần reallocate?
5. Container mặc định nên dùng khi không chắc?

## Homework

1. Benchmark `push_back` 10M int: không reserve vs `reserve(10M)`.
2. In size/capacity sau mỗi push 20 phần tử — vẽ biểu đồ capacity.
3. Đọc Effective STL Item 13–14 (reserve, shrink).

## What You Should Remember

- Vector = default container — contiguous, fast iteration, O(1) index.
- **Reallocate = mọi iterator/pointer/reference chết.**
- `reserve` khi biết upper bound — pattern game/server hot path.
- Amortized O(1) ≠ mỗi lần O(1) — một số push rất chậm (reallocate).

## Next Lesson

**Bài 3 — Sequence containers:** `array`, `deque`, `list`, `forward_list`.

