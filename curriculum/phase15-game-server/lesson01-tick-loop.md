# Bài 1 — Server Tick Loop & Authoritative Simulation

> Phase 15 · Game Server & High-Performance Server Architecture · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu vì sao game server multiplayer cần **tick loop cố định** thay vì update theo frame client.
2. Thiết kế được vòng lặp **authoritative simulation** — server là nguồn sự thật duy nhất.
3. Phân tách rõ **network I/O thread** vs **simulation thread** (hoặc job system).
4. Tính được tick rate, delta time, và backlog khi server chậm.
5. Viết được skeleton tick loop C++ tối thiểu với fixed timestep.

## Điều kiện tiên quyết

- Phase 9 (concurrency): thread, mutex, condition variable, thread pool.
- Phase 10 (networking): TCP server, connection lifecycle.
- Phase 14 (game loop): fixed vs variable timestep, ECS cơ bản.
- Editor: **VS Code**. Toolchain: **Windows / macOS / Linux**.

## Khái niệm

**Authoritative server** nghĩa là: mọi thay đổi gameplay có ý nghĩa (vị trí hợp lệ, damage, loot, quest state) chỉ được **chấp nhận** khi server xác nhận. Client chỉ gửi **input/intent**, không tự gán kết quả cuối.

**Tick loop** là vòng lặp server chạy theo bước thời gian cố định (ví dụ 20 Hz = 50 ms/tick, 30 Hz ≈ 33 ms/tick):

```text
while running:
    accumulate real_time
    while accumulated >= tick_duration:
        process_inbound_messages()   // input từ clients
        simulate_world(tick_dt)      // physics, AI, combat rules
        build_outbound_snapshots()   // state gửi về clients
        accumulated -= tick_duration
    sleep_or_do_light_work()
```

Compiler không "biết" tick loop — đây là kiến trúc runtime. Object sống trên stack (biến loop), heap (world state, connection buffers), hoặc static (singleton config — tránh nếu có thể).

## Mental Model

```text
CLIENT                    SERVER (authoritative)
──────                    ──────────────────────
WASD input  ──────────▶   Queue per connection
                          │
                          ▼
                    [Tick N @ 50ms]
                    ├─ Apply inputs (validated)
                    ├─ Simulate ECS/world
                    ├─ Resolve collisions/combat
                    └─ Snapshot diff → broadcast
                          │
State render ◀──────────  Position HP inventory...
(local display only)
```

Stack frame mỗi tick: biến `dt`, iterator tạm. Heap: `World`, `std::vector<Connection>`, component storage ECS. Lifetime world = process lifetime (RAII shutdown graceful).

## Syntax

Skeleton fixed timestep (C++20):

```cpp
#include <chrono>
#include <thread>

constexpr auto kTickDuration = std::chrono::milliseconds{50}; // 20 Hz

void run_server_tick_loop(ServerWorld& world, MessageQueue& inbound) {
    using clock = std::chrono::steady_clock;
    auto accumulated = clock::duration::zero();
    auto previous = clock::now();

    while (world.is_running()) {
        const auto now = clock::now();
        accumulated += now - previous;
        previous = now;

        while (accumulated >= kTickDuration) {
            inbound.drain_into(world);      // apply validated inputs
            world.simulate(kTickDuration);  // authoritative step
            world.broadcast_snapshots();    // outbound
            accumulated -= kTickDuration;
        }

        std::this_thread::sleep_for(std::chrono::milliseconds{1});
    }
}
```

`simulate` nhận **duration**, không nhận "frame count" — tránh drift tích lũy sai logic.

## Ví dụ 1 — Beginner

Tick counter đơn giản in ra mỗi 50 ms:

```cpp
#include <chrono>
#include <iostream>
#include <thread>

int main() {
    constexpr auto tick = std::chrono::milliseconds{50};
    int tick_id = 0;
    auto next = std::chrono::steady_clock::now();

    for (int i = 0; i < 10; ++i) {
        next += tick;
        std::this_thread::sleep_until(next);
        std::cout << "tick " << ++tick_id << '\n';
    }
}
```

- `tick_id` trên stack, lifetime = vòng `for`.
- `sleep_until(next)` giữ nhịp ổn định hơn `sleep(50)` lặp lại (tránh drift).

## Ví dụ 2 — Real World

Server MMORPG-lite: mỗi tick cập nhật vị trí player từ velocity đã validate:

```cpp
struct Transform { float x{}, y{}; };
struct Velocity { float vx{}, vy{}; };

void simulate_players(std::span<PlayerEntity> players, float dt_seconds) {
    for (auto& p : players) {
        p.transform.x += p.velocity.vx * dt_seconds;
        p.transform.y += p.velocity.vy * dt_seconds;
        clamp_to_world_bounds(p.transform);
    }
}
```

Server đọc input queue → set `velocity` (có giới hạn tốc độ) → `simulate_players`. Client **không** tự cộng vị trí permanent; chỉ dự đoán tạm (bài 4).

## Ví dụ 3 — Common Mistake

```cpp
void bad_loop(GameWorld& world) {
    while (world.running) {
        auto start = now();
        world.simulate(get_variable_delta()); // delta = thời gian frame thực
        world.broadcast();
        sleep_to_cap_fps(start);
    }
}
```

Sai ở đâu?

- Variable delta làm simulation **không deterministic** giữa các client/server replay.
- Combat timing, cooldown, physics phụ thuộc FPS thực → exploit / desync.
- Compiler không báo lỗi; bug là **logic kiến trúc**, phát hiện khi replay hoặc load test.

## Ví dụ 4 — Professional

Tách **network pump** và **simulation tick** qua lock-free queue hoặc double-buffer:

```cpp
class ServerRuntime {
public:
    void network_thread(ConnectionManager& cm) {
        while (running_) {
            cm.poll_and_enqueue(inbound_);  // non-blocking I/O
        }
    }

    void simulation_thread() {
        while (running_) {
            tick_once();  // fixed 50ms — chỉ thread này mutate World
        }
    }

private:
    void tick_once() {
        inbound_.swap_and_drain(pending_inputs_);
        world_.apply_inputs(pending_inputs_);
        world_.simulate(kTickDt);
        outbound_.publish(world_.capture_snapshot());
    }

    SpscQueue<InputEvent> inbound_;
    World world_;
    std::atomic<bool> running_{true};
};
```

Quy tắc: **một writer** cho world state mỗi tick (tránh data race). Network thread chỉ enqueue; simulation thread authoritative mutate.

## Common Mistakes

1. Cho client gửi "tôi đang ở (x,y)" thay vì "tôi nhấn phím trái".
2. Dùng variable timestep trên server authoritative.
3. Simulate và blocking `recv()` trên cùng thread → tick stall khi latency cao.
4. Không giới hạn số input xử lý/tick → flood exploit.
5. Quên đo thời gian simulate thực vs tick budget (50 ms).

## Deep Dive

### 1. Chọn tick rate

| Rate | Tick ms | Trade-off |
|------|---------|-----------|
| 10 Hz | 100 ms | Ít CPU/bandwidth; cảm giác laggy cho action |
| 20 Hz | 50 ms | Phổ biến MMO/strategy |
| 30–60 Hz | 16–33 ms | Action/FPS-like; CPU cao hơn |

Bandwidth ∝ số entity × tần suất snapshot × kích thước state.

### 2. Catch-up ticks (spiral of death)

Nếu `accumulated` > nhiều tick liên tiếp, server cố "bắt kịp" → CPU spike → càng chậm. Giải pháp chuyên nghiệp: **cap max ticks/frame** (vd. tối đa 3 tick catch-up), sau đó drop hoặc time-slice.

### 3. Determinism & replay

Fixed tick + deterministic simulate → có thể record input stream và replay debug. UB (uninitialized, data race) phá determinism — dùng sanitizers.

## Practice

### Level 1 — Basic (~5)

1. 20 Hz tương đương bao nhiêu ms/tick?
2. Authoritative server nghĩa là gì trong một câu?
3. Input client nên gửi state hay intent?
4. `steady_clock` vs `system_clock` — cái nào cho tick loop?
5. Vì sao server không nên tin vị trí client gửi trực tiếp?

### Level 2 — Understanding (~5)

1. Giải thích spiral of death trong fixed timestep catch-up.
2. Vì sao tách network thread và simulation thread?
3. Một tick gồm những phase nào (thứ tự)?
4. ECS Phase 14 gắn với tick loop thế nào?
5. So sánh 20 Hz vs 60 Hz cho game turn-based vs action.

### Level 3 — Application (~3)

1. Viết tick loop 20 Hz chạy 100 tick, in `tick_id` và thời gian drift so với lý tưởng.
2. Thiết kế struct `InputEvent` (player_id, move_dir, tick_seq) và queue nhận input trước simulate.
3. Thêm cap max 3 catch-up ticks/tick loop iteration.

### Level 4 — Challenge (~2)

1. Đo thời gian `simulate()` giả lập (sleep 10ms) — log warning khi vượt 80% tick budget.
2. Sketch double-buffer snapshot: writer tick N, reader network gửi tick N-1.

### Level 5 — Expert Challenge

1. Thiết kế tick loop tích hợp thread pool: AI pathfinding song song, merge kết quả trước combat resolve — liệt kê race cần tránh.

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 1
1. 50 ms/tick.
2. Server quyết định kết quả gameplay cuối cùng.
3. Intent (input).
4. `steady_clock` — monotonic, không bị chỉnh giờ OS làm lệch.
5. Client có thể cheat teleport / speed hack.

### Level 3 — Bài 1 gợi ý
Dùng `steady_clock::now()` mỗi tick, so sánh với `tick_id * 50ms` từ start.

### Level 3 — Bài 3
```cpp
int catch_up = 0;
while (accumulated >= kTickDuration && catch_up < 3) {
    tick_once();
    accumulated -= kTickDuration;
    ++catch_up;
}
```

### Level 4 — Bài 1
Đo bằng `std::chrono` quanh `simulate()`; if duration > kTickDuration * 0.8 → log.

</details>

## Debugging Challenge

```cpp
void server_loop(World& w) {
    while (true) {
        for (auto& c : w.clients) {
            auto msg = blocking_recv(c);  // có thể block vài giây
            apply(w, msg);
        }
        w.simulate(0.016f);  // "60 fps"
    }
}
```

1. Tìm ít nhất 3 vấn đề kiến trúc.
2. Có data race tiềm ẩn nếu thêm thread broadcast không?
3. Sanitizer nào giúp gì?

Gợi ý: blocking recv trong loop chính; variable dt; không fixed tick; single-thread nhưng thiết kế scale kém.

## Quiz

1. Fixed timestep giúp gì cho determinism?
2. Ai được phép mutate authoritative world state?
3. Input flood vào một tick xử lý thế nào?
4. Snapshot là gì so với full state mỗi tick?
5. Khi simulate > tick budget, bạn làm gì (profiling trước, optimize sau)?

## Homework

1. Implement tick loop 20 Hz với metric: avg tick time, max tick time, số catch-up/tick.
2. Viết doc 1 trang: tick pipeline cho game bạn muốn làm (genre, rate, phases).
3. Đọc lại Phase 14 game loop — so sánh client fixed timestep vs server tick.

## What You Should Remember

- Server authoritative = server simulate, client display.
- Fixed tick rate = predictable simulation + bandwidth + debug replay.
- Tách I/O khỏi simulate; một writer cho world/tick.
- Đo tick budget trước khi tối ưu — Phase 13 discipline.

## Next Lesson

Bài tiếp theo: `lesson02-session-management.md` — quản lý connection, session, authentication, reconnect, và timeout ở quy mô nhiều client.
