# Phase 3 Review — Memory, Ownership & RAII

> Checkpoint · **Không có đáp án** — tự làm trước khi hỏi hoặc mở spoiler các bài học.

## Tóm tắt phase

Phase 3 xây **mental model ownership** — trái tim C++ professional. Bạn học RAII gắn resource với object lifetime; Rule of 0 làm default; Rule of 3/5 khi buộc quản lý raw resource; `unique_ptr` cho exclusive ownership; `shared_ptr`/`weak_ptr` có chừng mực; chẩn đoán dangling/UAF/double-free/leak; đọc stack/heap layout; alignment/padding; ASan/UBSan trong workflow debug.

**Mental models cần giữ:**

```
RAII          → acquire ctor / release dtor — mọi resource
Rule of 0     → compose string, vector, unique_ptr — default
Rule of 3/5   → chỉ khi wrap resource không có STL — hoặc tránh bằng unique_ptr
unique_ptr    → một owner — move transfer
shared_ptr    → nhiều owner — atomic cost; weak phá cycle
Observer      → raw ptr/ref — không outlive owner
Sanitizer     → biến UB im lặng thành report có stack trace
```

**Syntax recap ngắn:**

| Chủ đề | Keywords / API |
|--------|----------------|
| RAII | ctor acquire, dtor `noexcept` release, `lock_guard` |
| Rule of 0 | không viết special members; members RAII |
| Rule of 3/5 | dtor, copy/move ctor/assign; `= delete` copy |
| unique_ptr | `make_unique`, move, `.get()` borrow, không copy |
| shared_ptr | `make_shared`, `use_count`, `weak_ptr::lock`, cycles |
| Bugs | dangling, UAF, double-free, leak, iterator invalidate |
| Layout | stack frame, heap qua owner, ctor/dtor LIFO |
| Alignment | padding, `alignof`, `sizeof` ≠ sum members |
| Sanitizers | `-fsanitize=address,undefined`, MSVC `/fsanitize=address` |

**Common mistakes recap:**

- Manual `new`/`delete` trong logic — exception path leak.
- Raw owning pointer member — shallow copy double-free.
- `shared_ptr` mọi nơi — overhead + ownership mơ hồ.
- Cyclic `shared_ptr` — leak.
- Return reference/pointer tới local stack.
- Cache raw pointer qua `erase`/`delete` session.
- `memcpy` whole struct lên wire — padding/endian UB.
- Release build không sanitizer rồi kết luận “memory OK”.

---

## 20 câu hỏi lý thuyết

1. RAII viết tắt gì? Resource release xảy ra ở đâu?
2. Vì sao C++ không có GC mặc định? Trade-off với Java?
3. Rule of 0 — khi nào áp dụng? Member types điển hình?
4. Rule of 3 gồm những special member nào?
5. Rule of 5 thêm gì so với Rule of 3?
6. Shallow copy gây bug gì với owning `int*`?
7. `unique_ptr` copy được không? Transfer ownership bằng gì?
8. Vì sao prefer `make_unique` over `unique_ptr<T>(new T)`?
9. `shared_ptr` destroy object khi nào?
10. Reference cycle A↔B — fix bằng gì?
11. `weak_ptr::lock()` trả gì nếu object đã destroy?
12. Dangling pointer vs null pointer?
13. Use-after-free — một tình huống gây ra?
14. Double-free — một tình huống gây ra?
15. Memory leak — vì sao server long-run vẫn quan trọng dù OS thu hồi khi exit?
16. Stack object destroy khi nào? Heap object qua `unique_ptr`?
17. Thứ tự dtor nested stack objects?
18. Vì sao `sizeof(struct)` thường lớn hơn tổng `sizeof` members?
19. Vì sao không serialize struct bằng `memcpy` trực tiếp?
20. ASan vs UBSan — mỗi cái bắt loại bug nào (ví dụ)?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Class `FileLogScope` — ctor in `"open"`, dtor in `"close"`; demo nested scopes predict output.

**C2.** Refactor class có `int*` owning sang `unique_ptr<int>` — Rule of 0.

**C3.** Factory `std::unique_ptr<Widget> makeWidget(int id)` — không raw `new` ở caller.

**C4.** Sửa cycle: `Node` có `next`/`prev` — một chiều dùng `weak_ptr`.

### Cấp độ trung bình (5–7)

**C5.** `SessionManager`: `unique_ptr<Session>` storage; `Session*` find(id) — viết comment lifetime cho caller async.

**C6.** `MeshCache`: `shared_ptr<const Mesh>` load(path); evict(path) — giải thích khi mesh destroy.

**C7.** Struct reorder: giảm `sizeof` từ ~12 xuống ~8 (draw layout before/after).

### Cấp độ nâng cao (8–10)

**C8.** Pimpl skeleton: `Widget` + `unique_ptr<Impl>` — move-only, dtor out-of-line declaration.

**C9.** `EventBus` subscribers `vector<weak_ptr<IListener>>` + notify xóa expired.

**C10.** CMake option `ENABLE_SANITIZERS` — document Win (MSVC) vs macOS/Linux (Clang) trong README comment.

---

## 5 bài debugging (tìm lỗi / giải thích / sửa)

**D1.** Return `std::string&` from local — UB. Identify + fix.

**D2.** Class có dtor `delete[] p` nhưng ctor `new int` — mismatch.

**D3.** `vector<int>` cache `int* p = &v[0]`; `push_back` — UAF. Explain.

**D4.** `shared_from_this` on stack object — UB. Fix.

**D5.** `Packet` memcpy send — padding leak. Fix serialize manual.

---

## 3 bài challenge

**X1. Resource handle library**

Thiết kế `UniqueHandle<T, Deleter>` tương tự `unique_ptr` ( có thể dùng `unique_ptr` bên trong) cho Win `HANDLE` hoặc POSIX fd — **move-only**, custom deleter. Document ownership API.

**X2. Ownership audit**

Cho pseudo-code module game server (sessions, players, mesh cache) — vẽ ownership diagram: unique vs shared vs raw observer; liệt kê 3 chỗ rủi ro dangling + cách sửa.

**X3. Memory exercises set**

Viết 5 câu predict-output (ctor/dtor + smart pointer) và 3 câu predict `sizeof` struct — đổi với partner chấm.

---

## Memory exercises set (bổ sung checkpoint)

**M1.** Trace: `main` owns `vector<unique_ptr<Entity>>` — vẽ stack vs heap tại entry `main`, sau `push_back`, sau `clear()`.

**M2.** Predict output đầy đủ:

```cpp
struct A { A(); ~A(); };
struct B { B(); ~B(); };
void f() { B b; A a; }
int main() { A x; f(); }
```

**M3.** Tính layout (LP64 typical): `{ char a; double b; char c; }` — offsets + sizeof.

**M4.** Liệt kê sanitizer report keywords bạn mong đợi cho: double-free, heap OOB, leak at exit.

**M5.** Argument viết ngắn (≤200 từ): “Vì sao curriculum cấm `new`/`delete` trong business logic?”

---

## Final test (gate Phase 4)

**Thời gian gợi ý:** 90 phút · **Điểm:** tự chấm theo rubric /100 (Correctness/Understanding/Code Quality/Modern C++/Performance/Memory Safety — xem `curriculum/README.md`).

| Phần | Số câu | Trọng số |
|------|--------|----------|
| Lý thuyết (§20) | 10 chọn ngẫu nhiên | 25% |
| Coding (§10 chọn 3) | 3 | 35% |
| Debugging (§5 chọn 2) | 2 | 25% |
| Memory exercises (§M chọn 2) | 2 | 15% |

**Ngưỡng (ROADMAP §8):**

```
≥90%  → Phase 4 (STL)
75–89% → Ôn Rule 3/5, smart pointers, sanitizer; rồi Phase 4
60–74% → Làm lại exercises Phase 3 trước khi tiếp
<60%  → Học lại cả phase
```

**Tự đánh giá trước khi nộp:**

- [ ] Mọi owning pointer trong code mới là `unique_ptr` / container — không raw `new`.
- [ ] Giải thích được vì sao không GC.
- [ ] Vẽ được cycle `shared_ptr` và fix `weak_ptr`.
- [ ] Bật được ASan trên OS của bạn (CMake flags).
- [ ] Dự đoán được ít nhất 3 ctor/dtor order exercises đúng.

---

## Tài liệu ôn nhanh

- Bài 1–2: RAII + Rule of 0
- Bài 3–4: Rule 3/5 + unique_ptr (ưu tiên)
- Bài 5: shared/weak — tiết chế
- Bài 6–7: bugs + layout
- Bài 8–9: padding + sanitizers

**Phase tiếp theo:** Phase 4 — The Standard Template Library (vector, iterators, algorithms).

---

*Đáp án nằm trong phần SPOILER từng bài `lesson01` … `lesson09`. Không mở trước khi tự làm review.*
