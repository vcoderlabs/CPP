# Bài 8 — `std::string` và `std::string_view`

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Hiểu `std::string` = owning sequence `char` (thường SSO + heap).
2. Dùng `std::string_view` làm **non-owning** read-only slice — tránh copy.
3. Phân biệt lifetime: view không kéo dài tuổi thọ buffer gốc.
4. API hiện đại: `starts_with`, `contains` (C++20), `substr` pitfalls.
5. Interop UTF-8 bytes vs Unicode display (awareness, không deep Unicode).

## Điều kiện tiên quyết

- Phase 1 Bài 6 (string intro), Bài 1 iterators.

## Khái niệm

**`std::string`:** owns char buffer; copy = allocate + copy bytes; move = cheap.

**SSO (Small String Optimization):** string ngắn lưu trong object, không heap — implementation-defined threshold (~15–22 chars).

**`std::string_view`:** `{const char* ptr, size_t len}` — view vào buffer **owned elsewhere**.

```
std::string s = "Hello";
std::string_view sv = s;     // OK — s owns buffer

const char* raw = s.c_str();
s += " World";               // may reallocate
// sv or raw from before → DANGLING if reallocate
```

**Rule:** `string_view` không extend lifetime — chỉ borrow.

## Mental Model

```
string (owning):                string_view (borrowing):

  STACK/HEAP                     STACK
  ┌──────────────┐              ┌ ptr ──► [H][e][l][l][o]
  │ string object│              │ len = 5
  │ ptr,len,cap  │──► buffer    └──────────────┘
  └──────────────┘                    │
                                      └── points into string's buffer
                                          (invalid if string reallocates)
```

## Cú pháp

```cpp
#include <string>
#include <string_view>

std::string s = "game";
std::string_view sv{s};

sv.substr(0, 2);           // "ga" — view, no alloc
s += "_server";            // OK for s

void print(std::string_view msg);  // accept string OR literal OR substring

// C++20
if (sv.starts_with("game")) { }
if (sv.contains("am")) { }

std::string owned = std::string(sv);  // explicit copy when need ownership
```

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <string>
#include <string_view>

int main() {
    std::string name{"Alice"};
    std::string_view view{name};
    std::cout << view << ' ' << view.size() << '\n';
    name = "Bob";  // view may invalidate if reallocate — here small string maybe OK
    return 0;
}
```

An toàn: dùng view **trong scope** string còn sống, không mutate string sau.

## Ví dụ 2 — Real World

Parse command token không copy:

```cpp
#include <string_view>
#include <vector>

std::vector<std::string_view> split(std::string_view line, char delim) {
    std::vector<std::string_view> tokens;
    while (!line.empty()) {
        auto pos = line.find(delim);
        if (pos == std::string_view::npos) {
            tokens.push_back(line);
            break;
        }
        tokens.push_back(line.substr(0, pos));
        line.remove_prefix(pos + 1);
    }
    return tokens;
}
```

`split("move north", ' ')` → views vào buffer của literal/temporary — **lifetime care**.

## Ví dụ 3 — Common Mistake

```cpp
std::string_view bad() {
    std::string temp = "hello";
    return temp;              // dangling view!
}

std::string_view sv = std::string("x");  // temporary string dies; sv dangling
```

Compiler có thể warn với `-Wreturn-local-addr` / lifetime analysis (C++23 extensions).

## Ví dụ 4 — Professional

API layer game server — accept string_view, store string:

```cpp
#include <string>
#include <string_view>
#include <unordered_map>

class CommandRouter {
    std::unordered_map<std::string, int> handlers_;
public:
    void register_cmd(std::string name, int id) {
        handlers_.emplace(std::move(name), id);
    }
    int lookup(std::string_view cmd) const {
        auto it = handlers_.find(std::string(cmd));  // hash needs owning for map key
        return it != handlers_.end() ? it->second : -1;
    }
};
```

Hot path parse = view; storage = owning string.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Return string_view to local string | Return string hoặc view to static/literal |
| string_view + null terminator assume | `.data()` not always `\0` terminated |
| Mutate string while holding view | Copy string hoặc dùng view sau mutate |
| `substr` on string creates copy | string_view substr = view |

## Deep Dive

**`string::data()` C++17:** returns `const char*` — mutable `data()` C++17 non-const.

**Literals:** `"text"` → `const char[N]` — string_view compatible.

**Performance:** passing `string_view` tránh copy trong parse pipeline; store `string` khi lifetime dài.

**Unicode:** `char` = UTF-8 bytes phổ biến; code point logic cần library (UTF-8 aware) — ngoài scope bài.

## Practice

### Level 1 — Basic (~5)

1. string owns data — string_view?
2. SSO là gì (khái niệm)?
3. `string_view` có `\0` terminate guarantee?
4. C++20 check prefix?
5. Khi nào convert view → string?

### Level 2 — Understanding (~5)

6. Vì sao `map<string_view, int>` nguy hiểm?
7. `sv.remove_prefix(n)` làm gì?
8. Pass `const string&` vs `string_view`?
9. Temporary string + string_view bind?
10. `string::substr` vs `string_view::substr` alloc?

### Level 3 — Application (~3)

11. Hàm `trim_view` spaces đầu cuối — không alloc.
12. Parse `"id:123"` → id int — view based.
13. Fix dangling trong factory return view.

### Level 4 — Challenge (~2)

14. Split path `/a/b/c` — vector string_view — lifetime requirements.
15. Design config API: get_value(string_view key) — internal storage.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- View non-owning; SSO inline buffer; no null guarantee on data(); starts_with; when storing beyond call.

### Bài 6
- Key points to dead buffer if source string destroyed.

### Bài 7
- Advance begin, shrink len — in-place on view object.

### Bài 8
- string_view accepts more sources, no alloc; const string& ties to string only.

### Bài 9
- Temporary dies end of full-expression — view dangling unless extended carefully.

### Bài 10
- string substr allocates; view substr O(1) slice.

### Bài 11–12
- Implement with find/find_first_not_of/remove_prefix/suffix.

### Bài 13
- Return std::string or static string_view to literal.

### Bài 14
- Views valid while source path buffer alive (parameter string).

### Bài 15
- unordered_map<string, Value> internal; lookup copies key once or transparent hash C++20.

</details>

## Debugging Challenge

```cpp
std::string_view get_prefix() {
    return std::string("debug") + "_mode";
}
std::cout << get_prefix();
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** Dangling — temporary string destroyed after return expression.
2. **Fix:** Return `std::string`; or return `string_view` to static literal only.
3. **Lifetime extension** doesn't apply to string_view from temp like const&.

</details>

## Quiz

1. Owning vs non-owning string type?
2. string_view safe with string literal?
3. Mutate string invalidate view when?
4. contains vs find != npos?
5. Default string container vs C string?

## Homework

1. Refactor 2 hàm nhận `const string&` → `string_view` where read-only.
2. Implement strip_comment — cut at `#`.
3. Read Herb Sutter string_view lifetime guidelines (summary 5 bullets).

## What You Should Remember

- **string** = own; **string_view** = borrow — không kéo lifetime.
- Parse/pass read-only = `string_view`; store long-term = `string`.
- C++20 `starts_with`/`contains` — code rõ hơn `find`.

## Next Lesson

**Bài 9 — Ranges & views (C++20):** filter, transform, take, drop pipelines.

