# Bài 2 — Minimal TCP Echo Server & Client

> Phase 10 · Networking · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Xây **TCP echo server** single-client: `socket → bind → listen → accept → recv/send loop`.
2. Viết **client** tương ứng: `connect → send → recv`.
3. Xử lý **partial send/recv** — loop đến khi hết buffer hoặc connection close.
4. Dùng **RAII Socket** từ Bài 1; tách `net/socket_raii.hpp` cho project Phase 10.
5. Build & chạy **cross-platform** trong VS Code (hai terminal).

## Điều kiện tiên quyết

- Bài 10.1: TCP/UDP, byte order, Winsock vs BSD, RAII Socket.
- Phase 1: strings, loops, `std::vector<char>`.
- Phase 13 preview: đọc return value âm = error.

## Khái niệm

Echo server nhận bytes từ client và **gửi lại y hệt** — pattern tối thiểu để verify stack mạng trước khi thiết kế protocol game.

```
CLIENT                         SERVER
  connect(127.0.0.1:9090)  ──▶  bind + listen :9090
                                 accept() → client_sock
  send("hello")            ──▶  recv → buffer
  recv ← "hello"           ◀── send(buffer)
  close()                  ──▶  recv returns 0 → close
```

**Blocking I/O:** `accept`/`recv`/`connect` block thread cho đến khi có event — OK cho bài này.

### Server lifecycle (stack)

```
main()
  WinsockGuard (Win)
  Socket listen = make_tcp()
  bind(listen, 0.0.0.0:9090)
  listen(listen, backlog=8)
  Socket client = accept(listen)   // client socket MỚI — RAII riêng
  loop recv → send until 0
  // dtors: client, listen — close tự động
```

## Mental Model

### recv return values

| Return | Ý nghĩa |
|--------|---------|
| `> 0` | Số bytes đọc được (có thể < buffer size — **partial**) |
| `0` | Peer **đóng** connection (EOF TCP) |
| `< 0` | Error — check `last_socket_error()`, retry nếu EINTR |

### send return values

| Return | Ý nghĩa |
|--------|---------|
| `> 0` | Bytes gửi **lần này** (có thể partial) |
| `< 0` | Error |

**TCP là byte stream** — không guarantee message boundary: `"hel"` + `"lo"` có thể thành một `recv` hoặc hai.

## Syntax

### Helper — send/recv all (idiomatic)

```cpp
bool send_all(native_socket_t s, const char* data, size_t len) {
    while (len > 0) {
        int sent = ::send(s, data, static_cast<int>(len), 0);
        if (sent <= 0) {
            if (sent < 0 && last_socket_error() == EINTR) continue;
            return false;
        }
        data += sent;
        len  -= static_cast<size_t>(sent);
    }
    return true;
}

ssize_t recv_some(native_socket_t s, char* buf, size_t cap) {
    int n = ::recv(s, buf, static_cast<int>(cap), 0);
    if (n < 0 && last_socket_error() == EINTR) return recv_some(s, buf, cap);
    return n;
}
```

> Windows: map `EINTR` → `WSAEINTR` trong macro cross-platform.

### Server core

```cpp
void run_echo_server(uint16_t port) {
#ifdef _WIN32
    WinsockGuard wsa;
#endif
    Socket listen = make_tcp_socket();
    set_reuseaddr(listen);

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port   = htons(port);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);

    if (::bind(listen.get(), reinterpret_cast<sockaddr*>(&addr), sizeof(addr)) != 0)
        throw std::runtime_error("bind failed");

    if (::listen(listen.get(), SOMAXCONN) != 0)
        throw std::runtime_error("listen failed");

    std::cout << "Listening on " << port << "...\n";

    sockaddr_in client_addr{};
    socklen_t len = sizeof(client_addr);
    native_socket_t raw = ::accept(listen.get(),
        reinterpret_cast<sockaddr*>(&client_addr), &len);
    if (raw == kInvalidSocket) throw std::runtime_error("accept failed");

    Socket client{raw};
    std::vector<char> buf(4096);

    for (;;) {
        ssize_t n = recv_some(client.get(), buf.data(), buf.size());
        if (n == 0) break;           // client closed
        if (n < 0) throw std::runtime_error("recv failed");
        if (!send_all(client.get(), buf.data(), static_cast<size_t>(n)))
            throw std::runtime_error("send failed");
    }
}
```

### Client core

```cpp
void run_echo_client(const char* host, uint16_t port, std::string msg) {
#ifdef _WIN32
    WinsockGuard wsa;
#endif
    Socket s = make_tcp_socket();

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port   = htons(port);
    if (inet_pton(AF_INET, host, &addr.sin_addr) != 1)
        throw std::runtime_error("bad host");

    if (::connect(s.get(), reinterpret_cast<sockaddr*>(&addr), sizeof(addr)) != 0)
        throw std::runtime_error("connect failed");

    if (!send_all(s.get(), msg.data(), msg.size()))
        throw std::runtime_error("send failed");

    std::vector<char> buf(4096);
    ssize_t n = recv_some(s.get(), buf.data(), buf.size());
    if (n <= 0) throw std::runtime_error("recv failed");

    std::string echo(buf.data(), static_cast<size_t>(n));
    std::cout << "Echo: " << echo << '\n';
}
```

### VS Code — tasks.json gợi ý

`.vscode/tasks.json` build cả server và client:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build echo",
      "type": "shell",
      "command": "clang++",
      "args": ["-std=c++17", "-Wall", "-Wextra",
               "server.cpp", "-o", "echo_server"],
      "group": "build"
    }
  ]
}
```

Windows: thay `clang++` bằng `g++ ... -lws2_32`.

## Ví dụ 1 — Beginner

Chạy thủ công:

```bash
# Terminal 1
./echo_server

# Terminal 2
./echo_client 127.0.0.1 9090 "ping"
# Output: Echo: ping
```

## Ví dụ 2 — Real World

Echo là bước đầu trước **login server**: thay vì echo, parse packet header (Bài 3). Giữ **cùng skeleton** `accept → read loop → dispatch`.

Dev workflow: server chạy trong VS Code **Run and Debug** với breakpoint tại `recv_some` — xem buffer từng chunk.

## Ví dụ 3 — Common Mistake

**Sai:** gọi `send` một lần, assume gửi hết.

```cpp
send(s, big.data(), big.size(), 0);  // có thể chỉ gửi một phần!
```

**Sai thứ hai:** dùng `strlen` trên binary protocol — chứa `\0` giữa chừng.

**Sai thứ ba:** `accept` socket không RAII — leak khi exception.

**Runtime:** client nhận thiếu data; hoặc fd leak qua nhiều lần test.

## Ví dụ 4 — Professional

Graceful shutdown — server đọc EOF rồi mới destroy:

```cpp
// Sau khi recv == 0:
// optional: shutdown(s, SHUT_WR) trước close — gửi FIN rõ ràng
#ifdef _WIN32
    ::shutdown(client.get(), SD_SEND);
#else
    ::shutdown(client.get(), SHUT_WR);
#endif
// client recv sẽ eventually 0
```

Tách `EchoSession` class owns `Socket client_` — destructor auto-close (RAII).

## Common Mistakes

1. **Single-shot send/recv** — partial I/O.
2. **Không check `recv == 0`** — spin vô hạn hoặc logic sai.
3. **Bind port < 1024** không root — permission denied.
4. **Firewall block** — test local `127.0.0.1` trước.
5. **Quên `SO_REUSEADDR`** khi restart server dev liên tục.
6. **Cast signed/unsigned** size — dùng `static_cast<int>` cẩn thận buffer > INT_MAX.

## Deep Dive

### listen backlog

`listen(sock, n)` — kernel queue cho SYN completed; không giới hạn số client active sau `accept`.

### INADDR_ANY vs 127.0.0.1

`INADDR_ANY` listen mọi interface; `127.0.0.1` chỉ loopback — bảo mật dev.

### MSG_NOSIGNAL (Linux)

Tránh SIGPIPE khi peer dead — `send(..., MSG_NOSIGNAL)`. macOS: `SO_NOSIGPIPE`. Windows: không SIGPIPE.

## Practice

### Level 1 — Basic (~5)

**L1.1** Liệt kê 5 bước TCP server theo thứ tự.

**L1.2** `recv` trả 0 nghĩa là gì?

**L1.3** Vì sao cần loop quanh `send`?

**L1.4** Client dùng hàm nào thay `accept`?

**L1.5** Port echo mặc định bài này?

### Level 2 — Understanding (~5)

**L2.1** Phân biệt socket `listen` và socket sau `accept`.

**L2.2** TCP stream vs message — echo string `"ab"` + `"c"` một lần recv có thể ra gì?

**L2.3** `EINTR` xử lý thế nào?

**L2.4** `SOMAXCONN` là gì?

**L2.5** Exception giữa `accept` và `close` — RAII giúp gì?

### Level 3 — Application (~3)

**L3.1** Hoàn thiện echo server + client; test message 64KB.

**L3.2** Thêm CLI args: `./server port`, `./client host port message`.

**L3.3** Log peer IP sau `accept` (`inet_ntop`).

### Level 4 — Challenge (~2)

**L4.1** Class `EchoSession` RAII — move client socket vào constructor.

**L4.2** Unit-style test: mock không có — dùng fork/process (Unix) hoặc thread client (Win).

### Level 5 — Expert Challenge

**L5.1** Non-blocking socket (`fcntl` O_NONBLOCK / `ioctlsocket` FIONBIO) — poll loop echo không block forever trên accept (timeout 5s).

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
socket → bind → listen → accept → recv/send loop → close.

### L1.2
Peer closed write side — EOF.

### L1.3
Kernel send buffer có giới hạn — `send` có thể partial.

### L1.4
`connect`.

### L1.5
9090 (curriculum default — có thể đổi).

### L2.1
Listen socket chỉ accept; client socket dùng I/O với peer.

### L2.2
`"abc"`, `"ab"+"c"`, hoặc 3 chunk — tất cả hợp lệ.

### L2.3
Retry call nếu error == EINTR/WSAEINTR.

### L2.4
Hằng gợi ý max backlog queue — thường dùng trực tiếp.

### L2.5
Destructor Socket gọi close — không leak fd.

### L3.1
Dùng `send_all`/`recv_some`; 64KB verify bằng so sánh hash/size.

**Step-by-step:** build server → run → client 65536 'A' → assert size match.

### L3.2

```cpp
int port = std::stoi(argv[1]);
// try/catch invalid_argument
```

### L3.3

```cpp
char ip[INET_ADDRSTRLEN]{};
inet_ntop(AF_INET, &client_addr.sin_addr, ip, sizeof(ip));
std::cout << "Peer: " << ip << '\n';
```

### L4.1

```cpp
class EchoSession {
public:
    explicit EchoSession(Socket c) : client_(std::move(c)) {}
    void run() { /* loop */ }
private:
    Socket client_;
};
```

### L4.2
Spawn thread chạy client connect/send — main server accept — join.

### L5.1
Set non-blocking; `accept` returns EAGAIN → sleep/retry with deadline.

**Complexity:** O(n) bytes transferred; per-chunk O(1) syscalls.

**Alternative:** `std::asio::read`/`write` (Bài 7).

</details>

## Debugging Challenge

```cpp
void echo(Socket& c) {
    char buf[4];
    int n = recv(c.get(), buf, 4, 0);
    send(c.get(), buf, 4, 0);  // always send 4 bytes
}
```

Client gửi `"hi"` (2 bytes). Tìm bug.

<details>
<summary>SPOILER — Debugging</summary>

1. Gửi 4 bytes khi chỉ recv 2 — **đọc garbage** stack bytes 3–4.
2. Fix: `send(c.get(), buf, n, 0)` với `n > 0`.
3. TCP stream — message boundary không preserved.
4. Valgrind có thể thấy uninitialized read nếu leak ra client — ASan không typical.

</details>

## Quiz

1. Hàm nào chuyển server socket sang trạng thái listening?
2. Partial recv xử lý ra sao cho protocol có length prefix?
3. `accept` tạo socket mới hay reuse?
4. Windows link library nào?
5. Graceful close bước đầu tiên?

## Homework

1. Package `echo_server` + `echo_client` + `socket_raii.hpp` trong folder `projects/phase10-echo/`.
2. Test với `nc 127.0.0.1 9090` (netcat) thay client C++.
3. Ghi log mỗi `recv` size — quan sát chunking với message lớn.

## What You Should Remember

- Server: **bind → listen → accept**; client: **connect**.
- **recv==0** = disconnect; **loop send/recv** cho partial I/O.
- Mỗi connection = **Socket RAII riêng**.
- TCP **không giữ message boundary** — framing ở app layer (Bài 3).

## Next Lesson

**Bài 3 — Serialization & Wire Framing**.
