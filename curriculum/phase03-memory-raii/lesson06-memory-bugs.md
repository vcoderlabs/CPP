# Bài 6 — Dangling pointer, use-after-free, double-free, memory leak

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. **Định nghĩa** và **nhận diện** bằng mắt: dangling, UAF, double-free, leak.
2. Liên kết bug với **lifetime** và **ownership** — không chỉ “pointer sai”.
3. Phân biệt **non-owning pointer/reference** hợp lệ vs dangling.
4. Chiến lược **phòng**: RAII, scope hẹp, không return ref tới local, `unique_ptr`.
5. **Chẩn đoán** bằng reasoning + sanitizer (Bài 9) — không đoán mò.

## Điều kiện tiên quyết

- Bài 1–5 (RAII, smart pointers).
- Phase 1: pointers, references, stack lifetime.

## Khái niệm

| Bug | Định nghĩa | Thường thấy khi |
|-----|------------|-----------------|
| **Dangling** | Pointer/ref trỏ tới storage **đã hết lifetime** | Return `&local`, iterator invalidate |
| **Use-after-free (UAF)** | **Truy cập** memory đã free | Dangling + dereference |
| **Double-free** | `delete`/dtor **hai lần** cùng allocation | Shallow copy, manual delete + dtor |
| **Memory leak** | Không free memory còn reachable | Early return, lost pointer, cycle |

**Undefined Behavior (UB):** compiler/OS có thể “chạy đúng” lúc test — production crash ngẫu nhiên.

## Mental Model

```
void f() {
    int x = 1;
    int* p = &x;
}  // x destroyed
// p dangling — *p is UAF

int* q = new int{1};
delete q;
delete q;  // double-free

int* r = new int{2};
// forgot delete — leak
```

```
Fix mental model:
  Owner: unique_ptr / stack object
  Observer: raw pointer/ref — MUST NOT outlive owner
```

## Cú pháp / Pattern an toàn

```cpp
// BAD
int& badRef() { int x = 0; return x; }

// GOOD
std::string makeName() { return "An"; }  // return by value

// Observer — document lifetime
void print(const std::string& s);  // caller keeps string alive

// Owning
auto data = std::make_unique<Buffer>(...);
const Buffer* view = data.get();  // view valid while data alive
```

## Ví dụ 1 — Beginner

Dangling reference:

```cpp
#include <iostream>

const int& broken() {
    int local = 42;
    return local;  // dangling reference
}

int main() {
    const int& r = broken();
    std::cout << r << '\n';  // UB — có thể in 42 “may mắn”
}
```

**Fix:** return `int` by value hoặc `std::optional<int>`.

## Ví dụ 2 — Real World

Session pointer trong game server — non-owning handle:

```cpp
#include <memory>
#include <unordered_map>

class Session { /* ... */ };

class SessionManager {
public:
    Session* find(std::uint64_t id) {
        auto it = sessions_.find(id);
        return it == sessions_.end() ? nullptr : it->second.get();
    }
    void remove(std::uint64_t id) { sessions_.erase(id); }

private:
    std::unordered_map<std::uint64_t, std::unique_ptr<Session>> sessions_;
};

void handlePacket(SessionManager& mgr, std::uint64_t id) {
    Session* s = mgr.find(id);
    if (!s) return;
    // MUST NOT store s past async callback unless Session guaranteed alive
    mgr.remove(id);
    // s now dangling if still held elsewhere
}
```

**Rule:** async code cần `weak_ptr` hoặc id lookup lại — không giữ raw `Session*`.

## Ví dụ 3 — Common Mistake

Double-free sau shallow copy:

```cpp
class Dup {
public:
    explicit Dup(int v) : p_{new int{v}} {}
    ~Dup() { delete p_; }
private:
    int* p_;
};
// implicit copy ctor → two Dup delete same p_
```

**Fix Modern:** `std::unique_ptr<int> p_;` — không copy.

## Ví dụ 4 — Professional

Iterator invalidation preview (Phase 4):

```cpp
#include <vector>

void invalidateDemo(std::vector<int>& v) {
    int* p = &v[0];
    v.push_back(99);  // reallocate possible
    // *p — UAF if reallocated
}
```

**Fix:** dùng index, iterator sau mutate, hoặc reserve trước.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Cache raw pointer qua `remove` | UAF trong tick/async |
| `delete` rồi dùng pointer | UAF |
| `shared_ptr` cycle | Leak — không phải dangling |
| “Null check đủ an toàn” | Dangling ≠ null — địa chỉ “hợp lệ nhìn” vẫn UB |

## Deep Dive

- **Temporal memory safety:** Rust borrow checker vs C++ convention + tools.
- **Poisoned memory:** allocator may reuse freed slot — UAF corrupt silently.
- **ASan** báo heap-use-after-free, double-free, leak (Bài 9).

## Practice

### Level 1 — Basic (~5)

1. Dangling pointer là gì?
2. UAF khác dangling thế nào?
3. Double-free xảy ra sau shallow copy — tại sao?
4. Leak: process exit OS thu hồi — vì sao vẫn bug?
5. Non-owning pointer an toàn khi nào?

### Level 2 — Understanding (~5)

6. `return std::string&` từ local — bug gì?
7. `unique_ptr::get()` sau `reset()` — gì?
8. `shared_ptr` cycle — leak hay UAF?
9. Vector reallocate ảnh hưởng pointer cache?
10. Sanitizer nào bắt UAF?

### Level 3 — Application (~3)

11. Sửa `broken()` return value an toàn.
12. Thiết kế API: `Session&` vs `Session*` vs `shared_ptr` cho callback 5s sau.
13. Viết comment ownership cho hàm nhận `const Widget*`.

### Level 4 — Challenge (~2)

14. Trace bug: factory return `T*`, caller `delete`, factory cũng giữ pointer — double-free sketch.
15. Checklist 5 câu review code memory safety trước merge.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Dangling = address outlives object; UAF = access that storage.
- Leak matters in servers long uptime, repeated alloc.
- After reset, raw from get() dangling.

### Level 3–4
- Async: store id + lookup, or `weak_ptr<Session>`.
- Factory must transfer ownership `unique_ptr` — single owner delete.

</details>

## Debugging Challenge

```cpp
#include <iostream>

std::string* makeGreeting() {
    auto s = new std::string("hi");
    return s;
}

int main() {
    std::string* p = makeGreeting();
    std::cout << *p << '\n';
    delete p;
    std::cout << *p << '\n';
    delete p;
}
```

Liệt kê từng dòng UB/leak. Sửa Modern.

<details>
<summary>SPOILER — Debugging</summary>

Line 2: UAF after first delete. Line 3: double-free. **Fix:** return `std::string` by value or `unique_ptr<string>`; no manual delete in caller.

</details>

## Quiz

1. Dangling vs null pointer?
2. Shallow copy + dtor → bug gì?
3. Observer pointer rule?
4. Vector push_back invalidates gì?
5. Tool chẩn đoán leak/UAF?

## Homework

1. Tìm 3 pattern dangling trong code mẫu (tự viết).
2. Refactor `makeGreeting` → return by value.
3. Chuẩn bị Bài 9: ghi flag sanitizer cho OS bạn dùng.

## Điều cần nhớ

- **Lifetime trước pointer** — hỏi “ai own? còn sống bao lâu?”
- **Một owner, một delete path** — `unique_ptr`/RAII.
- **UB có thể im lặng** — dùng sanitizer, không tin “chạy được”.
- **Raw pointer mặc định = observer**, không owner.

## Bài tiếp theo

**Bài 7 — Stack/heap memory layout exercises**
