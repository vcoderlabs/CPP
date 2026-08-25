# Bài 4 — std::unique_ptr: exclusive ownership

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Dùng **`std::unique_ptr`** làm default cho **exclusive ownership** heap object.
2. Tạo bằng **`std::make_unique`** (C++14) — không raw `new` trong logic.
3. Transfer ownership bằng **move** — không copy.
4. Dùng **`unique_ptr<T[]>`** cho array; biết **`std::vector`** thường thay thế tốt hơn.
5. Truyền ownership qua API: by value move, return `unique_ptr`, `release`/`reset` hiếm khi cần.

## Điều kiện tiên quyết

- Bài 1–3 (RAII, Rule of 0/3/5).
- Phase 1: pointers, move preview (Phase 5 sâu hơn).

## Khái niệm

**`unique_ptr<T>`** = một con trỏ owning, size nhỏ (thường = raw pointer), **zero overhead** khi không dùng custom deleter.

```
unique_ptr owns ──► object on heap
     │
     └─ dtor → delete (hoặc custom deleter)
```

**Vì sao `new`/`delete` obsolete trong app code:**

- Mọi exit path phải delete — exception = leak.
- Ownership không thể hiện trong type system (`T*` ai cũng pass được).
- `make_unique` **exception-safe** khi construct phức tạp.

## Mental Model

```
auto p = make_unique<Foo>(args);
┌─────────────┐     ┌──────────┐
│ unique_ptr  │────►│ Foo heap │
└─────────────┘     └──────────┘

auto q = std::move(p);
p → null          q → owns Foo
```

## Cú pháp

```cpp
#include <memory>

auto p = std::make_unique<int>(42);
auto obj = std::make_unique<MyClass>(arg1, arg2);

// Không copy:
// auto q = p;  // ERROR

auto q = std::move(p);  // transfer
if (!p) { /* empty */ }

p.reset();              // destroy owned, null
p.reset(new int{7});    // tránh — dùng make_unique
Raw* leaked = p.release(); // hiếm — caller phải delete

// Array:
auto arr = std::make_unique<int[]>(100);
// Hoặc: std::vector<int> v(100);
```

**CMake/VS Code:** `#include <memory>` — C++14 trở lên (`make_unique`). Windows MSVC, macOS Clang, Linux GCC đều hỗ trợ.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Player {
    std::string name;
    explicit Player(std::string n) : name{std::move(n)} {
        std::cout << "join " << name << '\n';
    }
    ~Player() { std::cout << "leave " << name << '\n'; }
};

int main() {
    auto p = std::make_unique<Player>("An");
    auto q = std::move(p);
    if (!p) std::cout << "p empty\n";
}  // ~Player via q
```

## Ví dụ 2 — Real World

Factory trả ownership — caller rõ ràng:

```cpp
#include <memory>
#include <stdexcept>
#include <string>

class ISession;  // abstract — Phase 2

std::unique_ptr<ISession> createTcpSession(const std::string& host, unsigned short port) {
    // parse, connect...
    if (host.empty()) throw std::invalid_argument("host");
    // return std::make_unique<TcpSession>(host, port);
    return nullptr;  // placeholder
}

void serverMain() {
    auto session = createTcpSession("127.0.0.1", 7777);
    // session owns connection — scope end closes
}
```

**Pattern:** return `unique_ptr` base = polymorphic ownership an toàn (virtual dtor trên base).

## Ví dụ 3 — Common Mistake

```cpp
void process(int* raw) { /* ... */ }

void caller() {
    auto p = std::make_unique<int>(1);
    process(p.get());       // OK — borrow non-owning
    process(p.release());   // BUG — mất ownership, ai delete?
}
```

**Quy tắc:** `.get()` cho **borrow**; `.release()` chỉ khi API legacy **nhận** ownership.

Mix `unique_ptr` và raw delete:

```cpp
int* raw = new int{1};
std::unique_ptr<int> p{raw};
delete raw;  // DOUBLE DELETE with ~unique_ptr
```

Dùng **chỉ** `make_unique`.

## Ví dụ 4 — Professional

Pimpl + unique_ptr — compile firewall (Phase 12 preview):

```cpp
// Widget.h
#include <memory>
class Widget {
public:
    Widget();
    ~Widget();  // must be defined where Impl complete
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;
private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

Move-only handle; copy deleted implicitly nếu không implement.

Container owning:

```cpp
#include <memory>
#include <vector>

std::vector<std::unique_ptr<Player>> roster;
roster.push_back(std::make_unique<Player>("B"));
// roster[i] unique — iterate by reference
```

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Copy `unique_ptr` | Compile error (good) — dùng `shared_ptr` nếu thật sự cần share |
| `get()` lưu lâu dài | Dangling nếu owner destroy |
| `new` + `unique_ptr` riêng | Exception leak giữa hai dòng |
| Dùng `unique_ptr` mọi nơi | `vector`, stack object thường đủ |

## Deep Dive

- **Custom deleter:** `unique_ptr<FILE, decltype(&fclose)>` — RAII C API.
- **`unique_ptr` in STL containers** — phải move khi insert (no copy).
- **Array specialization** `delete[]` tự động.

## Practice

### Level 1 — Basic (~5)

1. `unique_ptr` copy được không?
2. Tạo `unique_ptr<string>` bằng gì?
3. Sau `std::move(p)`, `p` trỏ đâu?
4. Khác `p.reset()` và `p = make_unique<T>()`?
5. Vì sao prefer `make_unique` over `unique_ptr<T>(new T)`?

### Level 2 — Understanding (~5)

6. Size `unique_ptr<int>` vs `int*`?
7. Pass `unique_ptr` vào hàm: by value vs `const unique_ptr&`?
8. Return `unique_ptr` từ factory — copy elision?
9. `vector<unique_ptr<T>>` sort — vấn đề gì?
10. Khi nào `vector` thay `unique_ptr[]`?

### Level 3 — Application (~3)

11. Refactor raw `new`/`delete` thành `make_unique`.
12. Hàm `std::unique_ptr<Widget> cloneOrNull(const Widget&)` — nếu không copy được thì thiết kế sao?
13. `vector<unique_ptr<Entity>>` + erase remove idiom sketch.

### Level 4 — Challenge (~2)

14. RAII wrapper FILE* với custom deleter + `unique_ptr`.
15. API nhận `unique_ptr<Connection>` — document ownership transfer comment style.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- No copy; move transfers; empty ptr null.
- Pass by value = consume ownership; `const&` = borrow không lấy ownership.
- RVO/NRVO on return `unique_ptr`.

### Level 3–4
- FILE deleter: `using FilePtr = std::unique_ptr<FILE, int(*)(FILE*)>;` + `fclose`.
- Clone: return new object or optional — không clone unique resource.

</details>

## Debugging Challenge

```cpp
#include <memory>

struct Node { int v; Node* next; };

int main() {
    auto head = std::make_unique<Node>();
    head->next = new Node{2, nullptr};
    return 0;
}
```

Leak ở đâu? Sửa Modern.

<details>
<summary>SPOILER — Debugging</summary>

`head` owns first node only; `next` raw owning → leak. **Fix:** `std::unique_ptr<Node> next;` recursive list, hoặc `vector<int>` thay linked list cho bài tập.

</details>

## Quiz

1. Ownership model của `unique_ptr`?
2. Hàm factory nên return gì?
3. `.get()` ownership hay borrow?
4. `make_unique` cần C++ mấy?
5. Array heap — `unique_ptr[]` hay `vector` default?

## Homework

1. Thay mọi `new`/`delete` trong project nhỏ bằng `unique_ptr`/`vector`.
2. Viết factory return `unique_ptr<Base>`.
3. Thử compile copy `unique_ptr` — đọc error message.

## Điều cần nhớ

- **`unique_ptr` = default owning pointer** — exclusive, move-only.
- **`make_unique` + không raw `new`** — exception-safe, readable.
- **`.get()` = borrow** — document lifetime.
- **`shared_ptr` chỉ khi thật sự share** (Bài 5).

## Bài tiếp theo

**Bài 5 — std::shared_ptr / std::weak_ptr: shared ownership & cycles**
