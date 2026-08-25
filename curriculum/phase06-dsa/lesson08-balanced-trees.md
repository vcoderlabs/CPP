# Bài 8 — Balanced Trees: AVL, Red-Black, và STL dùng khi nào

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu vì sao BST ngây thơ cần cơ chế tự cân bằng.
2. Phân biệt trực giác giữa AVL và Red-Black tree.
3. Biết rotation làm gì ở mức conceptual.
4. Nắm được khi nào STL dùng balanced tree.
5. Không cố học vẹt mọi case rotation mà quên mục tiêu lớn.

## Điều kiện tiên quyết

- BST, recursion, Big-O.
- Ý tưởng ordered lookup.
- VS Code, C++20, cross-platform.

## Khái niệm

Balanced tree là BST có thêm luật để giữ chiều cao không phình thành `n`.

Mục tiêu:

- giữ `find/insert/erase` quanh `O(log n)`,
- bất kể thứ tự chèn/xóa đầu vào xấu thế nào.

Hai họ nổi tiếng:

- **AVL tree**: cân bằng chặt hơn.
- **Red-Black tree**: cân bằng lỏng hơn nhưng thao tác cập nhật thường thực dụng hơn.

## Mental Model

Rotation không "sort lại toàn cây". Nó chỉ xoay cục bộ để giảm lệch.

```text
Lệch phải:
    10
      \
       20
         \
          30

Rotate trái tại 10:
      20
     /  \
   10    30
```

Ý tưởng:

- thứ tự inorder vẫn giữ nguyên,
- shape của cây cân bằng hơn.

## Syntax

Bài này thiên conceptual, không bắt bạn thuộc toàn bộ code rotation.

Pseudo-logic:

```cpp
insert(node, value)
update_metadata(node)   // height hoặc color/rule liên quan
if unbalanced:
    rotate_left / rotate_right / double rotate
```

Với AVL, metadata thường là `height` hoặc `balance factor`.
Với Red-Black, metadata là `color`.

## Ví dụ 1 — Beginner

AVL intuition:

- Mỗi node giữ `balance factor = height(left) - height(right)`.
- Nếu vượt ngưỡng cho phép, xoay.

Điều này làm cây cân bằng chặt hơn, nên lookup thường rất tốt.
Đổi lại, insert/erase phải cập nhật chiều cao kỹ hơn.

## Ví dụ 2 — Real World

STL ordered containers:

```cpp
std::map<int, std::string> m;
std::set<int> s;
std::multimap<int, int> mm;
std::multiset<int> ms;
```

Về mặt conceptual, chúng dựa trên self-balancing ordered tree, thường là Red-Black tree.

Lý do:

- cần `O(log n)` ổn định,
- cần thứ tự,
- cần `lower_bound`, `upper_bound`, range query.

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "Balanced tree nhanh hơn hash table vì luôn `O(log n)`."

Sai vì:

- `O(log n)` không tự động nhanh hơn average `O(1)`,
- hash table tốt cho exact lookup,
- balanced tree tốt khi cần thứ tự/range query/stability kiểu ordered.

## Ví dụ 4 — Professional

So sánh trực giác:

- AVL:
  - cân bằng chặt,
  - lookup thường nhỉnh,
  - update có thể xoay/cập nhật nhiều hơn.
- Red-Black:
  - cân bằng lỏng hơn một chút,
  - insert/erase thực dụng,
  - rất phổ biến trong thư viện chuẩn.

Kỹ sư C++ chuyên nghiệp không nhất thiết tự cài Red-Black tree mỗi ngày.
Điều quan trọng hơn là:

1. biết nó tồn tại dưới `map/set`,
2. chọn đúng container,
3. hiểu complexity và đặc tính thứ tự.

## STL Uses

Balanced tree thường đứng sau:

- `std::map`
- `std::set`
- `std::multimap`
- `std::multiset`

Hash-based alternative:

- `std::unordered_map`
- `std::unordered_set`

## Complexity

| Container kiểu tree | Complexity chính |
|---|---|
| `find` | `O(log n)` |
| `insert` | `O(log n)` |
| `erase` | `O(log n)` |
| `lower_bound` | `O(log n)` |
| duyệt theo thứ tự | `O(n)` |

## Common Mistakes

1. Cố học thuộc toàn bộ 100 case trước khi hiểu rotation để làm gì.
2. Nhầm `map` với `unordered_map`.
3. Nghĩ balanced tree là contiguous structure.
4. Quên cost pointer chasing và allocation.
5. Chọn `map` chỉ vì "nghe chuyên nghiệp" dù chỉ cần exact lookup.

## Deep Dive

### 1. AVL vs Red-Black

AVL:

- chiều cao chặt hơn,
- lookup tốt,
- metadata thiên về height.

Red-Black:

- luật màu để giới hạn đường đi,
- cây có thể cao hơn AVL một chút,
- nhưng vẫn `O(log n)`.

### 2. Rotation giữ gì?

Rotation phải giữ invariant của BST:

- bên trái vẫn nhỏ hơn,
- bên phải vẫn lớn hơn,
- inorder không đổi.

### 3. Vì sao STL thích Red-Black

Mục tiêu của STL không chỉ là lookup nhanh mà còn:

- ổn định hành vi,
- ordered iteration,
- update thực dụng,
- complexity worst-case rõ ràng.

## Practice

### Level 1 — Basic (~5)

1. Balanced tree giải quyết vấn đề gì của BST?
2. Rotation dùng để làm gì?
3. AVL và Red-Black đều thuộc họ nào?
4. `std::map` cần thứ tự hay không?
5. Complexity chính của `map::find` là gì?

### Level 2 — Understanding (~5)

1. Vì sao BST ngây thơ có thể lệch?
2. Vì sao balanced tree giữ được `O(log n)`?
3. Khi nào `unordered_map` vẫn hợp hơn `map`?
4. AVL và Red-Black khác nhau về trực giác ở đâu?
5. `lower_bound` là lợi thế của tree-based container ra sao?

### Level 3 — Application (~3)

1. Chọn `map` hay `unordered_map` cho bảng xếp hạng cần duyệt theo điểm.
2. Chọn `set` hay `vector` đã sort cho danh sách đọc nhiều ghi ít; giải thích.
3. Tự vẽ một rotation trái và một rotation phải.

### Level 4 — Challenge (~2)

1. Giải thích vì sao rotation cục bộ vẫn giữ thứ tự inorder.
2. So sánh tree-based container với vector đã sort + binary search.

### Level 5 — Expert Challenge

1. Nếu xây in-memory index cho game server và cần truy vấn theo khoảng timestamp, bạn chọn tree hay hash? Giải thích.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Balanced tree tồn tại để chặn BST lệch thành linked list.
- `std::map`/`std::set` phù hợp khi cần thứ tự và `lower_bound`.
- Exact lookup thuần, không cần thứ tự, thường nghiêng về `unordered_map`.
- Rotation đổi shape chứ không đổi thứ tự inorder.

</details>

## Debugging Challenge

Bạn benchmark `unordered_map` và `map`, thấy `unordered_map` nhanh hơn cho lookup exact key, rồi kết luận:

> "Từ nay luôn dùng unordered_map."

Bug tư duy:

1. bỏ qua nhu cầu thứ tự,
2. bỏ qua range query,
3. bỏ qua worst-case và tính ổn định,
4. bỏ qua chi phí hash / rehash / memory pattern.

## Quiz

1. `std::set` thường dựa trên hash table hay balanced tree?
2. Rotation có phá invariant BST không?
3. AVL cân bằng chặt hơn hay lỏng hơn Red-Black?
4. `lower_bound` hợp tự nhiên với tree hay hash?
5. Điểm mạnh cốt lõi của balanced tree là gì?

## Homework

1. Viết bảng `map/set` vs `unordered_map/unordered_set`.
2. Vẽ 3 ví dụ BST lệch và cách balanced tree cứu chúng về mặt ý tưởng.
3. Tạo note "khi nào dùng ordered container".
4. Đọc tài liệu `std::map` và `std::set`, ghi lại 5 API quan trọng.

## What You Should Remember

- Balanced tree tồn tại để giữ chiều cao ở mức `log n`.
- AVL và Red-Black là hai chiến lược cân bằng khác nhau.
- STL ordered containers thường dựa trên self-balancing tree.
- Không cần thuộc mọi case xoay để chọn container đúng.

## Next Lesson

Bài tiếp theo: `lesson09-heap-pq.md` — cấu trúc tối ưu cho bài toán "luôn lấy phần tử lớn nhất/nhỏ nhất tiếp theo".
