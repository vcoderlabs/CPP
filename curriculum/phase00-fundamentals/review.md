# Phase 0 — Review: Fundamentals & Toolchain

> **Review Phase 0** · Độ khó ★☆☆☆☆  
> Bao phủ Bài 1–4 · Đề tự đánh giá — không kèm đáp án chi tiết, tự chấm theo rubric bên dưới.

---

## Tóm tắt phase

Phase 0 xây **mental model** và **toolchain thực hành** trước khi đi sâu cú pháp C++:

| Bài | Chủ đề cốt lõi |
|-----|----------------|
| 1 | Source → compiler → binary → process; compile-time vs runtime |
| 2 | Cài & verify compiler, CMake, debugger, VS Code (Win/macOS/Linux) |
| 3 | `main`, compile `-std=c++20`, run, exit codes (`$?` / `$LASTEXITCODE`) |
| 4 | Workspace VS Code, terminal, đọc `file:line:col`, lỗi thường gặp |

**Output mong đợi:** Tự compile/run Hello World từ terminal + VS Code trên OS của bạn; đọc được lỗi compiler; phân tầng build vs runtime vs logic.

---

## Mental models — ôn nhanh

### Đường ống chương trình

```
  .cpp (source)  →  compiler+linker  →  binary (đĩa)  →  ./run  →  process (RAM)
                         ▲                                    │
                    lỗi compile-time                    lỗi runtime / logic
```

### Ba tầng debug (Bài 1)

```
  Triệu chứng
      ├─ Không ra binary        → compiler / linker / toolchain
      ├─ Crash / sanitizer      → runtime (Phase sau)
      └─ Chạy nhưng sai kết quả → logic (Phase sau)
```

### Toolchain vs editor

```
  VS Code = viết + terminal + đọc lỗi
  g++ / clang++ / cl = biên dịch
  CMake = tổ chức build (project lớn hơn)
  gdb / lldb = debug process
```

### Exit code

- `return 0` từ `main` → convention **success**.
- Shell: bash `echo $?` · PowerShell `$LASTEXITCODE`.
- CI/script tin exit code, không chỉ text in ra.

---

## Syntax recap (Phase 0)

Chương trình tối thiểu:

```cpp
#include <iostream>

int main() {
    std::cout << "Xin chao\n";
    return 0;
}
```

Biên dịch & chạy (chọn nhánh OS/compiler):

```bash
# GCC / Clang (Unix, MinGW)
g++ -std=c++20 -Wall -Wextra -o hello hello.cpp
./hello
echo $?

# PowerShell + MSVC hoặc MinGW
.\hello.exe
echo $LASTEXITCODE
```

Đọc lỗi mẫu:

```
hello.cpp:7:19: error: expected ';' after expression
```

---

## Common mistakes recap

1. Chạy `.cpp` thay vì binary — hoặc quên compile lại sau khi sửa source.
2. Nhầm **file executable trên đĩa** với **process đang chạy**.
3. Cài VS Code nhưng thiếu compiler → không build được.
4. Mở file lẻ thay vì **Open Folder** → terminal sai cwd.
5. Đọc lỗi cascade cuối thay vì lỗi **gốc** đầu tiên.
6. Nhầm output đúng với **exit code** success.
7. Quên `-std=c++20` / warnings khi build.
8. Windows: quên `.\` hoặc `.exe` khi run.

---

## 20 câu hỏi lý thuyết (Concept Questions)

*Tự làm hết rồi mới đối chiếu lại lesson tương ứng để kiểm tra.*

1. Kể đúng thứ tự bốn giai đoạn: source, compiler, binary, process.
2. CPU vòng fetch-decode-execute dùng để giải thích điều gì?
3. Compile-time error có tạo process từ bản build thất bại không (thường)?
4. Ba OS curriculum hỗ trợ đầy đủ là gì?
5. VS Code có vai trò gì trong toolchain — có thay compiler không?
6. `clang++`, `g++`, `cl` — điểm chung là gì?
7. CMake dùng để làm gì?
8. PE, Mach-O, ELF gắn với OS nào (khái niệm)?
9. Entry point chuẩn của chương trình C++ là gì?
10. `-std=c++20` dùng để làm gì?
11. Exit code 0 thường nghĩa là gì? `return 1` thì sao?
12. bash đọc exit code lệnh trước bằng gì? PowerShell?
13. `&&` trong shell script liên quan exit code thế nào?
14. Giải thích `file:line:column` trong thông báo lỗi GCC.
15. Cascade error là gì — chiến lược đọc?
16. Warning khác error ở hành vi build thường thấy?
17. Vì sao sau khi cài compiler cần mở lại terminal / reload VS Code?
18. `./hello` vs `hello` trên Unix — khác biệt quan trọng?
19. Implicit `return 0` ở cuối `int main()` — C++ có cho phép không? Thói quen pro?
20. Một game server executable và process đang chạy — khác nhau thế nào?

---

## 10 bài tập coding (Coding Exercises)

*Tạo file trong folder project của bạn; compile với `-std=c++20`. **Xin đáp án khi đã làm xong.***

1. **Hello personalized** — In `Xin chao, <ten-ban>!` và `return 0`.
2. **Two lines** — In hai dòng riêng; một dòng có `\n`, một dùng hai lệnh `cout`.
3. **Exit success** — Chương trình không in gì; chứng minh exit code 0 bằng shell.
4. **Exit failure** — In message lỗi ra `stderr`; `return 1`; shell phải thấy non-zero.
5. **Custom exit** — `return 42`; chạy và ghi lại giá trị `$?` / `$LASTEXITCODE`.
6. **Build script one-liner** — Một dòng shell: compile + run nếu compile OK (`&&`).
7. **Broken fix A** — File có thiếu `;` — sửa đến khi compile sạch.
8. **Broken fix B** — File có chuỗi xuống dòng sai — sửa đến khi compile sạch.
9. **Wrong header** — `#include <ioostream>` — sửa và ghi lại dòng error gốc trước khi sửa.
10. **tasks.json** — (Tuỳ chọn) Task build default cho một trong các bài trên; chạy Ctrl+Shift+B.

---

## 5 bài debugging (Debugging Exercises)

*Mô tả tình huống — không cần repo lớn. Viết giả thuyết + bước kiểm chứng + fix. **Xin đáp án khi đã làm xong.***

1. **Binary cũ** — Sửa chuỗi in trong `hello.cpp`, run không rebuild; output không đổi. Giải thích và quy trình fix 3 bước.

2. **VS Code không folder** — Terminal báo không tìm thấy `main.cpp`. cwd vs file mở.

3. **PATH sau cài MSYS2** — PowerShell ngoài VS Code có `g++`, terminal trong VS Code không. Nguyên nhân khả dĩ?

4. **CI false fail** — Log in đúng nhưng pipeline đỏ. Gợi ý: exit code vs stdout.

5. **Mười lỗi đỏ** — Một dấu `{` thiếu; compiler báo 8+ errors. Bạn sửa theo thứ tự nào?

---

## 3 thử thách (Challenge Exercises)

**Xin đáp án khi đã làm xong.**

1. **Toolchain card hoàn chỉnh** — Bảng: OS, shell, compiler+version, lệnh compile mẫu, lệnh verify, debugger. Dùng cho Phase 1+.

2. **Cross-platform cheat sheet** — Một trang: cột Unix vs Windows PowerShell (compile, run, exit code, path `./` vs `.\`).

3. **Mini pipeline** — Script 10 dòng (bash **hoặc** PowerShell): compile `checker.cpp`; nếu fail in "BUILD FAIL" và exit 1; nếu OK run binary; nếu exit code app ≠ 0 in "APP FAIL"; ngược lại "ALL OK".

---

## Final test — Checkpoint Phase 0

*Làm trong một session (~45–60 phút). Pass gợi ý: ≥ 16/20 lý thuyết đúng; coding/debug đủ compile/run trên máy bạn. **Xin đáp án khi đã làm xong.***

### Phần A — Trắc nghiệm / ngắn (10 câu, 2 điểm/câu)

1. Process chủ yếu sống ở đĩa hay RAM?
2. Ai đọc trực tiếp file `.cpp`: CPU hay compiler?
3. Tên debugger phổ biến trên macOS với Apple Clang?
4. Flag warning mạnh cho `g++` trong curriculum?
5. File output mặc định nếu GCC không `-o` (Linux)?
6. `std::cerr` khác `std::cout` ở stream nào (khái niệm)?
7. Lỗi "undefined reference to main" thuộc compile hay link?
8. Mở folder trong VS Code qua menu nào?
9. `$LASTEXITCODE` dùng trên shell nào?
10. Curriculum editor chuẩn là gì?

### Phần B — Thực hành (bắt buộc)

11. Tạo `phase0-final.cpp`: in 3 dòng (tên bạn, OS, compiler bạn dùng); compile `-std=c++20 -Wall -Wextra`; chạy; ghi exit code.

12. Cố ý tạo 1 lỗi syntax; copy **một dòng error** nguyên văn; sửa; build lại sạch.

13. Giải thích bằng 5–7 câu (viết tay): sửa source nhưng quên compile lại — điều gì xảy ra với binary và process?

### Phần C — Tư duy hệ thống (2 câu)

14. Server game crash lúc deploy mới — liệt kê 3 giả thuyết thuộc 3 tầng khác nhau (toolchain/deploy, runtime, logic). Kiểm tra tầng nào trước?

15. Vì sao Phase 0 dạy terminal trước khi dựa hoàn toàn vào nút Run IDE?

---

## Rubric tự đánh giá (tham ROADMAP §8)

| Tiêu chí | Tự kiểm |
|----------|---------|
| Giải thích được source → process không cần nhìn slide | ☐ |
| Verify compiler + compile Hello World trên OS của mình | ☐ |
| Đọc được `file:line:col` và sửa lỗi syntax cơ bản | ☐ |
| Biết đọc exit code và liên hệ `return` trong `main` | ☐ |
| Open Folder VS Code + terminal đúng cwd | ☐ |

**Sẵn sàng Phase 1** khi hầu hết ô trên được tick và Final test Phần B hoàn thành.

---

## Sau khi hoàn thành

- Tự chấm checkpoint theo rubric ở trên; đối chiếu lại lesson liên quan nếu còn sai.
- Phase tiếp theo: **Bài 1 — Types, variables, và bộ nhớ** (`phase01-core-language/lesson01-variables-types.md`).

## What You Should Remember (Phase 0)

- Máy chạy **binary**, không chạy `.cpp`.
- **Toolchain ≠ editor** — cả hai cần, vai trò khác nhau.
- **Compile → run → exit code** là vòng lặp hàng ngày.
- Đọc lỗi compiler **có hệ thống** — tiết kiệm hàng trăm giờ sau này.
- Mental model Phase 0 là nền cho Systems, Engine, Server — không bỏ qua.
