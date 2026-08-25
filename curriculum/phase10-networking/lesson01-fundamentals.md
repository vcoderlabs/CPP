# Bài 1 — Networking Fundamentals: TCP vs UDP, Sockets, Byte Order

> Phase 10 · Networking · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **TCP** (connection-oriented, reliable) và **UDP** (connectionless, datagram).
2. Giải thích **socket** là gì — file descriptor / `SOCKET` handle, endpoint `(IP, port)`.
3. Hiểu **byte order** (endianness): **network byte order** vs **host byte order**; dùng `htonl`/`ntohl`.
4. Nhận ra khác biệt **Winsock (Windows)** vs **BSD sockets (POSIX)** và pattern `#ifdef _WIN32`.
5. Viết **RAII wrapper** cơ bản cho socket handle + `WSAStartup`/`WSACleanup` trên Windows.

## Điều kiện tiên quyết

- Phase 3: RAII, destructor, move semantics preview.
- Phase 9 (preview): thread basics — chưa bắt buộc cho bài này.
- Biết `int`, pointer, `std::vector<uint8_t>`, exception hoặc `std::expected` (optional).
- Toolchain: **VS Code** + **Clang/GCC** (macOS/Linux) hoặc **MSVC/MinGW-w64** (Windows). C++17+.

## Khái niệm

### TCP vs UDP

| | **TCP** | **UDP** |
|---|---------|---------|
| Kết nối | Connection-oriented (handshake 3-way) | Connectionless |
| Độ tin cậy | Guaranteed delivery, ordered | Best-effort, có thể mất/trùng/lệch thứ tự |
| Flow control | Có (window) | Không |
| Overhead | Header lớn hơn, state per connection | Nhẹ, phù hợp real-time |
| Use case | HTTP, game login, file transfer | Voice, position sync tick, DNS |
| API pattern | `connect`/`listen`/`accept`/`send`/`recv` | `sendto`/`recvfrom` |

Game server thường dùng **UDP cho gameplay tick** (position, input) và **TCP cho auth/patch/chat** — Phase 15 đi sâu hơn.

### Socket — mental model

Socket = **endpoint** giao tiếp qua mạng, do OS quản lý.

```
  CLIENT                          SERVER
  ┌──────────┐                   ┌──────────┐
  │ socket   │ ── TCP connect ─▶ │ listen   │
  │ fd/handle│ ◀── accept ────── │ socket   │
  └──────────┘                   └────┬─────┘
       │                              │ accept → client socket (mới)
       │ send/recv                    │ send/recv per client
       ▼                              ▼
   (IP:port local)              (IP:port bound 0.0.0.0:8080)
```

**Lifetime:** socket handle tồn tại từ lúc `socket()` đến `close()` (POSIX) hoặc `closesocket()` (Winsock). **RAII** đảm bảo luôn đóng — Phase 3 pattern.

### Byte order (Endianness)

CPU lưu multi-byte integer theo **little-endian** (x86/ARM phổ biến) hoặc **big-endian**. **Network byte order** = **big-endian** (RFC convention).

```cpp
uint32_t port_host = 8080;
uint16_t port_net  = htons(static_cast<uint16_t>(port_host));  // host → network
uint32_t addr_net  = htonl(0x7F000001);  // 127.0.0.1
```

| Hàm | Ý nghĩa |
|-----|---------|
| `htons` / `htonl` | host → network (16/32 bit) |
| `ntohs` / `ntohl` | network → host |

**Wire protocol tự thiết kế:** luôn ghi integer trên wire bằng **fixed width + network order** (Bài 3).

### Winsock vs BSD sockets

| Khía cạnh | **POSIX (Linux/macOS)** | **Windows (Winsock2)** |
|-----------|-------------------------|------------------------|
| Header | `<sys/socket.h>`, `<netinet/in.h>`, `<unistd.h>` | `<winsock2.h>`, `<ws2tcpip.h>` |
| Handle type | `int` (fd) | `SOCKET` (`UINT_PTR`) |
| Invalid | `-1` | `INVALID_SOCKET` |
| Close | `close(fd)` | `closesocket(s)` |
| Init | không cần | **`WSAStartup`** trước, **`WSACleanup`** sau |
| Link | libc (implicit) | **`ws2_32.lib`** (MSVC: `#pragma comment`) |
| Error | `errno` + `strerror` | **`WSAGetLastError()`** |
| `errno` EINTR | retry `send`/`recv` | tương tự với `WSAEINTR` |

Curriculum dùng **một lớp RAII + `#ifdef _WIN32`** thay vì copy-paste hai codebase.

## Mental Model

### Stack vs heap trong chương trình mạng

```
main()
  │
  ├─ WinsockGuard wsa;        // stack — ctor WSAStartup, dtor WSACleanup (Win only)
  │
  ├─ Socket listen_sock;      // stack — owns SOCKET/fd
  │     └─ heap: kernel socket buffer (OS quản lý, không phải new/delete C++)
  │
  ├─ sockaddr_in addr{};       // stack struct — IP/port metadata
  │
  └─ std::vector<uint8_t> buf; // heap — buffer ứng dụng cho payload
```

**Initialization vs assignment:** `Socket s = socket(...)` qua ctor RAII = **initialization**; gán handle thô sau = **assignment** (tránh).

### Luồng TCP server (preview Bài 2)

```
socket → bind → listen → accept (block) → recv/send loop → close
```

### Luồng TCP client

```
socket → connect → send/recv → close
```

## Syntax

### Cross-platform includes & aliases

```cpp
#ifdef _WIN32
  #ifndef WIN32_LEAN_AND_MEAN
  #define WIN32_LEAN_AND_MEAN
  #endif
  #include <winsock2.h>
  #include <ws2tcpip.h>
  #pragma comment(lib, "ws2_32.lib")
  using native_socket_t = SOCKET;
  constexpr native_socket_t kInvalidSocket = INVALID_SOCKET;
  inline int close_socket(native_socket_t s) { return closesocket(s); }
  inline int last_socket_error() { return WSAGetLastError(); }
#else
  #include <sys/socket.h>
  #include <netinet/in.h>
  #include <arpa/inet.h>
  #include <unistd.h>
  using native_socket_t = int;
  constexpr native_socket_t kInvalidSocket = -1;
  inline int close_socket(native_socket_t s) { return close(s); }
  inline int last_socket_error() { return errno; }
#endif
```

### RAII — WinsockGuard (Windows only)

```cpp
#ifdef _WIN32
struct WinsockGuard {
    WinsockGuard() {
        WSADATA wsa{};
        if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0)
            throw std::runtime_error("WSAStartup failed");
    }
    ~WinsockGuard() { WSACleanup(); }
    WinsockGuard(const WinsockGuard&) = delete;
    WinsockGuard& operator=(const WinsockGuard&) = delete;
};
#endif
```

### RAII — Socket (move-only)

```cpp
class Socket {
public:
    Socket() = default;
    explicit Socket(native_socket_t s) : fd_{s} {}
    ~Socket() { reset(); }

    Socket(Socket&& o) noexcept : fd_{std::exchange(o.fd_, kInvalidSocket)} {}
    Socket& operator=(Socket&& o) noexcept {
        if (this != &o) { reset(); fd_ = std::exchange(o.fd_, kInvalidSocket); }
        return *this;
    }
    Socket(const Socket&) = delete;
    Socket& operator=(const Socket&) = delete;

    native_socket_t get() const { return fd_; }
    explicit operator bool() const { return fd_ != kInvalidSocket; }
    void reset() {
        if (fd_ != kInvalidSocket) {
            close_socket(fd_);
            fd_ = kInvalidSocket;
        }
    }
    native_socket_t release() { return std::exchange(fd_, kInvalidSocket); }

private:
    native_socket_t fd_{kInvalidSocket};
};
```

### Tạo TCP socket

```cpp
native_socket_t raw = ::socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
if (raw == kInvalidSocket) { /* handle error */ }
Socket sock{raw};
```

### Build (VS Code terminal)

```bash
# macOS / Linux
clang++ -std=c++17 -Wall -Wextra -pthread -o net_demo net_demo.cpp && ./net_demo

# Windows MinGW-w64
g++ -std=c++17 -Wall -Wextra -o net_demo.exe net_demo.cpp -lws2_32 && .\net_demo.exe

# Windows MSVC (Developer PowerShell)
cl /std:c++17 /EHsc /W4 net_demo.cpp ws2_32.lib && .\net_demo.exe
```

## Ví dụ 1 — Beginner

In host vs network byte order:

```cpp
#include <cstdint>
#include <iostream>
#include <iomanip>

#ifdef _WIN32
  #include <winsock2.h>
#else
  #include <arpa/inet.h>
#endif

int main() {
#ifdef _WIN32
    WSADATA wsa{}; WSAStartup(MAKEWORD(2, 2), &wsa);
#endif
    uint16_t host = 0x1234;
    uint16_t net  = htons(host);
    std::cout << std::hex << std::showbase
              << "host=" << host << " net=" << net
              << " back=" << ntohs(net) << '\n';
#ifdef _WIN32
    WSACleanup();
#endif
}
```

Trên **little-endian** máy: `net` thường khác `host` (byte swap). `ntohs(net) == host`.

## Ví dụ 2 — Real World

Resolve `127.0.0.1:8080` cho game dev server local:

```cpp
sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port   = htons(8080);
// inet_pton — portable (Windows Vista+ / POSIX)
if (inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr) != 1) {
    // handle invalid address
}
// addr sẵn sàng cho bind() hoặc connect()
```

**VS Code:** chạy server và client trong **hai terminal split** — Terminal 1 server, Terminal 2 client.

## Ví dụ 3 — Common Mistake

**Sai:** quên `htons` khi set port.

```cpp
addr.sin_port = 8080;  // BUG trên little-endian — wire sai port
```

**Compiler bắt?** Không — đây là **logic bug**, khó debug (server bind port lạ).

**Sai thứ hai:** quên `WSAStartup` trên Windows → `WSANOTINITIALISED`.

**Sai thứ ba:** dùng `close()` trên Windows thay vì `closesocket()`.

**Fix:** RAII guard + wrapper `close_socket()`.

## Ví dụ 4 — Professional

Socket factory move vào RAII — không leak khi exception:

```cpp
Socket make_tcp_socket() {
    native_socket_t raw = ::socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    if (raw == kInvalidSocket)
        throw std::runtime_error("socket() failed: " + std::to_string(last_socket_error()));
    return Socket{raw};  // NRVO/move — fd owned
}

int main() {
#ifdef _WIN32
    WinsockGuard wsa;
#endif
    Socket s = make_tcp_socket();  // nếu throw sau, không leak raw fd
}
```

**Move-only Socket** ngăn accidental copy → double-close UB.

## Common Mistakes

1. **Port không htons/htons** — bind/connect sai port âm thầm.
2. **Mix Windows/POSIX close** — UB hoặc leak handle table.
3. **Quên WSAStartup/WSACleanup** — mọi call fail trên Windows.
4. **Copy socket handle** — double-close; dùng move-only RAII.
5. **Assume `send` gửi hết buffer một lần** — preview Bài 2 (partial send).
6. **Blocking socket trong UI thread** — freeze; Phase 9/7 giải quyết.
7. **Dùng `inet_addr`** — deprecated; prefer `inet_pton`.

## Deep Dive

### File descriptor vs SOCKET

POSIX: socket là **fd** trong bảng fd của process (giống file). Winsock: **SOCKET handle** riêng — không dùng `write/read` POSIX trên Windows socket (dùng `send/recv`).

### IPv4 vs IPv6

Bài này dùng `AF_INET` (`sockaddr_in`). Production nên hỗ trợ `AF_INET6` (`sockaddr_in6`) hoặc **`getaddrinfo`** — abstract DNS + dual-stack.

### UDP peek (preview)

`recvfrom` với `MSG_PEEK` xem datagram không consume — hữu ích debug protocol.

### Kernel buffer

`send` copy vào **socket send buffer**; TCP đảm bảo delivery tới peer buffer (hoặc block/error). Ứng dụng vẫn phải handle **partial I/O**.

## Practice

### Level 1 — Basic (~5)

**L1.1** TCP và UDP khác nhau ở 3 điểm?

**L1.2** `htons(8080)` cần vì lý do gì?

**L1.3** Trên Windows, invalid socket value là gì? POSIX?

**L1.4** Hàm đóng socket đúng trên Linux vs Windows?

**L1.5** `sockaddr_in` nằm stack hay heap?

### Level 2 — Understanding (~5)

**L2.1** Vì sao Socket class nên **move-only**, không copy?

**L2.2** `WSAStartup` gọi mấy lần trong process lifetime?

**L2.3** Giải thích EINTR/WSAEINTR khi `recv` bị signal interrupt.

**L2.4** Difference: `SOCK_STREAM` vs `SOCK_DGRAM`?

**L2.5** Port 0 nghĩa là gì khi bind?

### Level 3 — Application (~3)

**L3.1** Viết `WinsockGuard` + `Socket` header-only; test ctor/dtor không leak (Valgrind/macOS leaks instrument).

**L3.2** Viết `set_reuseaddr(Socket&)` dùng `setsockopt` — giải thích `TIME_WAIT`.

**L3.3** Program in hex dump `sockaddr_in` sau `inet_pton("127.0.0.1")`.

### Level 4 — Challenge (~2)

**L4.1** Wrapper `SocketError` map `last_socket_error()` → message (`strerror` / `FormatMessage` Win).

**L4.2** Template `ToNetwork<T>` SFINAE chỉ cho integer 16/32 bit — compile fail float.

### Level 5 — Expert Challenge

**L5.1** Implement `getaddrinfo` RAII wrapper (`addrinfo*` → `freeaddrinfo`) — list port 8080 IPv4+IPv6.

## SPOILER — Solutions

<details>
<summary>Mở đáp án (chỉ sau khi đã tự làm)</summary>

### L1.1
TCP: connection, reliable, ordered. UDP: datagram, no connection, best-effort. TCP có flow control; UDP nhẹ hơn.

### L1.2
Port trên wire là big-endian; host có thể little-endian → cần chuẩn hóa.

### L1.3
Windows: `INVALID_SOCKET`. POSIX: `-1`.

### L1.4
Linux/macOS: `close(fd)`. Windows: `closesocket(s)`.

### L1.5
Stack (struct local). Kernel socket state nằm kernel space.

### L2.1
Copy handle → hai owner gọi close → double-close UB / use-after-close.

### L2.2
Một cặp Startup/Cleanup per process (reference count nội bộ nếu nhiều guard — đơn giản: một guard ở `main`).

### L2.3
Blocking call bị interrupt → return -1 + EINTR; retry loop là idiomatic.

### L2.4
STREAM = TCP byte stream. DGRAM = UDP message boundaries (logical).

### L2.5
OS chọn ephemeral port tự do.

### L3.1 Solution sketch

Header `socket_raii.hpp` như Syntax section. Test: tạo/destroy 1000 socket trong loop — không tăng fd count (`lsof -p` macOS / `Get-Process` handle Win).

**Why:** RAII = Rule of Zero cho raw handle.

### L3.2

```cpp
int yes = 1;
setsockopt(s.get(), SOL_SOCKET, SO_REUSEADDR,
           reinterpret_cast<const char*>(&yes), sizeof(yes));
```

**TIME_WAIT:** socket vừa close ở state chờ — reuse cho dev restart nhanh.

### L3.3
In `addr.sin_addr.s_addr` sau `htonl` path — thấy byte order 7f 00 00 01.

### L4.1

```cpp
std::string socket_error_string(int err) {
#ifndef _WIN32
    return std::strerror(err);
#else
    char* msg = nullptr;
    FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM,
                   nullptr, err, 0, (LPSTR)&msg, 0, nullptr);
    std::string s = msg ? msg : "unknown";
    LocalFree(msg);
    return s;
#endif
}
```

### L4.2

```cpp
template<typename T> struct is_net_int : std::false_type {};
template<> struct is_net_int<uint16_t> : std::true_type {};
template<> struct is_net_int<uint32_t> : std::true_type {};
template<typename T>
auto ToNetwork(T v) -> std::enable_if_t<is_net_int<T>::value, T> {
    if constexpr (sizeof(T) == 2) return htons(v);
    else return htonl(v);
}
```

### L5.1

```cpp
struct AddrInfoGuard {
    addrinfo* ptr{};
    ~AddrInfoGuard() { if (ptr) freeaddrinfo(ptr); }
};
// getaddrinfo(..., &guard.ptr) then iterate guard.ptr->ai_next
```

**Complexity:** O(1) per socket op; getaddrinfo O(DNS).

**Alternative:** Boost.Asio `ip::tcp::resolver` (Bài 7).

**Common mistake:** quên `freeaddrinfo`.

</details>

## Debugging Challenge

Code buggy:

```cpp
Socket s{::socket(AF_INET, SOCK_STREAM, 0)};
sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = 8080;
inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr);
::bind(s.get(), (sockaddr*)&addr, sizeof(addr));
```

1. **Find:** Ít nhất 2 bug cross-platform.
2. **Explain:** Hậu quả bind fail / port sai.
3. **Fix:** RAII + đúng API.
4. **Why:** Windows thiếu gì?
5. **Sanitizer:** ASan có bắt port bug không?

<details>
<summary>SPOILER — Debugging</summary>

1. `sin_port` thiếu `htons`. Windows: thiếu `WSAStartup`. C cast C-style nên tránh.
2. Bind fail hoặc connect tới sai port (hiển thị port ngẫu nhiên).
3. `htons(8080)`, `WinsockGuard`, `reinterpret_cast<sockaddr*>` hoặc `sockaddr_cast` helper.
4. Windows: mọi socket API cần Winsock initialized.
5. ASan **không** — logic/endian bug; dùng debugger + log `ntohs(sin_port)`.

</details>

## Quiz

1. TCP reliable nghĩa là gì ở tầng transport?
2. `htonl` viết tắt của gì?
3. Tại sao socket RAII move-only?
4. Winsock cần init gì trước `socket()`?
5. UDP có `accept()` không?

## Homework

1. Viết `socket_raii.hpp` dùng chung Bài 2–7; test trên OS của bạn.
2. Vẽ diagram TCP 3-way handshake (SYN, SYN-ACK, ACK) — ghi state CLOSED → ESTABLISHED.
3. Đọc Beej's Guide §5.1–5.5 (TCP/IP overview) — tóm 5 bullet.

## What You Should Remember

- **TCP** = stream reliable; **UDP** = datagram best-effort.
- Wire integers → **network byte order** (`htons`/`htonl`).
- **Winsock ≠ POSIX** — type, close, init, error function khác nhau.
- **RAII move-only Socket** — không leak, không double-close.
- `send`/`recv` **partial I/O** — bài sau xử lý loop.

## Next Lesson

**Bài 2 — Minimal TCP Echo Server/Client**.
