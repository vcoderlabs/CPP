# Bài 2 — Anti-Patterns Catalogue (C++ Professional)

> Phase 16 · Professional C++ · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Nhận diện **anti-pattern** phổ biến trong C++ legacy và code junior.
2. Giải thích **vì sao compiler không cứu** và **runtime/UB** nếu có.
3. Refactor sang Modern C++ idiom (RAII, value semantics, const).
4. Liên kết anti-pattern với checkpoint rubric (memory, concurrency, API).
5. Dùng catalogue này khi code review (self và peer).

## Điều kiện tiên quyết

- Phase 3 (RAII), Phase 5 (move), Phase 9 (concurrency), Phase 12 (patterns).
- Phase 16 Bài 1: API design.

## Khái niệm

**Anti-pattern** = giải pháp tưởng "nhanh" nhưng tạo nợ kỹ thuật, bug, hoặc phá invariant lâu dài.

Format mỗi mục trong bài:

```text
Problem → Anti-pattern code → Why bad → Good version → Detection
```

## Mental Model

```text
Symptom (leak, crash, slow build)
        │
        ▼
Root anti-pattern (ownership? lifetime? coupling?)
        │
        ▼
Idiom fix (RAII, unique_ptr, const, narrow API)
```

## Syntax — Catalogue Entries

### AP-01: Raw owning pointer

```cpp
// BAD
void foo() {
    auto* p = new Widget;
    if (fail) return;  // leak
    delete p;
}

// GOOD — Rule of 0
void foo() {
    auto p = std::make_unique<Widget>();
    if (fail) return;
}
```

### AP-02: Singleton mọi thứ

```cpp
// BAD — hidden global, test impossible
Logger& Logger::instance();

// GOOD — inject dependency
GameServer::GameServer(std::shared_ptr<ILogger> log);
```

### AP-03: God class `GameManager`

Thousand-line class owns network, render, physics, UI — split bounded contexts.

### AP-04: Catch `(...)`

Nuốt exception → mất context crash. Catch cụ thể hoặc log + rethrow at boundary.

### AP-05: Thread + shared mutable state không lock

Data race → UB. Mutex, atomic, hoặc single writer thread (Phase 15 tick).

### AP-06: `std::move` trong return local

```cpp
return std::move(local);  // BAD — blocks RVO
return local;             // GOOD
```

### AP-07: Enum không scoped + implicit convert

Dùng `enum class`, explicit convert khi cần wire format.

### AP-08: Macro function MAX(a,b)

Dùng `std::max` — macro double-eval UB.

## Ví dụ 1 — Beginner

```cpp
std::string get_name() {
    char buf[64];
    std::gets(buf);  // removed, UB overflow
    return buf;
}
```

Fix: `std::string line; std::getline(std::cin, line);` + size limit.

## Ví dụ 2 — Real World (Game Server)

```cpp
// BAD: broadcast trong lock giữ connection mutex
void tick() {
    std::lock_guard lock(conn_mutex_);
    for (auto& c : conns_) {
        c.send(large_snapshot);  // blocking send under lock
    }
}
```

Deadlock/slow — copy snapshot ids under lock, send outside lock.

## Ví dụ 3 — Common Mistake

```cpp
class Buffer {
    char* data_;
public:
    Buffer(const Buffer& o) { data_ = new char[o.size_]; /* shallow miss fields */ }
};
```

Incomplete Rule of 3/5 → double free. Rule of 0 with `vector<byte>`.

## Ví dụ 4 — Professional

Code review checklist 30 giây:

- [ ] Raw `new/delete`?
- [ ] Public mutable collections?
- [ ] Lock order documented?
- [ ] Move/noexcept on hot path containers?
- [ ] `const` correctness?

## Common Mistakes

1. Học anti-pattern để dùng "biết đường shortcut".
2. Refactor không đo — đổi all-at-once.
3. Chỉ fix symptom (thêm null check) không fix ownership.

## Deep Dive

### Game/Server specific anti-patterns

| Anti-pattern | Hậu quả |
|--------------|---------|
| Trust client packet | cheat |
| Sync DB in tick | lag spike |
| Global entity map raw ptr | UAF on disconnect |
| Copy whole world per send | bandwidth CPU |

## Practice

### Level 1 — Basic (~5)

1. AP-01 leak scenario?
2. Vì sao Singleton khó test?
3. `return std::move(local)` sai thế nào?
4. Data race là UB?
5. `enum class` lợi ích?

### Level 2 — Understanding (~5)

1. Refactor AP-01 thành unique_ptr — lifetime diagram.
2. God class split theo boundary game server?
3. Send under lock — fix steps?
4. Incomplete copy ctor symptom?
5. Macro MAX double-eval example?

### Level 3 — Application (~3)

1. Cho 5 đoạn BAD — viết GOOD tương ứng.
2. Review file capstone 100 LOC — liệt kê 5 finding.
3. ThreadSanitizer scenario reproduce AP-05 mini.

### Level 4 — Challenge (~2)

1. Legacy callback `void(*)(void* user)` → type-safe modern wrapper.
2. Eliminate `GameManager::instance()` trong 3 call sites — inject.

### Level 5 — Expert Challenge

1. Viết "anti-pattern card" 10 mục cho onboarding doc team.

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 1
Cover AP-01 through AP-08 mini snippets.

### Level 4 — Bài 1
```cpp
template<typename F>
class ScopedCallback { /* unique_ptr<std::function> storage */ };
```

</details>

## Debugging Challenge

Production crash `heap-use-after-free` trong disconnect path — gợi ý 4 anti-patterns hay gặp và cách verify ASan.

## Quiz

1. Anti-pattern vs bug?
2. Rule of 0 liên quan AP-01?
3. God class metric smell?
4. Catch-all tại boundary nào có thể OK?
5. Trust client thuộc AP category gì?

## Homework

1. Tạo `ANTIPATTERNS.md` cá nhân — 15 entries BAD/GOOD từ project của bạn.
2. Chạy clang-tidy modernize checks trên một module.
3. Map mỗi AP game-server-specific tới Phase 15 lesson.

## What You Should Remember

- Anti-patterns = recurring traps; Modern C++ có idiom thay thế.
- Compiler không thay judgment kiến trúc.
- Code review = hunt ownership, lifetime, concurrency, trust boundaries.
- Game server: trust và tick path là hai họ anti-pattern đắt nhất.

## Next Lesson

`lesson03-reading-oss.md` — workflow đọc fmt, spdlog, Catch2, EnTT, asio.
