# Bài 2 — Session & Connection Management

> Phase 15 · Game Server · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Mô hình hóa **connection lifecycle**: connect → auth → in-game → disconnect/reconnect.
2. Thiết kế **session** tách biệt khỏi socket (socket chết ≠ player biến mất ngay).
3. Xử lý heartbeat, idle timeout, graceful vs abrupt disconnect.
4. Map `connection_id` ↔ `player_id` ↔ `world_shard` an toàn với concurrency.
5. Tránh leak session và dangling pointer khi client drop.

## Điều kiện tiên quyết

- Phase 10: TCP lifecycle, heartbeat intro.
- Phase 15 Bài 1: tick loop, inbound message queue.
- Phase 3: RAII, smart pointers.

## Khái niệm

**Connection** = transport layer (socket, buffer, IP). **Session** = logical player presence (account, character, permissions, last tick active).

Một player reconnect có thể có **connection mới** nhưng **session cũ** (grace period):

```text
CONNECT → AUTH → JOIN_WORLD → PLAYING → DISCONNECT
                ↑                              │
                └──────── RECONNECT (session) ──┘
```

Object lifetime:
- `Connection`: tạo khi `accept()`, hủy khi socket close (RAII wrapper).
- `Session`: tạo sau auth thành công; có thể outlive connection vài phút (reconnect window).
- `PlayerEntity` trong world: gắn session; remove sau timeout hoặc logout explicit.

## Mental Model

```text
ConnectionManager                SessionRegistry
┌─────────────────┐             ┌──────────────────┐
│ conn_7 (socket) │──maps to──▶ │ session_42       │
│ conn_9 (socket) │             │  player_id: 42   │
└─────────────────┘             │  state: Playing  │
                                │  last_seen: tick │
                                └────────┬─────────┘
                                         │
                                         ▼
                                  World / ECS entity
```

## Syntax

```cpp
enum class SessionState { Connecting, Authenticated, InWorld, Disconnecting, Gone };

struct Session {
    std::uint64_t session_id{};
    std::uint64_t player_id{};
    SessionState state{SessionState::Connecting};
    std::uint32_t last_seen_tick{};
    std::optional<std::uint64_t> active_connection_id{};
};

class SessionRegistry {
public:
    Session* find_by_player(std::uint64_t player_id);
    Session* attach_connection(std::uint64_t session_id, std::uint64_t conn_id);
    void mark_seen(Session& s, std::uint32_t tick);
    void purge_expired(std::uint32_t current_tick, std::uint32_t timeout_ticks);

private:
    std::unordered_map<std::uint64_t, Session> by_session_id_;
    std::unordered_map<std::uint64_t, std::uint64_t> player_to_session_;
    std::mutex mutex_;  // hoặc shard lock
};
```

Initialization vs assignment: `Session s{}` value-init; `state` enum default Connecting.

## Ví dụ 1 — Beginner

Heartbeat đơn giản — client gửi ping mỗi 5 giây, server cập nhật `last_seen`:

```cpp
void on_ping(Session& session, std::uint32_t current_tick) {
    session.last_seen_tick = current_tick;
}
```

Timeout: nếu `current_tick - last_seen_tick > timeout_ticks` → chuyển `Disconnecting`, remove khỏi world ở tick sau.

## Ví dụ 2 — Real World

Reconnect trong 30 giây giữ inventory/position:

```cpp
void on_disconnect(Connection& conn, SessionRegistry& registry, World& world) {
    if (auto* session = registry.find_by_connection(conn.id())) {
        session->active_connection_id = std::nullopt;
        session->state = SessionState::Disconnecting;
        world.mark_player_afk(session->player_id);  // không simulate input
        registry.schedule_removal(session->session_id, kReconnectGraceTicks);
    }
}

void on_reconnect(Connection& new_conn, std::uint64_t resume_token,
                  SessionRegistry& registry) {
    if (auto* session = registry.find_by_token(resume_token)) {
        if (session->state == SessionState::Disconnecting) {
            session->active_connection_id = new_conn.id();
            session->state = SessionState::InWorld;
            registry.cancel_removal(session->session_id);
        }
    }
}
```

`resume_token` phát hành lúc auth — stored client-side, không phải password.

## Ví dụ 3 — Common Mistake

```cpp
Player* get_player(Connection& c) {
    return c.user_data;  // raw pointer, set lúc login
}

void on_close(Connection& c) {
    delete get_player(c);  // delete entity
    // socket wrapper destructor — OK
}
// Client reconnect 5s sau → player mất vĩnh viễn, inventory gone
```

- Raw owning pointer trên connection → ownership mơ hồ.
- Disconnect = delete ngay → không reconnect.
- Fix: session registry owns lifecycle; world entity refcount hoặc session_id index.

## Ví dụ 4 — Professional

Shard session theo `player_id % num_shards` để giảm lock contention:

```cpp
class ShardedSessionRegistry {
public:
    Session& get_or_create(std::uint64_t player_id) {
        return shards_[player_id % shards_.size()].get_or_create(player_id);
    }
private:
    std::vector<SessionRegistry> shards_;  // mỗi shard một mutex
};
```

Cross-shard lookup hiếm (admin tools); gameplay path chỉ touch một shard.

## Common Mistakes

1. Nhầm connection ID với player ID trong protocol.
2. Không invalidate session khi auth fail half-open.
3. Giữ `shared_ptr<Connection>` trong session gây cycle.
4. Timeout quá ngắn → mobile/WiFi flapping kick liên tục.
5. Quên thread-safe khi network thread và tick thread cùng đọc registry.

## Deep Dive

### 1. Half-open connections

TCP có thể "chết" mà process không biết đến khi timeout. Heartbeat **application-level** bắt buộc cho game server.

### 2. Backpressure

Nếu client không đọc outbound, send buffer đầy → cần policy: drop low-priority, disconnect slow consumer, hoặc interest management (bài sau).

### 3. Auth touchpoint

Session bắt đầu thật sự **sau** auth — trước đó chỉ là unauthenticated connection với rate limit chặt.

## Practice

### Level 1 — Basic (~5)

1. Connection khác session ở điểm nào?
2. Heartbeat giải quyết vấn đề gì TCP không tự làm đủ?
3. `SessionState` enum giúp gì?
4. Vì sao cần `last_seen_tick` thay vì `last_seen_time` tùy chọn?
5. Grace period reconnect là gì?

### Level 2 — Understanding (~5)

1. Vẽ lifecycle từ connect đến reconnect thành công.
2. Ai owns `PlayerEntity` — connection, session, hay world?
3. Mutex trên toàn registry vs sharding — trade-off?
4. Resume token khác session cookie web thế nào?
5. AFK player trong world có nên nhận simulation không?

### Level 3 — Application (~3)

1. Implement `SessionRegistry` với `create`, `find_by_player`, `purge_expired`.
2. Thêm `ConnectionManager` map `conn_id → session_id` (optional).
3. Viết unit test: disconnect → grace → reconnect restore session.

### Level 4 — Challenge (~2)

1. Thiết kế message flow auth: `LoginRequest` → `LoginResponse` + token.
2. Handle double-login: cùng account connect từ 2 client — policy kick old / reject new?

### Level 5 — Expert Challenge

1. Thiết kế session migration khi player chuyển shard/world server — data nào transfer?

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 1
`purge_expired`: duyệt sessions, nếu `Disconnecting && current_tick - last_seen > grace` → erase maps, notify world.

### Level 4 — Bài 2
Phổ biến MMO: kick session cũ (notify "logged in elsewhere") — document rõ cho client.

</details>

## Debugging Challenge

```cpp
std::unordered_map<int, Player*> players;

void on_packet(int conn, Packet p) {
    if (p.type == Login) {
        players[conn] = new Player{p.name};
    }
    if (p.type == Move) {
        players[conn]->x += p.dx;  // UB nếu chưa login
    }
}
```

1. Bug tiềm ẩn?
2. Memory leak scenario?
3. Fix bằng session state machine?

## Quiz

1. Khi nào xóa session khỏi registry?
2. Heartbeat interval phụ thuộc gì?
3. `weak_ptr` dùng ở đâu trong session graph?
4. Unauthenticated connection nên rate-limit thế nào?
5. Grace period dài quá rủi ro gì?

## Homework

1. Hoàn thiện session registry + tests (Catch2).
2. Viết state diagram (Mermaid) cho connection/session lifecycle.
3. Tích hợp heartbeat vào tick loop Phase 15 Bài 1 skeleton.

## What You Should Remember

- Connection ≠ Session ≠ Player entity — ba layer, ba lifetime.
- Heartbeat + timeout = phát hiện ghost clients.
- Reconnect grace = UX tốt hơn without sacrificing authority.
- Ownership rõ ràng — Rule of 0/unique_ptr/registry owns.

## Next Lesson

`lesson03-protocol-serialization.md` — thiết kế wire protocol và serialize game state hiệu quả.
