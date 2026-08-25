# Phase 5 Review — Copy/Move Semantics & Value Categories

> Checkpoint · **Không có đáp án** — tự làm trước khi hỏi hoặc mở SPOILER trong bài học.

## Tóm tắt phase

Phase 5 giải mã **value categories** và **copy/move semantics** — vùng C++ experienced dev thường chỉ “half-understand”. Bạn học phân loại biểu thức (lvalue/xvalue/prvalue/glvalue/rvalue), viết Rule of Three/Five, hiểu move thật vs `std::move` (cast), perfect forwarding với `std::forward`, và **trace lifetime** qua call chain.

**Mental models cần giữ:**

```
Expression → value category → reference binding / overload
                │
                ├─ lvalue  → copy / T& / const T&
                ├─ xvalue  → move (std::move, return T&&)
                └─ prvalue → temp / elision / bind T&&

std::move   = cast to rvalue (không move)
Move thật   = move ctor / move assign được chọn

Rule of Zero  → members RAII (preferred)
Rule of Five  → dtor + copy ×2 + move ×2 (resource class)

T&& deduced   → forwarding reference → std::forward<T>
T&& non-template → rvalue reference only → std::move
```

**Syntax recap ngắn:**

| Chủ đề | Keywords / pattern |
|--------|---------------------|
| Categories | lvalue, xvalue, prvalue, glvalue, rvalue |
| Copy | `T(const T&)`, `T& operator=(const T&)` |
| Move | `T(T&&) noexcept`, `T& operator=(T&&) noexcept` |
| Rule of 0/3/5 | `= default`, `= delete`, copy-and-swap |
| Cast | `std::move(x)`, `std::forward<T>(x)` |
| Elision | NRVO, guaranteed copy elision C++17 |
| Trace | ctor/dtor log, `-fno-elide-constructors` |
| Containers | `push_back`, `emplace_back`, move `noexcept` |

**Common mistakes recap:**

- Nhầm **rvalue** với “phải vế gán”.
- Nghĩ **`std::move` thực hiện move**.
- **Shallow copy** / thiếu Rule of Three.
- **Self-assignment** không an toàn (copy assign).
- **Use-after-move** logic (moved-from unspecified).
- **`return std::move(local)`** chặn elision.
- **`std::move` trong forwarding template** thay vì `forward`.
- Quên **`std::move` named `T&&` param** trong body.
- **`std::move` on const** → vẫn copy.
- Khai báo **copy** mà quên **explicit move** `= default`.
- Move **không reset source** → double free.
- Assume **moved-from empty** — không portable.

---

## 20 câu hỏi lý thuyết

1. **glvalue** gồm những value category nào?
2. Phân biệt **xvalue** và **prvalue** — identity và lifetime.
3. Vì sao `int& r = 42;` fail còn `const int& r = 42;` OK?
4. **`std::move(x)`** trả category gì? Có move bytes không?
5. Move **thật** xảy ra ở bước nào sau `std::move`?
6. Phân biệt **copy ctor** và **copy assignment** — object mới hay cũ?
7. **Rule of Three** gồm những special member nào?
8. **Copy-and-swap** cho exception guarantee gì?
9. **Moved-from** object được phép làm gì theo standard?
10. Vì sao move ctor thường **`noexcept`**? Liên hệ `vector`?
11. User-declared **copy ctor** — implicit move thế nào (C++11+)?
12. **`T&&` trong template** khác **`T&&` non-template** thế nào?
13. **Reference collapsing**: `T& &&` kết quả là gì?
14. **`std::forward<T>(u)`** vs **`std::move(u)`** — khi nào dùng?
15. Vì sao **`return std::move(local)`** thường xấu?
16. **Guaranteed copy elision** C++17 — ví dụ một dòng?
17. Named variable **`T&& param`** trong hàm — lvalue hay rvalue?
18. **`const std::string&` + `std::move`** — copy hay move?
19. **Pass-by-value + move vào member** — lợi ích so với `const T&` + assign?
20. **Trace notation [M] vs [m]** — move ctor vs move assign?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Viết overload `void tag(int&)` và `void tag(int&&)`; gọi với biến `int x` và `42`; giải thích output.

**C2.** Class `Counter` chỉ `int` member — dùng `= default` copy/move; đếm số lần copy/move bằng log tự viết hoặc compiler explorer.

**C3.** Implement `StringLite` char* owning — **Rule of Three** (copy ctor, copy assign, dtor); test `a = a`.

**C4.** Thêm **move ctor + move assign** vào C3; demo `StringLite b = std::move(a);` và in trạng thái `a` (legal).

### Cấp độ trung bình (5–7)

**C5.** `ByteBlob` raw buffer — Rule of Five hoàn chỉnh + `swap` noexcept + copy-and-swap assign.

**C6.** Template `relay(T&& x)` forward vào `void consume(const std::string&)` và `void consume(std::string&&)` — verify lvalue vs rvalue.

**C7.** `AssetCache::put(std::string key, std::string path)` — pass-by-value + move; viết call site không copy thừa từ temp.

### Cấp độ nâng cao (8–10)

**C8.** `TraceString` instrumentation — viết `pipeline()` 3 hàm; **dự đoán** log trước, verify với `-fno-elide-constructors`.

**C9.** Class **move-only** `UniqueBuffer` — delete copy, define move; store trong `std::vector<UniqueBuffer>` (push_back move).

**C10.** Factory `template<typename T, typename... Args> std::unique_ptr<T> make(Args&&...)` perfect forward; instantiate với ctor multi-arg.

---

## 5 bài debugging

**D1.** Shallow copy implicit — class `Bad` raw `int*` — crash double delete. Tìm/fix/ASan.

**D2.** `ingest(std::string&&)` gọi với lvalue — compile error. Fix 2 cách (API vs call site).

**D3.** Use-after-move: `push_back(std::move(s)); process(s);` — sửa thứ tự hoặc thiết kế.

**D4.** Forwarding bug: template `wrap(T&& u) { sink(std::move(u)); }` — lvalue bị move. Fix.

**D5.** Move ctor không reset source pointer — trace double free; fix + `noexcept`.

---

## 3 bài challenge

**CH1.** Refactor API:

```cpp
void load(const std::string& path);
void normalize(std::string& path);
void registerPath(const std::string& path);
```

→ thiết kế lại **ít copy nhất** (return value, pass-by-value, move). Vẽ trace before/after.

**CH2.** Implement mini `Vector<T>` với `push_back(T&&)` và `push_back(const T&)` — reallocation move elements; discuss `noexcept` requirement.

**CH3.** Đọc một hàm STL (ví dụ `vector::emplace_back`) signature — giải thích forwarding reference và `_Args&&...` trong comment của bạn (paste signature + 10 dòng giải thích).

---

## Bài test cuối phase (90 phút gợi ý)

### Phần A — Lý thuyết (30 điểm)

Trả lời ngắn 10/20 câu lý thuyết phía trên (giáo viên/tự học chọn đề).

### Phần B — Code reading (20 điểm)

Cho đoạn 25 dòng có `make`, `wrap`, `store` với `TraceString` — viết timeline [C/M/D/E] đầy đủ.

### Phần C — Implementation (30 điểm)

Hoàn thiện **C5** hoặc **C9** (chọn một) — compile clean `-Wall -Wextra -std=c++17`.

### Phần D — Debugging (20 điểm)

Sửa **D4** và **D5** — viết lại code đã fix kèm 2 câu giải thích.

---

## Rubric checkpoint (từ ROADMAP §8)

```
90–100% → Continue Phase 6 (DSA)
75–89%  → Review weak topics (categories / move / forward / trace), then continue
< 75%   → Re-study Phase 5 lessons + redo exercises before Phase 6
```

**Scoring gợi ý cho bài nộp code:**

| Tiêu chí | Điểm |
|----------|------|
| Correctness | /30 |
| Understanding (trace/category reasoning) | /20 |
| Code Quality | /15 |
| Modern C++ (Rule of 0/5, noexcept, delete copy) | /15 |
| Performance (avoid redundant copy) | /10 |
| Memory Safety | /10 |

---

## Tài liệu ôn nhanh

- Bài 1 — Value categories
- Bài 2 — Copy ctor/assign pitfalls
- Bài 3 — Move + Rule of Five + compiler generate/delete
- Bài 4 — `std::move` misuse
- Bài 5 — Perfect forwarding
- Bài 6 — Lifetime trace
- *Effective Modern C++* Items 1–25, 41–42 (Meyers)

---

## Sau khi pass

→ **Phase 6 — Data Structures & Algorithms** (dynamic array / vector from scratch).
