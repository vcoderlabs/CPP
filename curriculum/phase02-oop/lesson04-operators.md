# Bài 4 — Operator Overloading: khi giúp vs khi hại

> Phase 2 · Object-Oriented C++ · Độ khó ★★☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Overload **`operator==`**, **`operator<<`**, toán tử số học khi **semantics rõ ràng**.
2. Nhận ra khi nào overloading **gây hiểu nhầm** — tránh “clever API”.
3. Phân biệt **member** vs **free function** overload (symmetry).
4. Hiểu **implicit conversion** từ converting ctor / conversion operator — và cách hạn chế.
5. Áp dụng guideline: overload khi type **behaves like** số/iterator, không phải mọi class.

## Điều kiện tiên quyết

- Bài 1–3: class, encapsulation, `const`, `explicit`.
- Phase 1: toán tử, references, `iostream` cơ bản.

## Khái niệm

C++ cho phép định nghĩa lại toán tử cho user-defined types. Compiler **rewrite** expression thành lời gọi hàm:

```cpp
a + b  →  a.operator+(b)   // member
a + b  →  operator+(a, b)  // free function — thường tốt hơn cho symmetry
```

**Khi giúp:** `Vec2 + Vec2`, `Money + Money`, `Matrix * Matrix` — math type.

**Khi hại:** `Player + Weapon`, `Socket << File` — không có nghĩa toán học, khó đọc, khó debug.

```
Good:  position = a + velocity * dt;   // đọc như vật lý
Bad:   player << guild << quest;       // chuỗi << mơ hồ
Better: player.join(guild); quest.assign(player);
```

## Mental Model

Overload là **syntax sugar** cho named function. Hỏi: “Nếu viết `add(a,b)` thay vì `a+b`, có rõ không?” Nếu không → đừng overload.

## Syntax

```cpp
class Vec2 {
public:
    friend Vec2 operator+(Vec2 lhs, Vec2 rhs) {
        lhs += rhs;  // reuse compound op
        return lhs;
    }

    Vec2& operator+=(const Vec2& rhs) {
        x_ += rhs.x_;
        y_ += rhs.y_;
        return *this;
    }

    friend bool operator==(const Vec2& a, const Vec2& b) {
        return a.x_ == b.x_ && a.y_ == b.y_;
    }

    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {
        return os << '(' << v.x_ << ',' << v.y_ << ')';
    }

private:
    float x_{}, y_{};
};
```

**`explicit operator bool()`** — tránh `if (socket)` nhầm với pointer (C++11).

Quy ước: **`operator==`** nên consistent với **`operator!=`** (C++20 có `= default` spaceship `<=>` — Phase 8 preview).

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

class Minutes {
public:
    explicit Minutes(int m) : value_{m} {}

    Minutes& operator+=(Minutes other) {
        value_ += other.value_;
        return *this;
    }

    friend Minutes operator+(Minutes a, Minutes b) {
        a += b;
        return a;
    }

    friend bool operator==(Minutes a, Minutes b) {
        return a.value_ == b.value_;
    }

    friend std::ostream& operator<<(std::ostream& os, Minutes m) {
        return os << m.value_ << "min";
    }

private:
    int value_;
};

int main() {
    Minutes a{30}, b{15};
    std::cout << (a + b) << '\n';  // 45min
}
```

## Ví dụ 2 — Real World

`TileCoord` map grid — `+` offset, `<<` debug log:

```cpp
class TileCoord {
public:
    TileCoord(int x, int y) : x_{x}, y_{y} {}

    friend TileCoord operator+(TileCoord c, TileCoord delta) {
        return {c.x_ + delta.x_, c.y_ + delta.y_};
    }

    friend bool operator==(TileCoord a, TileCoord b) {
        return a.x_ == b.x_ && a.y_ == b.y_;
    }

    friend std::ostream& operator<<(std::ostream& os, TileCoord c) {
        return os << '[' << c.x_ << ',' << c.y_ << ']';
    }

private:
    int x_, y_;
};
```

Không overload `/` chia tile — không có nghĩa domain.

## Ví dụ 3 — Common Mistake

```cpp
class Connection {
public:
    operator bool() const { return connected_; }  // không explicit
};

void f(Connection c);
if (c) { /* ... */ }  // OK
f(c);                  // có thể gọi f(true)! — implicit conversion
```

**Fix:** `explicit operator bool() const;`

Hoặc **`= delete`** overload nguy hiểm:

```cpp
void operator+(Connection, Connection) = delete;
```

## Ví dụ 4 — Professional

**Không** overload `&&`, `||`, `,`, `.`, `.*` — không thể hoặc không nên.

Dùng **named** API cho domain phức tạp:

```cpp
class MatchmakingQueue {
public:
    void enqueue(PlayerId id);
    std::optional<MatchId> tryPopMatch();
    // KHÔNG: operator>> để “pop”
};
```

`operator<<` cho logging OK nếu **chỉ debug** — cân nhắc `format`/`fmt` (Phase 8).

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Overload `+` không commutative khi cần | Surprise khi đổi thứ tự operand |
| Return `T&` từ `operator+` (temporary) | Dangling reference — UB |
| `operator==` không khớp hash (container) | Bug subtle với `unordered_map` (Phase 4) |
| Conversion operator quá nhiều | Ambiguous overload |

## Deep Dive

- **Copy-and-swap idiom** liên quan `operator=` — Phase 5.
- **Spaceship `<=>`** (C++20) sinh `==`, `<`, … tự động khi phù hợp.
- **ADL** (argument-dependent lookup): free `operator<<` trong namespace type.

## Practice

### Level 1 — Basic (~5)

1. `Complex` số phức: `+`, `+=`, `==`, `<<`.
2. `explicit` ctor `Complex(double re, double im)`.
3. Viết `operator+` free function, không member.
4. In `Complex` ra `cout`.
5. Giải thích vì sao `operator+` trả **by value**.

### Level 2 — Understanding (~5)

6. `a + b` vs `b + a` với free function — cần gì?
7. `operator+=` return `*this&` lợi ích chain?
8. Khi nào **không** overload `==` (identity vs equality)?
9. `explicit operator bool` use case?
10. Compiler có thể tạo `operator==` default (C++20)?

### Level 3 — Application (~3)

11. `Currency` USD: cộng trừ, không nhân hai currency (delete hoặc không define).
12. `GridIndex` row/col: `+` offset, `==`.
13. Wrapper `StrongId<Tag>` — không implicit int.

### Level 4 — Challenge (~2)

14. Review codebase giả: liệt kê 3 overload nên xóa + lý do.
15. Thiết kế `Angle` class — sin/cos named; chỉ `+`/`-` overload.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- `operator+` return by value vì tạo object mới; ref to temporary = UB.
- Free function + ADL: `lhs + rhs` và `rhs + lhs` nếu cần mixed (hiếm).
- Identity (`==` address) vs value equality — domain quyết định.

### Level 3–4
- `Currency`: `operator*(Currency, double)` OK; `Currency*Currency` delete.
- StrongId: `explicit StrongId(int)`; no arithmetic with plain int.

</details>

## Debugging Challenge

```cpp
Vec2 operator+(const Vec2& a, const Vec2& b) {
    return Vec2{a.x + b.x, a.y + b.y};
}
Vec2& bad = (Vec2{1,0} + Vec2{0,1});  // compile? UB?
```

Phân tích value category và lifetime.

<details>
<summary>SPOILER — Debugging</summary>

`(Vec2{...}+Vec2{...})` là prvalue temporary. Non-const lvalue ref bind temporary (trước C++11 extension) — dangling sau statement. **Fix:** `Vec2 good = ...;` hoặc `const Vec2&` chỉ trong cùng full-expression an toàn.

</details>

## Quiz

1. Free `operator+` ưu điểm gì vs member?
2. Tại sao tránh overload `&&`/`||`?
3. `explicit` trên ctor liên quan overload thế nào?
4. `operator<<` nên friend không?
5. “Clever” overload dấu hiệu nhận biết?

## Homework

1. Hoàn thiện `Vec2`/`TileCoord` với full ops hợp lý.
2. Tìm 1 ví dụ stdlib dùng overload tốt (`std::string`, `chrono`).
3. Refactor 1 overload mơ hồ thành named function.

## Điều cần nhớ

- Overload khi **semantics tự nhiên như built-in**.
- **Symmetry** → free functions; **compound assign** → member.
- **`explicit`** chặn conversion bất ngờ.
- Inheritance sắp tới — không nhầm `+` với “kết hợp” hierarchy (Bài 5).

## Bài tiếp theo

**Bài 5 — Inheritance: virtual, vtable (khái niệm)**
