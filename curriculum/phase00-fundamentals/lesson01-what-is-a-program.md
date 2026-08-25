# Bài 1 — Chương trình máy tính thực sự là gì?

> Phase 0 · Fundamentals & Toolchain · Độ khó ★☆☆☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Giải thích được chuỗi **source → compiler → binary → process** bằng lời của mình.
2. Phân biệt được: mã nguồn (source), mã máy (machine code), file thực thi (executable), và tiến trình (process).
3. Hiểu CPU làm gì khi “chạy” một chương trình (fetch → decode → execute).
4. Biết vì sao cần compiler, và “compile” khác “run” ở chỗ nào.
5. Nhận ra lỗi biên dịch (compile-time) khác lỗi khi chạy (runtime) như thế nào.

## Điều kiện tiên quyết

- Không cần biết C++ trước.
- Cần: máy **Windows, macOS hoặc Linux**; mở được Terminal / PowerShell / shell.
- Editor mặc định của curriculum: **VS Code** (cài ở Bài 2).
- Toolchain (compiler, CMake, debugger…) sẽ cài ở **Bài 2** — bài này chỉ cần hiểu khái niệm.

## Khái niệm

Máy tính **không hiểu** tiếng Việt, tiếng Anh, hay cả “C++” theo nghĩa con người đọc. Máy tính chỉ hiểu một thứ: **mã máy** — chuỗi bit/byte mô tả lệnh rất cụ thể cho CPU (cộng, trừ, đọc/ghi bộ nhớ, nhảy đến địa chỉ khác…).

Vì vậy mọi chương trình C++ bạn viết đều phải đi qua một **đường ống biến đổi**:

```
[ Bạn viết ]     [ Công cụ dịch ]     [ File trên đĩa ]     [ OS nạp vào RAM ]
  source.cpp  →     compiler      →     a.out / app      →      process
  (văn bản)        (Clang/GCC)         (binary)              (đang chạy)
```

### Bốn “hình dạng” của cùng một chương trình

| Tên | Là gì? | Ở đâu? | Ví dụ |
|-----|--------|--------|--------|
| **Source** | Văn bản người đọc/viết được | File `.cpp`, `.h` trên đĩa | `hello.cpp` |
| **Object / Binary code** | Mã máy (có thể chưa “ghép” hết) | File `.o` tạm, hoặc đã link thành executable | `hello.o`, rồi `hello` |
| **Executable** | File sẵn sàng để OS chạy | Trên đĩa | `./hello` |
| **Process** | Bản sao chương trình **đang sống** trong RAM | Bộ nhớ + CPU time do OS cấp | Khi bạn gõ `./hello` và Enter |

Điểm then chốt: **file trên đĩa ≠ chương trình đang chạy**. File là “công thức”; process là “món đang nấu”.

### Compiler làm gì?

Compiler (Clang, GCC, hoặc MSVC tùy hệ điều hành — chi tiết Bài 2) đọc source và:

1. **Kiểm tra cú pháp / kiểu** — nhiều lỗi bị chặn tại đây (compile-time).
2. **Dịch** sang mã máy phù hợp kiến trúc CPU (ví dụ `x86_64`, `arm64`).
3. Thường kèm **linker**: ghép các mảnh (file object, thư viện chuẩn) thành một executable.

Bạn **không** chạy file `.cpp`. Bạn chạy **kết quả** sau khi biên dịch.

### CPU “chạy” chương trình như thế nào? (mức khái niệm)

Trong process, OS đã đặt mã máy vào vùng nhớ có thể thực thi. CPU lặp vòng:

```
┌─────────┐    ┌──────────┐    ┌──────────┐
│  FETCH  │ →  │  DECODE  │ →  │ EXECUTE  │  → (lặp lại)
│ lấy lệnh│    │ hiểu lệnh│    │ làm lệnh │
└─────────┘    └──────────┘    └──────────┘
       ↑                              │
       └──────── program counter ─────┘
              (địa chỉ lệnh kế tiếp)
```

- **Fetch:** lấy lệnh tại địa chỉ hiện tại.
- **Decode:** CPU hiểu đây là phép cộng, nhảy, đọc bộ nhớ…
- **Execute:** thực hiện; cập nhật thanh ghi / bộ nhớ; quyết định lệnh tiếp theo.

Bạn chưa cần biết assembly — chỉ cần hình dung: **chương trình = danh sách lệnh máy tuần tự (có nhảy)**.

### Compile-time vs Runtime

```
  Viết code ──► Biên dịch ──► Chạy
                 ▲              ▲
                 │              │
          lỗi cú pháp,      chia cho 0,
          thiếu ; , sai     file không tồn tại,
          kiểu…             logic sai…
          = COMPILE-TIME    = RUNTIME
```

- **Compile-time:** compiler từ chối tạo (hoặc cảnh báo) — chương trình thường **chưa chạy**.
- **Runtime:** binary đã chạy; lỗi xảy ra khi process đang sống.

## Mental Model

### Sơ đồ đường ống đầy đủ

```
  ┌──────────────────────────────────────────────────────────────┐
  │  DISK (đĩa)                                                  │
  │                                                              │
  │   hello.cpp          clang++ -o hello hello.cpp              │
  │   ┌─────────┐              │                                 │
  │   │ #include│              ▼                                 │
  │   │ int main│  ──────►  hello   (executable, mã máy)         │
  │   │ { ... } │           ┌─────┐                              │
  │   └─────────┘           │     │  (PE / Mach-O / ELF tùy OS)  │
  │                         └─────┘                              │
  └────────────────────────────┬─────────────────────────────────┘
                               │ bạn gõ: ./hello
                               ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  RAM + CPU  (do Operating System quản lý)                    │
  │                                                              │
  │   PROCESS "hello"                                            │
  │   ┌────────────┬────────────┬────────────┐                   │
  │   │ code (RX)  │  data      │   stack    │  ...              │
  │   │ lệnh máy   │  biến global│  biến local│                   │
  │   └────────────┴────────────┴────────────┘                   │
  │         ▲                                                    │
  │         │ CPU fetch/decode/execute                           │
  └─────────┴────────────────────────────────────────────────────┘
```

*(RX = Read + eXecute: vùng chứa lệnh. Chi tiết stack/heap sẽ sâu ở Phase 1–3.)*

### Before / After — nhầm lẫn phổ biến

```
SAI (mental model cũ):
  "Tôi chạy file .cpp"     →  thực tế: IDE/terminal đang biên dịch giúp bạn rồi mới chạy binary

ĐÚNG:
  .cpp  = công thức (source)
  binary = sản phẩm biên dịch trên đĩa
  process = lần chạy cụ thể trong RAM
```

## Syntax (preview — chỉ để neo khái niệm)

Bạn chưa học cú pháp C++ sâu. Đoạn dưới chỉ là “hình dạng” tối thiểu của một chương trình C++ hiện đại để bạn thấy source trông thế nào. Giải thích từng dòng bằng tiếng Việt:

- `#include <iostream>`: nhờ thư viện chuẩn để in ra màn hình.
- `int main()`: điểm vào — OS bắt đầu chạy từ đây.
- `return 0;`: báo với OS “thoát thành công” (exit code 0).

```cpp
#include <iostream>

int main() {
    std::cout << "Xin chao\n";
    return 0;
}
```

Biên dịch và chạy (sẽ luyện kỹ ở Bài 2–3; lệnh có thể là `g++` / `clang++` tùy máy):

```bash
c++ -std=c++20 -o hello hello.cpp   # hoặc g++ / clang++
./hello                             # Windows: .\hello.exe
echo $?                             # exit code (PowerShell: echo $LASTEXITCODE)
```

## Ví dụ 1 — Beginner: “Một dòng chữ” đi qua toàn bộ đường ống

Giả sử bạn có `hello.cpp` như trên.

| Bước | Bạn làm gì | Hệ thống làm gì | Kết quả bạn thấy |
|------|------------|-----------------|------------------|
| 1 | Lưu `hello.cpp` | Ghi văn bản lên đĩa | File tồn tại trong Finder/Terminal |
| 2 | `clang++ -o hello hello.cpp` | Parse → type-check → sinh mã máy → link | File `hello` xuất hiện; **chưa** in “Xin chao” |
| 3 | `./hello` | OS tạo process, nạp mã, CPU chạy `main` | Terminal in `Xin chao` |
| 4 | Process kết thúc | OS thu hồi bộ nhớ/tài nguyên | Shell sẵn sàng nhận lệnh mới |

**Câu hỏi tự kiểm:** Nếu chỉ làm bước 1–2, có thấy chữ “Xin chao” không?  
→ **Không.** In ra chỉ xảy ra ở runtime (bước 3).

## Ví dụ 2 — Real World: game / server cũng cùng một đường ống

Dù bạn sau này viết **game engine** hay **game server**, bản chất không đổi — chỉ phức tạp hơn:

```
  nhiều .cpp/.h  →  CMake gọi compiler nhiều lần  →  vài thư viện tĩnh/động
                 →  link thành  game_server
                 →  OS chạy nhiều process / nhiều thread
```

Ví dụ tư duy nghề nghiệp:

- **Client game:** executable trên máy người chơi; process vẽ frame, đọc input.
- **Game server:** executable trên máy chủ; process nhận packet mạng, cập nhật world state mỗi “tick”.

Cùng mental model Phase 0; Phase 14–15 chỉ thêm networking, concurrency, architecture — **không thay** chuỗi source→binary→process.

## Ví dụ 3 — Common Mistake

### Đoạn “sai kỳ vọng”

```cpp
#include <iostream>

int main() {
    std::cout << "Hello
    return 0;
}
```

### Chuyện gì xảy ra?

| Câu hỏi | Trả lời |
|---------|---------|
| Sai ở đâu? | Thiếu dấu `"` đóng chuỗi; thiếu `;` sau `cout` (tùy compiler báo thế nào trước). |
| Compiler bắt được không? | **Có** — lỗi compile-time. Thường **không** tạo được binary chạy được. |
| Runtime UB? | **Không chạy tới runtime** nếu biên dịch thất bại. |

Lỗi kiểu này dạy một thói quen nghề: **đọc thông báo compiler trước**, đừng đoán “máy hỏng”.

## Ví dụ 4 — Professional: nghĩ như kỹ sư hệ thống

Khi debug production, người giỏi tách tầng:

1. **Build broken?** → compile/link (toolchain, flag, missing symbol).
2. **Binary chạy nhưng crash?** → runtime (null, UB, race…).
3. **Process sống nhưng sai logic?** → algorithm / protocol / state.

Sơ đồ quyết định nhanh:

```
  Triệu chứng
      │
      ├─ Không ra binary          → nhìn compiler/linker errors
      ├─ Crash / sanitizer báo    → runtime / memory / UB
      └─ Chạy “ổn” nhưng sai kết quả → logic, dữ liệu, giả định
```

Bạn chưa cần thành thạo sanitizer (Phase 3) — chỉ cần **phân tầng** đúng từ hôm nay.

## Common Mistakes

1. Nghĩ “chạy `.cpp`” — thực tế luôn có bước biên dịch (dù IDE giấu đi).
2. Nhầm **executable trên đĩa** với **process đang chạy** (hai process = hai lần chạy độc lập).
3. Sửa code nhưng quên biên dịch lại → chạy binary **cũ**.
4. Sợ thông báo lỗi đỏ của compiler thay vì đọc dòng + file + số dòng.
5. Học cú pháp trước khi có mental model đường ống → dễ “gõ theo mẫu” mà không hiểu đang ở tầng nào.

## Deep Dive (đúng mức Phase 0)

### Translation unit (đơn vị biên dịch) — preview nhẹ

Mỗi file `.cpp` (sau khi `#include` bung header vào) thường được compiler xử lý như **một translation unit** → ra một file object → linker ghép lại. Chi tiết ODR/header ở Phase 1 Bài 12; giờ chỉ cần biết: **một project ≠ một lần “dịch một khối ma thuật”**, mà là nhiều mảnh ghép.

### Interpreter vs Compiler (để khỏi lẫn Python/JS)

| | Compiled (C++) | Interpreted (ý tưởng Python) |
|--|----------------|------------------------------|
| Trước khi chạy | Dịch sẵn ra mã máy / binary | Thường có bước khác (bytecode + VM) |
| Lỗi cú pháp | Hay lộ lúc build | Hay lộ lúc chạy dòng đó |
| Phân phối | Hay đưa binary | Hay đưa source + runtime |

C++ trong curriculum này: **biên dịch trước, chạy sau** (native binary).

### Exit code

Khi `main` `return 0` (hoặc `return 1`), process kết thúc và báo một số nguyên nhỏ cho shell/OS. Convention phổ biến: **0 = success**, khác 0 = failure. Công cụ CI, script, server supervisor đều dựa vào điều này.

## Practice

Làm **trước**, đừng nhảy xuống SPOILER.

### Level 1 — Basic (~5)

1. Kể bằng 4 từ khóa theo thứ tự đúng: source, compiler, binary, process.
2. File nào người viết bằng tay mỗi ngày: `.cpp` hay binary `hello`?
3. “In ra màn hình” xảy ra lúc compile hay lúc run?
4. CPU vòng lặp ba bước tên là gì?
5. Exit code `0` thường nghĩa là gì?

### Level 2 — Understanding (~5)

6. Bạn sửa `hello.cpp` nhưng quên chạy lại `clang++`. Bạn `./hello` — thấy bản cũ hay mới? Vì sao?
7. Hai lần `./hello` liên tiếp: một binary hay hai process? Giải thích.
8. Compiler báo lỗi thiếu `;` — đó là compile-time hay runtime? Process đã được tạo chưa?
9. Vì sao cùng một `.cpp` có thể cần biên dịch khác nhau trên máy CPU `x86_64` và `arm64`?
10. IDE có nút ▶ Run: theo bạn, nút đó đang giấu những bước nào trong đường ống?

### Level 3 — Application (~3)

11. Vẽ (ASCII cũng được) đường ống cho project có 3 file: `main.cpp`, `player.cpp`, `player.h`. Đánh dấu đâu là compile, đâu là link, đâu là run.
12. Viết checklist 5 câu hỏi bạn tự hỏi khi “chương trình không chạy” (phân tầng build vs runtime vs logic).
13. Giải thích cho người không biết lập trình (5–7 câu) sự khác giữa “file cài game” và “game đang mở”.

### Level 4 — Challenge (~2)

14. Sau Bài 2: trên macOS/Linux dùng `file ./ten_binary`; trên Windows xem Properties của `.exe` hoặc dùng công cụ tương đương. Đoán kiến trúc CPU; liên hệ bài này.
15. Giả sử server game crash lúc 3 giờ sáng. Liệt kê 3 giả thuyết thuộc 3 tầng khác nhau (build/deploy, runtime crash, logic). Bạn sẽ kiểm chứng giả thuyết nào trước?

### Level 5 — Expert Challenge

16. (Tuỳ chọn) So sánh ý tưởng ba định dạng executable: **PE** (Windows), **Mach-O** (macOS), **ELF** (Linux) — đều là “hộp chứa mã máy + metadata để OS nạp process”. Viết ½ trang ở mức khái niệm.

## SPOILER — Solutions

<details>
<summary>Chỉ mở khi đã tự làm</summary>

### Bài 1
- **Hint:** Nhớ thứ tự biến đổi.
- **Expected:** source → compiler → binary → process.
- **Solution:** Đúng chuỗi trên.
- **Why:** Mỗi bước đổi *dạng biểu diễn* hoặc *trạng thái sống* của chương trình.
- **Common mistake:** Đảo binary ↔ process.

### Bài 2
- **Expected:** `.cpp`.
- **Why:** Source là văn bản bạn edit; binary là sản phẩm máy sinh ra.

### Bài 3
- **Expected:** Lúc **run** (runtime).
- **Why:** `std::cout` là lệnh thực thi khi CPU chạy process.

### Bài 4
- **Expected:** Fetch → Decode → Execute.
- **Why:** Mô hình vòng lệnh cơ bản của CPU.

### Bài 5
- **Expected:** Thành công / success (theo convention phổ biến).

### Bài 6
- **Expected:** Bản **cũ**.
- **Why:** `./hello` chạy file binary trên đĩa; sửa `.cpp` chưa biên dịch lại thì binary chưa đổi.
- **Better habit:** Sau mỗi sửa đáng kể → build lại → rồi run.

### Bài 7
- **Expected:** **Một** binary trên đĩa; **hai** process (hai lần sống độc lập), trừ khi lần 1 chưa kết thúc và bạn chủ ý chạy song song.
- **Why:** Process = instance runtime.

### Bài 8
- **Expected:** Compile-time; thường **chưa** có process từ bản build thất bại đó.
- **Why:** Linker/compiler dừng trước khi có executable hợp lệ (hoặc bạn không chạy được bản mới).

### Bài 9
- **Expected:** Mã máy phụ thuộc **ISA** (arm64 vs x86_64). Compiler phải sinh lệnh đúng chip.
- **Note:** Universal binary / Rosetta là chủ đề nâng cao — Phase 11 đụng ABI/toolchain sâu hơn.

### Bài 10
- **Expected:** Ít nhất: lưu file → gọi compiler/linker → tạo/cập nhật binary → spawn process → gắn stdout vào panel.
- **Why:** “Run” là UX; đường ống vẫn tồn tại.

### Bài 11 — phác thảo

```
player.h ──include──► player.cpp ──clang++ -c──► player.o ──┐
main.cpp  (include player.h) ──clang++ -c──► main.o ───────┼── link ──► game ──./game──► process
```

### Bài 12 — checklist mẫu
1. Có binary mới sau lần sửa gần nhất chưa?
2. Lệnh build có exit code 0 không?
3. Có đang chạy nhầm đường dẫn binary cũ không?
4. Crash ngay khi start hay sau một thao tác?
5. Output có đúng kỳ vọng từng bước nhỏ không?

### Bài 13 — ý chính
File cài = dữ liệu trên đĩa (binary + asset). Game đang mở = process được OS cấp CPU/RAM, đang thực thi lệnh.

### Bài 14
- **Hint:** Dùng công cụ đọc định dạng binary trên OS của bạn.
- **Expected:** Thấy kiến trúc (x64 / arm64…) và/hoặc loại file (PE, Mach-O, ELF).
- **Why:** Xác nhận binary gắn với kiến trúc — khớp bài “compiler sinh mã cho CPU cụ thể”.

### Bài 15
- Ví dụ: (a) deploy nhầm binary cũ / thiếu thư viện động → (b) segfault do dangling pointer → (c) tick loop xử lý packet sai. Kiểm **deploy/version** trước thường rẻ hơn attach debugger ngay.

### Bài 16
- PE / Mach-O / ELF: đều là container cho code + data + thông tin nạp. Khác định dạng theo OS. Cùng vai trò: **đĩa → OS loader → process**.

</details>

## Debugging Challenge

Đọc kịch bản (chưa cần gõ code):

> Minh viết `hello.cpp`, bấm Run trong IDE. Lần trước in `Xin chao`. Hôm nay sửa thành `Xin chao, C++` nhưng màn hình vẫn ra `Xin chao`. Minh kết luận: “Compiler hỏng.”

**Nhiệm vụ của bạn:**

1. **Find:** Giả thuyết nào hợp lý hơn “compiler hỏng”?
2. **Explain:** Liên hệ binary cũ vs source mới.
3. **Fix:** Quy trình 3 bước để xác minh.
4. **Why:** Mental model nào bị gãy?
5. **Sanitizer?** Có giúp không trong case này? (Gợi ý: không — đây không phải bug memory.)

<details>
<summary>SPOILER — Debugging</summary>

1. Thường: **không rebuild**, hoặc Run trỏ nhầm target/binary khác, hoặc chạy binary trong thư mục khác.
2. Source đã đổi; process đang thực thi nội dung binary **chưa** cập nhật.
3. (1) Build sạch / build lại (2) xác nhận timestamp binary mới hơn `.cpp` (3) chạy đúng path `./hello`.
4. Nhầm “sửa source = chương trình chạy đã đổi” — quên tầng biên dịch.
5. ASan/UBSan **không** liên quan; đây là quy trình build.

</details>

## Quiz

1. Process sống ở đâu chủ yếu: đĩa hay RAM (do OS quản lý)?
2. Ai đọc `.cpp`: CPU trực tiếp hay compiler trước?
3. `return 1;` từ `main` gợi ý thành công hay thất bại theo convention?
4. Kể một lỗi compile-time và một lỗi runtime (không cần C++ sâu).
5. Vì sao curriculum này dạy “how C++ works” chứ không chỉ “gõ theo mẫu”?

## Homework

1. Viết lại bằng lời của bạn (½–1 trang) chuỗi source → process; gửi/paste để chấm nếu muốn.
2. Quan sát: mở một app bất kỳ trên Mac — đó là **process**. Thoát app — process kết thúc; file app vẫn còn trên đĩa.
3. Chuẩn bị Bài 2: mở Terminal, gõ `clang++ --version` (nếu chưa có cũng không sao — Bài 2 sẽ cài).

## What You Should Remember

- Máy chỉ chạy **mã máy**; C++ là ngôn ngữ nguồn cần **biên dịch**.
- **Binary ≠ process.** Một file, nhiều lần chạy = nhiều process.
- Sửa source mà không build lại → bạn đang chạy quá khứ.
- Phân tầng lỗi: **build** vs **runtime** vs **logic** — thói quen của kỹ sư chuyên nghiệp.
- Toàn bộ lộ trình Systems / Engine / Server sau này vẫn đứng trên mental model này.

## Next Lesson

**Bài 2 — Cài & kiểm tra toolchain** (compiler, CMake, debugger, VS Code trên Windows / macOS / Linux).

