# Bài 2 — Copy Constructor & Copy Assignment: Cơ chế và bẫy

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **copy construction** vs **copy assignment** — initialization ≠ assignment.
2. Viết **Rule of Three** đúng cho class quản lý tài nguyên (raw pointer / buffer).
3. Nhận diện **self-assignment**, **shallow copy**, **double delete**, **exception unsafe** copy-assign.
4. Biết khi nào compiler **generate / delete** copy operations (C++11+).
5. Áp dụng **copy-and-swap** idiom và hướng tới **Rule of Five** preview.

## Điều kiện tiên quyết

- Bài 1: lvalue, copy thường bind lvalue/prvalue qua const ref.
- Phase 2: ctor/dtor, init list.
- Phase 3: RAII, deep copy concept, `std::vector`/`std::string` copy cost.

## Khái niệm

### Copy constructor

Tạo object **mới** từ object có sẵn — **initialization**:

```cpp
Buffer b2 = b1;        // copy ctor
Buffer b3(b1);         // copy ctor
Buffer b4{ b1 };       // copy ctor
// Buffer b5; b5 = b1; // KHÔNG — đây là copy assign (object đã tồn tại)
```

### Copy assignment

Gán **object đã tồn tại** sang object khác:

```cpp
Buffer b1, b2;
b2 = b1;               // copy assign operator=
```

### Thứ tự sự kiện

```
Copy ctor:     [allocate/copy members] → object mới sống
Copy assign:   [dtor-like cleanup old?] → [copy new state] → same object identity
Destructor:    [release resources] → storage reclaimed
```

**Identity object không đổi** với assign — chỉ **state** đổi.

## Mental Model

### Shallow vs Deep copy

```
Shallow (BUG với raw pointer):

  b1.data_ ──► [ H E A P ]
  b2.data_ ──► [ cùng địa chỉ ]  → double delete

Deep (đúng):

  b1.data_ ──► [ A B C ]
  b2.data_ ──► [ A B C ]  (bản sao riêng)
```

### Copy-assign an toàn (copy-and-swap preview)

```
b2 = b1:

  1. Buffer tmp(b1);     // copy ctor — nếu throw, b2 còn nguyên
  2. swap(tmp, b2);    // O(1) thường — b2 nhận state mới
  3. tmp dtor          // giải phóng state cũ của b2
```

## Syntax

```cpp
class Widget {
public:
    Widget(const Widget& other);            // copy ctor
    Widget& operator=(const Widget& other); // copy assign
    ~Widget();

    Widget(const Widget&) = default;        // compiler-generated
    Widget& operator=(const Widget&) = delete;
};

// Signature chuẩn
T& operator=(const T& rhs) {
    if (this != &rhs) { /* ... */ }
    return *this;
}
```

### Implicit generation (C++11+)

Compiler **generate** copy ctor/assign nếu không khai báo và mọi member copyable.

Compiler **delete** (implicitly) nếu có member non-copyable (`unique_ptr`, `atomic`, reference member…).

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>

class PlayerTag {
public:
    PlayerTag() = default;
    PlayerTag(std::string name, int level)
        : name_{std::move(name)}, level_{level} {}

    // Compiler-generated copy OK — members tự deep copy
    void print() const {
        std::cout << name_ << " L" << level_ << '\n';
    }
private:
    std::string name_;
    int level_{};
};

int main() {
    PlayerTag a{"An", 10};
    PlayerTag b = a;   // copy ctor — string heap duplicated
    b = a;             // copy assign
}
```

**VS Code:** tạo `tasks.json` build `-std=c++17`; đặt breakpoint sau `b = a`, xem `name_.capacity()` — hai buffer khác nhau.

## Ví dụ 2 — Real World

Dynamic buffer — Rule of Three tối thiểu:

```cpp
#include <algorithm>
#include <cstddef>
#include <cstring>
#include <stdexcept>
#include <utility>

class ByteBlob {
public:
    explicit ByteBlob(std::size_t n) : size_{n}, data_(new unsigned char[n]) {}

    ~ByteBlob() { delete[] data_; }

    ByteBlob(const ByteBlob& o) : size_{o.size_}, data_(new unsigned char[o.size_]) {
        std::memcpy(data_, o.data_, size_);
    }

    ByteBlob& operator=(const ByteBlob& o) {
        if (this == &o) return *this;
        ByteBlob tmp{o};           // copy-and-swap
        swap(tmp);
        return *this;
    }

    void swap(ByteBlob& o) noexcept {
        std::swap(size_, o.size_);
        std::swap(data_, o.data_);
    }

    std::size_t size() const { return size_; }

private:
    std::size_t size_{};
    unsigned char* data_{nullptr};
};
```

Server packet buffer: copy đắt — Phase sau dùng move/`vector` thay raw.

## Ví dụ 3 — Common Mistake

**Shallow copy + double delete:**

```cpp
class Bad {
public:
    Bad() : p_(new int{0}) {}
    ~Bad() { delete p_; }
    // thiếu copy ctor/assign → compiler shallow copy p_
private:
    int* p_;
};
// Bad a, b = a; → ~Bad double delete → UB
```

**Compiler catch?** Không — compile OK, crash runtime / ASan heap-use-after-free.

**Self-assignment không check:**

```cpp
Blob& operator=(const Blob& o) {
    delete[] data_;
    data_ = new unsigned char[o.size_];
    std::memcpy(data_, o.data_, o.size_);  // nếu this==&o → đã delete data_ của chính mình!
    return *this;
}
```

Fix: `if (this == &o) return *this;` hoặc copy-and-swap.

## Ví dụ 4 — Professional

Deleted copy — unique ownership (engine resource):

```cpp
#include <memory>

class GpuBuffer {
public:
    explicit GpuBuffer(std::size_t bytes)
        : handle_{std::make_unique<int>(static_cast<int>(bytes))} {}

    GpuBuffer(const GpuBuffer&) = delete;
    GpuBuffer& operator=(const GpuBuffer&) = delete;

    GpuBuffer(GpuBuffer&&) noexcept = default;
    GpuBuffer& operator=(GpuBuffer&&) noexcept = default;

private:
    std::unique_ptr<int> handle_;  // stand-in for GPU id
};
```

**Pattern:** delete copy + default move → ownership duy nhất, transfer qua move (Bài 3).

## Common Mistakes

1. **Nhầm copy ctor vs copy assign** — syntax khác, semantics khác.
2. **Thiếu deep copy** với raw owning pointer.
3. **Self-assignment** không an toàn.
4. **Exception unsafe assign** — delete trước, copy throw → object hỏng.
5. **Copy `mutex`, `thread`, `atomic`** — bị delete hoặc không compile.
6. **Pass by value lớn** không cần thiết — dùng `const T&` cho read-only.

## Deep Dive

### Copy elision (C++17 guaranteed)

```cpp
Buffer make();
Buffer b = make();  // thường KHÔNG gọi copy ctor — NRVO/elision
```

Elision **không** thay thế việc viết copy đúng — chỉ tối ưu khi copy tồn tại.

### `= default` copy

Compiler-generated copy memberwise — **shallow** từng member. OK nếu mọi member RAII.

### Exception guarantee copy-assign

| Idiom | Guarantee |
|-------|-----------|
| delete-then-copy | Basic hoặc none — nguy hiểm |
| copy-and-swap | Strong — hoặc không đổi |
| Rule of Zero | Delegate to members |

## Practice

### Level 1 — Basic (~5)

**L1.1** Dòng nào copy ctor: `T a; T b(a);` vs `T b; b = a;`?

**L1.2** Vì sao `std::unique_ptr` không copy được?

**L1.3** `if (this == &rhs)` bảo vệ case nào?

**L1.4** Memberwise copy compiler-generated là deep hay shallow?

**L1.5** `vector v2 = v1;` — copy ctor hay assign?

### Level 2 — Understanding (~5)

**L2.1** Liệt kê Rule of Three members.

**L2.2** Copy-and-swap cho strong guarantee — giải thích 3 bước.

**L2.3** Khi nào `= default` copy an toàn?

**L2.4** Copy assign có gọi dtor không? Khi nào?

**L2.5** `const T&` param copy ctor — vì sao nhận lvalue và rvalue (bind temp)?

### Level 3 — Application (~3)

**L3.1** Implement `StringLite` char* owning — Rule of Three đầy đủ + test self-assign.

**L3.2** Thêm `swap` noexcept; viết `operator=` qua copy-and-swap.

**L3.3** Class `Connection` delete copy, document tại sao (socket handle).

### Level 4 — Challenge (~2)

**L4.1** Copy assign exception-safe không dùng copy-and-swap (placement new trick) — outline.

**L4.2** Benchmark copy `vector<int>` 1M elements — macOS/Linux `time`, Windows `Measure-Command`.

### Level 5 — Expert Challenge

**L5.1** Polymorphic base có copy virtual? slicing + copy — thiết kế `clone()` thay copy ctor.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`T b(a)` copy ctor; `b = a` copy assign (b đã constructed).

### L1.2
`unique_ptr` copy deleted — exclusive ownership.

### L1.3
`a = a` — tránh self-destruct mid-assign.

### L1.4
Shallow từng member — deep nếu members deep (string) hoặc manual.

### L1.5
Copy ctor — `v2` created from `v1`.

### L2.1
Copy ctor, copy assign, dtor — nếu quản lý resource thủ công.

### L2.2
Tmp copy rhs → swap với *this → tmp dtor old state; throw trong copy → *this intact.

### L2.3
Khi all members copyable và RAII đúng (string, vector, unique_ptr deleted OK).

### L2.4
Không gọi full dtor object; destroy-reassign subobjects/old resource manually.

### L2.5
`const T&` binds lvalue + const extend temp lifetime — one signature cho mọi nguồn.

### L3.1 StringLite sketch

```cpp
class StringLite {
    char* s_{nullptr};
public:
    StringLite(const char* c = "") { /* alloc + strcpy */ }
    ~StringLite() { delete[] s_; }
    StringLite(const StringLite& o) { /* deep */ }
    StringLite& operator=(const StringLite& o) {
        if (this != &o) { StringLite t{o}; swap(t); }
        return *this;
    }
    void swap(StringLite& o) noexcept { std::swap(s_, o.s_); }
};
```

### L3.2
`operator=(StringLite o) noexcept { swap(o); }` — pass-by-value copy-and-swap unified.

### L3.3
Socket FD duplicate nguy hiểm — single owner; move handoff (Bài 3).

### L4.1
Allocate new buffer → copy → delete old → swap pointer — careful exception order.

### L4.2
Expect ~milliseconds–tens ms for 1M ints copy — platform dependent.

### L5.1
`virtual unique_ptr<Base> clone() const = 0;` — tránh slice `Base b = derived;`.

**Complexity:** Copy O(n) resource size. **Better:** Rule of Zero với `std::vector<std::byte>`.

</details>

## Debugging Challenge

```cpp
class DynArray {
    int* data_;
    size_t n_;
public:
    DynArray(size_t n) : n_(n), data_(new int[n]) {}
    ~DynArray() { delete[] data_; }
    // missing copy operations
};
void foo(DynArray a) { /* by value */ }
int main() {
    DynArray x(10);
    foo(x);
    foo(x);
}
```

1. Find bug class.
2. ASan message expected?
3. Fix minimal.
4. Fix modern (Rule of Zero).
5. Pass by ref thay copy — tradeoff?

<details>
<summary>SPOILER — Debugging</summary>

1. Implicit shallow copy → double free khi `foo` param destruct.
2. ASan: `attempting double-free` or `heap-use-after-free`.
3. Implement/copy delete + move, or deep copy Rule of Three.
4. `std::vector<int> data_;` — zero manual copy.
5. `const DynArray&` — no copy cost; không transfer ownership.

</details>

## Quiz

1. Copy ctor vs copy assign — object mới hay cũ?
2. Rule of Three gồm gì?
3. Copy-and-swap guarantee gì?
4. Compiler-generated copy với `int*` member an toàn không?
5. `= delete` copy thường đi với ownership model nào?

## Homework

1. Implement `StringLite` full Rule of Three + unit test self-assign.
2. Chạy ASan build: `-fsanitize=address` (Clang/GCC) / MSVC `/fsanitize=address` nếu có.
3. Đếm số lần copy trong snippet 10 dòng — dùng ctor trace `std::cout`.

## What You Should Remember

- **Init ≠ assign** — copy ctor vs `operator=`.
- Resource class → **deep copy** hoặc **delete copy**.
- **Copy-and-swap** = strong exception safety.
- **Rule of Zero** preferred — members RAII.
- Copy expensive → chuẩn bị **move** (Bài 3).

## Next Lesson

**Bài 3 — Move constructor & move assignment**.
