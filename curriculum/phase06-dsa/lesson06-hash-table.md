# Bài 6 — Hash Table: tự xây `unordered_map` thu gọn

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu hash function, bucket, collision, load factor.
2. Tự cài hash table mức tối giản bằng separate chaining.
3. Biết vì sao average `O(1)` không có nghĩa là worst-case `O(1)`.
4. Nối bản tự làm với `std::unordered_map`.
5. Ghi đúng complexity và trade-off.

## Điều kiện tiên quyết

- Vector, linked list, Big-O.
- Pair, template, ownership cơ bản.
- VS Code, C++20, cross-platform.

## Khái niệm

Hash table ánh xạ `key -> value` qua hai bước:

1. Băm khóa thành số nguyên.
2. Dùng số đó chọn bucket.

Nếu nhiều khóa rơi cùng bucket, ta có **collision**.

Chiến lược xử lý collision phổ biến:

- separate chaining: mỗi bucket giữ danh sách phần tử,
- open addressing: dò ô khác theo quy tắc nào đó.

Trong bài này ta dùng **separate chaining** vì dễ học và dễ nối với `unordered_map` ở mức tư duy.

## Mental Model

```text
hash(key) % bucket_count

buckets:
0: [ ("cat",1) -> ("tac",9) ]
1: [ ]
2: [ ("dog",7) ]
3: [ ("bird",4) ]
```

Nếu hash phân phối tốt và load factor hợp lý:

- bucket ngắn,
- tìm/insert/erase trung bình gần `O(1)`.

Nếu hash tệ hoặc dữ liệu đối kháng:

- mọi khóa dồn vào 1 bucket,
- complexity tụt về `O(n)`.

## Syntax

Khung tối giản:

```cpp
struct Entry {
    std::string key;
    int value = 0;
};

class HashMap {
public:
    void insert(const std::string& key, int value);
    int* find(const std::string& key);
    bool erase(const std::string& key);

private:
    std::vector<std::vector<Entry>> buckets_{8};
    std::size_t size_ = 0;
};
```

Hash:

```cpp
std::size_t index_for(const std::string& key) const {
    return std::hash<std::string>{}(key) % buckets_.size();
}
```

## Ví dụ 1 — Beginner

Tìm phần tử:

```cpp
int* HashMap::find(const std::string& key) {
    std::size_t index = index_for(key);
    for (Entry& entry : buckets_[index]) {
        if (entry.key == key) {
            return &entry.value;
        }
    }
    return nullptr;
}
```

Giải thích:

- `buckets_` là vector các bucket.
- Mỗi bucket ở đây dùng vector con để đơn giản hóa.
- Trung bình tốt nếu bucket ngắn; tệ nhất phải quét dài.

## Ví dụ 2 — Real World

Mapping tên config -> giá trị:

```cpp
std::unordered_map<std::string, int> config;
config["port"] = 7777;
```

Vì sao `unordered_map` rất phổ biến:

- lookup trung bình nhanh,
- API tiện,
- phù hợp bảng tra cứu, cache, index, dedup.

Nhưng trong code performance-sensitive:

- vẫn phải để ý load factor,
- cấp phát,
- chất lượng hash,
- iteration order không ổn định.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "`unordered_map` luôn O(1), nên chắc chắn nhanh hơn `map`."

Sai vì:

- chỉ average-case mới gần `O(1)`,
- worst-case vẫn `O(n)`,
- constant factor, allocation, cache, hash cost đều ảnh hưởng,
- đôi lúc tree-based `map` ổn định hơn hoặc cần thứ tự.

## Ví dụ 4 — Professional

Một hash table tốt phải quản lý **load factor**:

```text
load_factor = size / bucket_count
```

Khi load factor quá cao:

- bucket dài hơn,
- collision nhiều hơn,
- lookup chậm hơn.

Giải pháp:

- rehash sang bucket_count lớn hơn,
- chèn lại phần tử vào bucket mới.

## From Scratch + STL Equivalent

From scratch:

1. hash khóa,
2. chọn bucket,
3. xử lý collision,
4. rehash khi tải cao.

STL equivalent:

- `std::unordered_map<Key, Value>`
- `std::unordered_set<Key>`

## Complexity

| Thao tác | Average | Worst |
|---|---|---|
| `find` | `O(1)` | `O(n)` |
| `insert` | `O(1)` | `O(n)` |
| `erase` | `O(1)` | `O(n)` |
| `rehash` | `O(n)` | `O(n)` |

## Common Mistakes

1. Tin rằng `unordered_map` có order ổn định.
2. Dùng key custom mà quên hash/equality phù hợp.
3. Không hiểu rehash làm invalid iterator/reference theo rule tương ứng.
4. Chọn hash table khi thật ra cần thứ tự sort.
5. Quên worst-case có thể rất xấu.

## Deep Dive

### 1. Separate chaining vs open addressing

Separate chaining:

- dễ cài,
- bucket có thể là vector/list,
- thêm allocation nếu bucket node-based.

Open addressing:

- locality tốt hơn,
- nhưng cần xử lý tombstone, probing, resize tinh tế hơn.

### 2. Chất lượng hash

Hash tốt cần:

- phân phối đều,
- tính nhanh,
- nhất quán với equality.

Nếu `a == b` thì hash của chúng phải bằng nhau.

### 3. Khi chọn `map` thay vì `unordered_map`

- cần thứ tự tăng dần của key,
- cần complexity ổn định `O(log n)`,
- cần lower_bound/range query.

## Practice

### Level 1 — Basic (~5)

1. Collision là gì?
2. Bucket là gì?
3. `load_factor` là gì?
4. `unordered_map` có giữ key theo thứ tự sort không?
5. Average complexity của `find` là gì?

### Level 2 — Understanding (~5)

1. Vì sao worst-case có thể thành `O(n)`?
2. Rehash dùng để làm gì?
3. Separate chaining khác open addressing ra sao?
4. Khi nào `map` hợp hơn `unordered_map`?
5. Vì sao hash function và equality phải tương thích?

### Level 3 — Application (~3)

1. Tự cài `insert` cho `HashMap`.
2. Tự cài `erase`.
3. Thêm logic `rehash` khi load factor vượt 0.75.

### Level 4 — Challenge (~2)

1. Viết hash đơn giản cho key kiểu `struct Point { int x, y; }`.
2. So sánh `vector<pair>` + linear search với hash table cho bảng nhỏ.

### Level 5 — Expert Challenge

1. Thiết kế cache đếm tần suất string; biện minh lựa chọn `unordered_map` hay cấu trúc khác.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Collision = nhiều key rơi cùng bucket.
- Rehash = tăng số bucket và phân phối lại phần tử.
- `unordered_map` không cung cấp thứ tự khóa tăng dần.
- Key custom cần cả hash lẫn equality hợp lệ.

</details>

## Debugging Challenge

```cpp
std::size_t index = std::hash<std::string>{}(key) % size_;
```

Bug:

- phải modulo theo `bucket_count`, không phải `size_`.
- Nếu `size_ == 0`, còn có nguy cơ chia cho 0.
- Đây là bug logic nghiêm trọng, không chỉ bug complexity.

## Quiz

1. Hash table mạnh ở dạng truy cập nào?
2. Vì sao average case mới gần `O(1)`?
3. `std::unordered_map` có phù hợp range query không?
4. Load factor cao gây gì?
5. Rehash có rẻ không?

## Homework

1. Tự cài `HashMap<string, int>` tối giản.
2. Thử hai dữ liệu: key ngắn ngẫu nhiên và key dễ collision; ghi quan sát.
3. Viết bảng so sánh `map` vs `unordered_map`.
4. Ghi lại 5 use case thực tế cho hash table.

## What You Should Remember

- Hash table đổi thứ tự ổn định lấy tra cứu trung bình rất nhanh.
- Collision là chuyện bình thường; quan trọng là xử lý tốt.
- `unordered_map` không phải "luôn tốt hơn map".
- Hash quality, load factor, rehash quyết định hiệu quả thực tế.

## Next Lesson

Bài tiếp theo: `lesson07-bst.md` — từ hash-based lookup sang tree-based ordered lookup.
