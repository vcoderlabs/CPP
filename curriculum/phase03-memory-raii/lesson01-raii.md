# Bài 1 — RAII: ý tưởng cốt lõi & vì sao C++ không có GC

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Định nghĩa **RAII** (Resource Acquisition Is Initialization) và liên kết **lifetime object** với **lifetime tài nguyên**.
2. Giải thích vì sao C++ **không có garbage collector** mặc định — và vì sao đó là **feature**, không phải thiếu sót.
3. Phân biệt **tài nguyên** (memory, file handle, mutex, socket) vs **object C++** (storage + lifetime).
4. Dự đoán thời điểm acquire/release khi object stack scope kết thúc.
5. Nhận ra pattern RAII trong STL (`std::string`, `std::lock_guard` preview).

## Điều kiện tiên quyết

- Phase 1: stack/heap, pointers, scope/lifetime.
- Phase 2: constructor/destructor, init list.

## Khái niệm

**RAII:** mọi tài nguyên được **lấy** trong constructor (hoặc ngay sau object hợp lệ) và **trả** trong destructor — **không** dựa vào programmer nhớ gọi hàm cleanup thủ công.

```
Scope enter  → ctor acquire resource (open file, lock mutex, allocate buffer)
... dùng ...
Scope exit   → dtor release resource (close, unlock, free)
```

**Tại sao không GC?**

| GC (Java/C#) | Deterministic RAII (C++) |
|--------------|---------------------------|
| Thu hồi khi runtime quyết định | Thu hồi **ngay** khi scope/object kết thúc |
| Khó dự đoán pause/latency | Phù hợp game loop, real-time, embedded |
| Không giải phóng **non-memory** (file, socket) tự động | Dtor giải phóng **mọi** loại resource |
| Overhead runtime + barrier | Zero-cost abstraction khi thiết kế đúng |

C++ trả **quyền kiểm soát và trách nhiệm** cho programmer — đổi lại **hiệu năng dự đoán** và **semantics rõ ràng** (ownership).

## Mental Model

```
void handle() {
    FileGuard f{"config.json"};   // stack object
    // f owns OS file handle internally
}  // ~FileGuard → close file — KHÔNG cần gọi close() tay

Stack frame:
┌──────────────────────┐
│ FileGuard f          │
│   └─ handle (RAII)   │  ← dtor chạy khi frame pop
└──────────────────────┘
```

**Ownership preview:** object **sở hữu** resource → chỉ một chỗ chịu trách nhiệm release (Phase 3 Bài 4–5).

## Cú pháp

```cpp
class ResourceGuard {
public:
    explicit ResourceGuard(/* acquire params */) {
        // acquire — throw nếu fail → không leak partial state
    }
    ~ResourceGuard() noexcept {
        // release — không throw (dtor safety)
    }

    ResourceGuard(const ResourceGuard&) = delete;
    ResourceGuard& operator=(const ResourceGuard&) = delete;
    // move có thể thêm Phase 5
};
```

**Modern C++:** đừng viết `ResourceGuard` cho memory — dùng `std::unique_ptr` + container (Bài 4). RAII class **tùy chỉnh** cho resource **không** có wrapper chuẩn (mutex, FILE*, socket).

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <fstream>

class LogScope {
public:
    explicit LogScope(const char* name) : name_{name} {
        std::cout << "ENTER " << name_ << '\n';
    }
    ~LogScope() {
        std::cout << "EXIT  " << name_ << '\n';
    }
private:
    const char* name_;
};

void inner() {
    LogScope s{"inner"};
}

int main() {
    LogScope outer{"main"};
    inner();
}  // EXIT main
```

Output: `ENTER main` → `ENTER inner` → `EXIT inner` → `EXIT main` — **LIFO** như stack.

## Ví dụ 2 — Real World

Mutex lock trong game server worker (preview concurrency):

```cpp
#include <iostream>
#include <mutex>

std::mutex g_logMutex;

void logSafe(const char* msg) {
    std::lock_guard<std::mutex> lock{g_logMutex};  // RAII: lock ctor, unlock dtor
    std::cout << msg << '\n';
}  // unlock tự động — kể cả khi throw
```

`lock_guard` là RAII wrapper — không gọi `unlock()` thủ công.

## Ví dụ 3 — Common Mistake

Cleanup thủ công — quên path, double-free, exception leak:

```cpp
void bad() {
    int* p = new int{42};
    if (someCondition()) return;  // LEAK — không delete
    delete p;
}
```

Compiler **không** báo leak. Runtime **có thể** chạy “ổn” — đó là nguy hiểm. **Sửa Modern:** `auto p = std::make_unique<int>(42);` — delete tự động.

## Ví dụ 4 — Professional

Engine texture handle — non-copyable RAII, transfer bằng move (Phase 5):

```cpp
#include <utility>

class TextureHandle {
public:
    explicit TextureHandle(unsigned id) : id_{id} {}
    ~TextureHandle() { /* gpuRelease(id_); */ id_ = 0; }

    TextureHandle(const TextureHandle&) = delete;
    TextureHandle& operator=(const TextureHandle&) = delete;
    TextureHandle(TextureHandle&& other) noexcept : id_{other.id_} { other.id_ = 0; }

private:
    unsigned id_{0};
};
```

Id `0` sau move = **moved-from state** an toàn — dtor không double-release.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Cleanup ngoài dtor (manual `close`/`free`) | Quên path → leak/UAF |
| Dtor throw | `std::terminate` during stack unwind |
| Copy RAII handle không kiểm soát | Double-free |
| Nghĩ GC sẽ “dọn pointer cũ” | C++ không có GC — leak vĩnh viễn |

## Deep Dive

- **Exception safety:** ctor throw → subobjects đã ctor được dtor; RAII members dọn partial work.
- **Static/global objects:** dtor chạy lúc shutdown — thứ tự phụ thuộc translation unit (Phase 11).
- **`noexcept` destructor:** cho phép compiler tối ưu; move containers yêu cầu dtor không throw (Phase 5).

## Practice

### Level 1 — Basic (~5)

1. Định nghĩa RAII bằng một câu.
2. Vẽ timeline acquire/release cho object stack trong một hàm.
3. Liệt kê 3 loại resource không phải heap memory.
4. Vì sao `return` sớm trong hàm vẫn an toàn với RAII stack object?
5. GC thu hồi object khi nào? RAII thu hồi khi nào?

### Level 2 — Understanding (~5)

6. Khác nhau destructor chạy khi exception vs khi return bình thường?
7. Tại sao dtor nên `noexcept` với resource handle?
8. `std::string` là RAII không? Giải thích acquire/release ẩn.
9. Nếu không copy được handle, nên `= delete` copy hay để compiler sinh?
10. So sánh latency: GC pause vs stack pop + dtor.

### Level 3 — Application (~3)

11. Viết class `ScopeTimer` in thời gian scope (dùng `<chrono>`, log trong dtor).
12. Viết `FileGuard` giả lập: ctor in "open", dtor in "close"; non-copyable.
13. Refactor ví dụ 3 dùng `unique_ptr` — giải thích ownership.

### Level 4 — Challenge (~2)

14. Thiết kế `ConnectionPool` slot RAII trả slot về pool trong dtor (sketch API).
15. Tranh luận ngắn: game engine 60 FPS — GC vs RAII — 3 bullet mỗi bên.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- RAII = bind resource lifetime to object lifetime; acquire ctor, release dtor.
- Stack unwind luôn gọi dtors local objects (trừ `std::abort`).
- `string`: ctor allocate buffer; dtor free — user không thấy `delete`.
- Copy deleted → chỉ một owner release resource.

### Level 3–4
- `ScopeTimer`: lưu `steady_clock::now()` ctor; dtor log duration.
- `FileGuard`: deleted copy/move hoặc chỉ move tùy design.
- `unique_ptr`: `auto p = std::make_unique<int>(42);` — no manual delete.

</details>

## Debugging Challenge

```cpp
class Buffer {
public:
    Buffer() : data_{new int[100]} {}
    ~Buffer() { delete data_; }  // bug
private:
    int* data_;
};
```

Tìm bug, giải thích UB, sửa theo Modern C++.

<details>
<summary>SPOILER — Debugging</summary>

**Bug:** `new[]` phải `delete[]` — mismatch → UB. **Sửa Modern:** `std::vector<int> data_{100};` hoặc `std::unique_ptr<int[]> data_{std::make_unique<int[]>(100)};` — Rule of 0.

**Sanitizer:** UBSan/ASan có thể phát hiện (Bài 9).

</details>

## Quiz

1. RAII viết tắt gì?
2. Resource release xảy ra ở hàm nào?
3. C++ có GC mặc định không?
4. `lock_guard` minh họa RAII thế nào?
5. Vì sao manual `new`/`delete` trong business logic là obsolete?

## Homework

1. Thêm `ScopeTimer` vào project CMake; chạy nested scopes, quan sát output.
2. Đọc header `std::lock_guard` — ctor/dtor làm gì?
3. Viết 1 đoạn so sánh RAII vs `try/finally` (Java) — 5 dòng.

## Điều cần nhớ

- **Lifetime object = lifetime resource** — đó là trái tim C++.
- **Không GC** → ownership phải **rõ ràng**; smart pointer giúp (Bài 4–5).
- **Dtor luôn chạy** khi stack unwind — dùng nó, đừng fight nó.
- **`new`/`delete` thủ công** = legacy; code mới dùng RAII wrappers.

## Bài tiếp theo

**Bài 2 — Rule of 0: default nên là gì**
