# Bài 2 — Cài & kiểm tra toolchain (Windows / macOS / Linux)

> Phase 0 · Fundamentals & Toolchain · Độ khó ★☆☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Biết mỗi thành phần toolchain làm gì: **compiler**, **CMake**, **debugger**, **VS Code**.
2. **Cài đặt đủ** trên đúng hệ điều hành bạn đang dùng (Windows, macOS, hoặc Linux).
3. Hiểu cùng một lộ trình C++ — khác nhau chủ yếu ở **lệnh cài và tên công cụ**, không đổi mental model Bài 1.
4. Tự **verify** bằng lệnh; chỉ sang Bài 3 khi checklist đã đủ.

## Điều kiện tiên quyết

- Đã hiểu Bài 1: source → compiler → binary → process.
- Một trong ba: **Windows 10/11**, **macOS**, hoặc **Linux** (Ubuntu/Debian/Fedora/Arch… đều được).
- Quyền cài phần mềm (admin / sudo khi cần).
- Internet để tải bộ cài.
- Editor của curriculum: **Visual Studio Code** (VS Code) — bắt buộc theo lộ trình này.

## Khái niệm

**Toolchain** = bộ công cụ biến source thành binary, rồi giúp chạy và debug.

| Thành phần | Vai trò | Windows (khuyến nghị) | macOS | Linux |
|------------|---------|------------------------|-------|-------|
| **Compiler** | Dịch `.cpp` → mã máy | **MSVC** (`cl`) *hoặc* **MinGW-w64 g++** / Clang | **Apple Clang** (`clang++`) | **GCC** (`g++`) hoặc Clang |
| **CMake** | Mô tả / sinh quy trình build | Cài đặt CMake (installer hoặc package) | Homebrew / installer | `apt` / `dnf` / … |
| **Debugger** | Gắn vào process, từng bước | Visual Studio debugger / **gdb** (MinGW) / lldb | **LLDB** | **GDB** (hoặc LLDB) |
| **VS Code** | Editor + Terminal tích hợp | Tải từ code.visualstudio.com | giống trái | giống trái |

Curriculum **không bắt** mọi người dùng cùng một compiler. Điểm chung:

- Viết C++ chuẩn (Modern C++).
- Dùng **CMake** khi project lớn hơn vài file.
- Dùng **VS Code** để viết / chạy terminal / đọc lỗi.
- Biết lệnh biên dịch tương đương trên máy mình.

### Mental model — không đổi theo OS

```
  VS Code (viết)
       │
       ▼
  hello.cpp
       │
       │  g++ / clang++ / cl   ← COMPILER (tên lệnh khác nhau)
       ▼
  hello  /  hello.exe
       │
       │  ./hello  hoặc  .\hello.exe
       ▼
  process đang chạy
       │
       │  gdb / lldb / debugger VS
       ▼
  dừng, xem biến, tìm lỗi
```

**CMake không thay compiler.** CMake gọi compiler giúp bạn khi project phức tạp.

### Chọn compiler trên Windows (đọc trước khi cài)

| Lựa chọn | Ưu | Nhược | Phù hợp |
|----------|-----|--------|---------|
| **A. MSVC** (Visual Studio Build Tools) | Chuẩn hệ sinh thái Windows, debug tốt với VS/VS Code | Lệnh `cl` khác Unix; môi trường cần “Developer shell” hoặc CMake generator | Làm việc lâu dài trên Windows |
| **B. MinGW-w64 (g++)** | Lệnh gần Linux (`g++`, `gdb`); dễ theo ví dụ Unix | Không phải MSVC ABI | Học nhanh, giống bài lab Linux |
| **C. Clang trên Windows** | Gần macOS/Linux | Cần setup PATH / LLVM | Ai đã quen Clang |

**Khuyến nghị curriculum:**  
- Mới bắt đầu trên Windows → **MinGW-w64 + g++ + gdb** (dễ theo cùng lệnh với Linux trong nhiều bài), **hoặc** MSVC nếu bạn đã quen Visual Studio.  
- macOS → Apple Clang (CLT).  
- Linux → `g++` từ distro.

Chọn **một** compiler chính và gắn bó trong Phase 0–1; sau này học thêm cái khác không muộn.

## Mental Model — thứ tự cài

```
  Bước 0  Xác định OS + mở terminal (PowerShell / Terminal / bash)
     ↓
  Bước 1  Cài compiler (+ debugger đi kèm)
     ↓
  Bước 2  Cài CMake
     ↓
  Bước 3  Cài VS Code + mở folder project
     ↓
  Bước 4  Checklist verify (--version / tương đương)
```

```
SAI:  “Tôi đã cài VS Code → thế là biên dịch được”
ĐÚNG: VS Code chỉ là editor. Phải có compiler (+ thường là CMake) trong PATH / môi trường build.
```

---

## Hướng dẫn cài đặt theo hệ điều hành

Làm **đúng mục OS của bạn**. Bỏ qua hai mục còn lại (đọc thêm khi cần hỗ trợ người khác).

---

### A) Windows

#### A0 — Terminal

Mở **PowerShell** hoặc **Windows Terminal**. Nhiều lệnh bên dưới dùng PowerShell.

#### A1 — Cài compiler (chọn một nhánh)

##### Nhánh A1-B — MinGW-w64 (khuyến nghị nếu muốn lệnh giống Linux)

1. Cài **MSYS2**: [https://www.msys2.org](https://www.msys2.org) — chạy installer.
2. Mở **“MSYS2 UCRT64”** (hoặc terminal MSYS2 đúng môi trường UCRT64).
3. Cập nhật và cài toolchain:

```bash
pacman -Syu
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gdb mingw-w64-ucrt-x86_64-cmake
```

Giải thích ngắn: `pacman` là trình quản lý gói của MSYS2; các gói trên cung cấp `g++`, `gdb`, `cmake` cho môi trường UCRT64.

4. Thêm vào **PATH** của Windows thư mục `bin` UCRT64 (thường dạng):

`C:\msys64\ucrt64\bin`

(Settings → System → About → Advanced system settings → Environment Variables → Path → New.)

5. **Đóng hết** PowerShell cũ → mở PowerShell mới → kiểm tra:

```powershell
g++ --version
gdb --version
cmake --version
```

##### Nhánh A1-A — MSVC (Visual Studio Build Tools)

1. Tải **Build Tools for Visual Studio**: [https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/) (mục Tools).
2. Chạy installer → workload **“Desktop development with C++”**.
3. Sau khi cài, mở **“x64 Native Tools Command Prompt for VS”** hoặc dùng CMake với generator Visual Studio.
4. Kiểm tra trong Developer shell:

```bat
cl
```

Kỳ vọng: in thông tin Microsoft C/C++ compiler (không phải “not recognized” nếu đã vào đúng shell).

> Với MSVC, nhiều bài Phase 0 sẽ ghi chú lệnh tương đương `cl` / CMake. Nếu bạn chọn MSVC, hãy quen mở đúng Developer shell.

#### A2 — CMake (nếu chưa có từ MSYS2)

- Đã cài qua MSYS2 → bỏ qua.
- Hoặc tải installer: [https://cmake.org/download/](https://cmake.org/download/) — tick **“Add CMake to the system PATH”**.

```powershell
cmake --version
```

#### A3 — VS Code trên Windows

1. Tải: [https://code.visualstudio.com](https://code.visualstudio.com) → Windows installer.
2. Cài đặt; khuyến nghị tick “Add to PATH” / mở bằng “Open with Code”.
3. Mở VS Code → **File → Open Folder…** → chọn thư mục học C++.
4. Cài extension **C/C++** (Microsoft) từ Extensions (`Ctrl+Shift+X`) — hỗ trợ IntelliSense / debug cơ bản.
5. Mở Terminal trong VS Code: `` Ctrl+` `` → chọn PowerShell.

---

### B) macOS

#### B0 — Terminal

Mở **Terminal.app**, hoặc Terminal trong VS Code sau khi cài editor.

#### B1 — Clang + LLDB (Command Line Tools)

```bash
xcode-select --install
```

1. Popup → **Install** → đợi xong.
2. Mở Terminal mới.

Hoặc cài **Xcode** từ App Store rồi:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
```

Kiểm tra:

```bash
clang++ --version
lldb --version
xcode-select -p
```

#### B2 — Homebrew + CMake

1. Cài Homebrew theo [https://brew.sh](https://brew.sh) (copy lệnh trên trang vào Terminal).
2. Mở Terminal mới → `brew --version`.
3. Cài CMake:

```bash
brew install cmake
cmake --version
```

#### B3 — VS Code trên macOS

1. Tải: [https://code.visualstudio.com](https://code.visualstudio.com).
2. Kéo vào Applications; mở lần đầu (có thể cần Right-click → Open).
3. **Shell Command: Install 'code' command in PATH** (tùy chọn, trong Command Palette).
4. Open Folder project; cài extension **C/C++** (Microsoft).
5. `` Ctrl+` `` (hoặc `` Cmd+` `` tùy keymap) mở Terminal.

Với curriculum này **không bắt buộc** Cursor — editor chuẩn là **VS Code**.

---

### C) Linux

Ví dụ dưới dùng **Ubuntu/Debian**. Fedora/Arch: đổi tên gói tương đương (`dnf`, `pacman`).

#### C0 — Terminal

Mở Terminal của desktop, hoặc Terminal trong VS Code.

#### C1 — GCC + GDB (+ build essentials)

```bash
sudo apt update
sudo apt install -y build-essential gdb
g++ --version
gdb --version
```

Giải thích: `build-essential` kéo theo `g++`, `make`, headers cần thiết để biên dịch C/C++.

Muốn thêm Clang:

```bash
sudo apt install -y clang lldb
clang++ --version
```

#### C2 — CMake

```bash
sudo apt install -y cmake
cmake --version
```

(Fedora: `sudo dnf install gcc-c++ gdb cmake` — kiểm tra tài liệu distro nếu khác.)

#### C3 — VS Code trên Linux

1. Tải `.deb` / `.rpm` / snapshot từ [https://code.visualstudio.com](https://code.visualstudio.com), **hoặc** cài qua repo chính thức Microsoft / flatpak tùy distro.
2. Mở VS Code → Open Folder → extension **C/C++**.
3. Terminal tích hợp: `` Ctrl+` ``.

---

## Syntax — bộ lệnh verify (tự chạy trên máy bạn)

Chạy đúng cột OS / compiler bạn đã chọn:

**macOS / Linux (Clang hoặc GCC):**

```bash
c++ --version || true
g++ --version || true
clang++ --version || true
cmake --version
gdb --version || true
lldb --version || true
which g++ clang++ cmake 2>/dev/null
code --version
```

**Windows PowerShell (MinGW):**

```powershell
g++ --version
gdb --version
cmake --version
code --version
Get-Command g++, cmake, code
```

**Windows (MSVC — trong Developer shell):**

```bat
cl
cmake --version
code --version
```

Kỳ vọng chung: **không** còn `command not found` / `not recognized` với compiler bạn đã chọn, CMake, và (nếu đã Add PATH) lệnh `code`.

### Checklist trước Bài 3

```
  [ ] Xác định OS: Windows / macOS / Linux
  [ ] Compiler chính đã chọn và --version OK
  [ ] Debugger tương ứng có mặt (gdb / lldb / MSVC debugger)
  [ ] cmake --version OK
  [ ] VS Code mở được folder project + có Terminal
  [ ] Extension C/C++ đã cài (khuyến nghị)
```

## Ví dụ 1 — Beginner: đọc output mẫu

Số version **sẽ khác** máy bạn — miễn lệnh chạy:

```
# ví dụ g++ trên Linux/Windows-MinGW
g++ (GCC) 13.2.0

# ví dụ Apple Clang trên macOS
Apple clang version 15.0.0
Target: arm64-apple-darwin23.0.0

# CMake
cmake version 3.28.0
```

| Quan sát | Ý nghĩa |
|----------|---------|
| Có tên compiler + số version | Đã cài và nằm trong PATH (hoặc đúng shell) |
| `Target:` / kiến trúc | Binary mặc định cho CPU máy bạn |
| `cmake version` | Sẵn sàng cho project đa file |

## Ví dụ 2 — Real World: cùng bài lab, ba máy

Ba học viên mở cùng `hello.cpp`:

| Máy | Lệnh biên dịch điển hình (preview Bài 3) |
|-----|------------------------------------------|
| Linux | `g++ -std=c++20 -o hello hello.cpp` |
| macOS | `clang++ -std=c++20 -o hello hello.cpp` |
| Windows MinGW | `g++ -std=c++20 -o hello.exe hello.cpp` |
| Windows MSVC | dùng `cl` / hoặc CMake + Visual Studio generator |

Chạy:

- Unix: `./hello`
- Windows: `.\hello.exe`

**Mental model giống nhau** — chỉ khác câu lệnh và tên file.

## Ví dụ 3 — Common Mistake

### Triệu chứng

```text
'g++' is not recognized as an internal or external command
# hoặc
zsh: command not found: clang++
```

| Câu hỏi | Trả lời |
|---------|---------|
| Sai? | Chưa cài compiler, hoặc chưa thêm vào PATH, hoặc (MSVC) không mở Developer shell. |
| VS Code hỏng? | Thường không — thiếu toolchain hệ thống. |
| Fix? | Quay lại mục cài **đúng OS**; mở terminal mới; kiểm tra PATH. |

## Ví dụ 4 — Professional: ghi “Toolchain card”

Trước khi báo lỗi trên forum/CI, ghi nhận môi trường:

```text
OS: ...
Compiler: ... (version ...)
CMake: ...
Debugger: ...
Editor: VS Code ...
Shell: PowerShell / zsh / bash
```

Thói quen này giảm 50% câu hỏi “trên máy tôi thì chạy”.

## Common Mistakes

1. Chỉ cài VS Code, quên compiler.
2. Windows: cài MinGW nhưng quên thêm `...\ucrt64\bin` vào PATH.
3. Windows MSVC: gõ `cl` trong PowerShell thường → “not recognized” (cần Developer shell / vsdevcmd).
4. macOS: có Xcode.app nhưng chưa `xcode-select --install`.
5. Linux: `apt install code` từ repo lệch — ưu tiên bản chính thức nếu IntelliSense lỗi lạ.
6. Nhầm CMake với compiler.

## Deep Dive (mức Phase 0)

### PATH / Path

Hệ điều hành tìm file thực thi theo danh sách thư mục. Sai PATH = “đã cài mà lệnh không ra”.

### Định dạng binary

| OS | Định dạng phổ biến |
|----|--------------------|
| Windows | PE (`.exe`, `.dll`) |
| macOS | Mach-O |
| Linux | ELF |

Cùng vai trò trong đường ống Bài 1: đĩa → loader → process.

### Portability trong curriculum

- Ví dụ ưu tiên **C++ chuẩn + CMake**.
- Khi lệnh lệch OS, bài sẽ ghi **song song** (Unix / Windows) thay vì giả định một nền tảng.
- Game server / networking sau này: lưu ý socket API khác nhau; C++ và thiết kế vẫn dùng chung.

## Practice

### Level 1 — Basic (~5)

1. Bạn đang dùng OS nào? Compiler chính bạn chọn tên gì (`g++` / `clang++` / `cl`)?
2. CMake dùng để làm gì — có thay compiler không?
3. Editor bắt buộc của curriculum là gì?
4. Kể debugger thường đi kèm OS/compiler bạn chọn.
5. Vì sao cài xong phải mở terminal mới rồi mới `--version`?

### Level 2 — Understanding (~5)

6. VS Code khác compiler chỗ nào trong đường ống Bài 1?
7. Trên Windows, MinGW và MSVC khác nhau điểm nào quan trọng với người mới?
8. `hello` vs `hello.exe` — liên quan OS nào?
9. Ba định dạng PE / Mach-O / ELF dùng khi nào?
10. Đồng nghiệp chỉ gửi screenshot lỗi VS Code đỏ — bạn hỏi thêm thông tin gì trong Toolchain card?

### Level 3 — Application (~3)

11. Viết quy trình cài 4 bước cho **đúng OS bạn đang dùng** (không cần thuộc OS khác).
12. Soạn hướng dẫn 5 dòng giúp người Windows bị `g++ not recognized`.
13. Soạn hướng dẫn 5 dòng giúp người macOS bị `clang++: command not found`.

### Level 4 — Challenge (~2)

14. Bảng 2 cột: lệnh verify tối thiểu trên máy bạn vs trên máy bạn học cùng (OS khác).
15. Giải thích vì sao curriculum chấp nhận nhiều compiler nhưng chỉ một editor chuẩn (VS Code).

### Level 5 — Expert Challenge

16. Điền Toolchain card đầy đủ cho máy bạn; lưu vào ghi chú cá nhân (không bắt buộc commit).

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1
- Theo máy học viên; tên lệnh khớp bảng khái niệm.

### Bài 2
- Tổ chức/sinh build; **không** thay compiler.

### Bài 3
- **VS Code**.

### Bài 4
- Ví dụ: gdb (MinGW/Linux), lldb (macOS/Clang), debugger MSVC.

### Bài 5
- PATH / môi trường shell cập nhật sau khi cài.

### Bài 6
- VS Code = nơi soạn thảo; compiler = tầng dịch source → binary.

### Bài 7
- ABI/tooling/lệnh khác; MinGW gần Unix; MSVC gắn ecosystem Windows.

### Bài 8
- `.exe` là quy ước Windows; Unix thường không cần đuôi.

### Bài 9
- Windows / macOS / Linux.

### Bài 10
- OS, compiler+version, CMake, shell, lệnh đã chạy, PATH.

### Bài 11–16
- Khớp mục cài đúng OS trong bài; không có một đáp án số version duy nhất.

</details>

## Debugging Challenge

> Minh cài VS Code trên Windows, tạo `hello.cpp`, bấm Run. Lỗi: không tìm thấy build tools / `g++` / `cl`. Minh kết luận C++ không chạy trên Windows.

1. **Find:** Kết luận sai chỗ nào?
2. **Explain:** Editor vs toolchain.
3. **Fix:** Chỉ đúng mục cài Windows trong bài (một nhánh compiler).
4. **Why:** Đường ống thiếu tầng compiler.
5. **Sanitizer?** Có liên quan không?

<details>
<summary>SPOILER — Debugging</summary>

1. Nhầm “Windows không hỗ trợ C++” với “chưa cài compiler”.
2. VS Code không tự kèm đầy đủ compiler.
3. Cài MinGW (MSYS2) hoặc Build Tools MSVC → PATH / Developer shell → verify → mở lại Terminal VS Code.
4. Không có binary vì không biên dịch được.
5. Không.

</details>

## Quiz

1. Ba hệ điều hành curriculum hỗ trợ đầy đủ là gì?
2. Editor chuẩn của lộ trình?
3. Cài Clang trên macOS bằng lệnh nào (CLT)?
4. Trên Ubuntu, gói nào thường kéo theo `g++`?
5. CMake có phải compiler không?

## Homework

1. Hoàn tất mục cài **đúng OS của bạn** đến hết checklist.
2. Ghi Toolchain card cá nhân.
3. Chỉ sang Bài 3 khi verify đã OK.

## What You Should Remember

- Curriculum chạy trên **Windows, macOS, Linux** — đủ cả ba, không khóa một OS.
- Editor chuẩn: **VS Code**.
- Compiler có thể là `g++` / `clang++` / `cl` — cùng vai trò trong đường ống.
- Cài theo thứ tự: **compiler → CMake → VS Code → verify**.
- “Xong” = lệnh verify trên **máy bạn** in ra version, không phải đoán.

## Next Lesson

**Bài 3 — Chương trình đầu tiên:** `main`, biên dịch, chạy, exit codes (lệnh song song cho từng OS).

