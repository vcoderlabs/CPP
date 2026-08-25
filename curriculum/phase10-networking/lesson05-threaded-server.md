# Bài 5 — Threaded Server với Thread Pool

> Phase 10 · Networking · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Kết nối **Phase 9 thread pool** với accept loop Phase 10.
2. Thiết kế **producer-consumer**: acceptor đẩy client socket vào queue — workers xử lý session.
3. Tránh **unbounded thread spawn** (Bài 4 detach anti-pattern).
4. Bảo vệ **shared state** (client list, broadcast) bằng mutex — data race awareness.
5. Graceful shutdown: stop accept, drain queue, join workers.

## Điều kiện tiên quyết

- Phase 9: thread pool, `std::mutex`, `std::condition_variable`, task queue.
- Bài 10.2–10.4: session loop, MessageReader, multi-client concepts.

## Khái niệm

### Architecture

```
┌──────────────┐     push Socket      ┌─────────────────┐
│ Acceptor     │ ──────────────────▶  │ BlockingQueue   │
│ thread       │                      │ <Socket>        │
└──────────────┘                      └────────┬────────┘
                                               │ pop
                    ┌──────────────────────────┼──────────────────────────┐
                    ▼                          ▼                          ▼
              ┌──────────┐              ┌──────────┐              ┌──────────┐
              │ Worker 1 │              │ Worker 2 │              │ Worker N │
              │ session  │              │ session  │              │ session  │
              └──────────┘              └──────────┘              └──────────┘
```

**Acceptor** chỉ làm: `accept` → `queue.push(std::move(client))`.

**Worker** pop socket → chạy read/dispatch loop → RAII close khi xong.

### Thread pool từ Phase 9 (recap)

```cpp
class ThreadPool {
public:
    explicit ThreadPool(size_t n);
    ~ThreadPool(); // join all
    template<class F>
    void enqueue(F&& f);
    void shutdown();
private:
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex mu_;
    std::condition_variable cv_;
    bool stop_{false};
};
```

## Mental Model

### Object lifetime qua queue

```
accept → Socket s on stack acceptor
       → push(move(s)) vào queue  // s empty, fd moved
       → worker pop → Socket s2
       → session ends → ~Socket → close(fd)
```

**Move-only Socket** bắt buộc — `std::queue<Socket>` OK.

### Shared registry (optional)

```cpp
struct ClientInfo { uint64_t id; Socket sock; /* ... */ };
std::mutex registry_mu_;
std::unordered_map<uint64_t, ClientInfo> registry_;
```

Mọi read/write registry qua **lock_guard** — giữ lock ngắn, không recv blocking trong lock.

## Syntax

### BlockingQueue cho Socket

```cpp
template<typename T>
class BlockingQueue {
public:
    void push(T item) {
        {
            std::lock_guard lock(mu_);
            if (closed_) throw std::runtime_error("closed");
            q_.push(std::move(item));
        }
        cv_.notify_one();
    }

    std::optional<T> pop_wait() {
        std::unique_lock lock(mu_);
        cv_.wait(lock, [&]{ return closed_ || !q_.empty(); });
        if (q_.empty()) return std::nullopt;
        T v = std::move(q_.front());
        q_.pop();
        return v;
    }

    void close() {
        {
            std::lock_guard lock(mu_);
            closed_ = true;
        }
        cv_.notify_all();
    }

private:
    std::queue<T> q_;
    std::mutex mu_;
    std::condition_variable cv_;
    bool closed_{false};
};
```

### Server wiring

```cpp
void run_pooled_server(uint16_t port, size_t num_workers) {
#ifdef _WIN32
    WinsockGuard wsa;
#endif
    Socket listen = make_tcp_socket();
    bind_listen(listen, port);

    BlockingQueue<Socket> pending;
    std::atomic<bool> running{true};

    std::vector<std::thread> workers;
    for (size_t i = 0; i < num_workers; ++i) {
        workers.emplace_back([&] {
            while (running) {
                auto sock = pending.pop_wait();
                if (!sock) break;
                session_loop(std::move(*sock));
            }
        });
    }

    while (running) {
        Socket client = accept_socket(listen);
        pending.push(std::move(client));
    }

    pending.close();
    for (auto& w : workers) w.join();
}
```

### session_loop

```cpp
void session_loop(Socket client) {
    MessageReader reader;
    uint8_t buf[4096];
    for (;;) {
        ssize_t n = recv_some(client.get(), reinterpret_cast<char*>(buf), sizeof(buf));
        if (n <= 0) break;
        reader.append(buf, static_cast<size_t>(n));
        while (auto msg = reader.try_pop_message())
            dispatch(*msg);
    }
    // log disconnect
}
```

## Ví dụ 1 — Beginner

Pool size = 4, 8 clients connect — queue serializes excess; không 8 threads OS.

Quan sát: worker id log khi handle session.

## Ví dụ 2 — Real World

Matchmaking server: acceptor nhanh, worker parse login packet (Bài 3), push player vào world thread (Phase 15).

Tune `num_workers ≈ hardware_concurrency()` — measure, không đoán.

## Ví dụ 3 — Common Mistake

**Sai:** recv trong khi giữ `registry_mu_` — deadlock nếu broadcast cần cùng lock.

**Sai:** push copy Socket — compile fail (good) hoặc nếu dùng shared_ptr fd — double close.

**Sai:** không `close()` queue on shutdown — workers block forever.

**Sai:** detach workers — leak on exit.

## Ví dụ 4 — Professional

Separate **I/O thread** (poll) + **logic pool** — advanced:

```
poll thread: recv bytes → push complete messages to logic queue
logic pool: game tick, no blocking recv
```

Bridge tới async model Bài 7.

## Common Mistakes

1. **Lock ordering** — A lock registry then chat; B lock chat then registry → deadlock.
2. **Unbounded pending queue** — memory DoS; cap + drop accept.
3. **Exception escape session_loop** — terminate worker thread; wrap try/catch log.
4. **Thread pool size = connection count** — defeats pool purpose.
5. **Static locals không sync** trong workers.

## Deep Dive

### Work stealing (preview)

Pool tinh vi chia local queue per worker — giảm contention; Phase 9 job system.

### SO_REUSEPORT multi acceptor

Nhiều process/thread listen cùng port — kernel load balance (Linux).

### `std::jthread` (C++20)

stop_token cho cooperative cancel — thay atomic running flag.

## Practice

### Level 1 — Basic (~5)

**L1.1** Acceptor thread làm gì?

**L1.2** Vì sao queue giữa accept và worker?

**L1.3** Socket move-only ảnh hưởng queue?

**L1.4** shutdown sequence 3 bước?

**L1.5** Pool 4 workers, 100 idle TCP — mấy thread OS?

### Level 2 — Understanding (~5)

**L2.1** Contention trên queue mutex?

**L2.2** session_loop exception safety?

**L2.3** Broadcast cần lock registry khi nào?

**L2.4** accept nhanh hơn xử lý — queue growth?

**L2.5** Phase 9 pool vs dedicated accept thread?

### Level 3 — Application (~3)

**L3.1** Implement pooled echo server với 4 workers.

**L3.2** Cap queue 128 — reject accept khi full.

**L3.3** Stats atomic: active_sessions, total_bytes.

### Level 4 — Challenge (~2)

**L4.1** Graceful shutdown: Ctrl+C handler set flag, join all.

**L4.2** Priority queue: admin client jump queue (optional).

### Level 5 — Expert Challenge

**L5.1** Split I/O poll thread + logic pool — message queue between.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
accept only → push Socket to queue.

### L1.2
Decouple rate accept vs process; bound concurrency.

### L1.3
`std::queue<Socket>` requires move; copy deleted.

### L1.4
(1) running=false (2) pending.close() (3) join workers.

### L1.5
4 workers + 1 acceptor = 5 (plus main).

### L3.1
Full wiring Syntax section; test concurrent clients.

### L3.2

```cpp
if (pending.size() >= 128) {
    // close immediately accepted socket or don't accept
}
```

Need `size()` under mutex on queue.

### L4.1

```cpp
std::signal(SIGINT, +[](int){ g_running = false; });
```

Windows: SetConsoleCtrlHandler.

### L5.1
Poll thread pushes `vector<uint8_t>` messages; workers consume — no recv in workers.

**Complexity:** accept O(1); queue push/pop O(1); total throughput bounded by workers.

**Better version:** lock-free MPMC queue (advanced).

</details>

## Debugging Challenge

Worker gọi `broadcast()` giữ `registry_mu_`, broadcast gọi `send_all` block chậm — symptom?

<details>
<summary>SPOILER — Debugging</summary>

Lock held during slow I/O — other workers starve registry; latency spike. Fix: copy recipient fds under lock, send outside lock.

</details>

## Quiz

1. Thread pool vs thread-per-client?
2. Vì sao move Socket vào queue?
3. shutdown phải close queue vì sao?
4. recv có nên trong mutex?
5. Worker count tune bằng gì?

## Homework

1. Integrate Phase 9 ThreadPool class nếu đã có — else implement minimal.
2. Load test 20 clients gửi ping liên tục 30s — log throughput.
3. Document shutdown sequence diagram.

## What You Should Remember

- **Acceptor + bounded workers** — scale control.
- **Move Socket** qua queue — RAII per session.
- **Short critical sections** — không I/O trong lock.
- **Graceful shutdown** — close queue, join threads.
- Bước tiếp: **lifecycle/heartbeat** (Bài 6), **async** (Bài 7).

## Next Lesson

**Bài 6 — Connection Lifecycle: Heartbeat, Timeout, Reconnect**.
