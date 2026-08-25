# Bài 3 — Encapsulation & Invariants

> Phase 2 · Object-Oriented C++ · Độ khó ★★☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Định nghĩa **encapsulation**: ẩn representation, expose **interface** ổn định.
2. Thiết kế **invariant** — điều kiện luôn đúng sau mọi public operation.
3. Chọn **getter/setter** vs methods có nghĩa nghiệp vụ (`deposit`, không `setBalance`).
4. Dùng `private`/`protected`/`public` có chủ đích; tránh “struct giả dạng class”.
5. Viết class mà client **không thể** đưa object vào trạng thái invalid.

## Điều kiện tiên quyết

- Bài 1–2: class, ctor/dtor, init list.
- Phase 1: `assert`, exception cơ bản.

## Khái niệm

**Encapsulation** không chỉ là keyword `private`. Đó là **ranh giới contract**: bên ngoài chỉ gọi API công khai; bên trong tự do đổi representation miễn invariant giữ nguyên.

**Invariant** ví dụ `BankAccount`:

```
Luôn đúng sau mọi hàm public thành công:
  balance_ >= 0
  accountId_ không rỗng
```

Nếu expose `balance_` public, client gán `-1000` → invariant gãy **không qua** logic class → bug lan rộng.

```
Client code                Class boundary
    │                            │
    │  withdraw(50)              │
    ├───────────────────────────►│ kiểm tra số dư
    │                            │ cập nhật balance_
    │◄───────────────────────────┤ trả bool / exception
    │                            │
    ✗ balance = -999  (private)   │ không compile
```

## Mental Model

Thiết kế **từ ngoài vào**:

1. Client cần **làm gì**? (use cases)
2. Operation nào **duy trì** invariant?
3. State nào **không cần** lộ ra?

Anti-pattern: getter/setter cho mọi field — vẫn là struct với extra steps.

## Syntax

```cpp
class Account {
public:
    explicit Account(std::string id, int initialBalance);
    bool withdraw(int amount);   // semantic API
    void deposit(int amount);
    int balance() const;         // read-only view

private:
    void ensureValidAmount(int amount) const;
    std::string id_;
    int balance_{0};
};
```

**`protected`:** cho derived class truy cập — dùng cẩn thận; composition thường tốt hơn (Bài 7).

## Ví dụ 1 — Beginner

```cpp
#include <stdexcept>
#include <string>

class Temperature {
public:
    explicit Temperature(double celsius)
        : celsius_{celsius} {
        if (celsius_ < -273.15)
            throw std::invalid_argument("below absolute zero");
    }

    double celsius() const { return celsius_; }

    double fahrenheit() const {
        return celsius_ * 9.0 / 5.0 + 32.0;
    }

    void addDelta(double delta) {
        const double next = celsius_ + delta;
        if (next < -273.15)
            throw std::invalid_argument("would violate invariant");
        celsius_ = next;
    }

private:
    double celsius_;
};
```

Không có `setCelsius` tùy ý — mọi thay đổi qua `addDelta` có kiểm tra.

## Ví dụ 2 — Real World

`HealthComponent` game entity — clamp HP server-side:

```cpp
class HealthComponent {
public:
    static constexpr int kMaxHp = 100;

    explicit HealthComponent(int hp = kMaxHp)
        : hp_{clamp(hp)} {}

    int hp() const { return hp_; }
    bool isDead() const { return hp_ <= 0; }

    void applyDamage(int dmg) {
        if (dmg <= 0) return;
        hp_ = clamp(hp_ - dmg);
    }

    void heal(int amount) {
        if (amount <= 0) return;
        hp_ = clamp(hp_ + amount);
    }

private:
    static int clamp(int v) {
        if (v < 0) return 0;
        if (v > kMaxHp) return kMaxHp;
        return v;
    }

    int hp_;
};
```

Server authority: client không gửi “set hp=999” — chỉ gửi event, server gọi `applyDamage`/`heal`.

## Ví dụ 3 — Common Mistake

```cpp
class Leaky {
public:
    int& mutableRef() { return secret_; }  // phá encapsulation
private:
    int secret_{0};
};

Leaky l;
l.mutableRef() = -1;  // invariant? không ai bảo vệ
```

**Fix:** trả về copy, hoặc operation có kiểm soát.

## Ví dụ 4 — Professional

Interface nhỏ, **const-correct**, tránh leak implementation:

```cpp
// stats.h — client chỉ include header này
#pragma once

class PlayerStats {
public:
    void recordKill();
    void recordDeath();
    double killDeathRatio() const;

private:
    int kills_{0};
    int deaths_{0};
};
```

Đổi nội bộ sang `std::array` histogram sau này — client không đổi code nếu public API giữ nguyên.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Mọi field public “cho nhanh” | Invariant không enforce được |
| Setter không validate | Trạng thái invalid im lặng |
| Friend lạm dụng (Bài 9) | Boundary mờ |
| Trả reference tới internal mutable | Alias bug, lifetime risk |

## Deep Dive

- **Design by Contract:** precondition (caller), postcondition (callee), invariant (class).
- **`[[nodiscard]]`** trên hàm trả `bool`/`optional` — caller không bỏ quên kết quả.
- **Pimpl idiom** (Phase 11/12): ẩn hoàn toàn members khỏi header — giảm compile time.

## Practice

### Level 1 — Basic (~5)

1. `Counter` chỉ tăng qua `increment()`, không giảm public.
2. `Email` validate có `@` trong ctor (đơn giản).
3. Liệt kê invariant cho `Rectangle` width,height > 0.
4. Viết `balance()` const; không có public `setBalance`.
5. Giải thích vì sao `fahrenheit()` nên là method, không phải field lưu sẵn.

### Level 2 — Understanding (~5)

6. Encapsulation khác “information hiding” thế nào? (cùng family, focus contract)
7. Khi nào **nên** expose read-only reference (`const string& name()`)?
8. `protected` member + inheritance — rủi ro gì với invariant?
9. Exception vs `bool` return cho `withdraw` — trade-off?
10. Const object gọi được operation nào?

### Level 3 — Application (~3)

11. `Inventory` fixed slots: `add`, `remove`, `slot(i)` read-only; không slot âm.
12. `Cooldown` skill: `tryUse()` trả false nếu chưa hết CD; invariant time >= 0.
13. Refactor struct Phase 1 thành class có invariant.

### Level 4 — Challenge (~2)

14. Thiết kế API `OrderBook` (game trade) — không lộ internal map.
15. Viết test mental: liệt kê 5 cách client **cố** phá invariant nếu fields public.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Invariant Rectangle: cạnh > 0; scale luôn dương nếu có.
- `const string& name()` khi copy đắt và lifetime object ổn định.
- `protected` → derived có thể sửa state bypass public API.
- Exception: lỗi hiến nhiên; bool: expected failure (insufficient funds).

### Level 3–4
- `Inventory::add` kiểm tra slot trống; `slot(i) const` trả optional/view.
- OrderBook: `placeBid`, `cancel`, `bestBid()` — không expose `std::map` trực tiếp.

</details>

## Debugging Challenge

Bug report: HP âm sau combo skill. Code client:

```cpp
player.hpRef() -= 999;  // API cũ
```

Thiết kế lại API ngăn case này.

<details>
<summary>SPOILER — Debugging</summary>

Xóa `hpRef()`; chỉ `applyDamage(int)` server-side. HP private. Client nhận snapshot read-only hoặc event sync.

</details>

## Quiz

1. Invariant là gì?
2. Encapsulation giúp đổi implementation mà không sửa client — vì sao?
3. Getter/setter cho mọi field có phải OOP tốt không?
4. `const` member function đảm bảo gì với caller?
5. Validate trong ctor hay setter — ưu tiên đâu?

## Homework

1. Hoàn thiện `HealthComponent` + unit test tay (main in scenarios).
2. Viết 3 invariant + 3 public ops cho class game tự chọn.
3. Review code cũ: tìm 1 chỗ public field nên private.

## Điều cần nhớ

- **Class = invariant + interface**, không phải bag of fields.
- **Ẩn representation; lộ hành vi có nghĩa.**
- **Const-correctness** là một phần encapsulation.
- Chuẩn bị operator overloading — chỉ khi phục vụ interface tự nhiên (Bài 4).

## Bài tiếp theo

**Bài 4 — Operator overloading: khi nào giúp vs hại**
