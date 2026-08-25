# C++ Master Curriculum

Lộ trình tự học **Zero → Professional Modern C++**, chuyên sâu **Systems Programming + Game Engine + Game Server**.

Nội dung bài học bằng **tiếng Việt**. `ROADMAP.md` giữ bản tiếng Anh làm nguồn chuẩn cấu trúc (phase, skill tree, timeline).

## Mục tiêu

Không chỉ dạy cách viết C++ — dạy **C++ hoạt động thế nào** (compiler, bộ nhớ, lifetime, UB, idioms Modern C++).

## Nền tảng hỗ trợ

| Thành phần   | Quy ước                                      |
| ------------ | -------------------------------------------- |
| Hệ điều hành | **Windows**, **macOS**, **Linux** (đủ cả ba) |
| Editor       | **VS Code**                                  |
| Compiler     | `g++` / `clang++` / MSVC (`cl`) tùy OS       |
| Build        | CMake (khi project nhiều file)               |
| Debugger     | GDB / LLDB / Visual Studio debugger          |

## Cấu trúc thư mục

```
ROADMAP.md             # Lộ trình đầy đủ: phase, skill tree, assessment, capstone
curriculum/             # Bài học — mục lục: curriculum/README.md
projects/               # Mini-project & capstone — mục lục: projects/README.md
```

## Điều hướng nhanh

| Mục | Link |
|-----|------|
| **Mục lục toàn bộ phase (0–16)** | [curriculum/README.md](curriculum/README.md) |
| **Bắt đầu học — Phase 0** | [curriculum/phase00-fundamentals/README.md](curriculum/phase00-fundamentals/README.md) |
| **Projects & Capstone** | [projects/README.md](projects/README.md) |
| **Capstone outline** | [projects/capstone/README.md](projects/capstone/README.md) |

Mỗi thư mục `curriculum/phaseNN-*` có **README.md** riêng: danh sách bài kèm link file.

## Cách học

1. Mở từng file `lessonNN-*.md` theo đúng thứ tự trong `curriculum/phaseNN-*/README.md`.
2. Làm bài tập ở mục **Practice**, sau đó tự đối chiếu với mục **SPOILER — Solutions** ở cuối bài.
3. Hết phase → làm `review.md` của phase đó, tự chấm theo rubric trong file
   (xem thêm "Cách tự chấm bài tập" trong [curriculum/README.md](curriculum/README.md)).
4. Qua checkpoint (Phase 1, 8, 13, 16) mới nên sang giai đoạn tiếp theo.

## Nội dung đã có

Toàn bộ phase 0–16 đã có đủ file lesson + review trong `curriculum/`; capstone có outline sẵn tại
`projects/capstone/README.md`. **Có file không đồng nghĩa đã học xong** — vẫn học tuần tự và qua
checkpoint theo `ROADMAP.md` §8 trước khi sang phase kế.

| Phase | Thư mục | Nội dung |
|-------|---------|----------|
| 0 | `phase00-fundamentals/` | 4 lesson + review |
| 1 | `phase01-core-language/` | 13 lesson + review |
| 2 | `phase02-oop/` | 9 lesson + review |
| 3 | `phase03-memory-raii/` | 9 lesson + review |
| 4 | `phase04-stl/` | 9 lesson + review |
| 5 | `phase05-move-semantics/` | 6 lesson + review |
| 6 | `phase06-dsa/` | 15 lesson + review |
| 7 | `phase07-templates/` | 9 lesson + review |
| 8 | `phase08-modern-cpp/` | 6 lesson + review |
| 9 | `phase09-concurrency/` | 9 lesson + review |
| 10 | `phase10-networking/` | 7 lesson + review |
| 11 | `phase11-systems/` | 7 lesson + review |
| 12 | `phase12-architecture/` | 9 lesson + review |
| 13 | `phase13-performance/` | 7 lesson + review |
| 14 | `phase14-game-engine/` | 7 lesson + review |
| 15 | `phase15-game-server/` | 6 lesson + review |
| 16 | `phase16-professional/` | 5 lesson + review |
| Capstone | `projects/capstone/` | outline M01–M08 |

**Tổng:** 154 file lesson + review trong `curriculum/`, cộng 1 capstone README.

## Bắt đầu nhanh

1. Đọc `ROADMAP.md` để nắm toàn cảnh lộ trình.
2. Làm **Phase 0 Bài 2** trên đúng OS của bạn (`curriculum/phase00-fundamentals/lesson02-toolchain.md`).
3. Tiếp tục Bài 3 (`lesson03-first-program.md`) rồi đi hết Phase 0 theo thứ tự.

## Lộ trình phase (rút gọn)

```
0–1   Nền tảng + ngôn ngữ cốt lõi
2–3   OOP + Memory / RAII
4–5   STL + Move semantics
6–8   DSA + Templates + Modern C++
9–13  Concurrency, Networking, Systems, Architecture, Performance
14–15 Game Engine + Game Server
16    Professional C++
      Capstone — Mini MMORPG-style server
```

## License / ghi chú

Tài liệu học tập cá nhân / tutorial. Có thể chỉnh sửa tự do cho mục đích học.
