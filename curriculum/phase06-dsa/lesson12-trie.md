# Bài 12 — Trie: cây tiền tố

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu trie tối ưu cho prefix search như thế nào.
2. Tự cài trie cơ bản cho chữ thường.
3. So sánh trie với hash table và BST cho bài toán chuỗi.
4. Ghi complexity theo độ dài chuỗi `L`.
5. Nhận ra cost bộ nhớ của trie.

## Điều kiện tiên quyết

- Cây, hash table, vector/array.
- String và indexing.
- VS Code, C++20, cross-platform.

## Khái niệm

Trie lưu chuỗi theo từng ký tự dọc theo đường đi từ gốc.

Ví dụ lưu:

- `cat`
- `car`
- `dog`

thì `cat` và `car` chia sẻ prefix `ca`.

Ưu điểm:

- tìm prefix rất tự nhiên,
- complexity gắn theo độ dài chuỗi, không phụ thuộc trực tiếp số lượng key như BST/hash table theo kiểu so sánh chuỗi toàn phần.

Nhược điểm:

- tốn bộ nhớ,
- node nhiều,
- alphabet lớn thì overhead rất lớn.

## Mental Model

```text
(root)
 ├─ c
 │   └─ a
 │      ├─ t*
 │      └─ r*
 └─ d
     └─ o
        └─ g*

* = kết thúc một từ hợp lệ
```

## Syntax

Khung đơn giản:

```cpp
struct Node {
    std::array<Node*, 26> next{};
    bool is_word = false;
};
```

Insert:

```cpp
void insert(Node* root, const std::string& word) {
    Node* current = root;
    for (char ch : word) {
        int index = ch - 'a';
        if (current->next[index] == nullptr) {
            current->next[index] = new Node{};
        }
        current = current->next[index];
    }
    current->is_word = true;
}
```

## Ví dụ 1 — Beginner

Search exact word:

```cpp
bool contains(Node* root, const std::string& word) {
    Node* current = root;
    for (char ch : word) {
        int index = ch - 'a';
        if (current->next[index] == nullptr) {
            return false;
        }
        current = current->next[index];
    }
    return current->is_word;
}
```

Complexity:

- `O(L)` với `L` là độ dài chuỗi.

## Ví dụ 2 — Real World

Use case:

- autocomplete,
- từ điển,
- kiểm tra prefix cấm,
- routing theo path segment ở mức ý tưởng,
- tìm từ trong game command console.

Hash table tìm exact word rất tốt.
Trie sáng khi câu hỏi là:

> "Có từ nào bắt đầu bằng prefix này không?"

## Ví dụ 3 — Common Mistake

```cpp
return true;
```

Sai thiết kế nếu trả `true` ngay sau khi đi hết đường dẫn mà không kiểm tra `is_word`.

Vì:

- có thể `car` tồn tại,
- nhưng `ca` chỉ là prefix, không phải từ hoàn chỉnh.

Trie cần phân biệt:

1. đường đi tồn tại,
2. từ hoàn chỉnh tồn tại.

## Ví dụ 4 — Professional

Trie thường không phải lựa chọn mặc định cho mọi bài chuỗi vì:

- memory overhead cao,
- allocator pressure lớn,
- locality không đẹp nếu node rải rác.

Trong code production, đôi khi:

- `unordered_set<std::string>` đủ tốt cho exact lookup,
- trie chỉ dùng khi prefix query là yêu cầu chính.

## From Scratch + STL Equivalent

Trie không có container chuẩn trực tiếp trong STL.
Ta thường tự cài bằng:

- `array<Node*, alphabet>`
- hoặc `unordered_map<char, Node*>` cho alphabet thưa.

STL hỗ trợ gián tiếp qua:

- `std::array`
- `std::vector`
- `std::unordered_map`
- smart pointer nếu muốn ownership an toàn hơn

## Complexity

| Thao tác | Trie |
|---|---|
| insert | `O(L)` |
| search exact | `O(L)` |
| search prefix | `O(L)` |
| bộ nhớ | cao, phụ thuộc số node/alphabet |

## Common Mistakes

1. Quên `is_word`.
2. Không xử lý alphabet ngoài `'a'..'z'`.
3. Quên giải phóng toàn bộ node.
4. Dùng trie cho bài chỉ cần exact lookup nhỏ.
5. Không để ý memory overhead.

## Deep Dive

### 1. Array vs hash map cho children

`array[26]`:

- truy cập nhanh,
- đơn giản,
- tốn chỗ nếu node thưa.

`unordered_map<char, Node*>`:

- tiết kiệm hơn với alphabet lớn/thưa,
- nhưng phức tạp và có hash overhead.

### 2. Prefix search

`starts_with(prefix)` chỉ cần đi hết prefix.
Không cần `is_word = true` ở node cuối prefix.

### 3. Nén trie

Trong hệ thống thật, người ta có radix tree / compressed trie để giảm node.
Bài này chỉ cần biết hướng đó tồn tại.

## Practice

### Level 1 — Basic (~5)

1. Trie tối ưu cho loại query nào?
2. `is_word` dùng để làm gì?
3. Complexity theo đại lượng nào?
4. Exact search và prefix search khác nhau ở đâu?
5. Trie có thể tốn gì hơn hash table?

### Level 2 — Understanding (~5)

1. Vì sao `unordered_set<string>` không thay thế hoàn toàn trie?
2. Khi nào `array[26]` hợp?
3. Khi nào `unordered_map<char, Node*>` hợp hơn?
4. Vì sao trie thường nhiều allocation?
5. Prefix `ca` tồn tại có nghĩa `ca` là word không?

### Level 3 — Application (~3)

1. Cài `starts_with`.
2. Thêm `erase` ở mức ý tưởng.
3. Lưu các từ `cat`, `car`, `dog` và thử query.

### Level 4 — Challenge (~2)

1. Thiết kế trie không phân biệt hoa/thường.
2. So sánh trie với sorted vector + binary search cho autocomplete nhỏ.

### Level 5 — Expert Challenge

1. Thiết kế cấu trúc prefix blocklist cho server chat và biện minh chọn trie hay hash table.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- `starts_with(prefix)` chỉ cần đi hết prefix mà không fail.
- Exact search phải kiểm tra `is_word`.
- Trie mạnh khi prefix query là hạng nhất; nếu chỉ exact lookup, hash set thường đơn giản và tiết kiệm hơn.

</details>

## Debugging Challenge

```cpp
int index = ch - 'a';
current = current->next[index];
```

Bug tiềm ẩn:

- nếu `ch` không nằm trong `'a'..'z'`, `index` có thể âm hoặc vượt 25.
- Truy cập ngoài mảng là UB.

## Quiz

1. Trie lưu dữ liệu theo cái gì?
2. Search trie thường là `O(L)` hay `O(n)`?
3. Prefix search là điểm mạnh hay yếu của trie?
4. `is_word` có bắt buộc không?
5. Trie có container chuẩn trong STL không?

## Homework

1. Tự cài trie chữ thường.
2. Thêm `starts_with`.
3. Ghi bảng so sánh trie, hash table, BST cho chuỗi.
4. Vẽ trie cho 8 từ bất kỳ.

## What You Should Remember

- Trie là cây tiền tố, rất hợp cho prefix search.
- Complexity gắn với độ dài chuỗi, không phải trực tiếp số key.
- Đổi lại, trie dễ tốn bộ nhớ và allocation.
- Không có structure nào "tốt nhất mọi mặt".

## Next Lesson

Bài tiếp theo: `lesson13-sorting.md` — các thuật toán sort kinh điển và vì sao `std::sort` thường là lựa chọn production đúng.
