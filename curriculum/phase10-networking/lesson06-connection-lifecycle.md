# Bài 6 — Connection Lifecycle: Heartbeat, Timeout, Reconnect

> Phase 10 · Networking · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Thiết kế **connection state machine**: Connecting → Active → Idle → Dead → Closed.
2. Implement **heartbeat / keepalive** (PING/PONG opcode) phát hiện dead peer.
3. Áp dụng **read/write timeout** (`SO_RCVTIMEO`/`SO_SNDTIMEO` hoặc poll deadline).
4. Xử lý **reconnect** phía client — exponential backoff, session token (concept).
5. **Graceful disconnect** vs **hard close** — game kick vs crash.

## Điều kiện tiên quyết

- Bài 10.3: opcode framing PING/PONG.
- Bài 10.4–10.5: multi-client / thread pool.
- Phase 9: chrono, atomic.

## Khái niệm

### Tại sao cần lifecycle?

TCP **không báo** peer crash ngay — connection có thể **half-open** (một bên chết, bên kia treo).

Game cần:
- Phát hiện AFK / mất mạng.
- Giải phóng slot player.
- Sync state khi reconnect.

### State machine

```
                    connect OK
   [Closed] ─────────────────▶ [Active]
       ▲                           │
       │                           │ no data > idle_timeout
       │                           ▼
       │                        [Idle]
       │                           │
       │    heartbeat fail         │ ping timeout
       └────────────────────────── [Dead]
                close                   │
                                        ▼
                                   [Closed]
```

### Heartbeat protocol

| Opcode | Direction | Payload | Response |
|--------|-----------|---------|----------|
| PING | either | optional timestamp u64 | PONG echo timestamp |
| PONG | reply | same timestamp | — |

Server rule: nếu `now - last_seen > 30s` → send PING; nếu không PONG trong 10s → disconnect.

Client rule: respond PONG ngay khi nhận PING.

## Mental Model

### Time tracking per connection

```cpp
struct ConnectionState {
    Socket sock;
    MessageReader reader;
    std::chrono steady_clock::time_point last_activity;
    std::chrono::steady_clock::time_point last_ping_sent;
    bool awaiting_pong{false};
};
```

**steady_clock** — monotonic, không bị NTP jump.

### Timeout layers

| Layer | Mechanism | Detects |
|-------|-----------|---------|
| TCP keepalive | `SO_KEEPALIVE` OS | Dead peer (chậm, OS-dependent) |
| App heartbeat | PING/PONG | Logic AFK, load balancer idle |
| Socket timeout | `SO_RCVTIMEO` | Block recv quá lâu |
| poll timeout | `poll(..., ms)` | Idle tick server |

Curriculum ưu tiên **app heartbeat** — kiểm soát được.

## Syntax

### Socket receive timeout (cross-platform)

```cpp
void set_recv_timeout_ms(native_socket_t s, int ms) {
#ifdef _WIN32
    DWORD tv = static_cast<DWORD>(ms);
    setsockopt(s, SOL_SOCKET, SO_RCVTIMEO, (char*)&tv, sizeof(tv));
#else
    timeval tv{};
    tv.tv_sec  = ms / 1000;
    tv.tv_usec = (ms % 1000) * 1000;
    setsockopt(s, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
#endif
}
```

Recv sau timeout → error `WSAETIMEDOUT` / `EAGAIN`/`EWOULDBLOCK` tùy platform.

### Heartbeat tick (server)

```cpp
using clock = std::chrono::steady_clock;
constexpr auto kIdleLimit = std::chrono::seconds(30);
constexpr auto kPongWait  = std::chrono::seconds(10);

void tick_connection(ConnectionState& c) {
    auto now = clock::now();
    if (c.awaiting_pong && now - c.last_ping_sent > kPongWait) {
        disconnect(c, "pong timeout");
        return;
    }
    if (!c.awaiting_pong && now - c.last_activity > kIdleLimit) {
        send_ping(c);
        c.awaiting_pong = true;
        c.last_ping_sent = now;
    }
}
```

Gọi `tick_connection` mỗi poll cycle hoặc timer thread.

### Client reconnect với backoff

```cpp
int attempt = 0;
while (running) {
    try {
        Socket s = connect_with_timeout(host, port, 5000);
        attempt = 0;
        run_session(s);
    } catch (...) {
        int delay_ms = std::min(30000, 1000 * (1 << attempt));
        ++attempt;
        std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
    }
}
```

### Graceful disconnect packet

```cpp
enum Opcode : uint16_t { Disconnect = 99 };
// send Disconnect + reason string before close
// peer recv → cleanup → close
```

## Ví dụ 1 — Beginner

Client nhận PING → trả PONG — in log RTT:

```cpp
if (opcode == Ping) {
    auto ts = read_u64_be(payload);
    send_pong(ts);
}
// server: rtt = now - ts
```

## Ví dụ 2 — Real World

MMORPG: disconnect grace 5s cho combat — state **Zombie** trước khi remove entity khỏi world (Phase 15).

Session token trong PONG payload để **resumed session** sau reconnect.

## Ví dụ 3 — Common Mistake

**Sai:** chỉ dựa TCP keepalive — default 2h trên Linux.

**Sai:** reset `last_activity` mọi lần poll wake — phải reset khi **có data/application message**.

**Sai:** gửi PING flood mỗi 100ms — bandwidth waste.

**Sai:** reconnect instant loop — hammer server DDoS self.

## Ví dụ 4 — Professional

```cpp
enum class ConnPhase { Handshake, Active, Draining, Closed };

void enter_draining(ConnectionState& c, std::string_view reason) {
    c.phase = ConnPhase::Draining;
    send_disconnect_notice(c, reason);
    c.drain_deadline = clock::now() + std::chrono::seconds(5);
}
// không nhận gameplay packet mới; flush outbound queue
```

## Common Mistakes

1. **system_clock** cho timeout — NTP jump.
2. **Không clear awaiting_pong** khi nhận bất kỳ data — policy sai; nên clear on PONG.
3. **Half-open** — cần send probe (PING) detect.
4. **Reconnect không idempotent** — duplicate login.
5. **Timeout quá ngắn** trên mobile NAT — false kick.

## Deep Dive

### TCP_USER_TIMEOUT (Linux)

Fine-grained dead connection — complement app heartbeat.

### WebSocket ping (comparison)

WS frame ping/pong — same idea at different layer.

### Session resumption

Token + server-side state TTL map — reconnect gửi `RESUME token` thay login lại.

## Practice

### Level 1 — Basic (~5)

**L1.1** Half-open connection là gì?

**L1.2** Heartbeat app-layer vs TCP keepalive?

**L1.3** steady_clock vs system_clock?

**L1.4** PING không PONG trong 10s — action?

**L1.5** Exponential backoff first 3 delay?

### Level 2 — Understanding (~5)

**L2.1** last_activity update khi nào?

**L2.2** Graceful vs hard close?

**L2.3** recv timeout vs poll timeout?

**L2.4** Zombie player state purpose?

**L2.5** NAT idle timeout liên quan heartbeat?

### Level 3 — Application (~3)

**L3.1** Add PING/PONG to pooled server; kick idle 60s.

**L3.2** Client auto-reconnect backoff max 30s.

**L3.3** Measure RTT print mỗi PONG.

### Level 4 — Challenge (~2)

**L4.1** Draining phase — reject new gameplay packets.

**L4.2** Server-wide tick thread gọi tick_connection mỗi 1s.

### Level 5 — Expert Challenge

**L5.1** Session token map `uuid → player_id` survive reconnect; duplicate token reject.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
Một bên nghĩ connected, peer đã crash không FIN/RST rõ.

### L1.2
App: fast, configurable. TCP keepalive: slow OS default.

### L1.3
steady monotonic; system wall clock có thể jump.

### L1.4
disconnect(c).

### L1.5
~1s, 2s, 4s (cap 30s).

### L3.1
Integrate opcode Ping/Pong Bài 3; poll timeout 1s calls tick.

### L3.2
Reconnect loop Syntax; reset attempt on successful connect.

### L3.3
`rtt_ms = duration_cast<ms>(now - from_ts).count()`.

### L4.1
if (phase == Draining && !is_control_opcode) drop;

### L5.1

```cpp
std::unordered_map<std::string, Session> sessions_;
// RESUME: lookup token, rebind socket, erase old fd
```

**Complexity:** tick O(C) connections per second.

**Alternative:** hierarchical timer wheel for many connections.

</details>

## Debugging Challenge

Server kick client sau 5s dù client gửi data — bug: `last_activity` chỉ update on PING. Fix?

<details>
<summary>SPOILER — Debugging</summary>

Update `last_activity` on any valid application message AND on recv bytes. Heartbeat only when truly idle.

</details>

## Quiz

1. Vì sao TCP không đủ detect crash nhanh?
2. Heartbeat opcode pair?
3. Backoff tránh gì?
4. Draining phase làm gì?
5. SO_RCVTIMEO effect?

## Homework

1. Implement lifecycle spec: timers + state diagram paste vào README project.
2. Test: kill -9 client, measure server detect time.
3. Compare TCP keepalive defaults Linux vs Windows (research 1 paragraph).

## What You Should Remember

- **Half-open** cần app-level probe (PING/PONG).
- Dùng **steady_clock** cho timeout.
- **Reconnect backoff** — không hammer server.
- **Graceful disconnect** packet + draining phase.
- Lifecycle gắn với **opcode protocol** (Bài 3) và **pool** (Bài 5).

## Next Lesson

**Bài 7 — Intro Async I/O (Asio conceptual)**.
