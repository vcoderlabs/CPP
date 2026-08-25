# Bài 4 — VS Code, terminal, và đọc lỗi compiler như chuyên gia

> Phase 0 · Fundamentals & Toolchain · Độ khó ★☆☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mở **workspace folder** đúng cách trong VS Code (không chỉ mở lẻ một file).
2. Dùng **Integrated Terminal** để compile/run — cùng thư mục với source.
3. **Đọc** thông báo lỗi dạng `file:line:column: message` (GCC/Clang/MSVC).
4. Nhận diện và sửa **5 lỗi compile-time** phổ biến ở Phase 0.
5. Biết **tasks.json** là gì (giới thiệu nhẹ — không bắt buộc thuộc lòng).

## Điều kiện tiên quyết

- Bài 1–3: mental model, toolchain, Hello World compile/run.
- VS Code đã cài; compiler hoạt động trong terminal ngoài hoặc trong VS Code.

## Khái niệm

**VS Code** là editor + shell tích hợp — **không** thay compiler. Luồng làm việc chuẩn:

```
  File → Open Folder…  →  chọn thư mục project (vd. ~/cpp-lab)
         │
         ▼
  Terminal → New Terminal  →  cwd = thư mục project
         │
         ▼
  g++ / clang++ / cl  …  →  đọc lỗi trong panel Problems hoặc terminal
```

### Workspace folder vs mở file đơn

| Cách mở | Hậu quả |
|---------|---------|
| **Open Folder** | Explorer hiện cây thư mục; terminal mặc định đúng root; `.vscode/` có hiệu lực |
| Chỉ kéo một `hello.cpp` | Dễ lệch cwd; tasks/debug không gắn project |

Thói quen pro: **một folder = một mini-project** (dù chỉ một file lúc đầu).

### Định dạng lỗi compiler (đọc từ trái sang phải)

**GCC / Clang (Unix-style):**

```
hello.cpp:7:19: error: expected ';' after expression
    std::cout << "Hi"
                  ^
```

| Phần | Ý nghĩa |
|------|---------|
| `hello.cpp` | File nguồn |
| `7` | Dòng (1-based) |
| `19` | Cột (thường 1-based) |
| `error:` / `warning:` | Mức độ |
| Phần còn lại | Mô tả + đôi khi gợi ý sửa |
| `^` | Vị trí gần đúng trên dòng đó |

**MSVC (rút gọn):**

```
hello.cpp(7): error C2143: syntax error: missing ';' before '}'
```

Cùng logic: **file → dòng → mã lỗi → message**. Click dòng lỗi trong VS Code (nếu compiler in đúng format) thường nhảy tới editor.

## Mental Model

### Khi compile fail — không có process “app” mới

```
  hello.cpp ──X── compiler dừng ──► KHÔNG có binary mới (hoặc giữ binary cũ)
                │
                ▼
         đọc error đầu tiên (hoặc error gốc, không phải cascade)
                │
                ▼
         sửa → compile lại
```

**Cascade errors:** một lỗi thiếu `}` có thể sinh thêm 10 dòng lỗi vô nghĩa. Sửa **lỗi đầu tiên** hợp lý, compile lại.

### Integrated Terminal vs terminal ngoài

Cùng compiler nếu **PATH giống nhau**. VS Code kế thừa môi trường lúc **khởi động** VS Code — cài compiler xong mà VS Code mở từ trước → đôi khi cần **Reload Window** hoặc mở terminal mới.

## Syntax

### Mở workspace (VS Code)

1. **File → Open Folder…** (macOS: **Open…** chọn folder).
2. Chọn ví dụ `cpp-lab` chứa `hello.cpp`.
3. **Terminal → New Terminal** (`Ctrl+`` ` / `` Ctrl+` ``).

Kiểm cwd:

```bash
pwd          # Unix
cd           # PowerShell — in working directory
```

Phải thấy đúng folder có `hello.cpp`.

### Compile trong terminal (ôn Bài 3)

```bash
g++ -std=c++20 -Wall -Wextra -o hello hello.cpp
./hello
```

### tasks.json — giới thiệu nhẹ (tuỳ chọn)

VS Code có thể lưu lệnh build lặp lại. Tạo **`.vscode/tasks.json`** trong workspace:

Giải thích: task `"label": "build hello"` chạy lệnh shell compile; `"group": "build"` gắn phím tắt Build (Ctrl+Shift+B).

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build hello",
            "type": "shell",
            "command": "g++",
            "args": [
                "-std=c++20",
                "-Wall",
                "-Wextra",
                "-o",
                "hello",
                "hello.cpp"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"]
        }
    ]
}
```

**Windows MSVC:** đổi `command`/`args` thành `cl` với `/std:c++20 /W4 /EHsc hello.cpp`; `problemMatcher` có thể `$msCompile`.

Chưa cần thuộc JSON — biết **Ctrl+Shift+B** gọi task default là đủ Phase 0.

## Ví dụ 1 — Beginner: sửa lỗi thiếu `;`

Code lỗi — thiếu chấm phẩy sau `cout`:

```cpp
#include <iostream>

int main() {
    std::cout << "Hi"
    return 0;
}
```

Compiler (GCC/Clang) thường báo dòng **return** hoặc dòng **cout** — đọc `^` và message `expected ';'`. **Fix:** thêm `;` sau `"Hi"`.

## Ví dụ 2 — Real World: đọc nhanh trong code review / CI log

Log CI:

```
src/main.cpp:42:13: error: use of undeclared identifier 'playerHealth'
```

Quy trình 3 giây:

1. Mở `src/main.cpp` dòng **42**.
2. Cột **13** — con trỏ gần `playerHealth`.
3. Sửa: thiếu khai báo / typo / thiếu `#include` — chưa cần đoán sâu Phase 1.

Không scroll cả trăm dòng warning — tìm dòng **`error:`** đầu tiên.

## Ví dụ 3 — Common Mistake — 5 lỗi compile-time kinh điển

| # | Triệu chứng message | Nguyên nhân | Sửa nhanh |
|---|---------------------|-------------|-----------|
| 1 | `expected ';'` | Thiếu `;` | Thêm sau statement |
| 2 | `was not declared in this scope` | Typo tên / thiếu `#include` | Kiểm chính tả, include header |
| 3 | `'iostream' file not found` | Sai tên header / toolchain lỗi | `#include <iostream>`; kiểm PATH compiler |
| 4 | `unterminated string` / `missing terminating "` | Chuỗi xuống dòng sai | Đóng `"` cùng dòng hoặc dùng `\n` |
| 5 | `undefined reference to main` | Không có `main` / sai tên file link | Đảm bảo `int main()` trong file được compile |

Ví dụ lỗi 4:

```cpp
std::cout << "Hello
";
```

**Fix:**

```cpp
std::cout << "Hello\n";
```

| Câu hỏi | Trả lời |
|---------|---------|
| Compiler bắt? | **Có** — compile-time |
| Runtime UB? | Không build được → không chạy |

## Ví dụ 4 — Professional: phân loại lỗi trên terminal

```
hello.cpp:3:10: fatal error: 'ioostream' file not found
```

→ **Toolchain / typo header** — sửa `#include <iostream>`.

```
/usr/bin/ld: cannot find -lpthread
```

→ **Link error** (Phase sau) — khác syntax error trong file bạn.

```
hello.cpp:8:5: warning: unused variable 'x' [-Wunused-variable]
```

→ **Warning** — vẫn ra binary; nên sửa ( `-Wextra` cố ý nhắc).

Thói quen: **errors block build**; **warnings không block** nhưng coi như nợ kỹ thuật.

## Common Mistakes

1. Mở VS Code không qua **folder** → terminal cwd sai → `hello.cpp: No such file`.
2. Đọc lỗi cuối cùng thay vì **lỗi gốc** đầu tiên.
3. Sửa code nhưng compile **file khác** (sai tên trong lệnh).
4. Nhầm **warning** với **error** — hoặc bỏ qua warning mãi.
5. Copy lệnh Unix (`./hello`) vào **cmd** thuần mà không điều chỉnh (`hello.exe`).

## Deep Dive (đúng mức Phase 0)

### Problems panel vs terminal

- **Terminal:** stdout/stderr thô từ compiler.
- **Problems:** VS Code parse lỗi (nhờ `problemMatcher` trong tasks) → click nhảy file.

Không có tasks.json vẫn compile được — chỉ mất tiện click-to-error.

### Encoding và đường dẫn có dấu cách

- Lưu source **UTF-8** (VS Code mặc định).
- Path có space: `"g++" ... -o "my hello" "my hello.cpp"` — quote path.

### Reload sau khi cài compiler

Cài GCC/CLT xong mà VS Code mở từ sáng → **Developer: Reload Window** hoặc thoát mở lại để PATH cập nhật.

## Practice

### Level 1 — Basic (~5)

1. Menu VS Code nào mở **folder** thay vì single file?
2. Phím tắt mở terminal tích hợp (mặc định)?
3. Trong `hello.cpp:10:5: error: ...`, số `10` là gì?
4. `warning` khác `error` ở chỗ compiler có tạo binary không (thường)?
5. File cấu hình task build trong VS Code thường nằm đâu?

### Level 2 — Understanding (~5)

6. Vì sao nên sửa lỗi **đầu tiên** trước khi đọc 20 dòng phía dưới?
7. Integrated Terminal cwd sai — triệu chứng gì khi `g++ hello.cpp`?
8. `$gcc` trong `problemMatcher` làm gì?
9. MSVC báo lỗi không có cột — bạn vẫn làm gì?
10. Compiler báo lỗi nhưng bạn chắc code đúng — kiểm tra gì trước (gợi ý: đúng file, đã save)?

### Level 3 — Application (~3)

11. Cố ý tạo 3 lỗi khác nhau trong `broken.cpp`; ghi lại **nguyên văn** 3 dòng error và cách sửa.
12. Tạo `tasks.json` build cho project Hello World; chạy **Ctrl+Shift+B** và xác nhận binary mới.
13. Viết checklist 5 bước “đọc lỗi compiler” cho người mới.

### Level 4 — Challenge (~2)

14. Một lỗi thiếu `}` — đếm xem compiler báo bao nhiêu dòng; sửa một chỗ và compile lại.
15. So sánh output lỗi `g++` vs `clang++` trên cùng file sai (nếu có cả hai).

### Level 5 — Expert Challenge

16. (Tuỳ chọn) Thêm task `"label": "run hello"` phụ thuộc task build — chỉ gợi ý, không bắt buộc hoàn thiện.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1 — File → Open Folder…

### Bài 2 — Ctrl+` (backtick) — có thể khác nếu user remap

### Bài 3 — Số dòng (line)

### Bài 4 — Warning thường vẫn tạo binary; error thì không (hoặc link fail)

### Bài 5 — `.vscode/tasks.json`

### Bài 6 — Lỗi sau thường là hệ quả (cascade)

### Bài 7 — `No such file or directory` hoặc compile file không tồn tại

### Bài 8 — Parse GCC/clang errors vào Problems panel

### Bài 9 — Nhảy tới dòng file; đọc message, tự tìm cột gần đúng

### Bài 10 — Save file? Đúng path? Đúng lệnh compile?

### Bài 11–16 — Thực hành cá nhân; kiểm tra rubric tự chấm

</details>

## Debugging Challenge

> Hùng mở `hello.cpp` bằng double-click (không Open Folder). Terminal VS Code báo `g++: fatal error: hello.cpp: No such file`. Hùng kết luận: "GCC hỏng."

1. **Find:** Giả thuyết hợp lý hơn?
2. **Explain:** cwd vs vị trí file.
3. **Fix:** 3 bước cụ thể.
4. **Why:** Workspace mental model.
5. **Sanitizer?**

<details>
<summary>SPOILER — Debugging</summary>

1. **cwd** terminal không trùng thư mục chứa `hello.cpp`; hoặc chưa lưu file.
2. `g++` tìm file relative to cwd, không phải "file đang mở trong tab".
3. Open Folder đúng project → terminal tại root → `ls`/`dir` thấy `hello.cpp` → compile lại.
4. Nhầm "tab mở" với "working directory của shell".
5. Không liên quan.

</details>

## Quiz

1. VS Code có biên dịch C++ một mình không?
2. `file:line:col` — col dùng để làm gì?
3. Cascade error là gì?
4. `-Wall` liên quan errors hay warnings?
5. Sau khi cài compiler mới, nên làm gì với VS Code nếu lệnh không nhận?

## Homework

1. Tạo folder project Phase 0, **Open Folder**, lưu `hello.cpp`, build trong Integrated Terminal.
2. (Tuỳ chọn) Thêm `tasks.json`, build bằng Ctrl+Shift+B.
3. Tự tạo và sửa 5 lỗi trong bảng Ví dụ 3 — ghi lại message compiler.

## What You Should Remember

- **Open Folder** + terminal cùng root = nền tảng làm việc sạch.
- Đọc lỗi: **file → line → col → message**; sửa lỗi **gốc** trước.
- Phân biệt **error** (block) vs **warning** (nên sửa).
- `tasks.json` tiện lợi, không thay compiler.
- Compiler message là **bạn đồng hành**, không phải kẻ thù.

## Next Lesson

**Phase 1 — Bài 1:** kiểu dữ liệu, biến, bộ nhớ stack — bắt đầu C++ Core Language.

Hoàn thành **review.md** của Phase 0 trước khi sang Phase 1: `curriculum/phase00-fundamentals/review.md`.
