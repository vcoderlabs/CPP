# Bài 8 — Alignment & padding: vì sao sizeof(struct) ≠ tổng members

> Phase 3 · Memory, Ownership & RAII · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Giải thích **alignment** — CPU đọc memory hiệu quả tại địa chỉ bội số.
2. Dự đoán **padding** bytes compiler chèn giữa members.
3. Tính **`sizeof(T)`** gần đúng cho struct đơn giản (platform phổ biến 64-bit).
4. Biết **`alignof`**, **`alignas`**, **`std::hardware_destructive_interference_size`** preview.
5. Liên hệ **cache line / false sharing** preview (Phase 13).

## Điều kiện tiên quyết

- Phase 1: fundamental types, `sizeof`.
- Bài 7 (memory layout mindset).

## Khái niệm

**Alignment:** type `T` thường yêu cầu địa chỉ `% alignof(T) == 0`.

**Padding:** compiler thêm byte **không tên** để member tiếp theo align đúng; struct tổng size là bội số alignment lớn nhất (thường member hoặc `alignas`).

```
struct Example {
    char c;    // 1 byte + 3 pad
    int i;     // 4 bytes
};             // often sizeof = 8, not 5
```

**Không portable tuyệt đối:** luôn ghi `sizeof` **trên platform target** — curriculum dùng **LP64** (Windows/macOS/Linux 64-bit): `int` 4, `double` 8, pointer 8.

## Mental Model

```
Offset:  0   1 2 3   4   5 6 7 8 9 ...
         [c][pad pad pad][  i  ][ char d][pad...]
         ^align 4 for int
```

## Cú pháp

```cpp
#include <cstddef>
#include <iostream>

struct Pod {
    char a;
    int b;
};

static_assert(alignof(int) >= alignof(char));

std::cout << sizeof(Pod) << ' ' << alignof(Pod) << '\n';

struct alignas(64) CacheLineBlock {
    int counter;
    char pad[64 - sizeof(int)];  // manual — careful with sizeof
};

// C++11
alignas(16) float simdBlock[4];
```

**Kiểm tra cross-platform:** cùng snippet build trên Win/macOS/Linux — so sánh `sizeof` trong bài tập.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>

struct S1 {
    char c;
    double d;
};

int main() {
    std::cout << "sizeof S1=" << sizeof(S1)
              << " offsetof d~" << alignof(double) << '\n';
}
```

Typical LP64: `c` at 0, pad 1–7, `d` at 8 → **sizeof = 16**.

## Ví dụ 2 — Real World

Network message header — pack carefully (protocol):

```cpp
#include <cstdint>

#pragma pack(push, 1)  // MSVC/GCC extension — dùng cẩn thận, perf hit
struct WireHeader {
    std::uint8_t  version;
    std::uint16_t length;
    std::uint32_t crc;
};
#pragma pack(pop)
```

Production thường **manual serialize** (`write_u16`) thay `#pragma pack` — tránh UB unaligned access.

**Modern:** `std::bit_cast` + byte buffer (Phase 10).

## Ví dụ 3 — Common Mistake

Giả định `sizeof` = sum members:

```cpp
struct BadGuess {
    char flag;
    int count;
    char tag;
};
// NOT 1+4+1=6 — often 12 bytes (padding after tag to align struct size)
```

Reorder giảm padding:

```cpp
struct Better {
    int count;
    char flag;
    char tag;
    // often 8 bytes total on LP64
};
```

**Member order matters** for size — không đổi semantics nhưng đổi memory.

## Ví dụ 4 — Professional

Hot counter false sharing (preview):

```cpp
#include <atomic>
#include <cstddef>

struct alignas(64) PaddedCounter {
    std::atomic<int> value;
    char pad[64 - sizeof(std::atomic<int>)];  // sketch — verify size
};

// Two counters on same cache line → cores invalidate each other
// Separate cache lines → scale better (Phase 13)
```

Game server stats per thread — pad counters.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Serialize struct bằng `memcpy` whole struct | Padding garbage / UB cross-compiler |
| `#pragma pack(1)` everywhere | Slow unaligned access |
| Assume `bool` size 1 in wire format | `sizeof(bool)` implementation-defined |
| Ignore empty base optimization | Polymorphism size surprise (Phase 2/13) |

## Deep Dive

- **`offsetof` macro** — chỉ POD hợp lệ; standard layout types.
- **Standard layout / trivial** — memcpy criteria strict hơn “looks POD”.
- **Over-alignment** `operator new` C++17 — advanced.

## Practice

### Level 1 — Basic (~5)

1. `alignof(double)` typical LP64?
2. Vì sao padding tồn tại?
3. Predict `sizeof`: `{ char; char; int; }` — typical 8?
4. Reorder members giảm size — ví dụ?
5. `sizeof` return type?

### Level 2 — Understanding (~5)

6. Tính layout `S1` (char + double) offset từng member.
7. `{ int; char; }` vs `{ char; int; }` — ai lớn hơn?
8. `alignas(32)` struct empty — size?
9. Vì sao không `memcpy` struct có pointer ra disk?
10. `bool` + `int` + `bool` padding pattern?

### Level 3 — Application (~3)

11. Thiết kế `Vec3` (float x,y,z) — padding? `alignas(16)` for SIMD?
12. Refactor struct 12 bytes → 8 bằng reorder — show before/after.
13. Viết `static_assert(sizeof(Wire) == expected)` guard.

### Level 4 — Challenge (~2)

14. Predict sizeof class với `virtual` function — + vptr (typical +8 LP64).
15. So sánh AoS vs SoA cache — 3 bullet (Phase 13 teaser).

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- double align 8; char+int often 8 with pad after char.
- `{int, char}` often 8; `{char,int}` often 8 too — order affects internal pad.
- Virtual: +1 pointer per object with virtual func.

### Level 3–4
- Vec3: 12 bytes often; SIMD may alignas(16) → 16.
- Wire: manual serialize preferred over packed struct.

</details>

## Debugging Challenge

```cpp
#include <cstring>
#include <iostream>

struct Packet { char type; int payload; };

void send(const Packet& p) {
    char buf[sizeof(Packet)];
    std::memcpy(buf, &p, sizeof(Packet));
    // send buf over network
}
```

Bug portability/security? Sửa hướng đúng.

<details>
<summary>SPOILER — Debugging</summary>

Padding bytes in `buf` **uninitialized/garbage** — leak stack heap to wire. Different endian/size cross-platform. **Fix:** write fields explicitly (`buf[0]=type; write_le32(buf+1, payload)`).

</details>

## Quiz

1. Padding là gì?
2. `sizeof` struct ≥ sum `sizeof` members — tại sao?
3. `#pragma pack(1)` trade-off?
4. Reorder members ảnh hưởng gì?
5. False sharing liên quan alignment thế nào?

## Homework

1. In `sizeof` 5 struct tự thiết kế — Win hoặc macOS hoặc Linux.
2. Reorder một struct giảm ≥4 bytes.
3. Đọc cppreference `alignas` — một use case.

## Điều cần nhớ

- **`sizeof` ≠ sum members** — luôn đo, đừng đoán trên paper sai pad.
- **Wire format ≠ memory layout** — serialize field-by-field.
- **Member order** = size + cache behavior.
- **Alignment** là lý do struct lớn hơn “dữ liệu thực”.

## Bài tiếp theo

**Bài 9 — AddressSanitizer & UndefinedBehaviorSanitizer hàng ngày**
