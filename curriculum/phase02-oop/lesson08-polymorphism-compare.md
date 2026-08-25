# Bài 8 — Runtime vs Compile-time Polymorphism (Templates Preview)

> Phase 2 · Object-Oriented C++ · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **runtime polymorphism** (virtual) và **compile-time** (templates).
2. Biết **khi nào chọn** virtual vs template — perf, coupling, binary size.
3. Viết **function template** đơn giản `max`, `print`.
4. Hiểu **monomorphization** (compiler sinh nhiều bản hàm) ở mức khái niệm.
5. Nhận **std::vector<T>** là template — bridge tới Phase 4/7.

## Điều kiện tiên quyết

- Bài 5–7: virtual, interface, composition.
- Phase 1: function overloading, `auto` (optional).

## Khái niệm

| | Runtime (virtual) | Compile-time (templates) |
|---|-------------------|---------------------------|
| **Binding** | Dynamic qua vtable | Static — type known at compile |
| **Cost** | Indirection, vtable | Code bloat nếu nhiều `T` |
| **Flexibility** | Plugin, runtime swap | Type phải visible lúc compile |
| **Typical API** | `IWriter&` | `template<typename T> void f(T&)` |

```
Virtual:
  writer.write("x")  →  jump vtable → FileWriter::write

Template:
  sort(v.begin(), v.end())  →  compiler generates sort<int> for this call
```

**Không đối lập:** có thể **compose** — template algorithm trên iterator; virtual sink cuối pipeline.

## Mental Model

```
template<typename Numeric>
Numeric clamp(Numeric v, Numeric lo, Numeric hi) {
    if (v < lo) return lo;
    if (v > hi) return hi;
    return v;
}

// Compiler emits:
//   clamp<int>(...)
//   clamp<double>(...)   // nếu cả hai được gọi
```

## Syntax

```cpp
template <typename T>
const T& maxRef(const T& a, const T& b) {
    return (a < b) ? b : a;
}

template <typename Container>
void printAll(const Container& c) {
    for (const auto& x : c)
        std::cout << x << ' ';
    std::cout << '\n';
}
```

**Class template preview:**

```cpp
template <typename T>
class Box {
public:
    explicit Box(T value) : value_{std::move(value)} {}
    const T& get() const { return value_; }

private:
    T value_;
};
```

**Constraints preview (Phase 7/8):** `requires` / concepts — hiện dùng `static_assert` hoặc SFINAE nâng cao.

## Ví dụ 1 — Beginner

Cùng logic, nhiều kiểu — không virtual:

```cpp
#include <iostream>
#include <string>

template <typename T>
T minVal(T a, T b) {
    return (a < b) ? a : b;
}

int main() {
    std::cout << minVal(3, 7) << '\n';
    std::cout << minVal(3.14, 2.72) << '\n';
    std::cout << minVal(std::string("a"), std::string("b")) << '\n';
}
```

`T` phải hỗ trợ `operator<` — contract implicit.

## Ví dụ 2 — Real World

**Hot path** game math — template tránh virtual:

```cpp
template <typename Scalar>
struct Vec3T {
    Scalar x{}, y{}, z{};

    Vec3T operator+(const Vec3T& o) const {
        return {x + o.x, y + o.y, z + o.z};
    }
};

using Vec3f = Vec3T<float>;
using Vec3d = Vec3T<double>;
```

Render loop gọi `Vec3f` — inline, không vtable.

**Config / plugin path** — virtual `IRenderBackend` (Bài 5) khi swap DLL runtime.

## Ví dụ 3 — Common Mistake

Template trong `.cpp` không export instantiation → **linker error**:

```cpp
// utils.cpp
template<typename T> void foo(T) { /* ... */ }
// utils.cpp only — main.cpp gọi foo(1) → undefined reference
```

**Fix:** template **definition** trong header (hoặc explicit instantiation).

## Ví dụ 4 — Professional

**Type erasure lite** — runtime API bọc template (stdlib `std::function` pattern preview):

```cpp
class Drawable {
public:
    template <typename T>
    Drawable(T obj) : self_{std::make_unique<Model<T>>(std::move(obj))} {}

    void draw() { self_->draw(); }

private:
    struct Concept {
        virtual ~Concept() = default;
        virtual void draw() = 0;
    };
    template <typename T>
    struct Model : Concept {
        T obj_;
        explicit Model(T o) : obj_{std::move(o)} {}
        void draw() override { obj_.draw(); }
    };
    std::unique_ptr<Concept> self_;
};
```

Hybrid: compile-time variety bên trong, runtime boundary bên ngoài.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Template mọi nơi thay virtual | Binary lớn, compile chậm |
| Virtual trong inner loop numeric | Miss inline, cache miss |
| Implicit contract không document | Error message khó đọc |
| ODR với template misuse | Link hoặc UB hiếm |

## Deep Dive

- **Duck typing:** `T` cần operations, không cần inherit base.
- **CRTP** (Phase 7): static polymorphism không vtable.
- **`if constexpr`** (C++17): branch compile-time trong template.

## Practice

### Level 1 — Basic (~5)

1. `template<typename T> T square(T x)`.
2. Gọi với `int`, `double`.
3. `printTwice(T x)` in 2 lần.
4. `Box<int>`, `Box<std::string>`.
5. Giải thích vì sao template header thường nằm `.h`.

### Level 2 — Understanding (~5)

6. Virtual vs template — chọn cho plugin audio backend?
7. Code bloat là gì với template?
8. `vector<int>` vs `vector<double>` — mấy class?
9. Template type check xảy ra lúc nào?
10. `auto` với template function argument deduction?

### Level 3 — Application (~3)

11. `average(Container)` template — range-for (preview).
12. So sánh `IComparable` virtual vs `template<typename T> compare(T,T)`.
13. Benchmark mental: 1M virtual calls vs templated — giả thuyết.

### Level 4 — Challenge (~2)

14. Sketch type-erasure `Drawable` như trên — giải thích trade-off.
15. Khi nào **cả** virtual interface **và** template impl (NVI + template helper)?

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Plugin backend runtime → virtual/interface.
- Template mỗi `T` → separate function instantiation → bloat.
- Type check at compile → error at call site.

### Level 3–4
- `average`: sum / size; requires `+=`, `/`.
- Hybrid: public virtual thin, private template crunch data.

</details>

## Debugging Challenge

```cpp
template<typename T>
void swapWrong(T a, T b) {
    T tmp = a; a = b; b = tmp;
}
int x=1,y=2; swapWrong(x,y); // x,y unchanged — why?
```

<details>
<summary>SPOILER — Debugging</summary>

Tham số by value — swap local copies. **Fix:** `template<typename T> void swap(T& a, T& b)` hoặc `std::swap`.

</details>

## Quiz

1. Runtime polymorphism mechanism?
2. Compile-time polymorphism mechanism?
3. Template có thể thay mọi virtual không?
4. Monomorphization nghĩa là gì?
5. Phase nào đi sâu templates?

## Homework

1. Viết `clamp` template cho int/double.
2. Bảng so sánh 1 trang: virtual vs template cho renderer.
3. Đọc error message compiler khi `T` thiếu `operator<`.

## Điều cần nhớ

- **Virtual = runtime, extensibility, binary boundaries.**
- **Template = compile-time, performance, generic algorithms.**
- Chọn theo **when type known** và **need open set**.
- `static`/`friend` là công cụ khác — Bài 9.

## Bài tiếp theo

**Bài 9 — static members & friend (tránh lạm dụng)**
