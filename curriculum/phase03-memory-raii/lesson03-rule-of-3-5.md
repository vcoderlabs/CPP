# Bài 3 — Rule of 3 và Rule of 5

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Phát biểu **Rule of 3** (dtor, copy ctor, copy assign) và **Rule of 5** (+ move ctor, move assign).
2. Giải thích **shallow copy** vs **deep copy** với raw owning pointer.
3. Biết khi nào **`= delete`**, **`= default`**, hoặc **implement tay**.
4. Ưu tiên **tránh** Rule of 5 bằng Rule of 0 + `unique_ptr` — chỉ implement khi wrap resource không có STL.
5. Dự đoán behavior compiler khi thiếu một trong special members.

## Điều kiện tiên quyết

- Bài 1–2 (RAII, Rule of 0).
- Phase 2: copy ctor preview.

## Khái niệm

**Rule of 3:** nếu class **tự định nghĩa** một trong (dtor, copy ctor, copy assign) vì quản lý resource → **nên định nghĩa cả ba**.

**Rule of 5 (C++11):** thêm **move ctor** và **move assign** — transfer ownership thay copy expensive.

```
Owns raw resource (pointer/handle)
    ├─ Option A (Modern): wrap unique_ptr → Rule of 0
    └─ Option B (legacy/custom): implement Rule of 5 OR delete copy + move only
```

**Shallow copy bug:**

```
a.p_ ──► [heap int: 42]
b.p_ ──► cùng address ← compiler default copy
~a delete → ~b delete → DOUBLE FREE
```

## Mental Model

```
Copy (deep):
  src.p_ → [42]          dst copy ctor → new [42]
  
Move:
  src.p_ → [42]          dst move: steal pointer, src.p_ = nullptr
  ~src: delete nullptr OK
```

## Cú pháp

```cpp
class DynInt {
public:
    explicit DynInt(int v) : p_{std::make_unique<int>(v)} {}  // Rule of 0 path ✓

    // Nếu BẮT BUỘC raw pointer (đọc legacy):
    // ~DynInt(); DynInt(const DynInt&); DynInt& operator=(const DynInt&);
    // DynInt(DynInt&&) noexcept; DynInt& operator=(DynInt&&) noexcept;
};
```

Hand-written Rule of 5 skeleton (chỉ khi cần học / wrap C API):

```cpp
class CHandle {
public:
    explicit CHandle(int* p) : p_{p} {}
    ~CHandle() { delete p_; p_ = nullptr; }
    CHandle(const CHandle& o) : p_{o.p_ ? new int{*o.p_} : nullptr} {}
    CHandle& operator=(const CHandle& o) {
        if (this != &o) { delete p_; p_ = o.p_ ? new int{*o.p_} : nullptr; }
        return *this;
    }
    CHandle(CHandle&& o) noexcept : p_{o.p_} { o.p_ = nullptr; }
    CHandle& operator=(CHandle&& o) noexcept {
        if (this != &o) { delete p_; p_ = o.p_; o.p_ = nullptr; }
        return *this;
    }
private:
    int* p_{nullptr};
};
```

**Curriculum khuyến nghị:** dùng `unique_ptr` thay block trên.

## Ví dụ 1 — Beginner

Default copy với raw owner — bug:

```cpp
#include <iostream>

class Leaky {
public:
    explicit Leaky(int v) : p_{new int{v}} {}
    ~Leaky() { delete p_; }
    int get() const { return *p_; }
private:
    int* p_;
};

int main() {
    Leaky a{10};
    Leaky b = a;  // shallow copy — UB at end
    std::cout << b.get() << '\n';
}
```

**Sửa Modern:** `std::unique_ptr<int> p_;` — Rule of 0.

## Ví dụ 2 — Real World

Buffer growable — **không** dùng Rule of 5 tay; dùng `vector`:

```cpp
#include <vector>
#include <cstdint>

class ByteBuffer {
public:
    void append(std::uint8_t byte) { data_.push_back(byte); }
    std::size_t size() const { return data_.size(); }
    const std::uint8_t* data() const { return data_.data(); }
private:
    std::vector<std::uint8_t> data_;  // Rule of 0
};
```

Network packet builder — copy/move đúng nhờ `vector`.

## Ví dụ 3 — Common Mistake

Chỉ viết dtor, quên copy assign:

```cpp
class HalfRule {
public:
    HalfRule() : p_{new int{0}} {}
    ~HalfRule() { delete p_; }
    HalfRule(const HalfRule& o) : p_{new int{*o.p_}} {}
    // THIẾU operator= → compiler copy assign shallow
private:
    int* p_;
};
```

Self-assignment và exception safety trong copy assign: copy-and-swap idiom (Phase 5).

## Ví dụ 4 — Professional

Move-only resource — **delete copy**, implement move (hoặc `unique_ptr`):

```cpp
#include <memory>
#include <utility>

class GpuBuffer {
public:
    explicit GpuBuffer(std::size_t bytes)
        : handle_{std::make_unique<std::byte[]>(bytes)}, size_{bytes} {}

    GpuBuffer(GpuBuffer&&) = default;
    GpuBuffer& operator=(GpuBuffer&&) = default;
    GpuBuffer(const GpuBuffer&) = delete;
    GpuBuffer& operator=(const GpuBuffer&) = delete;

    std::size_t size() const { return size_; }

private:
    std::unique_ptr<std::byte[]> handle_;
    std::size_t size_;
};
```

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Rule of 3 không đủ khi có moveable resource | Miss optimization; bugs nếu mix |
| Copy assign không self-assign safe | Corrupt state |
| Move không set source null | double-free |
| Implement Rule of 5 thay vì `vector` | Bug surface lớn, waste time |

## Deep Dive

- **Copy-and-swap:** `friend void swap`; assign via temp — strong exception guarantee.
- **`= default` move** với member `unique_ptr` → move default OK.
- **Law of zero** = Rule of 0 — tên khác cùng ý tưởng.

## Practice

### Level 1 — Basic (~5)

1. Liệt kê 3 thành viên Rule of 3.
2. Rule of 5 thêm gì?
3. Default copy ctor shallow hay deep với pointer member?
4. Cách tránh viết Rule of 5?
5. Move-only type delete copy — tại sao?

### Level 2 — Understanding (~5)

6. Thiếu user dtor — compiler có sinh delete không?
7. `unique_ptr` member → copy ctor class?
8. Exception trong copy assign — rủi ro gì?
9. `noexcept` move — liên quan `vector` reallocate?
10. Khi nào `= default` copy an toàn?

### Level 3 — Application (~3)

11. Refactor `Leaky` → `unique_ptr` — xóa hết special members tay.
12. Viết `StringWrapper` dùng `std::string` member — Rule of 0; so sánh nếu dùng `char*`.
13. Implement copy assign an toàn cho `CHandle` (copy-and-swap sketch).

### Level 4 — Challenge (~2)

14. `DynamicArray` minimal với `unique_ptr<T[]>` + size — Rule of 0; API `at(i)`.
15. Giải thích vì sao `std::fstream` không copyable (OS handle).

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Rule of 3: dtor, copy ctor, copy assign.
- `unique_ptr` → copy deleted, move default.
- `= default` copy safe khi **mọi member** copyable đúng semantics.

### Level 3–4
- `Leaky`: `std::unique_ptr<int> p_;` ctor `std::make_unique<int>(v)`.
- Copy-and-swap: `CHandle tmp{o}; swap(*this, tmp); return *this;`

</details>

## Debugging Challenge

```cpp
class Bag {
public:
    Bag(const Bag& o) : items_{o.items_} {}
    ~Bag() = default;
private:
    int* items_{nullptr};
    std::size_t n_{0};
};
```

Liệt kê mọi bug. Sửa theo Modern C++.

<details>
<summary>SPOILER — Debugging</summary>

**Bugs:** (1) copy ctor copy pointer không copy n (2) không own array đúng (3) default dtor không `delete[]` (4) Rule of 3 vi phạm. **Fix:** `std::vector<int> items_;` Rule of 0.

</details>

## Quiz

1. Rule of 3 gồm những hàm nào?
2. Shallow copy gây gì với owning pointer?
3. Giải pháp Modern tránh Rule of 5?
4. Move ctor nên để source ở trạng thái nào?
5. `GpuBuffer` vì sao delete copy?

## Homework

1. Chạy ví dụ `Leaky` dưới ASan (Bài 9) — quan sát double-free report.
2. Viết cùng class với `unique_ptr` — so sánh line count.
3. Đọc Effective Modern C++ Item 11 (copy/move) — note 3 ý.

## Điều cần nhớ

- **Thấy dtor tay → hỏi copy/move** (Rule of 3/5).
- **Default = Rule of 0** với RAII members — đừng hero implement Rule of 5.
- **`new`/`delete` trong class** → hoặc wrap đúng Rule of 5, hoặc thay `unique_ptr`.
- **Move-only** hợp lý cho resource đắt copy (GPU, file descriptor unique).

## Bài tiếp theo

**Bài 4 — std::unique_ptr: exclusive ownership**
