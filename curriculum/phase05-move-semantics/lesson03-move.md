# Bài 3 — Move Constructor & Move Assignment: Cơ chế và compiler generate/delete

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Implement **move ctor** và **move assign** — “cướp” tài nguyên thay vì copy.
2. Để source ở trạng thái **valid but unspecified** sau move.
3. Biết khi compiler **implicitly generate / delete** move operations.
4. Hoàn thiện **Rule of Five** và so sánh **Rule of Zero**.
5. Đánh dấu move **`noexcept`** khi phù hợp — ảnh hưởng `vector` reallocation.

## Điều kiện tiên quyết

- Bài 1–2: value categories, copy semantics.
- `std::move` preview (chi tiết Bài 4).
- Phase 3: RAII, `unique_ptr` non-copyable.

## Khái niệm

**Move** = transfer ownership của resource đã allocated — **không** duplicate bytes (thường O(1)).

```cpp
std::vector<int> a = makeHuge();
std::vector<int> b = std::move(a);  // move ctor — pointer steal
// a.size() có thể 0; a vẫn destroy-safe
```

### Move constructor

```cpp
Buffer(Buffer&& other) noexcept
    : size_{other.size_}, data_{other.data_} {
    other.size_ = 0;
    other.data_ = nullptr;   // leave other valid empty
}
```

### Move assignment

```cpp
Buffer& operator=(Buffer&& other) noexcept {
    if (this == &other) return *this;
    delete[] data_;
    data_ = other.data_;
    size_ = other.size_;
    other.data_ = nullptr;
    other.size_ = 0;
    return *this;
}
```

**Self-move assignment** hiếm (UB nếu không guard) — production code: `if (this == &other) return *this;`.

## Mental Model

```
Before move:
  src.data_ ──► [ 1 2 3 4 5 ]
  dst.data_ ──► nullptr

After move ctor into dst:
  src.data_ ──► nullptr     (valid, empty)
  dst.data_ ──► [ 1 2 3 4 5 ]  (same heap block, no copy)
```

### Rule of Five

Nếu bạn khai báo/tự viết **một trong**:

- destructor
- copy ctor
- copy assign
- move ctor
- move assign

→ cân nhắc **explicit** cả năm — hoặc chuyển **Rule of Zero**.

## Syntax

```cpp
class T {
public:
    T(T&&) noexcept;
    T& operator=(T&&) noexcept;

    T(T&&) = default;
    T& operator=(T&&) = default;

    T(T&&) = delete;
    T& operator=(T&&) = delete;
};
```

### Implicit move generation (C++11)

| Tình huống | Move ctor/assign |
|------------|------------------|
| Không khai báo; không copy deleted; members movable | **Generated** |
| User-declared **copy** (ctor or assign) | Move **not generated** (deprecated implicit in C++11, gone C++11 strict) |
| User-declared **copy ctor** only | Move **deleted** implicitly (C++11+) |
| Destructor user-declared | Move **not implicitly generated** (same as copy rule evolution — C++11: no implicit move if dtor declared) |

**Thực tế hiện đại:** khai báo copy → **explicitly** `= default` move hoặc `= delete`.

```cpp
class Widget {
public:
    Widget(const Widget&) = default;
    Widget(Widget&&) noexcept = default;
    Widget& operator=(const Widget&) = default;
    Widget& operator=(Widget&&) noexcept = default;
    ~Widget() = default;
};
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>
#include <utility>

struct LogString {
    std::string s;
    LogString(std::string v) : s{std::move(v)} {
        std::cout << "ctor\n";
    }
    LogString(LogString&& o) noexcept : s{std::move(o.s)} {
        std::cout << "move ctor\n";
    }
    LogString(const LogString& o) : s{o.s} {
        std::cout << "copy ctor\n";
    }
};

int main() {
    LogString a{"hello"};
    LogString b{std::move(a)};  // move ctor
}
```

## Ví dụ 2 — Real World

Job queue handoff — move task vào vector:

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <utility>
#include <vector>

class Task {
public:
    explicit Task(std::string name) : name_{std::move(name)} {}
    Task(Task&&) noexcept = default;
    Task& operator=(Task&&) noexcept = default;
    Task(const Task&) = delete;
    Task& operator=(const Task&) = delete;

    void run() const { std::cout << "run: " << name_ << '\n'; }

private:
    std::string name_;
};

int main() {
    std::vector<Task> queue;
    Task t{"load_map"};
    queue.push_back(std::move(t));  // move into vector
    queue.back().run();
}
```

`vector::push_back(T&&)` → move ctor nếu có; reallocation cần move **noexcept** để dùng move thay copy.

## Ví dụ 3 — Common Mistake

**Thiếu noexcept → vector copy thay move khi realloc (pre-C++17 behavior; vẫn best practice):**

```cpp
class SlowMove {
public:
    SlowMove(SlowMove&&) { /* not noexcept */ }
};
std::vector<SlowMove> v;
v.reserve(2);
v.emplace_back();
v.emplace_back();  // realloc — có thể copy nếu move not noexcept (libc++ implementation-defined nuances)
```

**Mark `noexcept` khi move không throw** — members `string`, `vector` move noexcept.

**Dùng sau move:**

```cpp
std::string s = "data";
std::string t = std::move(s);
std::cout << s;  // legal — unspecified content, often empty
```

## Ví dụ 4 — Professional

Rule of Five hoàn chỉnh — `ByteBlob` từ Bài 2 + move:

```cpp
class ByteBlob {
    // ... copy from lesson 2 ...
public:
    ByteBlob(ByteBlob&& o) noexcept : size_{o.size_}, data_{o.data_} {
        o.size_ = 0;
        o.data_ = nullptr;
    }
    ByteBlob& operator=(ByteBlob&& o) noexcept {
        if (this == &o) return *this;
        delete[] data_;
        data_ = o.data_;
        size_ = o.size_;
        o.data_ = nullptr;
        o.size_ = 0;
        return *this;
    }
};
```

Hoặc **Rule of Zero:**

```cpp
class ByteBlob {
    std::vector<unsigned char> bytes_;
public:
    explicit ByteBlob(std::size_t n) : bytes_(n) {}
    // move/copy/dtor = compiler default
};
```

## Common Mistakes

1. **Move không reset source** → double free.
2. **Move const object** — move ctor cần non-const `T&&`; `const T&&` thường fallback copy.
3. **Khai báo copy mà quên move** → moves degrade to copies.
4. **Self-move UB** không guard.
5. **Assume moved-from empty** — chỉ safe: destroy hoặc assign; không portable assume `.empty()`.
6. **Move rvalue reference member** — advanced pitfall (Bài 6).

## Deep Dive

### Moved-from state

Standard: moved-from object **valid** — destroy và assign lại OK; **không** guarantee nội dung cụ thể.

### `noexcept` và `vector`

`std::vector<T>::resize/realloc` — nếu `T` move ctor noexcept → move elements; else copy (strong guarantee historical).

### Compiler elision vs move

```cpp
return std::move(local);  // often PESSIMIZATION — NRVO first
return local;             // prefer — elision + move fallback
```

## Practice

### Level 1 — Basic (~5)

**L1.1** Move ctor signature chuẩn?

**L1.2** Sau move, có gọi dtor source không? Khi nào?

**L1.3** `T&&` param move ctor — nhận category gì?

**L1.4** Vì sao reset pointer source về nullptr?

**L1.5** `= default` move khi nào an toàn?

### Level 2 — Understanding (~5)

**L2.1** Rule of Five list đủ 5.

**L2.2** User-declared dtor ảnh hưởng implicit move thế nào (C++11)?

**L2.3** `noexcept` on move — liên hệ vector.

**L2.4** Move assign vs move ctor — identity object?

**L2.5** `const T&&` — move ctor gọi không?

### Level 3 — Application (~3)

**L3.1** Add move to `StringLite` / `ByteBlob`; trace cout.

**L3.2** `JobSystem::submit(Task&&)` — implement stub.

**L3.3** Class delete copy, default move — `FileHandle`.

### Level 4 — Challenge (~2)

**L4.1** Implement move-only `UniqueBlob` wrapper.

**L4.2** Benchmark copy vs move 10MB string — ratio?

### Level 5 — Expert Challenge

**L5.1** Move semantics với `std::atomic` member — tại sao move thường deleted?

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
`T(T&& other) noexcept;` (noexcept recommended)

### L1.2
Có — source destructor chạy end scope; phải valid empty state.

### L1.3
xvalue (and binds rvalue ref param).

### L1.4
Tránh dtor source `delete[]` cùng pointer đã steal.

### L1.5
All members movable; no invariant cần manual cleanup logic conflict.

### L2.1
Dtor, copy ctor, copy assign, move ctor, move assign.

### L2.2
C++11: user dtor → implicit move not generated; must `= default` explicit.

### L2.3
Vector realloc moves if noexcept move.

### L2.4
Move assign: same object id; move ctor: new object.

### L2.5
`const T&&` won't bind `T(T&&)` — calls copy if available.

### L3.1–L3.3
Standard implementations as examples 2–4.

### L4.1

```cpp
class UniqueBlob {
    std::unique_ptr<unsigned char[]> p_;
    size_t n_;
public:
    UniqueBlob(UniqueBlob&&) = default;
    UniqueBlob& operator=(UniqueBlob&&) = default;
    UniqueBlob(const UniqueBlob&) = delete;
    UniqueBlob& operator=(const UniqueBlob&) = delete;
};
```

### L4.2
Move ~pointer swap; copy ~10MB memcpy — orders of magnitude slower.

### L5.1
Atomic not movable in general — deleted or not trivial.

</details>

## Debugging Challenge

```cpp
class Handle {
    int* p_;
public:
    Handle(int* p) : p_(p) {}
    ~Handle() { delete p_; }
    Handle(Handle&& o) : p_(o.p_) {}  // bug: missing ?
};
```

1. Missing step?
2. Runtime symptom?
3. Fix + noexcept?
4. = default safe?
5. unique_ptr alternative?

<details>
<summary>SPOILER — Debugging</summary>

1. Missing `o.p_ = nullptr` reset.
2. Double delete both handles.
3. Steal + null source + `noexcept`.
4. Not if raw pointer — need manual or use `unique_ptr<int>`.
5. `std::unique_ptr<int> p_;` Rule of Zero.

</details>

## Quiz

1. Move O(?) so với deep copy buffer lớn?
2. Moved-from object có thể destroy không?
3. Rule of Five vs Rule of Zero?
4. Vì sao move ctor thường `noexcept`?
5. User copy ctor declared — move implicit?

## Homework

1. Hoàn thiện Rule of Five cho `ByteBlob`.
2. Thử `vector<SlowMove>` vs `vector<FastMove noexcept>` — quan sát copy ctor count.
3. Đọc Meyers Item 23–25.

## What You Should Remember

- Move = **transfer**, không copy bytes.
- **Valid but unspecified** moved-from.
- Declare **five** hoặc dùng **Rule of Zero**.
- **`noexcept` move** — container performance.
- Copy declared → **explicit** move `= default`.

## Next Lesson

**Bài 4 — `std::move`: cast, không phải move**.
