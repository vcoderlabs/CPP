# Bài 7 — Binary Search Tree

> Phase 6 · Data Structures & Algorithms · Độ khó ★★★★☆

## Mục tiêu học tập

1. Hiểu invariant của BST.
2. Tự cài insert/find tối giản.
3. Biết vì sao cây mất cân bằng làm complexity xấu đi.
4. Nối BST với `std::map` / `std::set` ở mức ý tưởng.
5. Phân biệt ordered lookup với hash lookup.

## Điều kiện tiên quyết

- Linked list, recursion, Big-O.
- Con trỏ, dynamic allocation.
- VS Code, C++20, Windows/macOS/Linux.

## Khái niệm

BST giữ invariant:

- mọi node bên trái `< node`,
- mọi node bên phải `> node`.

Nhờ đó ta có thể:

- tìm kiếm bằng cách đi trái/phải,
- duy trì dữ liệu theo thứ tự,
- duyệt inorder để lấy dãy đã sort.

Nhưng BST thường chỉ đẹp khi chiều cao nhỏ.
Nếu cây lệch như danh sách, complexity tụt mạnh.

## Mental Model

```text
        8
      /   \
     3     10
    / \      \
   1   6      14
      / \     /
     4   7   13
```

Inorder traversal:

```text
1 3 4 6 7 8 10 13 14
```

Nếu chèn `1,2,3,4,5` theo thứ tự tăng:

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
```

Lúc này BST gần như linked list.

## Syntax

```cpp
struct Node {
    int value = 0;
    Node* left = nullptr;
    Node* right = nullptr;
};
```

Find:

```cpp
Node* find(Node* root, int target) {
    Node* current = root;
    while (current != nullptr) {
        if (target == current->value) return current;
        if (target < current->value) current = current->left;
        else current = current->right;
    }
    return nullptr;
}
```

## Ví dụ 1 — Beginner

Insert recursive:

```cpp
Node* insert(Node* root, int value) {
    if (root == nullptr) {
        return new Node{value};
    }
    if (value < root->value) {
        root->left = insert(root->left, value);
    } else if (value > root->value) {
        root->right = insert(root->right, value);
    }
    return root;
}
```

Giải thích:

- `new Node{value}` tạo node trên heap.
- Con trỏ trả về được gắn vào `left` hoặc `right`.
- Recursion dùng call stack; độ sâu theo chiều cao cây `h`.

## Ví dụ 2 — Real World

Ordered dictionary:

- cần duyệt theo thứ tự key,
- cần `lower_bound`,
- cần truy vấn khoảng.

Đây là nơi tree-based container sáng hơn hash-based container.

Ví dụ STL:

```cpp
std::map<std::string, int> scores;
```

## Ví dụ 3 — Common Mistake

Nhận định sai:

> "BST search luôn O(log n)."

Sai vì chỉ đúng khi cây cân bằng tương đối.
BST thường không tự cân bằng có thể thành `O(n)`.

## Ví dụ 4 — Professional

Điểm mạnh thực tế của BST:

- giữ thứ tự,
- hỗ trợ predecessor/successor,
- range query tốt,
- complexity ổn định hơn hash ở worst-case nếu dùng self-balancing tree.

Điểm yếu:

- locality kém vector,
- mỗi node là allocation riêng,
- constant factor không nhỏ.

## From Scratch + STL Equivalent

From scratch:

1. node với `left/right`,
2. invariant trái/nhỏ, phải/lớn,
3. insert/find/erase,
4. traversal inorder.

STL equivalent ở mức conceptual:

- `std::set`
- `std::map`

Ghi chú: STL thường dùng **balanced tree**, không phải BST ngây thơ.

## Complexity

| Thao tác | Balanced-ish BST | Worst lệch |
|---|---|---|
| `find` | `O(log n)` | `O(n)` |
| `insert` | `O(log n)` | `O(n)` |
| `erase` | `O(log n)` | `O(n)` |
| inorder traversal | `O(n)` | `O(n)` |

## Common Mistakes

1. Nghĩ BST tự động cân bằng.
2. Quên xử lý trùng khóa.
3. Viết destructor/tree clear thiếu node con gây leak.
4. Dùng recursion rất sâu trên cây lệch có thể làm stack sâu.
5. Chọn tree dù chỉ cần lookup exact key trung bình nhanh.

## Deep Dive

### 1. Chiều cao cây `h`

Nhiều complexity của BST nên viết là `O(h)`.
Khi cây cân bằng, `h ~ log n`.
Khi cây lệch, `h ~ n`.

### 2. Xóa node

Ba trường hợp kinh điển:

1. leaf,
2. có 1 con,
3. có 2 con: thường thay bằng inorder successor hoặc predecessor.

### 3. Inorder traversal

Đây là lý do tree-based ordered map/set có thể duyệt sorted mà không cần sort lại.

## Practice

### Level 1 — Basic (~5)

1. Invariant của BST là gì?
2. Node nhỏ hơn nằm ở đâu?
3. Inorder traversal trả ra dữ liệu theo thứ tự gì?
4. Vì sao BST ngây thơ có thể chậm?
5. Chiều cao cây ảnh hưởng gì?

### Level 2 — Understanding (~5)

1. Khi nào `std::map` hợp hơn `std::unordered_map`?
2. Vì sao insert theo dãy tăng gây lệch cây?
3. `O(h)` tốt hơn viết cứng `O(log n)` ở điểm nào?
4. Xóa node hai con vì sao khó hơn?
5. Recursion trên cây dùng loại "stack" nào?

### Level 3 — Application (~3)

1. Tự cài `contains`.
2. Viết inorder traversal in ra phần tử.
3. Chèn dãy `8,3,10,1,6,14,4,7,13` và vẽ cây.

### Level 4 — Challenge (~2)

1. Cài `find_min`.
2. Mô tả ý tưởng `erase` cho cả 3 trường hợp.

### Level 5 — Expert Challenge

1. So sánh BST với vector đã sort + binary search cho workload đọc nhiều, ghi ít.

## SPOILER — Solutions

<details>
<summary>Xem lời giải tóm tắt</summary>

- Inorder của BST hợp lệ trả về dãy tăng dần.
- Dãy chèn tăng dần làm cây lệch phải.
- `find_min` đi liên tục sang `left` đến khi `nullptr`.
- Với node hai con, thay bằng successor nhỏ nhất ở cây con phải là cách kinh điển.

</details>

## Debugging Challenge

```cpp
Node* find_min(Node* root) {
    while (root->left != nullptr) {
        root = root->left;
    }
    return root;
}
```

Bug tiềm ẩn:

- Nếu `root == nullptr`, dereference `root->left` là crash/UB.
- Cần precondition rõ hoặc kiểm tra null đầu hàm.

## Quiz

1. BST có giữ thứ tự không?
2. BST ngây thơ có tự cân bằng không?
3. STL nào gần ý tưởng BST nhất?
4. Inorder traversal của BST cho kết quả gì?
5. Worst-case của BST lệch là bao nhiêu?

## Homework

1. Tự cài BST với `insert`, `find`, `inorder`, `clear`.
2. Vẽ cây cho 3 dãy chèn khác nhau và so sánh chiều cao.
3. So sánh `map` với `unordered_map` bằng bảng nhỏ.
4. Ghi chú 3 bài toán cần ordered lookup.

## What You Should Remember

- BST cho ordered lookup và inorder sorted traversal.
- Complexity thực sự phụ thuộc chiều cao cây.
- BST ngây thơ rất dễ bị lệch.
- Đây là cầu nối để hiểu balanced tree của STL.

## Next Lesson

Bài tiếp theo: `lesson08-balanced-trees.md` — AVL và Red-Black ở mức conceptual, cùng lý do STL dựa vào chúng.
