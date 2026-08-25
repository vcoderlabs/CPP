# Bài 4 — `std::move`: Cast, không phải move — và các misuse

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích **`std::move` không di chuyển gì** — chỉ `static_cast` sang rvalue reference.
2. Phân biệt **where move happens** (overload/ctor) vs **where cast happens** (`std::move`).
3. Nhận diện **misuse**: move const, double move, move return local, move và dùng lại.
4. Biết **`std::move` vs `std::forward`** — scope khác nhau (forwarding Bài 5).
5. Dùng `std::move` **có chủ đích** trong API sink / factory / container insert.

## Điều kiện tiên quyết

- Bài 1: xvalue.
- Bài 3: move ctor/assign thực sự “move”.
- `<utility>` header.

## Khái niệm

Implementation chuẩn (rút gọn):

```cpp
namespace std {
template<typename T>
constexpr std::remove_reference_t<T>&& move(T&& t) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(t);
}
}
```

**Không** có logic allocate/deallocate — chỉ **đổi value category** expression thành rvalue (xvalue nếu từ lvalue).

```
std::move(x)  →  xvalue expression
       │
       └──► overload resolution chọn T(T&&) hoặc operator=(T&&)
                 │
                 └──► ĐÂY mới là "move thật"
```

### Tên gây hiểu nhầm lịch sử

`std::move` nên được mental-model là **`cast_to_rvalue`** — Meyers gọi là “cast that creates rvalue”.

## Mental Model

```
Timeline một dòng:

  std::vector<int> v = std::move(u);

  Step 1: std::move(u)     → biểu thức xvalue (u vẫn object stack)
  Step 2: vector move ctor → steal pointer từ u (move thật)
  Step 3: scope end        → ~u trên empty vector — OK
```

### Không move nếu không có move overload

```cpp
const std::string cs = "x";
auto s = std::move(cs);  // cast thành const string&& → COPY ctor (const move = copy)
```

## Syntax

```cpp
#include <utility>

void sink(std::string s);                    // by value — move/copy vào param
void sink2(std::string&& s);                 // rvalue ref — thường move vào trong
void store(std::string name) {
    members_.push_back(std::move(name));     // name sắp die — OK move
}

// Return — thường KHÔNG std::move(local)
std::vector<int> make() {
    std::vector<int> v{1, 2, 3};
    return v;           // NRVO / move elision
    // return std::move(v);  // BAD — block elision often
}
```

### Cross-platform build note

`std::move` C++11 — bật `-std=c++11` tối thiểu; curriculum dùng **C++17**.

## Ví dụ 1 — Beginner

Chứng minh `std::move` không đổi object ngay:

```cpp
#include <iostream>
#include <string>
#include <utility>

int main() {
    std::string a = "hello";
    std::string b = a;                    // copy
    std::cout << "a after copy: " << a << '\n';

    std::string c = std::move(a);         // move ctor
    std::cout << "a after move: " << a << '\n';  // often empty
    std::cout << "c: " << c << '\n';
}
```

**Quan sát VS Code debugger:** sau move ctor, xem `a` capacity/size — unspecified.

## Ví dụ 2 — Real World

Insert vào cache — tránh copy string lớn:

```cpp
#include <string>
#include <unordered_map>
#include <utility>

class AssetCache {
public:
    void put(std::string key, std::string path) {
        map_.emplace(std::move(key), std::move(path));
    }
    const std::string* find(const std::string& key) const {
        auto it = map_.find(key);
        return it == map_.end() ? nullptr : &it->second;
    }
private:
    std::unordered_map<std::string, std::string> map_;
};

void loadAsset(AssetCache& cache, std::string path) {
    std::string key = path;  // derive key
    cache.put(std::move(key), std::move(path));  // both moved — không copy 2 lần
}
```

## Ví dụ 3 — Common Mistake

**Misuse 1 — dùng sau move:**

```cpp
std::string build();
void use(std::string s);

void bad() {
    std::string s = build();
    use(std::move(s));
    log(s);  // logic bug — s unspecified
}
```

**Misuse 2 — move const:**

```cpp
void f(const std::string& s) {
    auto copy = std::move(s);  // vẫn COPY — const không move được
}
```

**Misuse 3 — `return std::move(local)`:**

```cpp
std::vector<int> make() {
    std::vector<int> v(1'000'000);
    return std::move(v);  // pessimization — prevents RVO
}
```

**Misuse 4 — move tham số rvalue reference:**

```cpp
void wrap(std::string&& s) {
    box_.set(std::move(s));  // OK — s là lvalue name trong body!
    // Phải std::move(s) vì tên s là lvalue
}
```

## Ví dụ 4 — Professional

Sink API pattern — nhận by value + move vào member:

```cpp
class Session {
public:
    void setPlayerName(std::string name) {
        playerName_ = std::move(name);  // 1 move vào member
    }
    // Call site:
    // session.setPlayerName(getName());  // prvalue → move into param
    // session.setPlayerName(existing);   // lvalue → copy into param (hoặc move nếu std::move(existing))
private:
    std::string playerName_;
};
```

**Pass-by-value + move** = copy elision từ temp + single move vào storage — idiom hiện đại.

## Common Mistakes

1. Nghĩ `std::move` thực hiện move.
2. **`std::move` const** → copy.
3. Dùng object **sau move** cho logic.
4. **`return std::move(local)`** chặn elision.
5. Quên **`std::move` named rvalue ref param** trong function body.
6. Move **subobject** shared — invalidate aliases.

## Deep Dive

### Expression value category after move call

`std::move(x)` là **xvalue** — full-expression kết thúc, không “xóa” `x`.

### `std::move` on universal reference — DON'T (Bài 5)

```cpp
template<typename T>
void bad(T&& u) {
    sink(std::move(u));  // luôn move — mất lvalue forwarding
}
```

Dùng `std::forward<T>(u)`.

### Algorithm `std::remove` + erase

Không liên quan `std::move` — tên gây nhầm; `remove` là swap-logic iterator.

## Practice

### Level 1 — Basic (~5)

**L1.1** `std::move` là hàm runtime hay constexpr cast?

**L1.2** Sau `auto b = std::move(a);`, `a` còn legal không?

**L1.3** Move const `const string s` — copy hay move?

**L1.4** Param `T&& x` trong body — cần std::move để move không?

**L1.5** `<utility>` còn cung cấp gì liên quan?

### Level 2 — Understanding (~5)

**L2.1** Vẽ 2 bước: cast vs move ctor.

**L2.2** Vì sao `return std::move(v)` xấu?

**L2.3** Pass-by-value sink lợi gì vs `const T&` + copy assign?

**L2.4** `vector::push_back(std::move(x))` — mấy lần move thật?

**L2.5** Double `std::move(x)` liên tiếp — vấn đề?

### Level 3 — Application (~3)

**L3.1** Refactor class setter dùng pass-by-value + move.

**L3.2** Viết `void consume(string&&)` và demo quên move trong body.

**L3.3** Trace log ctor/copy/move cho pipeline 5 dòng.

### Level 4 — Challenge (~2)

**L4.1** List 5 chỗ STL dùng move internally (`insert`, `emplace`, …).

**L4.2** Implement `move_only` helper `to_rvalue(T&)` — so sánh std::move.

### Level 5 — Expert Challenge

**L5.1** Audit 50-line module — label mỗi `std::move` necessary / harmful / redundant.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
constexpr cast — zero runtime cost nếu không gọi move ctor.

### L1.2
Legal — moved-from valid.

### L1.3
Copy — `const T&&` không gọi non-const move.

### L1.4
Cần — tên `x` là lvalue.

### L1.5
`std::forward`, `std::swap`, `exchange` (C++14).

### L2.1
[move call → xvalue] → [move ctor steals].

### L2.2
Blocks guaranteed RVO; forces move when copy elision free.

### L2.3
Temp → param direct construct; lvalue one copy then move to member vs copy+assign.

### L2.4
Typically one into vector element (realloc may move all).

### L2.5
Second move from empty — OK but redundant; first already emptied.

### L3.1–L3.3
See examples 2–4.

### L4.1
`vector::push_back`, `emplace_back`, `map::insert`, `optional::emplace`, `unique_ptr` ctor.

### L4.2
Same as std::move for non-const lvalues.

### L5.1
Rubric: necessary at last use; harmful before further read; redundant on prvalue.

</details>

## Debugging Challenge

```cpp
void add(std::vector<std::string>& v) {
    std::string s = "payload";
    v.push_back(std::move(s));
    processMetadata(s);  // bug?
}
```

1. Bug type?
2. Fix options?
3. `s` category trong push_back arg?
4. Sanitizer?
5. Code review comment?

<details>
<summary>SPOILER — Debugging</summary>

1. Logic — use after move.
2. process before move; or copy `s` trước; or pass metadata separately.
3. xvalue from std::move(s).
4. ASan maybe no; logic test fail.
5. "Do not read moved-from state; reorder or clone."

</details>

## Quiz

1. std::move làm gì ở mức implementation?
2. Move thật xảy ra ở đâu?
3. return std::move(local) vì sao tránh?
4. const object + std::move → ?
5. T&& param trong body là lvalue hay rvalue?

## Homework

1. Godbolt paste Example 1 — xem không có call `move` runtime.
2. Sửa một hàm có use-after-move trong code của bạn (hoặc snippet giả).
3. Meyers Item 23–25 checklist 5 điểm.

## What You Should Remember

- **`std::move` = cast to rvalue** — không move.
- Move thật = **move ctor/assign** được chọn.
- **Đừng** `return std::move(local)`.
- **Đừng** đọc moved-from (trừ destroy/assign).
- Named **`T&&` param** cần `std::move` để move tiếp.

## Next Lesson

**Bài 5 — Perfect forwarding & `std::forward`**.
