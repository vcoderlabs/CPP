# Bài 2 — Rule of 0: default nên là gì

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Phát biểu **Rule of 0** — không viết dtor/copy/move tùy chỉnh khi không cần.
2. Chọn members **tự RAII** (`string`, `vector`, `unique_ptr`) thay raw pointer.
3. Hiểu compiler **implicitly declared** special members khi nào `= default` vs `= delete`.
4. Nhận code vi phạm Rule of 0 sớm — raw owning pointer trong class “data-only”.
5. Refactor legacy class sang Rule of 0.

## Điều kiện tiên quyết

- Bài 1 (RAII).
- Phase 2: ctor/dtor, `= default`/`= delete`.

## Khái niệm

**Rule of 0 (Herb Sutter / Scott Meyers):** class **không trực tiếp** quản lý resource → **để compiler** sinh destructor, copy/move constructor, copy/move assignment — vì **members** đã làm đúng.

```
Class KHÔNG owns raw resource
    → members: std::string, std::vector, std::unique_ptr, ...
    → Rule of 0: zero special member functions viết tay
```

Ngược lại: class **owns** raw `FILE*`, `int*`, socket fd → **Rule of 3/5** (Bài 3) hoặc bọc thành member RAII.

## Mental Model

```
PlayerProfile (Rule of 0)
┌─────────────────────────┐
│ std::string name_       │──► string dtor frees heap của string
│ std::vector<int> scores_│──► vector dtor frees buffer
└─────────────────────────┘
~PlayerProfile compiler-generated → gọi ~string, ~vector theo thứ tự ngược
```

Bạn **không** viết `~PlayerProfile()` trừ khi có logic ngoài members.

## Cú pháp

```cpp
class Widget {
public:
    Widget() = default;
    Widget(std::string name, std::vector<int> data)
        : name_{std::move(name)}, data_{std::move(data)} {}

    // KHÔNG khai báo: ~Widget, Widget(const Widget&), Widget(Widget&&), ...

private:
    std::string name_;
    std::vector<int> data_;
};
```

**`= default` explicit** khi cần giữ triviality hoặc vtable policy — hiếm với Rule of 0 thuần.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>
#include <vector>

class TodoList {
public:
    TodoList() = default;
    explicit TodoList(std::vector<std::string> items)
        : items_{std::move(items)} {}

    void add(std::string item) { items_.push_back(std::move(item)); }
    std::size_t size() const { return items_.size(); }

private:
    std::vector<std::string> items_;
};

int main() {
    TodoList a;
    a.add("Learn RAII");
    TodoList b = a;  // copy OK — vector copy deep
    std::cout << b.size() << '\n';
}
```

## Ví dụ 2 — Real World

Game entity component **chỉ data** — ECS-friendly:

```cpp
#include <string>

struct TransformComponent {
    float x{0}, y{0}, z{0};
    float yaw{0};
};

struct NameTag {
    std::string displayName;
    // Rule of 0 — copy/move entity metadata an toàn
};
```

Composition + Rule of 0 → dễ test, ít bug ownership.

## Ví dụ 3 — Common Mistake

Empty dtor “cho chắc” + raw pointer member:

```cpp
class Bad {
public:
    Bad() : p_{new int{0}} {}
    ~Bad() { delete p_; }  // Rule of 3 bắt buộc — nhưng author quên copy
private:
    int* p_;
};
// Compiler sinh copy ctor shallow → double-free
```

**Sửa Rule of 0:** `std::unique_ptr<int> p_;` — không viết dtor.

## Ví dụ 4 — Professional

Server session state — move-only container bên trong, class vẫn Rule of 0:

```cpp
#include <memory>
#include <string>
#include <unordered_map>

class SessionState {
public:
    SessionState(std::string sessionId, std::unordered_map<std::string, std::string> kv)
        : sessionId_{std::move(sessionId)}, kv_{std::move(kv)} {}

    const std::string& id() const { return sessionId_; }

private:
    std::string sessionId_;
    std::unordered_map<std::string, std::string> kv_;
};
```

Copy map lớn có thể đắt — nếu cần move-only **type**, dùng `= delete` copy ở **class level** (không phải Rule of 0 thuần) — Bài 3.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Raw `T*` member “tạm” | Phá Rule of 0 → phải Rule of 3/5 |
| Viết dtor rỗng + member có `vector` | Che giấu warning; đôi khi ảnh hưởng `=trivially_destructible` |
| `= default` copy nhưng member move-only | Copy bị `= delete` implicitly |
| Dùng `shared_ptr` mặc định | Overhead không cần — ưu tiên `unique_ptr` (Bài 4) |

## Deep Dive

- **Implicitly deleted:** có reference member hoặc `const` member → copy assign thường deleted.
- **Three-way comparison** `operator<=>` C++20 — Rule of 0 class thường dùng `= default`.
- **PImpl idiom** — class handle Rule of 0 nếu impl class cũng Rule of 0 (Phase 12).

## Practice

### Level 1 — Basic (~5)

1. Rule of 0 nói gì về số special member viết tay?
2. Liệt kê 3 STL types phù hợp làm members Rule of 0.
3. Copy `TodoList` ở ví dụ 1 — ai free memory của strings?
4. Khi nào **không** áp dụng Rule of 0?
5. `= default` destructor khác không khai báo gì?

### Level 2 — Understanding (~5)

6. Compiler-generated copy ctor làm gì với từng member?
7. Member `unique_ptr` → copy class bị gì?
8. Empty user-declared dtor có làm class non-trivial không?
9. Rule of 0 vs “struct POD” — giống/khác?
10. Vì sao `vector<T*>` vẫn Rule of 0 nhưng **không** own pointed objects?

### Level 3 — Application (~3)

11. Refactor `Bad` (ví dụ 3) sang `unique_ptr<int>`.
12. Viết `EmailMessage` (from, subject, body `string`) — Rule of 0, method `preview()` const.
13. Thêm member `std::optional<int>` — có cần viết dtor không?

### Level 4 — Challenge (~2)

14. Audit class cũ của bạn: tìm raw owning pointer → đề xuất Rule of 0 refactor.
15. Thiết kế `Inventory` dùng `vector<Item>` — `Item` Rule of 0; giải thích copy inventory.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Rule of 0: không viết dtor/copy/move/assign nếu class không own raw resource trực tiếp.
- `unique_ptr` member → copy ctor/assign **deleted**; move OK.
- `vector<T*>`: vector owns **pointers**, not `*T` — cần policy riêng hoặc `vector<unique_ptr<T>>`.

### Level 3–4
- `Bad` fix: `std::unique_ptr<int> p_ = std::make_unique<int>(0);`
- `optional` member: Rule of 0 vẫn đủ — optional dtor gọi khi có value.

</details>

## Debugging Challenge

```cpp
class Team {
public:
    Team(std::string name) : name_{name} {}
    ~Team() = default;
    Team(const Team&) = delete;
    Team& operator=(const Team&) = delete;
private:
    std::vector<std::string> members_;
    std::string name_;
};

void grow(Team t) { /* ... */ }
Team t{"Alpha"};
grow(t);  // error
```

Giải thích lỗi compile. Có phải Rule of 0 sai? Sửa nếu muốn pass vào `grow` by value.

<details>
<summary>SPOILER — Debugging</summary>

**Không phải Rule of 0 sai** — author **chủ đích** delete copy (identity type). `grow(t)` cần `Team&` hoặc `const Team&`, hoặc implement move. Rule of 0 ≠ “phải copy được”.

</details>

## Quiz

1. Rule of 0 khuyên viết mấy dtor/copy/move tay?
2. Type member nào khiến class không copy được?
3. Raw `new` trong class vi phạm rule nào?
4. `std::string` trong class giúp Rule of 0 thế nào?
5. Ưu tiên smart pointer nào cho exclusive ownership?

## Homework

1. Chuyển một class Phase 2 sang Rule of 0 hoàn toàn.
2. Compile với `-Wall`; ghi nhận warnings về special members.
3. Đọc cppreference “Special member functions” — khi nào implicitly deleted?

## Điều cần nhớ

- **Default = Rule of 0** — compose RAII members, đừng viết boilerplate.
- **Raw owning pointer trong class** = signal đỏ → `unique_ptr` hoặc Rule of 3/5.
- **Copy hay move** là quyết định **API**, không phải “Rule of 0 cấm copy”.
- **`new`/`delete` trong class body** gần như luôn sai hướng Modern C++.

## Bài tiếp theo

**Bài 3 — Rule of 3 và Rule of 5**
