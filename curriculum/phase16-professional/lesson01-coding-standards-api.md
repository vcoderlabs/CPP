# Bài 1 — Coding Standards & API Design cho Team

> Phase 16 · Professional C++ · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Áp dụng **C++ Core Guidelines** vào style hàng ngày (không học thuộc số).
2. Thiết kế **API surface** rõ ownership, preconditions, thread-safety.
3. Tổ chức header/source, include guard, forward declare — giảm compile time.
4. Viết tên, namespace, và comment **tại sao** (không **cái gì** hiển nhiên).
5. Document breaking vs non-breaking API change cho thư viện nội bộ.

## Điều kiện tiên quyết

- Toàn bộ Phase 1–15 (ngôn ngữ + systems + domain).
- Phase 11: clang-format, clang-tidy intro.

## Khái niệm

**Coding standard** = tập quy ước giúp nhiều người đọc cùng một codebase như một người viết.

**API design** = ranh giới public của module/class/function — điều caller được phép assume.

Hai câu hỏi mỗi public function:

1. **Ownership**: ai own input/output? copy, borrow, transfer?
2. **Lifetime**: tham chiếu/trỏ/con trỏ valid đến khi nào?

## Mental Model

```text
Public API (stable, documented)
        │
Implementation detail (private, .cpp)
        │
Platform / third-party (asio, fmt — không leak vào public header nếu tránh được)
```

PIMPL giảm compile coupling khi ABI/header stability quan trọng.

## Syntax

Ownership rõ trong signature:

```cpp
// BAD: ai delete?
Widget* create_widget();

// GOOD: exclusive ownership transfer
std::unique_ptr<Widget> create_widget();

// Borrow: không own, không null (ref) hoặc optional (pointer)
void draw(const Widget& w);
void maybe_notify(const Widget* w);  // có thể nullptr — document
```

`[[nodiscard]]` cho factory/error returns:

```cpp
[[nodiscard]] bool try_connect(std::string_view host);
```

## Ví dụ 1 — Beginner

clang-format + `.clang-format` repo root:

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
ColumnLimit: 100
```

Chạy format trước commit — tranh cãi style giảm.

## Ví dụ 2 — Real World

Module `network` public header tối thiểu:

```cpp
#pragma once
#include <cstdint>
#include <memory>
#include <string_view>

namespace game::net {

class Connection;  // forward

[[nodiscard]] std::unique_ptr<Connection> connect(std::string_view host, std::uint16_t port);

}  // namespace game::net
```

Chi tiết socket ẩn trong `.cpp` — include `<asio.hpp>` không lộ ra mọi translation unit.

## Ví dụ 3 — Common Mistake

```cpp
class Server {
public:
    std::vector<Connection>& connections() { return conns_; }  // mutable interior
private:
    std::vector<Connection> conns_;
};
```

- Caller có thể mutate state bypass invariant Server.
- Fix: `const` overload, hoặc trả view read-only, hoặc method có kiểm soát `add/remove`.

## Ví dụ 4 — Professional

Document precondition + thread affinity:

```cpp
/// Applies queued inputs for tick `t`.
/// @pre Called only from simulation thread.
/// @pre `t` monotonically increases.
void World::apply_inputs(TickId t);
```

Doxygen optional; comment ngắn tại declaration đủ cho team nhỏ.

## Common Mistakes

1. Header include everything → build chậm.
2. `using namespace std` trong header.
3. Macro thay constant/function.
4. Public data members phá invariant.
5. Exception/not exception policy không nhất quán module.

## Deep Dive

### 1. Core Guidelines highlights

- I.11: never transfer ownership by raw pointer.
- C.21: define all special members hoặc Rule of 0.
- F.16: pass cheap types by value, lớn by ref.

### 2. Error handling policy

Pick one primary per layer: `expected`/error code gameplay server; exception cho config parse startup.

### 3. Semantic versioning (internal libs)

Breaking: đổi signature, enum value. Non-breaking: thêm overload, thêm enum ở cuối.

## Practice

### Level 1 — Basic (~5)

1. Rule of 0 nghĩa là gì?
2. Vì sao tránh `using namespace std` trong header?
3. Forward declaration giúp gì?
4. `[[nodiscard]]` use case?
5. PIMPL giải quyết vấn đề gì?

### Level 2 — Understanding (~5)

1. Thiết kế API `load_config(path)` — return type và error?
2. Khi nào pass `string_view` vs `const string&`?
3. `const` method promise gì?
4. Breaking change ví dụ?
5. clang-tidy check nào hữu ích Phase 16?

### Level 3 — Application (~3)

1. Refactor header lộ `<vector>` thành forward + pimpl stub.
2. Viết `.clang-format` + format một file mẫu.
3. Document 5 public functions module tick world (pre/post/thread).

### Level 4 — Challenge (~2)

1. Thiết kế namespace layout `game::server::sim` vs flat.
2. API versioning wire protocol vs C++ API — khác nhau thế nào?

### Level 5 — Expert Challenge

1. Review một header open-source (fmt) — liệt kê 3 kỹ thuật API design họ dùng.

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 1
Header chỉ declare class; `.cpp` include heavy deps; unique_ptr impl in class.

### Level 2 — Bài 1
`expected<Config, Error>` hoặc `optional` + `error_code` out-param — document.

</details>

## Debugging Challenge

Team merge conflict style + một dev thêm raw owning pointer API. Liệt kê review comment professional.

## Quiz

1. Ownership documentation minimum?
2. Interior mutability smell?
3. Header include guard vs `#pragma once`?
4. Comment why vs what?
5. Simulation thread API rule?

## Homework

1. Audit capstone skeleton headers — apply forward declare + unique_ptr.
2. Đọc Core Guidelines I, C, F sections — note 10 rules apply project bạn.
3. Setup clang-format on save VS Code (all OS).

## What You Should Remember

- Public API = contract: ownership, lifetime, thread, errors.
- Headers lean; implementation heavy in .cpp.
- Tools enforce style; design enforce architecture.
- Document preconditions cho concurrent game server code.

## Next Lesson

`lesson02-anti-patterns.md` — catalogue anti-pattern C++ với code BAD/GOOD.
