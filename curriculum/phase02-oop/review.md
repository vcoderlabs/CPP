# Phase 2 Review — Object-Oriented C++

> Checkpoint · Không có đáp án — tự làm trước khi hỏi hoặc mở spoiler bài học.

## Tóm tắt phase

Phase 2 xây dựng tư duy **class như vehicle cho invariant và interface**, không phải “struct có hàm”. Bạn học construction/destruction, encapsulation, operator overloading có chừng mực, inheritance/virtual có mục đích, abstract interface, **ưu tiên composition**, so sánh runtime vs compile-time polymorphism, và dùng `static`/`friend` tiết chế.

**Mental models cần giữ:**

```
Class (blueprint)  →  Object (instance, lifetime riêng)
Ctor/dtor           →  RAII preview (Phase 3)
public API          →  duy trì invariant
virtual + vtable    →  runtime dispatch (có cost)
template            →  compile-time generic (Phase 7 sâu hơn)
has-a               →  default design tool
```

**Syntax recap ngắn:**

| Chủ đề | Keywords / pattern |
|--------|---------------------|
| Class | `class`, `struct`, `this`, `const` member |
| Lifecycle | ctor, dtor, init list, delegating ctor, `= default/delete` |
| Encapsulation | `private`, semantic methods, không lộ representation |
| Operators | `operator+`, `+=`, `==`, `<<`, `explicit`, free vs member |
| Inheritance | `public` inherit, `virtual`, `override`, `final`, virtual dtor |
| Abstract | `= 0`, interface class, `unique_ptr<I>` |
| Composition | member objects, `std::function`, strategy inject |
| Polymorphism | virtual vs `template<typename T>` |
| Static/friend | `static`, `inline static`, `friend`, namespace utils |

**Common mistakes recap:**

- Object **slicing** (pass base by value).
- **Non-virtual destructor** + `delete` qua base pointer.
- **Public fields** phá invariant.
- **Inheritance for reuse** thay vì is-a / LSP.
- **God interface** full empty overrides.
- **Operator overload** không có semantics tự nhiên.
- **Friend/static singleton** lạm dụng → coupling & test khó.

---

## 20 câu hỏi lý thuyết

1. Phân biệt **class** và **object** — cái nào tồn tại lúc runtime?
2. `this` là gì? Kiểu của `this` trong hàm `const` member?
3. Khác nhau **initialization** (init list) và **assignment** trong ctor body?
4. Thứ tự khởi tạo/hủy members khi có nhiều fields + nested object?
5. **Invariant** là gì? Cho ví dụ với `BankAccount`.
6. Vì sao trả **non-const reference** tới private member nguy hiểm?
7. Khi nào nên overload `operator==`? Khi nào không?
8. `explicit` constructor giải quyết vấn đề gì liên quan implicit conversion?
9. **Public inheritance** diễn đạt quan hệ gì (lý tưởng)?
10. Virtual function resolve lúc compile hay runtime?
11. Vẽ/sơ tả **vtable/vptr** ở mức khái niệm.
12. **Object slicing** xảy ra trong tình huống nào?
13. Pure virtual (`= 0`) khác virtual function thường?
14. Interface C++ khác Java `interface` thế nào?
15. **LSP** (Liskov) vi phạm trong ví dụ Square/Rectangle — giải thích ngắn.
16. Liệt kê 3 câu hỏi trong **decision framework** composition vs inheritance.
17. So sánh **virtual** vs **template** — flexibility, performance, binary size.
18. Template definition thường ở header — vì sao?
19. Static member function có `this` không? Truy cập non-static member thế nào?
20. Friend function “phá” encapsulation — khi nào vẫn chấp nhận được?

---

## 10 bài tập coding

### Cấp độ cơ bản (1–4)

**C1.** Class `Counter` với `increment()`, `value() const`, invariant `value >= 0`.

**C2.** Class `Rgb` (r,g,b) validate 0–255 trong ctor; `toHexString()` const; không public setter tùy ý.

**C3.** Class `Vec2` với `operator+`, `operator+=`, `operator==`, `operator<<`.

**C4.** Hierarchy `Animal` / `Dog` / `Cat` — virtual `speak()`, virtual dtor, in qua `const Animal&`.

### Cấp độ trung bình (5–7)

**C5.** Abstract `IStorage` với `save/load`; implement `MemoryStorage` và dùng trong hàm `backup(IStorage&)`.

**C6.** Refactor: class `Stack` **không** public inherit `vector`; dùng has-a; giữ API `push/pop/empty/size`.

**C7.** Class `Cooldown` — `tryActivate()` trả `bool`; invariant thời gian không âm; inject `IClock` fake cho test (interface đơn giản).

### Cấp độ nâng cao (8–10)

**C8.** `Entity` compose `Transform` + `HealthComponent` (Bài 3); không deep inheritance.

**C9.** Template `clamp(T value, T lo, T hi)` + dùng với `int` và `double`; giải thích contract implicit.

**C10.** Thiết kế `GameServer` skeleton: compose `SessionManager`, `ITransport&`, không god base class — vẽ diagram + khai báo class headers (không cần full impl).

---

## 5 bài debugging (tìm lỗi / giải thích / sửa)

**D1.** Non-`const` member gọi trên `const Widget&` — compiler error.

**D2.** Init list order bug: `total_(price * qty_)` trước khi `qty_` init.

**D3.** `delete` qua `Base*` nhưng `~Base()` không virtual — leak/UB.

**D4.** `void take(Base b); take(derived);` — slicing, virtual không giúp.

**D5.** `template<typename T> void swap(T a, T b)` — swap không hiệu lực với caller ints.

---

## 3 bài challenge

**X1. Mini inventory system**

Thiết kế `Item`, `Inventory` (fixed slots), invariant slot hợp lệ. API: `add`, `removeAt`, `findByName`. Viết invariant list + public operations map. **Không** dùng `vector` (Phase 4) — dùng array fixed.

**X2. Damage pipeline**

`Damageable` interface; `Player`, `DestructibleProp` implement. Hàm `applyAreaDamage(vector<Damageable*>, amount)` — polymorphic. Giải thích vì sao pointer/reference, không by value.

**X3. Strategy refactor**

Cho code giả dùng `switch(WeaponType)` 50 dòng. Refactor sang **composition** (`IWeaponBehavior` hoặc `std::function`) — không thêm inheritance sâu. Liệt kê trade-off so với switch.

---

## Bài test cuối phase (90 phút gợi ý)

**Phần A — Trắc nghiệm / ngắn (30 phút)**  
Trả lời 15/20 câu lý thuyết ở trên (chọn ngẫu nhiên).

**Phần B — Code (45 phút)**  
Làm **C4**, **C6**, **C9** trong VS Code; build `-std=c++17 -Wall -Wextra` trên OS của bạn.

**Phần C — Thiết kế (15 phút)**  
Trả lời bằng lời + diagram: “Renderer backend có OpenGL/Vulkan/Null — chọn inheritance, composition, hay template? Vì sao?”

---

## Rubric checkpoint (tự đánh giá — tham ROADMAP §8)

| Tiêu chí | Ngưỡng pass gợi ý |
|----------|-------------------|
| Giải thích class/object/this/dtor | ≥ 80% câu lý thuyết cốt lõi (1–13) |
| Viết class có invariant | C2, C7 pass |
| Virtual + abstract đúng | C4, C5 pass; không slice |
| Composition over inheritance | C6, C8 pass; giải thích được X3 |
| Template cơ bản | C9 pass; hiểu D5 |
| Debugging | ≥ 4/5 D1–D5 tìm đúng root cause |

**Nếu chưa pass:** ôn lại bài tương ứng (map mistake → lesson), làm lại Practice Level 3–4 của bài đó.

**Nếu pass:** sẵn sàng **Phase 3 — Memory, Ownership & RAII**.

---

## Ghi chú cho người học

- **Không mở đáp án** trong `<details>SPOILER</details>` của từng bài cho đến khi đã attempt.
- Build cross-platform: VS Code + Terminal; compiler Clang/GCC/MSVC theo Phase 0.
- Tự chấm bài theo rubric /100 ở trên (Correctness/Understanding/Code Quality/Modern C++/Performance/Memory Safety).

## Liên kết bài học

1. `lesson01-classes-objects.md`
2. `lesson02-ctors-dtors.md`
3. `lesson03-encapsulation.md`
4. `lesson04-operators.md`
5. `lesson05-inheritance.md`
6. `lesson06-abstract-interfaces.md`
7. `lesson07-composition-vs-inheritance.md`
8. `lesson08-polymorphism-compare.md`
9. `lesson09-static-friend.md`
