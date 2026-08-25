# Bài 3 — Chương trình đầu tiên: main, biên dịch, chạy, exit codes

> Phase 0 · Fundamentals & Toolchain · Độ khó ★☆☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Viết và lưu chương trình **Hello World** C++ hiện đại (`std::cout`, `return 0`).
2. **Biên dịch** bằng lệnh terminal với `-std=c++20` trên máy mình (`g++` / `clang++` / `cl`).
3. **Chạy** binary đúng cách trên Unix vs Windows; hiểu khác biệt `./hello` và `.\hello.exe`.
4. Đọc và dùng **exit code** — `$?` (bash/zsh) vs `$LASTEXITCODE` (PowerShell).
5. Giải thích vì sao `main` trả về `int` và `return 0` có ý nghĩa gì với OS/shell.

## Điều kiện tiên quyết

- Đã hoàn thành **Bài 1–2**: mental model source → binary → process; toolchain đã verify.
- VS Code đã cài; terminal mở được trong thư mục project.
- Biết compiler chính trên máy bạn (ghi trong Toolchain card Bài 2).

## Khái niệm

Mọi chương trình C++ executable đều cần **điểm vào** — hàm `main`. OS loader nạp binary, tìm symbol `main`, nhảy vào đó. Khi `main` kết thúc (hoặc gọi `return`), process chết và trả một **exit code** (số nguyên nhỏ) cho shell.

```
  hello.cpp  ──compiler──►  hello / hello.exe  ──run──►  process
       │                           │                         │
   bạn viết                   trên đĩa                  CPU chạy main
                                                               │
                                                               ▼
                                                    return 0 → exit code 0
```

### Ba hành động tách biệt

| Hành động | Ai làm | Kết quả |
|-----------|--------|---------|
| **Viết / lưu** | Bạn + editor | File `.cpp` trên đĩa |
| **Biên dịch (compile + link)** | Compiler | Binary mới (hoặc lỗi compile-time) |
| **Chạy (run)** | OS + CPU | Process; stdout/stderr; exit code |

Sửa `.cpp` **không** tự động đổi binary — phải biên dịch lại.

### Exit code — ngôn ngữ chung của script và CI

Convention phổ biến (không phải luật C++ bắt buộc, nhưng cả hệ sinh thái Unix/Windows đều dùng):

- **`0`** = thành công (success).
- **Khác `0`** = thất bại (failure); số cụ thể có thể mang ý nghĩa riêng trong app.

Shell lưu exit code của lệnh vừa chạy để bạn/script kiểm tra:

| Shell | Đọc exit code lệnh trước |
|-------|---------------------------|
| bash / zsh / sh | `echo $?` |
| PowerShell | `echo $LASTEXITCODE` |
| cmd.exe | `echo %ERRORLEVEL%` |

## Mental Model

### Vòng lặp làm việc hàng ngày

```
  ┌─────────────┐
  │ Sửa hello.cpp│
  └──────┬──────┘
         ▼
  ┌─────────────┐     lỗi? ──► đọc file:line:col (Bài 4)
  │  COMPILE    │
  └──────┬──────┘
         ▼
  ┌─────────────┐
  │    RUN      │ ──► in ra màn hình / exit code
  └─────────────┘
```

### Stack khi `main` chạy (preview Phase 1)

```
  RAM (process)
  ┌──────────────────┐
  │ stack            │  ← frame của main() (biến local sau này)
  ├──────────────────┤
  │ code (main, …)   │  ← lệnh máy từ binary
  └──────────────────┘
```

Bài này chưa có biến local phức tạp — chỉ cần biết `main` là hàm đầu tiên OS gọi.

## Syntax

Chương trình tối thiểu Modern C++ — giải thích ngắn trước khi đọc code:

- `#include <iostream>` — kéo thư viện chuẩn cho `std::cout`.
- `int main()` — hàm trả về `int`; không tham số (Phase 1 sẽ thêm `argc`/`argv`).
- `std::cout << "...\n"` — ghi ra stdout; `\n` xuống dòng.
- `return 0;` — thoát `main`, exit code = 0.

```cpp
#include <iostream>

int main() {
    std::cout << "Xin chao, C++!\n";
    return 0;
}
```

Lưu file tên `hello.cpp` trong thư mục project (ví dụ `~/cpp-lab/hello.cpp`).

### Biên dịch — lệnh theo compiler

**Unix-style (macOS / Linux / MinGW g++):**

```bash
g++ -std=c++20 -Wall -Wextra -o hello hello.cpp
# hoặc: clang++ -std=c++20 -Wall -Wextra -o hello hello.cpp
```

**MSVC (Developer PowerShell / x64 Native Tools):**

```powershell
cl /std:c++20 /W4 /EHsc hello.cpp
# tạo hello.exe (không cần -o)
```

| Flag | Ý nghĩa |
|------|---------|
| `-std=c++20` / `/std:c++20` | Dùng chuẩn C++20 (curriculum mặc định) |
| `-Wall -Wextra` / `/W4` | Bật cảnh báo hữu ích |
| `-o hello` | Tên file output (Unix); MSVC mặc định `.exe` |

### Chạy binary

```bash
# macOS / Linux / Git Bash / MSYS2
./hello
echo $?          # 0 nếu return 0

# PowerShell (Windows)
.\hello.exe
echo $LASTEXITCODE
```

**Lưu ý Windows:** `./hello` có thể hoạt động trong Git Bash/MSYS2; trong PowerShell thường dùng `.\hello.exe`. Thiếu `.\` đôi khi PowerShell tìm nhầm lệnh khác.

## Ví dụ 1 — Beginner: từ file đến exit code 0

| Bước | Lệnh / hành động | Kỳ vọng |
|------|------------------|---------|
| 1 | Tạo `hello.cpp` như Syntax | File lưu UTF-8, đuôi `.cpp` |
| 2 | `g++ -std=c++20 -o hello hello.cpp` | Không lỗi; file `hello` xuất hiện |
| 3 | `./hello` | In `Xin chao, C++!` |
| 4 | `echo $?` hoặc `$LASTEXITCODE` | In `0` |

**Tự hỏi:** Bước 2 có in ra chữ không? → **Không** — chỉ tạo binary.

## Ví dụ 2 — Real World: exit code trong script / CI

Server build script thường:

```bash
g++ -std=c++20 -o deploy_check check.cpp
./deploy_check
if [ $? -ne 0 ]; then
    echo "Deploy check FAILED"
    exit 1
fi
```

PowerShell tương đương:

```powershell
g++ -std=c++20 -o deploy_check.exe check.cpp
.\deploy_check.exe
if ($LASTEXITCODE -ne 0) { exit 1 }
```

Game CI pipeline: unit test binary trả `0` = pass; `1` = fail — Jenkins/GitHub Actions đọc exit code, không cần parse log.

## Ví dụ 3 — Common Mistake

### A) Quên biên dịch lại

Sửa chuỗi trong `hello.cpp` nhưng chỉ `./hello` → vẫn thấy output cũ. **Fix:** compile lại rồi run.

### B) `return` thiếu hoặc sai kiểu (C++ hiện đại)

```cpp
#include <iostream>

int main() {
    std::cout << "Hi\n";
    // quên return — với int main() vẫn OK: C++ coi như return 0 ở cuối
}
```

Compiler **có thể** chấp nhận; nhưng thói quen pro: **luôn ghi `return 0;`** (hoặc `return 1;` khi báo lỗi).

### C) Exit code khác 0 — cố ý báo lỗi

```cpp
#include <iostream>

int main() {
    std::cerr << "Config file missing\n";
    return 1;   // shell thấy failure
}
```

Chạy `./app; echo $?` → in `1`. Script phía sau biết app thất bại.

| Câu hỏi | Trả lời |
|---------|---------|
| Compiler bắt được không? | Có — nếu syntax OK thì compile được |
| Runtime? | Process chạy, in stderr, thoát với code 1 |
| UB? | Không — hành vi hợp lệ |

## Ví dụ 4 — Professional: một lệnh build + run an toàn

Kỹ sư hay gói compile + chạy + kiểm exit code:

```bash
g++ -std=c++20 -Wall -Wextra -o hello hello.cpp && ./hello && echo "OK exit=$?"
```

- `&&` — chỉ chạy bước sau nếu bước trước **exit code 0**.
- PowerShell 7+: `g++ ... ; if ($?) { .\hello.exe }`

Thêm `-g` (Unix) hoặc `/Zi` (MSVC) khi cần debug — Phase 0 chỉ cần biết flag tồn tại.

## Common Mistakes

1. Chạy file `.cpp` trực tiếp thay vì binary.
2. Quên `-std=c++20` → compiler cũ có thể từ chối cú pháp Modern C++ sau này.
3. Nhầm thư mục làm việc — compile `hello.cpp` ở A, run `./hello` ở B (binary cũ/khác).
4. Trên Windows: quên `.exe` hoặc quên `.\` trong PowerShell.
5. Nghĩ output in ra = compile thành công — phải kiểm **exit code** khi viết tool/script.

## Deep Dive (đúng mức Phase 0)

### `int main()` vs `int main(int argc, char* argv[])`

Cả hai đều hợp lệ. Bản không tham số đủ cho Hello World. Bản có `argc`/`argv` đọc argument dòng lệnh — học ở Phase 1.

### Implicit `return 0`

C++ cho phép `int main()` kết thúc mà không `return` → coi như `return 0`. **Không lạm dụng** — code production luôn explicit.

### `-o` và tên output

Unix: `-o hello` tạo file tên `hello`. Không `-o`: GCC/Clang thường tạo `a.out` (macOS/Linux) — dễ nhầm. Luôn đặt tên rõ.

### `main` không phải thread đầu tiên

OS/runtime có thể chạy code khởi tạo trước `main` (static init). Phase 0: coi `main` là **entry point logic** của bạn.

## Practice

Làm trước — đừng mở SPOILER.

### Level 1 — Basic (~5)

1. Hàm nào là entry point chuẩn của chương trình C++?
2. Flag nào bật chuẩn C++20 với `g++`?
3. Lệnh chạy binary vừa build trên Linux/macOS?
4. Exit code `0` thường nghĩa là gì?
5. PowerShell đọc exit code lệnh trước bằng biến nào?

### Level 2 — Understanding (~5)

6. Biên dịch thành công có in `std::cout` ra terminal không? Vì sao?
7. Bạn chạy `./hello` hai lần — mấy process? Mấy file binary trên đĩa?
8. `return 2` từ `main` — shell coi success hay failure?
9. Vì sao curriculum dùng `-Wall -Wextra` ngay từ đầu?
10. So sánh `echo $?` (bash) và `$LASTEXITCODE` (PowerShell) — cùng mục đích gì?

### Level 3 — Application (~3)

11. Viết `hello.cpp` in tên bạn + OS bạn đang dùng (chuỗi tự gõ). Compile, run, chụp/ghi exit code.
12. Viết chương trình trả `return 3`; chạy và chứng minh shell đọc được `3`.
13. Viết quy trình 4 bước (sửa code → …) bạn sẽ làm mỗi lần đổi output.

### Level 4 — Challenge (~2)

14. Dùng `&&` (bash) hoặc `$?` (PowerShell) viết one-liner: compile `hello.cpp`; nếu OK thì run và in "BUILD OK".
15. Thử compile **không** `-std=c++20` trên máy bạn — có warning/error gì không? Ghi nhận (phụ thuộc version compiler).

### Level 5 — Expert Challenge

16. (Tuỳ chọn) Tìm hiểu sự khác `a.out` vs tên `-o` trên macOS vs Linux; ghi 1 đoạn ngắn.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1 — `main` (thường `int main()` hoặc với argc/argv).

### Bài 2 — `-std=c++20`

### Bài 3 — `./hello` (hoặc `.\hello.exe` trên Windows PowerShell)

### Bài 4 — Success / thành công

### Bài 5 — `$LASTEXITCODE`

### Bài 6
- **Expected:** Không in (trừ warning compiler).
- **Why:** `cout` chỉ chạy lúc **run** process, không lúc compile.

### Bài 7
- **Expected:** Hai process (tuần tự); một binary trên đĩa (trừ khi bạn đổi `-o`).

### Bài 8 — Failure (khác 0).

### Bài 9 — Bắt lỗi/suspicious code sớm; thói quen pro.

### Bài 10 — Lưu exit status của child process cho shell/script.

### Bài 11–13 — Kiểm tra thực hành trên máy bạn; exit code 0 / 3 tùy bài.

### Bài 14 — Ví dụ bash: `g++ -std=c++20 -o hello hello.cpp && ./hello && echo BUILD OK`

### Bài 15–16 — Ghi chú cá nhân theo compiler version.

</details>

## Debugging Challenge

> Lan sửa `return 0` thành `return 1` để test CI, compile OK, chạy `./app` thấy output đúng. Script bash vẫn báo FAIL. Lan nói: "Chương trình in đúng mà."

1. **Find:** Script đang kiểm gì ngoài stdout?
2. **Explain:** Output đúng vs exit code.
3. **Fix:** Lan nên đổi gì nếu muốn CI pass?
4. **Why:** Mental model nào bị thiếu?
5. **Sanitizer?** Có liên quan?

<details>
<summary>SPOILER — Debugging</summary>

1. Script kiểm **exit code** (`$?`), không chỉ text in ra.
2. `return 1` = failure dù in đẹp.
3. Đổi lại `return 0` hoặc sửa script nếu test failure là chủ ý.
4. Nhầm "nhìn thấy đúng trên màn hình" với "process báo success cho OS".
5. Không liên quan sanitizer.

</details>

## Quiz

1. Ba bước tách biệt: viết, compile, run — bước nào tạo process?
2. `-std=c++20` dùng để làm gì?
3. `./hello` vs `hello` trên bash — khác gì (gợi ý: PATH và thư mục hiện tại)?
4. `return 0` gửi thông tin cho ai?
5. Vì sao phải compile lại sau khi sửa `.cpp`?

## Homework

1. Tạo thư mục `first-cpp` (hoặc mở folder trong VS Code), làm đủ vòng compile → run → kiểm exit code.
2. Thử cả `$?` và `$LASTEXITCODE` (nếu có cả bash và PowerShell).
3. Sửa in thêm dòng thứ hai; xác nhận phải compile lại mới thấy đổi.

## What You Should Remember

- **`main`** = entry point; **`return N`** = exit code gửi cho shell.
- **Compile ≠ run** — binary mới chỉ có sau compiler thành công.
- Luôn **`-std=c++20`** + warnings (`-Wall -Wextra` hoặc `/W4`).
- Unix: `./hello` + `$?` — Windows PowerShell: `.\hello.exe` + `$LASTEXITCODE`.
- CI/script tin exit code hơn "mắt nhìn output".

## Next Lesson

**Bài 4 — VS Code, terminal, và đọc lỗi compiler như chuyên gia** (workspace, file:line:col, lỗi thường gặp, giới thiệu nhẹ `tasks.json`).

