# Bài 7 — Intro Async I/O: Asio Conceptual

> Phase 10 · Networking · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu **async I/O model**: không block thread trên `recv` — completion callback / coroutine.
2. So sánh **blocking + poll + thread pool** (Bài 4–5) với **proactor** pattern (Asio, IOCP).
3. Nắm khái niệm **`io_context` / event loop**, **`async_read` / `async_write`**, **strand**.
4. Đọc pseudo-code Asio map sang mental model Phase 10 (RAII socket → `ip::tcp::socket`).
5. Biết khi nào **nên** adopt Boost.Asio / standalone Asio vs raw sockets.

## Điều kiện tiên quyết

- Bài 10.1–10.6: full blocking server path.
- Phase 9: thread pool, futures preview.
- Phase 8 (optional): coroutines preview — `co_await` với Asio C++20.

## Khái niệm

### Reactor vs Proactor

| Pattern | Ai đọc data? | Ví dụ |
|---------|--------------|-------|
| **Reactor** | App gọi `recv` khi fd readable | `poll` + non-blocking recv |
| **Proactor** | OS/runtime đọc xong → callback | Windows IOCP, Asio `async_read` |

Asio trên Windows dùng **IOCP**; Linux thường **epoll** reactor simulate proactor.

### Blocking path vs Async path

**Blocking (Bài 2–5):**
```
thread ──recv (block)──▶ process ──send (block)──▶ recv ...
```

**Async (Asio):**
```
thread ──io_context.run()──▶ dispatch handlers
         ▲                      │
         └── async_read completes ─┘ (callback/co_await)
```

Một thread có thể **nhiều connection** nếu không block trong handler.

## Mental Model

```
┌─────────────────────────────────────────┐
│            io_context (event loop)       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │ socket A│ │ socket B│ │ timer   │   │
│  │ async_  │ │ async_  │ │ async_  │   │
│  │ read    │ │ write   │ │ wait    │   │
│  └────┬────┘ └────┬────┘ └────┬────┘   │
│       └───────────┴───────────┘         │
│              completion queue            │
└─────────────────────────────────────────┘
                    │
                    ▼
              handler callbacks
         (keep state in shared_ptr session)
```

### Session object lifetime

Async handler chạy **sau** khi hàm initiate return — local variables **chết**. Pattern:

```cpp
auto session = std::make_shared<Session>(std::move(socket));
session->start(); // posts async_read with lambda capturing shared_ptr
```

**RAII:** `tcp::socket` destructor close khi `Session` destroy — giống Bài 1 `Socket`.

## Syntax

### Standalone Asio setup (conceptual — không bắt buộc cài trong bài)

```cpp
#include <asio.hpp>
// CMake: find_package(Asio) hoặc FetchContent standalone Asio

using asio::ip::tcp;

void async_echo(tcp::socket socket) {
    auto buf = std::make_shared<std::array<char, 4096>>();
    auto session = std::make_shared<int>(0); // ref count trick

    socket.async_read_some(asio::buffer(*buf),
        [buf, &socket](std::error_code ec, std::size_t n) {
            if (ec) return;
            asio::async_write(socket, asio::buffer(buf->data(), n),
                [&socket](std::error_code ec2, std::size_t) {
                    if (!ec2) async_echo(std::move(socket)); // tail recurse repost
                });
        });
}
```

Production không tail-recurse vô hạn — class `Session::do_read()`.

### Accept loop async

```cpp
void do_accept(tcp::acceptor& acc, asio::io_context& io) {
    acc.async_accept(
        [&, &acc = acc](std::error_code ec, tcp::socket sock) {
            if (!ec) {
                std::make_shared<Session>(std::move(sock))->start();
            }
            do_accept(acc, io); // accept next
        });
}
```

### io_context run

```cpp
asio::io_context io;
tcp::acceptor acc(io, {tcp::v4(), 9090});
do_accept(acc, io);
io.run(); // block until work finished (or io.stop())
```

### Strand — serialize handlers

```cpp
asio::strand<asio::io_context::executor_type> strand(io.get_executor());
asio::post(strand, [&]{ /* touch connection state — no data race */ });
```

Tương đương **mutex nhẹ** per connection executor ordering.

### Coroutine style (C++20 preview)

```cpp
asio::awaitable<void> echo(tcp::socket socket) {
    std::array<char, 4096> buf;
    for (;;) {
        std::size_t n = co_await socket.async_read_some(asio::buffer(buf), asio::use_awaitable);
        co_await asio::async_write(socket, asio::buffer(buf.data(), n), asio::use_awaitable);
    }
}
```

Code **trông** blocking — runtime **không** block thread pool (cooperative).

## Ví dụ 1 — Beginner

Map Bài 2 echo sang Asio diagram (không cần compile):

| Blocking | Asio |
|----------|------|
| `recv` block | `async_read_some` + handler |
| `send_all` loop | `async_write` chain |
| `Socket` RAII | `tcp::socket` member |
| `while` loop | repost `do_read()` at end handler |

## Ví dụ 2 — Real World

Game gateway: 10k idle connections, **1–2 io_context threads** + thread pool cho game logic:

```
async_read ──▶ parse header ──post──▶ logic_pool.enqueue(process_packet)
```

Tách **I/O** khỏi **CPU-heavy simulation** — Phase 15 architecture.

## Ví dụ 3 — Common Mistake

**Sai:** capture reference `[&socket]` trong async handler — socket stack đã destroy → UB.

**Sai:** heavy work trong io handler — block mọi connection trên context.

**Sai:** quên repost `async_accept` sau mỗi accept.

**Sai:** nghĩ async = multithread free — vẫn cần strand/lock shared state.

## Ví dụ 4 — Professional

```cpp
class Session : public std::enable_shared_from_this<Session> {
public:
    explicit Session(tcp::socket s) : socket_(std::move(s)) {}

    void start() { do_read_header(); }

private:
    void do_read_header() {
        auto self = shared_from_this();
        asio::async_read(socket_, asio::buffer(header_),
            [this, self](std::error_code ec, std::size_t) {
                if (ec) return;
                do_read_body(parse_len(header_));
            });
    }
    tcp::socket socket_;
    std::array<uint8_t, 12> header_{};
};
```

`enable_shared_from_this` — safe self in callback lifetime.

## Common Mistakes

1. **Stack reference capture** in handlers.
2. **Blocking call** in `io_context` thread (`sleep`, mutex long, DB sync).
3. **Shared state** without strand — data race.
4. **Confuse async with parallel** — single-threaded context serial handlers.
5. **Ignore error_code** — treat empty as success only.
6. **Mix Asio socket fd với raw `::close`** — double close.

## Deep Dive

### io_context::run vs run_one vs poll

| API | Use |
|-----|-----|
| `run()` | Block until no work |
| `poll()` | Non-block dispatch ready |
| `run_one()` | Block one handler |

Embed game loop: `poll()` mỗi frame + game tick.

### Executor / io_context separation (Asio 2)

Multiple `io_context` — network vs DNS vs timers — tie to thread pools.

### IOCP / epoll / kqueue

Platform reactor backend — Asio abstracts; **conceptual** cho interview và Phase 15.

### So với raw poll Bài 4

| Raw poll | Asio |
|----------|------|
| Manual fd set | socket object |
| Manual partial buffer | buffer sequence helpers |
| Manual state machine | async chain / coroutines |
| Portable #ifdef | Mostly portable |

## Practice

### Level 1 — Basic (~5)

**L1.1** Proactor khác reactor?

**L1.2** `io_context.run()` làm gì?

**L1.3** Vì sao handler cần `shared_ptr<Session>`?

**L1.4** Strand dùng khi nào?

**L1.5** Async có loại bỏ thread pool logic không?

### Level 2 — Understanding (~5)

**L2.1** Map `async_read_some` sang Bài 2 recv loop.

**L2.2** Error trong handler — close socket thế nào?

**L2.3** `co_await` advantage?

**L2.4** N thread chạy cùng `io_context` — safety?

**L2.5** Khi nào vẫn dùng raw socket?

### Level 3 — Application (~3)

**L3.1** Pseudocode Session class: read header → read body → dispatch → repost.

**L3.2** Diagram gateway: io thread + logic pool queue.

**L3.3** (Optional) Build minimal Asio echo nếu đã cài — compare LOC vs Bài 2.

### Level 4 — Challenge (~2)

**L4.1** Design timer heartbeat với `asio::steady_timer` thay sleep loop.

**L4.2** Explain double-buffer outbound queue async write chain.

### Level 5 — Expert Challenge

**L5.1** Read Asio docs `async_read` vs `read_some` — khi nào dùng composed operation cho exact N bytes header?

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Proactor: OS completes I/O then notifies. Reactor: app notified readable then calls recv.

### L1.2
Run event loop — dispatch ready handlers until stopped/no work.

### L1.3
Handler chạy async — locals gone; session must live on heap/shared ownership.

### L1.4
Serialize handlers touching same connection state without mutex.

### L1.5
Không — CPU work vẫn cần pool; async chỉ I/O wait.

### L3.1

```cpp
void Session::do_read_header() {
  async_read(12, [this](auto ec, auto n) {
    if (ec) return shutdown();
    body_len_ = parse_len();
    do_read_body(body_len_);
  });
}
void Session::do_read_body(size_t len) {
  body_.resize(len);
  async_read(len, [this](auto ec, auto) {
    if (ec) return shutdown();
    dispatch(body_);
    do_read_header();
  });
}
```

### L4.1

```cpp
timer.expires_after(30s);
timer.async_wait([this](auto ec) {
  if (!ec) send_ping();
  schedule_timer();
});
```

### L5.1
Header fixed 12 bytes — `async_read` (composed) guarantees full buffer or error; `read_some` may partial → manual accumulate (MessageReader again).

**Complexity:** O(1) per handler invoke; scalability from non-blocking waits.

**Alternative:** libuv, muduo, custom epoll — trade library weight.

**Better version:** C++20 coroutines reduce callback nesting.

</details>

## Debugging Challenge

```cpp
void on_read(error_code ec, size_t n) {
    process(buffer);
    socket.async_read_some(..., on_read); // captures stack buffer by reference
}
```

Bug?

<details>
<summary>SPOILER — Debugging</summary>

1. `buffer` stack — next async may outlive frame if recursion reentrant wrong; use member buffer or shared_ptr.
2. `on_read` recursive bind — need `shared_from_this` session object.
Fix: class member `std::array<char,4096> buf_`; `Session::do_read()`.

</details>

## Quiz

1. Asio `tcp::socket` maps to Bài nào concept?
2. Proactor completion nghĩa là gì?
3. Strand thay thế gì?
4. Vì sao không sleep trong handler?
5. `async_read` vs `async_read_some`?

## Homework

1. Vẽ diagram compare Bài 4 poll vs Bài 5 pool vs Bài 7 asio (3 cột).
2. (Optional) CMake FetchContent Asio — build echo — paste lessons learned.
3. Đọc [Asio overview](https://think-async.com/Asio/asio-1.30.2/doc/asio/overview.html) — tóm 5 khái niệm.

## What You Should Remember

- **Async** = initiate now, complete later — callback/coroutine.
- **Session shared_ptr** — lifetime qua async gap.
- **Strand** / logic pool — tách I/O vs CPU; tránh race.
- Asio **abstract** IOCP/epoll — same mental model cross-platform.
- Raw sockets (Bài 1–6) = foundation; **Asio** = production scale path (Phase 15).

## Next Lesson

**Phase 10 Review + Checkpoint** — mở `review.md`.
