# Bài 4 — Associative containers: map/set vs unordered_*

> Phase 4 · The Standard Template Library · Độ khó ★★★☆☆

## Mục tiêu học tập

1. Phân biệt **ordered** (tree) vs **unordered** (hash) associative containers.
2. Dùng `map`, `set`, `multimap`, `unordered_map`, `unordered_set` đúng semantics.
3. Hiểu complexity: O(log n) vs average O(1), worst-case hash.
4. Chọn key type phù hợp — `std::less<>`, transparent comparator (C++14).
5. Tránh `operator[]` trên `const map` và hiểu iterator invalidation.

## Điều kiện tiên quyết

- Bài 1 (iterators, bidirectional).
- Hiểu cơ bản ordering và equality.

## Khái niệm

**Associative container** = tra cứu theo **key** (hoặc set = key-only).

| Container | Backend | Ordered? | Unique keys? | find |
|-----------|---------|----------|--------------|------|
| `set<K>` | Red-black tree | Yes | Yes | O(log n) |
| `map<K,V>` | Tree | Yes | Yes | O(log n) |
| `multiset` / `multimap` | Tree | Yes | Duplicates OK | O(log n) |
| `unordered_set<K>` | Hash table | No* | Yes | avg O(1) |
| `unordered_map<K,V>` | Hash table | No* | Yes | avg O(1) |

\* Unordered = không sort theo `<`; iteration order implementation-defined.

```
map (tree):                unordered_map (hash):

      [50]                      buckets
     /    \                    [0]: (empty)
   [30]  [70]                 [1]: key→value
   /  \                        [2]: ...
 [20][40]

In-order traversal = sorted   hash(key) % bucket_count
```

**`map::operator[]`:** nếu key chưa có → **insert default-constructed V** → trả reference. Side effect!

**`insert` / `emplace` / `try_emplace` (C++17):** không insert nếu key exists (map/set); `try_emplace` tránh construct V thừa.

## Mental Model

```
Game inventory: item_id → count

  unordered_map<int, int> inventory;   // lookup by id — hot path
  inventory[101] += 1;                 // creates entry if missing

  map<string, int> scores;               // cần leaderboard sorted by name
  for (const auto& [name, score] : scores)  // in-order by name
```

**Khi chọn unordered:** key có `hash` + `==`; không cần sorted iteration; chấp nhận rehash occasional spike.

**Khi chọn map/set:** cần duyệt sorted; cần `lower_bound`; key không hash được dễ dàng.

## Cú pháp

```cpp
#include <map>
#include <unordered_map>
#include <set>

std::map<std::string, int> scores;
scores["Alice"] = 100;
scores.emplace("Bob", 90);
scores.try_emplace("Carol", 85);   // C++17 — không construct nếu exists

if (auto it = scores.find("Dave"); it != scores.end())
    std::cout << it->second;

std::unordered_map<int, std::string> id_to_name;
id_to_name.reserve(1024);          // giảm rehash

std::set<int> unique_ids{1, 2, 2, 3};  // {1,2,3}
```

Structured bindings (C++17): `for (const auto& [k, v] : map)`

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<std::string, int> ages;
    ages["An"] = 20;
    ages["Binh"] = 22;

    for (const auto& [name, age] : ages)
        std::cout << name << ": " << age << '\n';
    return 0;
}
```

In theo thứ tự alphabet tên (std::less<string>).

## Ví dụ 2 — Real World

Session lookup server — `unordered_map` cho connection ID:

```cpp
#include <unordered_map>
#include <optional>

struct Session { int user_id; int ping_ms; };

class SessionTable {
    std::unordered_map<std::uint64_t, Session> table_;
public:
    std::optional<Session> find(std::uint64_t conn_id) const {
        if (auto it = table_.find(conn_id); it != table_.end())
            return it->second;
        return std::nullopt;
    }
    void upsert(std::uint64_t conn_id, Session s) {
        table_.insert_or_assign(conn_id, std::move(s));
    }
};
```

Average O(1) lookup — critical cho server hot path.

## Ví dụ 3 — Common Mistake

```cpp
void print_score(const std::map<std::string, int>& m) {
    std::cout << m["Ghost"];   // COMPILE ERROR — const map
}

// Runtime bug:
std::map<std::string, int> m;
int x = m["missing"];          // inserts {"missing", 0} silently!
```

- **const map:** dùng `.at("key")` hoặc `.find()`.
- **`operator[]`:** side effect insert — cẩn thận khi chỉ đọc.

## Ví dụ 4 — Professional

Frequency count — `unordered_map` + `try_emplace`:

```cpp
#include <string_view>
#include <unordered_map>
#include <vector>

std::unordered_map<std::string, int> word_freq(const std::vector<std::string_view>& words) {
    std::unordered_map<std::string, int> freq;
    freq.reserve(words.size());
    for (std::string_view w : words) {
        auto [it, inserted] = freq.try_emplace(std::string(w), 0);
        ++it->second;
    }
    return freq;
}
```

`reserve` giảm rehash; `try_emplace` tránh default-construct rồi assign.

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| `unordered_map` với key không hash | Custom `Hash` hoặc dùng map |
| Dùng `float` làm key | Equality/hash nightmare |
| Quên `const` + `operator[]` | `.at()` / `.find()` |
| Assume unordered iteration sorted | Sort keys riêng nếu cần |

## Deep Dive

**Custom hash (C++17):** specialize `std::hash<MyKey>` hoặc truyền template param `Hash`.

**Rehash:** `unordered_*` rehash khi `load_factor` vượt ngưỡng → invalidate iterators; references to **elements** stay valid (C++11+).

**Tree invalidation:** insert/erase không invalidate **other** iterators (except erased).

**`node_type` extract/insert (C++17):** move node giữa containers không copy elements.

## Practice

### Level 1 — Basic (~5)

1. `map` vs `unordered_map` — backend khác gì?
2. `set` lưu gì?
3. `find` average trên unordered_map?
4. `operator[]` trên map làm gì nếu key mới?
5. Iteration order trên map?

### Level 2 — Understanding (~5)

6. Worst-case unordered_map khi nào?
7. `try_emplace` vs `emplace`?
8. `multimap` use case?
9. `const map&` — cách đọc an toàn?
10. Rehash invalidate iterator unordered_map?

### Level 3 — Application (~3)

11. Design player name → entity_id registry — chọn container.
12. Đếm vote: candidate → count — code skeleton.
13. Cần top-10 scores sorted — map hay unordered + sort?

### Level 4 — Challenge (~2)

14. Implement LRU cache preview — map + list (Phase 6 foreshadow).
15. Key = `std::pair<int,int>` — cần gì cho unordered_map?

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1–5
- Tree vs hash; set = unique keys only; avg O(1) find; `[]` inserts default V; map sorted by key.

### Bài 6
- Hash collision attack / poor hash → O(n) buckets.

### Bài 7
- try_emplace constructs in-place only if key missing; emplace always constructs args.

### Bài 8
- Multiple values per key (e.g. index → positions).

### Bài 9
- `.find()`, `.at()`, range-for.

### Bài 10
- **Yes** — all iterators invalidated on rehash.

### Bài 11
- `unordered_map<string, id>` nếu lookup by name hot; `map` nếu cần sorted names.

### Bài 12

```cpp
std::unordered_map<std::string, int> votes;
++votes[candidate_name];
```

### Bài 13
- `map` by score (multimap) hoặc vector + partial_sort — tùy n và update pattern.

### Bài 14
- `unordered_map` + `list` for order — classic LRU (Phase 6).

### Bài 15
- `std::hash<std::pair<int,int>>` (provided C++20) hoặc custom hash combine.

</details>

## Debugging Challenge

```cpp
std::unordered_map<int, int> m;
for (int i = 0; i < 1000000; ++i)
    m[i] = i;
auto it = m.find(500000);
m.reserve(2000000);   // rehash
std::cout << it->second;  // ???
```

<details>
<summary>SPOILER — Debugging</summary>

1. **Find:** UB — iterator invalid after rehash.
2. **Fix:** `reserve` **trước** bulk insert; hoặc find lại sau reserve.
3. **Why:** Rehash moves all elements to new buckets.

</details>

## Quiz

1. Container nào giữ keys sorted?
2. `unordered_set` duplicate key?
3. `map::at` vs `operator[]` trên missing key?
4. Average vs worst find unordered?
5. `insert_or_assign` (C++17) dùng khi nào?

## Homework

1. Benchmark insert+find 100K string keys: map vs unordered_map.
2. Implement word counter từ file text.
3. Đọc cppreference `unordered_map::load_factor`.

## What You Should Remember

- **unordered** = speed lookup; **map/set** = sorted order + range queries.
- `operator[]` **inserts** — không dùng cho read-only trên non-const cẩn thận; never on const.
- Hash containers: custom hash + reserve; watch rehash invalidation.

## Next Lesson

**Bài 5 — Container adaptors:** stack, queue, priority_queue.

