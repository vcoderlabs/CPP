# Curriculum — Mục lục

Lộ trình **Zero → Professional Modern C++** (tiếng Việt). Học **tuần tự** theo phase.

| Phase | Thư mục | Bài | Mô tả ngắn |
|-------|---------|-----|------------|
| **0** | [phase00-fundamentals](phase00-fundamentals/README.md) | 4 + review | Nền tảng lập trình & Toolchain |
| **1** | [phase01-core-language](phase01-core-language/README.md) | 13 + review | Nền tảng ngôn ngữ C++ |
| **2** | [phase02-oop](phase02-oop/README.md) | 9 + review | Lập trình hướng đối tượng |
| **3** | [phase03-memory-raii](phase03-memory-raii/README.md) | 9 + review | Bộ nhớ, Ownership & RAII |
| **4** | [phase04-stl](phase04-stl/README.md) | 9 + review | Standard Template Library (STL) |
| **5** | [phase05-move-semantics](phase05-move-semantics/README.md) | 6 + review | Copy/Move & Value Categories |
| **6** | [phase06-dsa](phase06-dsa/README.md) | 15 + review | Cấu trúc dữ liệu & Thuật toán |
| **7** | [phase07-templates](phase07-templates/README.md) | 9 + review | Templates & Generic Programming |
| **8** | [phase08-modern-cpp](phase08-modern-cpp/README.md) | 6 + review | Modern C++ Deep Dive |
| **9** | [phase09-concurrency](phase09-concurrency/README.md) | 9 + review | Đa luồng & Song song |
| **10** | [phase10-networking](phase10-networking/README.md) | 7 + review | Mạng máy tính |
| **11** | [phase11-systems](phase11-systems/README.md) | 7 + review | Systems Programming |
| **12** | [phase12-architecture](phase12-architecture/README.md) | 9 + review | Kiến trúc & Design Patterns |
| **13** | [phase13-performance](phase13-performance/README.md) | 7 + review | Performance Engineering |
| **14** | [phase14-game-engine](phase14-game-engine/README.md) | 7 + review | Game Engine Programming |
| **15** | [phase15-game-server](phase15-game-server/README.md) | 6 + review | Game Server Architecture |
| **16** | [phase16-professional](phase16-professional/README.md) | 5 + review | Professional C++ |

## Checkpoint quan trọng

| Phase | Gate |
|-------|------|
| 1 | Beginner Checkpoint |
| 8 | Intermediate Checkpoint |
| 13 | Advanced Checkpoint |
| 16 | Professional Checkpoint → Capstone |

## Liên kết

- [README gốc](../README.md)
- [ROADMAP](../ROADMAP.md)
- [Projects](../projects/README.md)

## Cách tự học

1. Mở `README.md` của phase hiện tại, học lần lượt từng bài theo đúng thứ tự trong bảng.
2. Mỗi bài có bài tập ở mục **Practice** — tự làm trước, sau đó mới mở mục **SPOILER —
   Solutions** ở cuối bài để đối chiếu (đáp án được cố tình đặt cuối file, không đọc trước).
3. Hết phase → làm `review.md` của phase đó (20 câu lý thuyết, 10 bài coding, 5 bài debugging,
   3 bài challenge, 1 final test) rồi tự chấm theo rubric ghi trong file trước khi sang phase kế.
4. Checkpoint quan trọng (bảng trên) là mốc nên dừng lại ôn kỹ trước khi đi tiếp, không bắt buộc
   phải đạt điểm tuyệt đối mới được học tiếp.

## Cấu trúc một bài học

Mỗi file `lessonNN-slug.md` theo cùng một khung để dễ theo dõi:

```
Learning Objectives → Prerequisites → Concept → Mental Model → Syntax
→ Example 1 (Beginner) → Example 2 (Real World) → Example 3 (Common Mistake)
→ Example 4 (Professional) → Common Mistakes → Deep Dive → Practice (5 mức độ)
→ SPOILER — Solutions → Debugging Challenge → Quiz → Homework
→ What You Should Remember → Next Lesson
```

## Cách tự chấm bài tập

Khi làm xong 1 bài tập, tự chấm theo rubric 100 điểm dưới đây (đối chiếu với phần SPOILER —
Solutions của bài đó để biết đáp án/hướng giải đúng):

```
Correctness       / 30   — chạy đúng hành vi kỳ vọng chưa?
Understanding     / 20   — có hiểu compiler/bộ nhớ/lifetime đứng sau đoạn code không?
Code Quality      / 15   — dễ đọc, đặt tên rõ, không lặp code thừa
Modern C++        / 15   — dùng đúng idiom hiện đại (RAII, smart pointer, range-for, ...)
Performance       / 10   — không có chi phí thừa rõ ràng (copy thừa, allocation thừa)
Memory Safety     / 10   — không leak, không dangling pointer/reference, không UB
---------------------
Total             /100
```
