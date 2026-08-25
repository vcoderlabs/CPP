# Bài 4 — Multi-Client Server: select/poll & Thread-per-Client

> Phase 10 · Networking · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mở rộng server **nhiều client đồng thời** — không block cả server sau một `accept`.
2. Dùng **`select` / `poll` / `ppoll`** (POSIX) hoặc **`select` Winsock** để multiplex I/O trên nhiều fd.
3. So sánh **I/O multiplexing** vs **thread-per-client** — trade-offs cho game server.
4. Quản lý tập connection: add/remove socket khi connect/disconnect.
5. Tích hợp **MessageReader** per connection (Bài 3).

## Điều kiện tiên quyết

- Bài 10.1–10.3: RAII socket, echo, framing.
- Phase 9: `std::thread`, mutex basics — cho nhánh thread-per-client.

## Khái niệm

### Vấn đề single-thread blocking

```
accept() block → client A connect → recv loop A block → client B không được accept kịp
```

Hai hướng chính:

| Mô hình | Ý tưởng | Ưu | Nhược |
|---------|---------|-----|--------|
| **Multiplexing** | Một thread, `poll` nhiều fd | Ít thread, predictable memory | Code phức tạp; CPU scale hạn chế |
| **Thread-per-client** | `accept` → spawn thread | Code đơn giản từng session | N clients = N threads — overhead lớn |

Game server production thường: **thread pool + async I/O** (Bài 5–7) — bài này là bước trung gian.

### select vs poll

| | **select** | **poll** |
|---|-----------|----------|
| API | `fd_set`, `FD_SET`, `FD_ISSET` | `pollfd` array |
| Max fd | `FD_SETSIZE` (thường 1024) — Win/mac/Linux khác | Không hard cap nhỏ |
| Performance | O(n) scan mỗi lần | O(n) — tốt hơn khi n lớn |
| Portable | Winsock + POSIX | POSIX; Win có WSAPoll |

Curriculum: ưu tiên **`poll` trên POSIX**, **`WSAPoll` hoặc select** trên Windows nếu cần.

## Mental Model

```
                    ┌─────────────────┐
                    │  listen socket  │
                    └────────┬────────┘
                             │ readable → accept()
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
   ┌───────────┐       ┌───────────┐       ┌───────────┐
   │ client 1  │       │ client 2  │       │ client 3  │
   │ MessageReader     │ ...       │       │ ...       │
   └───────────┘       └───────────┘       └───────────┘

poll([listen, c1, c2, c3]) → dispatch readable sockets
```

### Connection table

```cpp
struct Connection {
    Socket sock;
    MessageReader reader;
    std::string name; // optional
};
std::vector<Connection> clients;
```

Remove on `recv==0` or error: **swap-with-back** hoặc erase — cập nhật pollfd list.

## Syntax

### poll loop (POSIX sketch)

```cpp
void run_multiclient_poll(uint16_t port) {
#ifdef _WIN32
    WinsockGuard wsa;
#endif
    Socket listen = make_tcp_socket();
    bind_listen(listen, port);

    std::vector<Connection> conns;
    conns.reserve(64);

    for (;;) {
        std::vector<pollfd> fds;
        fds.push_back({listen.get(), POLLIN, 0});
        for (auto& c : conns)
            fds.push_back({c.sock.get(), POLLIN, 0});

        int ready = ::poll(fds.data(), static_cast<nfds_t>(fds.size()), -1);
        if (ready < 0) { /* EINTR retry */ continue; }

        // index 0 = listen
        if (fds[0].revents & POLLIN) {
            Socket client = accept_socket(listen);
            conns.push_back({std::move(client), {}, {}});
        }

        for (size_t i = 1; i < fds.size(); ++i) {
            if (!(fds[i].revents & POLLIN)) continue;
            auto& c = conns[i - 1];
            uint8_t tmp[4096];
            ssize_t n = recv_some(c.sock.get(), reinterpret_cast<char*>(tmp), sizeof(tmp));
            if (n <= 0) { close_connection(conns, i - 1); continue; }
            c.reader.append(tmp, static_cast<size_t>(n));
            while (auto msg = c.reader.try_pop_message())
                handle_message(c, *msg);
        }
    }
}
```

### Thread-per-client sketch

```cpp
void handle_client(Socket client) {
    Connection c{std::move(client), {}, {}};
    // blocking recv loop — giống Bài 2
}

// accept loop:
Socket client = accept_socket(listen);
std::thread(handle_client, std::move(client)).detach();
// hoặc join pool Bài 5
```

**RAII:** move `Socket` vào thread — không copy.

### Cross-platform poll note

```cpp
#ifdef _WIN32
  // WSAPoll(fds, count, timeout) — pollfd tương thích
#else
  #include <poll.h>
#endif
```

## Ví dụ 1 — Beginner

Hai terminal client cùng connect echo — server poll phục vụ xen kẽ:

```bash
# Terminal 1: ./multi_server 9090
# Terminal 2: ./client A
# Terminal 3: ./client B
```

Quan sát log accept order và echo không block client kia.

## Ví dụ 2 — Real World

Lobby server chờ 100 client idle — **poll** với timeout 1000ms để tick heartbeat (Bài 6 preview):

```cpp
int ready = poll(fds.data(), nfds, 1000); // ms
if (ready == 0) { on_idle_tick(); continue; }
```

## Ví dụ 3 — Common Mistake

**Sai:** quên add client mới vào poll set sau accept.

**Sai:** erase connection mà không rebuild poll fd list — index lệch.

**Sai:** `FD_SET` trên fd > 1024 (Linux select) — silent truncate.

**Sai:** detach thread không giới hạn — 10k connect → 10k threads crash.

## Ví dụ 4 — Professional

Non-blocking accept storm: loop `accept` until EAGAIN sau listen readable — tránh backlog drop.

```cpp
while ((client = accept4(..., SOCK_NONBLOCK)) != -1) {
    conns.emplace_back(std::move(client), MessageReader{}, {});
}
```

## Common Mistakes

1. **Index mismatch** giữa `pollfd` và `conns` vector.
2. **Không handle POLLHUP/POLLERR** — zombie connection.
3. **select FD_SETSIZE** trên Linux production scale.
4. **Unbounded detach threads** — dùng queue + pool (Bài 5).
5. **Shared state không lock** giữa threads — data race.
6. **Quên set listen non-blocking** khi dùng edge-triggered epoll (preview).

## Deep Dive

### epoll / kqueue / IOCP (preview Bài 7)

Linux **epoll**, macOS **kqueue**, Windows **IOCP** — scale hơn poll O(n). Asio abstract các backend này.

### Thundering herd

Nhiều thread block `accept` — kernel wake all — chỉ một thành công; dùng SO_REUSEPORT / single acceptor.

### Backpressure

Send buffer đầy — `send` partial/block; cần track **writable** poll event cho outbound queue.

## Practice

### Level 1 — Basic (~5)

**L1.1** Multiplexing giải quyết vấn đề gì?

**L1.2** `poll` timeout 0 vs -1?

**L1.3** Thread-per-client weakness khi N lớn?

**L1.4** Listen socket có cần POLLIN?

**L1.5** recv 0 xử lý thế nào trong multi-client?

### Level 2 — Understanding (~5)

**L2.1** O(n) của poll nghĩa là gì?

**L2.2** Tại sao mỗi connection cần MessageReader riêng?

**L2.3** detach vs join thread — rủi ro?

**L2.4** POLLHUP vs recv 0?

**L2.5** WSAPoll khác poll POSIX?

### Level 3 — Application (~3)

**L3.1** Implement poll-based multi echo (≥3 clients).

**L3.2** Implement thread-per-client variant — so sánh LOC/complexity.

**L3.3** Broadcast: message từ A gửi tới mọi client khác.

### Level 4 — Challenge (~2)

**L4.1** Connection cap `kMaxClients=256` — từ chối accept politely.

**L4.2** Track per-client bytes sent/received — in stats on disconnect.

### Level 5 — Expert Challenge

**L5.1** Hybrid: poll cho accept + thread pool cho session (bridge Bài 5).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Một thread phục vụ nhiều socket không block lẫn nhau.

### L1.2
0 = poll non-blocking; -1 = block forever.

### L1.3
Memory + context switch + scheduler overhead.

### L1.4
Có — readable khi có connection pending accept.

### L1.5
Remove connection khỏi vector + close socket RAII.

### L3.1
Dùng skeleton Syntax; test 3 client scripts.

### L3.2
Thread path ~30 LOC session; poll ~80 LOC dispatcher — thread dễ đọc, poll ít thread hơn.

### L3.3

```cpp
void broadcast(const Connection& from, std::span<const uint8_t> msg) {
    for (auto& c : clients)
        if (c.sock.get() != from.sock.get())
            send_all(c.sock.get(), msg.data(), msg.size());
}
```

### L4.1
if (conns.size() >= kMaxClients) { close(accept); send error optional }

### L5.1
Main poll listen only; push accepted Socket vào BlockingQueue → pool workers.

**Complexity:** poll O(n) per wake; thread-per-client O(N) threads.

**Alternative:** epoll edge-triggered + non-blocking fds.

</details>

## Debugging Challenge

Server dùng `select`; client thứ 1025 connect fail silently trên Linux. Why?

<details>
<summary>SPOILER — Debugging</summary>

`FD_SETSIZE` often 1024 — fd 1025 not tracked. Fix: use poll/epoll or increase FD_SETSIZE (not portable). Better: poll/WSAPoll.

</details>

## Quiz

1. poll vs thread-per-client — khi nào chọn poll?
2. MessageReader per connection vì sao?
3. accept tạo socket mới — add vào đâu?
4. POLLERR nên làm gì?
5. Broadcast cần lock không nếu multi-thread?

## Homework

1. Hoàn thiện poll server + 3 client test script.
2. Benchmark: 50 idle connections — poll loop CPU (top/htop).
3. Viết bảng so sánh poll vs thread-per-client vs thread pool (3 cột).

## What You Should Remember

- Multi-client cần **không block toàn server** trên một connection.
- **poll/select** = one thread, many fds; **thread-per-client** = simple code, poor scale.
- Mỗi client: **Socket RAII + MessageReader**.
- Remove dead connections khỏi poll set **đồng bộ index**.
- Production scale → **epoll/IOCP/asio** (Bài 7).

## Next Lesson

**Bài 5 — Threaded Server với Thread Pool**.
