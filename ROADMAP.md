# C++ MASTER CURRICULUM — ROADMAP
### Zero → Professional Modern C++ Engineer, chuyên sâu Systems Programming + Game Engine + Game Server

Đây là kế hoạch tổng thể. File này cố tình ở **độ sâu roadmap** — mục tiêu từng phase, tên bài học,
cấu trúc phụ thuộc, timeline, project, tài nguyên, và assessment. Nội dung đầy đủ của từng bài học
(lý thuyết, ví dụ, bài tập, lời giải, debugging challenge) nằm trong
`curriculum/phaseNN-slug/lessonNN-slug.md` — xem `curriculum/README.md` để biết cách học.

---

## 1. Roadmap tổng quan

```
PHASE 0  — Nền tảng lập trình & Toolchain
   ↓
PHASE 1  — Nền tảng ngôn ngữ C++
   ↓
PHASE 2  — Lập trình hướng đối tượng (OOP) trong C++
   ↓
PHASE 3  — Bộ nhớ, Ownership & RAII
   ↓
PHASE 4  — Standard Template Library
   ↓
PHASE 5  — Copy/Move Semantics & Value Categories
   ↓
PHASE 6  — Cấu trúc dữ liệu & Thuật toán (tự cài từ đầu)
   ↓
PHASE 7  — Templates & Generic Programming
   ↓
PHASE 8  — Modern C++ Deep Dive (17/20/23: concepts, ranges, coroutines)
   ↓
PHASE 9  — Concurrency & Parallelism
   ↓
PHASE 10 — Networking
   ↓
PHASE 11 — Systems Programming (compilation, linking, ABI, CMake, toolchain)
   ↓
PHASE 12 — Kiến trúc phần mềm & Design Patterns
   ↓
PHASE 13 — Performance Engineering
   ↓
        ┌─────────────────────────────┐
        ↓                             ↓
PHASE 14 — Game/Engine Programming   PHASE 14b — (cùng track Phase 14,
   ↓                                    engine & server hội tụ ở dưới)
PHASE 15 — Game Server & Kiến trúc Server hiệu năng cao
   ↓
PHASE 16 — Professional C++ (code review, testing, đọc source, luyện phỏng vấn)
   ↓
CAPSTONE — Mini MMORPG-style Server
```

Phase 0–8 tuần tự và bắt buộc (Core). Phase 9–13 tuần tự (Systems). Phase 14–15 là track chuyên sâu
(Game/Engine/Server) và giả định đã xong Phase 0–13. Phase 16 và Capstone tích hợp toàn bộ.

---

## 2. Skill Tree

```
C++ CORE
├─ Syntax & Types ──────────────┐
├─ Scope / Lifetime / Storage   │
├─ Pointers & References        ├──▶ RAII ──▶ Smart Pointers ──▶ Move Semantics ──▶ Templates
├─ const-correctness             │                                                    │
└─ Functions & Control Flow ────┘                                                    │
                                                                                       ▼
OOP                                                                          GENERIC PROGRAMMING
├─ Classes/Encapsulation                                                     ├─ Function/Class templates
├─ Inheritance vs Composition                                                ├─ Specialization
└─ Runtime Polymorphism (virtual)                                            ├─ Variadic templates / folds
                                                                              ├─ Type traits / SFINAE
STL                                                                          └─ Concepts (C++20)
├─ Containers (vector/map/set/...) ──▶ Iterators ──▶ Algorithms ──▶ Ranges (C++20)
└─ (phụ thuộc: templates, value semantics, iterators)

DATA STRUCTURES & ALGORITHMS
├─ Array/List/Stack/Queue/Deque ──▶ Hash Table ──▶ Trees/Heaps ──▶ Graphs/Tries
└─ (phụ thuộc: pointers, RAII, templates cho container generic)

CONCURRENCY
Thread ─▶ Mutex/Lock ─▶ Condition Variable ─▶ Atomic ─▶ Memory Ordering ─▶ Thread Pool ─▶ Job System
(phụ thuộc: RAII, move semantics, lambdas, function objects)

NETWORKING
Sockets ─▶ TCP/UDP ─▶ Serialization ─▶ Client/Server ─▶ Async I/O ─▶ Thiết kế Game/App Protocol
(phụ thuộc: concurrency, RAII, error handling, buffers/memory)

SYSTEMS PROGRAMMING
Compilation ─▶ Linking (static/dynamic) ─▶ ABI cơ bản ─▶ CMake ─▶ Debugger/Sanitizers ─▶ Profiler
(phụ thuộc: core language; nuôi performance & architecture)

PERFORMANCE ENGINEERING
Big-O ─▶ Cache/Alignment/Padding ─▶ Data-Oriented Design (AoS/SoA) ─▶ Benchmarking ─▶ SIMD (nhập môn)
(phụ thuộc: DSA, systems programming, memory model)

GAME/ENGINE SPECIALIZATION
Game Loop ─▶ ECS ─▶ Quản lý Resource/Asset ─▶ Điểm tích hợp Rendering/Physics ─▶ Job System
(phụ thuộc: OOP+composition, DSA, performance engineering, concurrency)

GAME SERVER SPECIALIZATION
Socket Server ─▶ Threaded/Async Server ─▶ Quản lý Session/Connection ─▶ Tick Loop ─▶ Serialization/
Protocol ─▶ Client Prediction & Server Authority ─▶ Kiến trúc mở rộng (Scalable)
(phụ thuộc: networking, concurrency, DSA, performance engineering)
```

---

## 3. Đồ thị phụ thuộc (cấp độ chủ đề)

```
Variables/Types
   └─▶ Pointers & References
          └─▶ Stack vs Heap
                 └─▶ RAII
                        ├─▶ Smart Pointers (unique_ptr/shared_ptr/weak_ptr)
                        │      └─▶ Mô hình ownership (ECS resource mgmt, engine assets)
                        └─▶ Rule of 0/3/5
                               └─▶ Copy/Move Semantics (lvalue/rvalue/xvalue/prvalue)
                                      └─▶ std::move / std::forward
                                             └─▶ Templates (function/class)
                                                    ├─▶ Variadic templates / fold expressions
                                                    ├─▶ Type traits / SFINAE
                                                    └─▶ Concepts (C++20)
                                                           └─▶ Container/algorithm generic có ràng buộc

Classes & Encapsulation
   └─▶ Inheritance vs Composition
          └─▶ Runtime Polymorphism (virtual dispatch)
                 └─▶ Design Patterns (Strategy/Observer/Factory/...)
                        └─▶ Kiến trúc phần mềm (layered/ECS/service-oriented)

Iterators (cần: pointers, templates)
   └─▶ STL Containers
          └─▶ STL Algorithms
                 └─▶ Ranges & Views (C++20)

Lambdas & Function Objects (cần: closures, templates)
   └─▶ std::function / callbacks
          └─▶ Thread entry points / task queues
                 └─▶ Thread Pool / Job System

Threads (cần: RAII, lambdas)
   └─▶ Mutex/Lock/Condition Variable
          └─▶ Atomics & Memory Ordering
                 └─▶ Nhập môn Lock-free
                        └─▶ Thread Pool
                               └─▶ Async Networking / Job Systems

Sockets (cần: RAII, buffers, error handling)
   └─▶ TCP/UDP client-server
          └─▶ Serialization (cần: templates, type traits)
                 └─▶ Thiết kế protocol
                        └─▶ Tick loop Game Server (cần: concurrency, DSA, perf)

Compilation/Linking (cần: core language)
   └─▶ CMake
          └─▶ Project nhiều module
                 └─▶ Testing/Sanitizers/Profiling
                        └─▶ Performance Engineering
                               └─▶ Chuyên sâu Game Engine / Game Server
```

---

## 4. Các phương án timeline

Ba track theo ngân sách thời gian mỗi ngày; cả ba đều tới cùng đích, chỉ khác tốc độ.

| Track | Ngân sách/ngày | Kế hoạch 3 tháng | Kế hoạch 6 tháng | Kế hoạch 12 tháng |
|---|---|---|---|---|
| **A** | ~1h/ngày | Chỉ Phase 0–4 (Core đến STL) | Phase 0–8 (đến Modern C++) | Toàn bộ curriculum + Capstone |
| **B** | ~2h/ngày | Phase 0–6 (đến DSA) | Phase 0–11 (đến Systems Programming) | Toàn bộ curriculum + Capstone + đọc source |
| **C** | ~3h+/ngày | Phase 0–9 (đến Concurrency) | Toàn bộ curriculum đến Phase 15 + bắt đầu Capstone | Toàn bộ curriculum + Capstone + luyện phỏng vấn + độ sâu mức đóng góp OSS |

### Lịch tham khảo 12 tháng (nhịp Track B, có thể điều chỉnh)

| Tháng | Phase |
|---|---|
| 1 | Phase 0–1 (Nền tảng, Ngôn ngữ cốt lõi) |
| 2 | Phase 2–3 (OOP, Memory/RAII) |
| 3 | Phase 4–5 (STL, Copy/Move) |
| 4 | Phase 6 (DSA) |
| 5 | Phase 7–8 (Templates, Modern C++ deep dive) |
| 6 | Phase 9 (Concurrency) |
| 7 | Phase 10–11 (Networking, Systems Programming) |
| 8 | Phase 12–13 (Architecture, Performance) |
| 9 | Phase 14 (Chuyên sâu Game/Engine) |
| 10 | Phase 15 (Chuyên sâu Game Server) |
| 11 | Phase 16 (Professional C++, luyện phỏng vấn, đọc source) |
| 12 | Capstone (Mini MMORPG-style server) |

Các tuần ôn tập/checkpoint đã được tính vào thời lượng ước tính của từng phase ở mục §5 bên dưới,
không liệt kê thành dòng lịch riêng.

---

## 5. Chi tiết từng Phase

Mỗi phase liệt kê: mục tiêu, điều kiện tiên quyết, thời lượng ước tính (nhịp Track B), độ khó, và
tên các bài học. Nội dung đầy đủ từng bài nằm trong `curriculum/phaseNN-slug/`.

### PHASE 0 — Nền tảng lập trình & Toolchain
**Mục tiêu:** có mental model đúng về "chương trình là gì" và một toolchain cross-platform chạy
được (Windows, macOS, hoặc Linux) trước khi động vào cú pháp C++. **Điều kiện tiên quyết:** không.
**Thời lượng:** 3–5 ngày. **Độ khó:** ★☆☆☆☆.
**Kết quả:** compile/chạy/debug được một chương trình C++ đơn giản từ terminal và VS Code trên
đúng OS của bạn.

Bài học:
1. Chương trình máy tính thực chất là gì (source → compiler → binary → OS process, ở mức khái niệm)
2. Cài & kiểm tra toolchain (compiler, CMake, debugger, VS Code — Windows / macOS / Linux)
3. Chương trình đầu tiên: `main`, compile, chạy, exit code
4. Editor, terminal, và đọc lỗi compiler như một kỹ sư chuyên nghiệp

### PHASE 1 — Nền tảng ngôn ngữ C++
**Mục tiêu:** hiểu vững types, biến, bộ nhớ cơ bản, control flow, và function — giải thích qua cơ
chế compiler/bộ nhớ, không phải "chỉ là cú pháp". **Điều kiện tiên quyết:** Phase 0.
**Thời lượng:** 3 tuần. **Độ khó:** ★★☆☆☆. **Kết quả:** viết được chương trình nhỏ đúng, idiomatic
(chưa có class) và giải thích được từng dòng xảy ra gì về mặt bộ nhớ.

Bài học:
1. Biến, kiểu, declaration vs definition vs initialization vs assignment
2. Kiểu cơ bản, `sizeof`, biểu diễn số nguyên/số thực, overflow
3. `const` và `constexpr` correctness ngay từ đầu
4. Scope, storage duration (automatic/static/thread/dynamic), và lifetime
5. Stack vs heap — mental model và `new`/`delete` đầu tiên (rồi sau đó vì sao ta sẽ ngừng dùng)
6. Mảng, C-string vs `std::string`
7. Pointer: là gì, pointer arithmetic, `nullptr`
8. Reference vs pointer — khi nào dùng cái nào
9. Control flow (`if`/`switch`/loop) kiểu Modern C++ (preview `if constexpr`, range-based for)
10. Function: tham số (by value/ref/const ref), giá trị trả về, overloading
11. `auto`, cơ bản về type deduction, và khi nào *không* nên dùng `auto`
12. Namespace, header, translation unit, One Definition Rule
13. Nền tảng error handling: exception vs error code (nhập môn)
14. **Ôn tập + Checkpoint:** Beginner Checkpoint (xem §8)

### PHASE 2 — Lập trình hướng đối tượng trong C++
**Mục tiêu:** class như công cụ để encapsulation và giữ invariant, không chỉ là "struct có
function"; hiểu khi nào inheritance là (và không phải là) công cụ đúng.
**Điều kiện tiên quyết:** Phase 1. **Thời lượng:** 3 tuần. **Độ khó:** ★★☆☆☆.
**Kết quả:** thiết kế đúng các class hierarchy nhỏ, mặc định dùng composition, dùng virtual dispatch
có chủ đích.

Bài học:
1. Class & object: member data, member function, `this`
2. Constructor, destructor, initialization list, delegating constructor
3. Encapsulation & invariant — thiết kế interface đúng
4. Operator overloading (equality, streaming, arithmetic) — khi nào có ích, khi nào hại
5. Cơ chế inheritance (public/protected/private, virtual function, vtable ở mức khái niệm)
6. Abstract class & interface trong C++
7. Composition vs Inheritance — khung ra quyết định, "ưu tiên composition"
8. Runtime polymorphism vs compile-time polymorphism (templates) — so sánh đầu tiên
9. Member `static`, friend function (và vì sao tránh lạm dụng friend)
10. **Ôn tập + Checkpoint**

### PHASE 3 — Bộ nhớ, Ownership & RAII
**Mục tiêu:** mental model quan trọng nhất của C++ — resource lifetime gắn với object lifetime.
**Điều kiện tiên quyết:** Phase 2. **Thời lượng:** 2–3 tuần. **Độ khó:** ★★★☆☆.
**Kết quả:** không bao giờ tự tay ghép cặp `new`/`delete`; lập luận về ownership một cách tường
minh; dự đoán được bug memory-safety chỉ bằng cách đọc code.

Bài học:
1. RAII: ý tưởng cốt lõi, và vì sao C++ không có garbage collector
2. Rule of 0 (vì sao nên là mặc định của bạn)
3. Rule of 3 và Rule of 5 (khi RAII wrapping chưa đủ)
4. `std::unique_ptr` — ownership độc quyền
5. `std::shared_ptr` / `std::weak_ptr` — ownership chia sẻ, cycle, khi nào nên tránh
6. Dangling pointer, use-after-free, double-free, memory leak (tập trung chẩn đoán)
7. Bài tập layout bộ nhớ stack/heap (kiểu predict-the-output)
8. Alignment & padding — vì sao `sizeof(struct)` không phải tổng size các member
9. AddressSanitizer / UndefinedBehaviorSanitizer như công cụ dùng hàng ngày
10. **Ôn tập + Checkpoint** — kèm bộ Memory Exercises riêng

### PHASE 4 — Standard Template Library
**Mục tiêu:** ngừng tự cài lại data structure cho code hàng ngày; biết *dùng container/algorithm
nào* và *vì sao*, kể cả Big-O và quy tắc iterator-invalidation.
**Điều kiện tiên quyết:** Phase 3 (RAII), có nhận biết cơ bản về templates (giới thiệu ở đây, đào
sâu ở Phase 7). **Thời lượng:** 3 tuần. **Độ khó:** ★★★☆☆.
**Kết quả:** chọn đúng container/algorithm cho bài toán và giải thích được qua complexity và hành
vi bộ nhớ.

Bài học:
1. Iterator: khái niệm, phân loại, iterator vs pointer, quy tắc invalidation
2. Cơ chế bên trong `std::vector` (chiến lược tăng trưởng, amortized cost, invalidation)
3. `std::array`, `std::deque`, `std::list`, `std::forward_list` — đánh đổi
4. Container liên kết: `map`/`set` (dựa cây) vs `unordered_map`/`unordered_set` (dựa hash)
5. Container adaptor: `stack`, `queue`, `priority_queue`
6. Algorithm cốt lõi: `sort`, `find`/`find_if`, `transform`, `accumulate`, `copy`, idiom `remove`/erase
7. Họ binary search: `lower_bound`, `upper_bound`, `binary_search`
8. Đào sâu `std::string` và `std::string_view`
9. Ranges & views (C++20): `filter`, `transform`, `take`, `drop`, pipeline
10. **Ôn tập + Checkpoint**

### PHASE 5 — Copy/Move Semantics & Value Categories
**Mục tiêu:** giải mã lvalue/rvalue/xvalue/prvalue và move semantics — mảng mà ngay cả người dùng
C++ lâu năm cũng thường chỉ hiểu nửa vời.
**Điều kiện tiên quyết:** Phase 3 (Rule of 3/5). **Thời lượng:** 2 tuần. **Độ khó:** ★★★★☆.
**Kết quả:** implement đúng các type có move, dùng `std::move`/`std::forward` chính xác, lập luận
được khi nào xảy ra copy vs move.

Bài học:
1. Value category giải thích qua mental model (lvalue/rvalue/xvalue/prvalue/glvalue)
2. Copy constructor & copy assignment — cơ chế và bẫy
3. Move constructor & move assignment — cơ chế và khi nào compiler tự sinh/xoá chúng
4. `std::move` — nó thực sự làm gì (một cast, không phải move) và các cách dùng sai
5. Perfect forwarding & `std::forward` (bắc cầu sang templates ở Phase 7)
6. Bài tập visualize object-lifetime (trace copy/move qua một call chain)
7. **Ôn tập + Checkpoint**

### PHASE 6 — Cấu trúc dữ liệu & Thuật toán (tự cài từ đầu)
**Mục tiêu:** tự implement các cấu trúc mà STL giấu đi, và xây năng lực thuật toán.
**Điều kiện tiên quyết:** Phase 1–5 (pointer, RAII, nhập môn templates, move semantics).
**Thời lượng:** 5–6 tuần. **Độ khó:** ★★★★☆.
**Kết quả:** tự cài từng cấu trúc với đúng complexity, map nó với STL tương đương, và giải được các
bài kiểu phỏng vấn chuẩn.

Bài học (mỗi bài theo: khái niệm → visualize → tự cài → STL tương đương → complexity → use case →
lỗi thường gặp → bài tập):
1. Ký hiệu Big-O và phân tích complexity
2. Mảng động (tự cài `vector` của riêng bạn)
3. Danh sách liên kết đơn/đôi
4. Stack & Queue (dựa mảng và dựa list)
5. Cài đặt Deque
6. Hash table (tự cài `unordered_map`) — hashing, va chạm, load factor
7. Binary Search Tree
8. Cây cân bằng (AVL/Red-Black) ở mức khái niệm; khi nào STL dùng chúng
9. Heap & Priority Queue (tự cài)
10. Biểu diễn đồ thị (adjacency list/matrix)
11. Thuật toán đồ thị: BFS/DFS, Dijkstra, topological sort
12. Trie
13. Thuật toán sắp xếp (quicksort/mergesort/heapsort) và vì sao `std::sort` thường tốt hơn
14. Đệ quy & backtracking
15. Nền tảng dynamic programming
16. **Ôn tập + Checkpoint** — kèm bộ coding-challenge có tính giờ

### PHASE 7 — Templates & Generic Programming
**Mục tiêu:** viết code generic tái sử dụng được, type-safe; đọc code thư viện dùng nhiều template
mà không sợ.
**Điều kiện tiên quyết:** Phase 5 (value categories), Phase 4 (dùng STL). **Thời lượng:** 3 tuần.
**Độ khó:** ★★★★☆. **Kết quả:** viết được function/class template, hiểu specialization, variadics,
type traits, và đủ SFINAE/concepts để đọc header thư viện hiện đại.

Bài học:
1. Function template — deduction, explicit instantiation
2. Class template
3. Template specialization & partial specialization
4. Variadic template & parameter pack
5. Fold expression (C++17)
6. Type traits (`<type_traits>`) và vì sao chúng quan trọng
7. SFINAE — đủ để đọc code generic legacy
8. Concepts (C++20) — thay SFINAE bằng ràng buộc dễ đọc
9. Perfect forwarding trong factory function generic (nối lại Phase 5)
10. **Ôn tập + Checkpoint**

### PHASE 8 — Modern C++ Deep Dive (17/20/23)
**Mục tiêu:** củng cố bộ công cụ "idiom hiện đại" và xem trước các tính năng hướng tương lai.
**Điều kiện tiên quyết:** Phase 1–7. **Thời lượng:** 2 tuần. **Độ khó:** ★★★☆☆.
**Kết quả:** đọc/viết thoải mái các codebase hiện đại (kiểu C++20).

Bài học:
1. `enum class`, structured bindings, `if`/`switch` kèm init-statement
2. Đào sâu lambda: capture, generic lambda, `mutable`, lưu trong `std::function`
3. `constexpr`/`consteval`/`constinit` — phổ tính toán tại thời điểm compile
4. Kết hợp lại Concepts & Ranges
5. Modules — giải quyết vấn đề gì, độ chín của ecosystem hiện tại (chỉ mức thực dụng)
6. Coroutine — giải quyết vấn đề gì, một ví dụ generator tối giản (chỉ mức thực dụng)
7. **Ôn tập + Checkpoint** → cổng **Intermediate Checkpoint** (xem §8)

### PHASE 9 — Concurrency & Parallelism
**Mục tiêu:** viết C++ đa luồng đúng và lập luận tường minh về data race/deadlock.
**Điều kiện tiên quyết:** Phase 3 (RAII), Phase 5 (move semantics), Phase 8 (lambda).
**Thời lượng:** 4 tuần. **Độ khó:** ★★★★★.
**Kết quả:** tự xây thread pool, chẩn đoán được race condition/deadlock, dùng atomic đúng cho các
trường hợp đơn giản.

Bài học:
1. Thread: tạo, join, detach; vì sao raw thread khó quản lý
2. Mutex & lock guard (`std::mutex`, `lock_guard`, `unique_lock`, `scoped_lock`)
3. Condition variable — pattern producer/consumer
4. Atomic — dùng cơ bản, khi nào mutex vẫn là công cụ đúng
5. Memory ordering — đủ để không gây nguy hiểm (`memory_order_relaxed/acquire/release`)
6. `std::future`/`std::promise`/`std::async`
7. Race condition & deadlock — bài tập chẩn đoán, ThreadSanitizer
8. Tự cài thread pool từ đầu
9. Thiết kế job system (nối sang Phase 14/15)
10. **Ôn tập + Checkpoint**

### PHASE 10 — Networking
**Mục tiêu:** xây hệ thống client/server từ raw socket lên tới server đa client threaded/async.
**Điều kiện tiên quyết:** Phase 9 (concurrency), Phase 3 (RAII cho lifetime của socket).
**Thời lượng:** 3 tuần. **Độ khó:** ★★★★☆.
**Kết quả:** xây được TCP server đa client chạy được với wire protocol xác định rõ.

Bài học:
1. Nền tảng networking: TCP vs UDP, socket, byte order
2. TCP echo server/client đơn client tối giản
3. Chiến lược serialization (binary framing thủ công vs text protocol)
4. Server đa client (kiểu select/poll hoặc one-thread-per-client)
5. Threaded server dùng thread pool ở Phase 9
6. Vòng đời connection: heartbeat, timeout, reconnection
7. Nhập môn mô hình async I/O (khái niệm; ví dụ `asio` trừu tượng hoá cái gì)
8. **Ôn tập + Checkpoint**

### PHASE 11 — Systems Programming
**Mục tiêu:** hiểu chuyện gì xảy ra giữa "source code" và "process đang chạy," và làm chủ một
toolchain build/debug/profile thật.
**Điều kiện tiên quyết:** Phase 1 (core language). Có thể học song song các phase sau khi xong
Phase 1, nhưng xếp ở đây để CMake sẵn sàng cho project ở Phase 9–10.
**Thời lượng:** 2–3 tuần. **Độ khó:** ★★★☆☆.
**Kết quả:** cấu trúc được project nhiều file bằng CMake, debug bằng LLDB, và dùng sanitizer/static
analysis như thói quen hàng ngày.

Bài học:
1. Pipeline biên dịch: preprocessor → compiler → assembler → linker
2. Static vs dynamic library, executable, symbol
3. CMake: single file → multi-file → library → executable → test → install
4. Debug bằng LLDB (breakpoint, stepping, xem bộ nhớ)
5. Sanitizer (Address/UB/Thread) và ghi chú về Valgrind cho tính portable
6. `clang-tidy` / `clang-format` và static analysis trong workflow kiểu CI
7. Unit testing (Catch2 hoặc GoogleTest) và benchmark harness cơ bản
8. **Ôn tập + Checkpoint**

### PHASE 12 — Kiến trúc phần mềm & Design Patterns
**Mục tiêu:** cấu trúc hệ thống không tầm thường; biết pattern kiểu GoF nào vẫn đáng dùng trong
C++ và pattern nào là anti-pattern trong ngôn ngữ này.
**Điều kiện tiên quyết:** Phase 2 (OOP), Phase 7 (templates cho pattern kiểu policy-based).
**Thời lượng:** 2–3 tuần. **Độ khó:** ★★★★☆.

Bài học (mỗi bài: vấn đề → giải pháp tệ → pattern → cài đặt trong C++ → đánh đổi → khi nào KHÔNG dùng):
1. Factory & Abstract Factory
2. Builder
3. Singleton — và vì sao nên nghi ngờ nó trong C++
4. Observer
5. Strategy & Command
6. State
7. Adapter & Decorator
8. Visitor
9. Kiến trúc layered vs kiến trúc kiểu ECS (bắc cầu sang Phase 14)
10. **Ôn tập + Checkpoint**

### PHASE 13 — Performance Engineering
**Mục tiêu:** chuyển từ "đúng" sang "nhanh," bằng kỷ luật đo lường, không đoán mò.
**Điều kiện tiên quyết:** Phase 6 (DSA), Phase 11 (công cụ profiler).
**Thời lượng:** 2–3 tuần. **Độ khó:** ★★★★★.

Bài học:
1. Lập luận về chi phí: chi phí allocation, Big-O trong thực tế vs hằng số ẩn
2. Cơ bản CPU cache, cache locality, false sharing
3. Data-oriented design: Array-of-Structures vs Structure-of-Arrays
4. Branch prediction — là gì, cách viết code thân thiện với branch
5. Kỷ luật benchmarking (tránh kết luận sai từ benchmark tệ)
6. Quy trình profiling (sampling profiler: công cụ nền tảng trên Windows / macOS / Linux)
7. SIMD — nhập môn khái niệm, khi nào compiler đã tự vector hoá cho bạn
8. **Ôn tập + Checkpoint** → cổng **Advanced Checkpoint**

### PHASE 14 — Game/Engine Programming
**Mục tiêu:** áp dụng mọi thứ đã học vào bài toán kiểu engine: game loop, ECS, ownership resource,
điểm tích hợp cho rendering/physics.
**Điều kiện tiên quyết:** Phase 1–13. **Thời lượng:** 3–4 tuần. **Độ khó:** ★★★★☆.

Bài học:
1. Kiến trúc game loop (fixed vs variable timestep)
2. Entity-Component-System: vì sao OOP inheritance sụp đổ với game object
3. Tự xây một ECS tối giản từ đầu
4. Quản lý & ownership resource/asset (nối lại smart pointer ở Phase 3)
5. Hệ thống scene/entity, spatial partitioning ở mức khái niệm
6. Rendering/physics engine gắn vào đâu (ranh giới tích hợp, không phải nội bộ engine)
7. Job system cho công việc engine (nối lại Phase 9)
8. **Ôn tập + Checkpoint**

### PHASE 15 — Game Server & Kiến trúc Server hiệu năng cao
**Mục tiêu:** chuyên sâu hoá nền tảng networking/concurrency hướng tới thiết kế server multiplayer
authoritative.
**Điều kiện tiên quyết:** Phase 9 (concurrency), Phase 10 (networking), Phase 14 (ECS/game loop).
**Thời lượng:** 3–4 tuần. **Độ khó:** ★★★★★.

Bài học:
1. Tick loop server & mô phỏng authoritative
2. Quản lý session/connection ở quy mô lớn
3. Thiết kế serialization/protocol cho game state
4. Client prediction & server reconciliation (khái niệm + cài đặt tối giản)
5. Pattern mở rộng quy mô: sharding, worker pool, phân tải (khái niệm)
6. Điểm chạm persistence layer (database gắn vào đâu, không đi sâu kỹ thuật DB)
7. **Ôn tập + Checkpoint**

### PHASE 16 — Professional C++
**Mục tiêu:** các meta-skill phân biệt "biết ngôn ngữ" với "kỹ sư chuyên nghiệp": đọc codebase lạ,
kỷ luật code review, và độ trôi chảy ở mức phỏng vấn.
**Điều kiện tiên quyết:** Tất cả phase trước. **Thời lượng:** 2–3 tuần. **Độ khó:** ★★★★☆.

Bài học:
1. Coding standards & thiết kế API cho team (đặt tên, header, tài liệu ownership)
2. Danh mục anti-pattern kèm code (xem thêm checkpoint ở §8)
3. Đọc C++ mã nguồn mở (fmt, spdlog, Catch2, EnTT, asio — workflow build → entry point → trace →
   sửa → debug)
4. Mock interview: Core/Memory/STL/OOP/Templates/Move/Concurrency/Performance/Architecture
5. Mock interview: track Game/Server (game loop, ECS, object/memory pool, job system, networking,
   tick rate, client prediction, server authority, khả năng mở rộng)
6. **Professional Checkpoint** (cổng cuối trước Capstone)

---

## 6. Roadmap Project

Mini-project mở khoá dần; mỗi project được giao khi phase điều kiện tiên quyết đã xong.

| # | Project | Mở khoá sau Phase | Bài tập rèn |
|---|---|---|---|
| 01 | CLI Calculator | 1 | parsing, control flow, function |
| 02 | Text Adventure Game | 2 | class, inheritance vs composition |
| 03 | File Manager | 3 | RAII, filesystem, smart pointer |
| 04 | Logger library | 3–4 | RAII, STL container, formatting |
| 05 | Configuration System | 4–5 | STL, parsing, value semantics |
| 06 | Custom Container (giống `vector`) | 6–7 | templates, iterator, Rule of 5 |
| 07 | Memory Pool Allocator | 6, 13 | memory layout, alignment, performance |
| 08 | Thread Pool | 9 | concurrency primitives |
| 09 | TCP Chat Server (đa client) | 10 | socket, threading |
| 10 | HTTP Server (tối giản) | 10–11 | parsing protocol, architecture |
| 11 | Mini ECS | 12, 14 | architecture, data-oriented design |
| 12 | Mini Game Engine (loop + ECS + resource) | 14 | tích hợp 6–11 |
| 13 | Mini Game Server (tick loop + session) | 15 | tích hợp 8–10, 14 |
| 14 | Benchmark Suite (so sánh DS tự cài vs STL) | 6, 13 | kỷ luật đo lường |
| 15 | Source-Reading Report (chọn 1 project OSS) | 16 | đọc code lạ |

Mỗi project đi theo từng milestone; xem `projects/README.md`.

---

## 7. Roadmap Tài nguyên

### Miễn phí (luôn cập nhật, ưu tiên dùng làm tham khảo chính)
- **cppreference.com** — tham khảo chuẩn về ngôn ngữ/thư viện, dùng xuyên suốt mọi phase.
- **C++ Core Guidelines** (isocpp.github.io/CppCoreGuidelines) — lý do đằng sau best-practice, bắt
  đầu đọc lướt từ Phase 3 trở đi (phần RAII/ownership), quay lại ở Phase 12/16.
- **Tài liệu CMake** (cmake.org/cmake/help/latest) — Phase 11.
- **Tài liệu LLVM/Clang** — Phase 11 (sanitizer, clang-tidy).
- **Compiler Explorer** (godbolt.org) — dùng từ Phase 1 trở đi để xem code compile ra gì; rất hữu
  ích cho Phase 5 (move semantics) và Phase 13 (performance).

### Sách, theo mức độ sẵn sàng của từng phase
| Mức | Sách | Đọc khi | Ghi chú |
|---|---|---|---|
| Beginner | *A Tour of C++* (Stroustrup) | Phase 1–2 | Đọc hết từ đầu đến cuối; sách ngắn và ưu tiên modern-first. |
| Beginner→Intermediate | *Effective Modern C++* (Meyers) | Phase 5–8 | Đọc hết — đây *chính là* kinh thánh move-semantics/templates của curriculum này. |
| Intermediate | *C++ Templates: The Complete Guide* (Vandevoorde/Josuttis/Gregor) | Phase 7 | Đọc các chương cốt lõi; bỏ qua phụ lục metaprogramming sâu đến Phase 16. |
| Intermediate | *C++ Concurrency in Action* (Williams) | Phase 9 | Đọc trọn vẹn; đây là tài liệu concurrency tốt nhất hiện có. |
| Advanced | *C++ Software Design* (Klaus Iglberger) | Phase 12 | Đọc trọn vẹn — góc nhìn hiện đại về pattern so với sách GoF kinh điển. |
| Advanced | *Game Engine Architecture* (Gregory) | Phase 14 | Đọc các chương hệ thống liên quan tới hướng bạn quan tâm (chương rendering/physics là tuỳ chọn, không bắt buộc). |
| Advanced | *Game Programming Patterns* (Nystrom, miễn phí online) | Phase 12/14 | Đọc trọn vẹn — ngắn, miễn phí, áp dụng trực tiếp được. |
| Tham khảo (tra cứu, không cần đọc hết) | *The C++ Programming Language* (Stroustrup, bản in lần 4) | Phase 16+ | Dùng để tra cứu case đặc biệt, không phải sách đọc đầu tiên. |

Không dùng sách tiền-C++11 cũ (ví dụ các bản "Thinking in C++" cũ) làm tài liệu chính — chúng dạy
các pattern mà curriculum này cố tình tránh (idiom `new`/`delete` thủ công, không dạy RAII-first).

---

## 8. Roadmap Assessment

Bốn checkpoint có gate. Mỗi checkpoint kết hợp câu hỏi lý thuyết, đọc/viết code, debugging, thuật
toán, và (từ Intermediate trở lên) câu hỏi architecture/performance.

```
BEGINNER CHECKPOINT       — sau Phase 1
INTERMEDIATE CHECKPOINT   — sau Phase 8
ADVANCED CHECKPOINT       — sau Phase 13
PROFESSIONAL CHECKPOINT   — sau Phase 16 (mở cổng vào Capstone)
```

Rubric chấm điểm áp dụng cho mọi checkpoint và mọi review cấp phase:

```
90–100% → Tiếp tục sang phase kế
75–89%  → Ôn lại các chủ đề yếu bị đánh dấu, rồi tiếp tục
60–74%  → Học lại module trước khi tiếp tục
<60%    → Lặp lại toàn bộ phase
```

Không nên sang phase mới nếu chưa đạt ngưỡng "Ôn lại chủ đề yếu" — tự kỷ luật bằng final test trong
`review.md` của từng phase, không chỉ chờ tới 4 checkpoint lớn.

---

## 9. Roadmap Capstone — Mini MMORPG-style Server

Tích hợp: Modern C++, CMake, STL, DSA, Quản lý bộ nhớ, Networking, Multithreading, Serialization,
Logging, một điểm chạm persistence, Testing, Profiling, Architecture.

Điều kiện tiên quyết: hoàn thành Phase 16 (đã pass Professional Checkpoint).

Milestone (chỉ nêu mục tiêu — architecture/tasks/test sẽ triển khai chi tiết khi thực sự bắt đầu
làm từng milestone):

1. **Milestone 01 — Project Skeleton:** layout CMake nhiều module, logging, config, test harness đã nối dây.
2. **Milestone 02 — Core Data Model:** entity/component (ECS-lite) cho player/NPC/world object.
3. **Milestone 03 — Networking Layer:** TCP server nhận nhiều kết nối client đã xác thực.
4. **Milestone 04 — Protocol & Serialization:** wire protocol xác định rõ cho message client↔server.
5. **Milestone 05 — Tick Loop & Authoritative Simulation:** world update fixed-timestep, chạy bằng thread pool/job system.
6. **Milestone 06 — Session & World State Management:** player join/leave, broadcast world state, interest management (cơ bản).
7. **Milestone 07 — Persistence Touchpoint:** save/load đơn giản cho player state (file-based hoặc embedded DB — bản thân kỹ thuật DB nằm ngoài phạm vi).
8. **Milestone 08 — Performance Pass:** profile tick loop và đường networking, áp dụng fix data-oriented dựa trên đo lường (không đoán).
9. **Milestone 09 — Hardening:** sạch sanitizer, test cho hệ thống lõi, stress test với nhiều client giả lập.
10. **Milestone 10 — Extension:** chọn một trong: client prediction, matchmaking cơ bản, prototype sharding ngang — rồi implement.

Bắt đầu tại `projects/capstone/README.md` khi sẵn sàng; đi qua từng milestone theo thứ tự, không
phải một codebase hoàn chỉnh dump sẵn.

---

## Bước tiếp theo

Roadmap này cố tình chỉ ở độ sâu tổng quan. Để bắt đầu học thực sự:

- `curriculum/phase00-fundamentals/lesson01-what-is-a-program.md` — bắt đầu Phase 0, Bài 1.
- `curriculum/phaseNN-slug/review.md` — bộ ôn tập/quiz cho một phase đã hoàn thành.
- `projects/README.md` / `projects/capstone/README.md` — milestone của mini-project hoặc capstone.
