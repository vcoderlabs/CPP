# Bài 5 — Scalability Patterns: Sharding, Workers & Load Distribution

> Phase 15 · Game Server · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt **vertical scale** vs **horizontal scale** cho game server.
2. Hiểu **sharding** world/player theo zone, instance, hoặc hash.
3. Thiết kế **worker pool** cho I/O vs simulation vs background jobs.
4. Nhận diện bottleneck: CPU simulate, bandwidth, connection count, DB.
5. Vẽ kiến trúc multi-process conceptual — không cần deploy cloud thật.

## Điều kiện tiên quyết

- Phase 9: thread pool, job system.
- Phase 15 Bài 1–4: tick loop, sessions, protocol.
- Phase 13: profiling mindset.

## Khái niệm

**Vertical scaling**: máy mạnh hơn (CPU/RAM). **Horizontal**: nhiều process/máy chia tải.

Game server thường hit limit một process:
- ~N concurrent connections (OS fd, memory per conn).
- Tick CPU khi entity count tăng.
- Bandwidth egress cap.

**Sharding** chia population:
- **Zone shard**: map A → server 1, map B → server 2.
- **Instance shard**: dungeon copy riêng per party.
- **Layer shard**: chat/global vs gameplay process.

**Worker pool** (conceptual roles):

```text
[ Gateway ] ──▶ [ World Server A ] [ World Server B ]
                    │ job pool          │
                    ▼                   ▼
              simulate tick        simulate tick
              [ DB writer worker ]  (async persistence)
```

## Mental Model

```text
Players 1..1000
        │
   Gateway (auth, route)
        │
   ┌────┴────┐
Shard A   Shard B
(Zone 1)  (Zone 2)
 500 pl     500 pl
 20 Hz       20 Hz
```

Cross-shard travel = handoff session + migrate entity state (phức tạp — capstone extension).

## Syntax

Routing table conceptual:

```cpp
struct ShardInfo {
    std::string host;
    std::uint16_t port{};
    std::uint32_t zone_id{};
};

class ShardRouter {
public:
    ShardInfo route_for_position(float x, float y) const {
        const auto zone = zone_map_.lookup(x, y);
        return shards_.at(zone);
    }
private:
    std::unordered_map<ZoneId, ShardInfo> shards_;
};
```

Worker submit job (Phase 9 pattern):

```cpp
thread_pool_.submit([path_request = std::move(req)] {
    auto result = compute_path(path_request);
    path_results_.publish(result);
});
// Tick thread merge results — không block simulate
```

## Ví dụ 1 — Beginner

Một process, một thread simulate — đủ cho prototype 10–50 players. Scale path: profile trước, shard sau.

## Ví dụ 2 — Real World

MMO zone server:

- Gateway xác thực, trả `ShardEndpoint`.
- Client reconnect trực tiếp tới zone server.
- Zone server không gọi DB mỗi tick — batch qua persistence worker (Bài 6).

## Ví dụ 3 — Common Mistake

```cpp
// "Scale" bằng 1000 threads — one per player
for (auto& p : players) {
    std::thread([ &p ] { p.simulate(); }).detach();
}
```

- Data race trên world.
- Context switch overhead khổng lồ.
- Không phải scalability — là bug architecture.

## Ví dụ 4 — Professional

**Interest management** giảm O(players²) broadcast:

- Spatial grid: mỗi entity chỉ notify neighbors trong cell.
- Worker build visibility sets song song; tick thread apply snapshot per client list.

Conceptual — đo bandwidth trước/sau (Phase 13).

## Common Mistakes

1. Shard quá sớm trước khi đo bottleneck.
2. Shared mutable world across threads without design.
3. Gateway là SPOF không có failover plan (conceptual ít nhất).
4. Sticky session sai khi rebalance shard.
5. Quên backpressure khi shard overload → accept queue vô hạn.

## Deep Dive

### 1. Stateless vs stateful

Gateway/stateless dễ scale horizontal. World server **stateful** — migration costly.

### 2. Load metrics

- CPU ms/tick
- P99 tick duration
- Connections per process
- Outbound Mbps
- DB write queue depth

### 3. Matchmaking / instance

Instanced dungeon = shard lifecycle ngắn: spawn process hoặc pool slot, destroy khi empty.

## Practice

### Level 1 — Basic (~5)

1. Vertical vs horizontal scale?
2. Shard là gì?
3. Gateway làm gì?
4. Vì sao 1000 threads/player sai?
5. Stateful server khó scale hơn stateless ở điểm nào?

### Level 2 — Understanding (~5)

1. Zone shard vs instance shard use case?
2. Job pool trong tick pipeline — job nào an toàn parallel?
3. Cross-shard handoff cần transfer data gì?
4. Interest management giải quyết gì?
5. Backpressure policy 3 câu?

### Level 3 — Application (~3)

1. Vẽ diagram kiến trúc 1 gateway + 2 zone server cho game 2 map.
2. Implement `ShardRouter` mock với 4 zones.
3. Liệt kê metrics cần log cho scale decision.

### Level 4 — Challenge (~2)

1. Thiết kế queue khi shard đầy — reject, queue, redirect?
2. Prototype spatial grid notify O(k) thay O(n²).

### Level 5 — Expert Challenge

1. So sánh Kubernetes scale stateful pod vs dedicated game server binaries — trade-off conceptual.

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 1
Client → Gateway auth → JSON/ binary `Redirect{host,port,zone}` → client connect zone direct.

### Level 4 — Bài 1
Gameplay thường queue/login wait; không unbounded accept — UX message + retry shard khác nếu có.

</details>

## Debugging Challenge

Server 200 players, CPU tick 40ms (budget 50ms). Dev thêm thread per connection vẫn lag. Root cause và hướng fix đúng?

## Quiz

1. Khi nào shard theo zone hợp lý?
2. Worker pool AI pathfinding — merge point ở đâu?
3. Gateway bottleneck symptom?
4. Instance dungeon lifecycle?
5. Profile metric quan trọng nhất trước sharding?

## Homework

1. Viết architecture doc 2 trang cho game target scale (CCU goal).
2. Spreadsheet ước lượng bandwidth: P players, E entity, R Hz, B bytes/entity.
3. Sketch capstone M08 performance pass liên kết sharding (nếu cần).

## What You Should Remember

- Measure → bottleneck → pattern (không shard mù).
- Stateful world = shard + handoff problem.
- Parallelize safe work (pathfinding, visibility), merge at tick boundary.
- Gateway/route + zone simulate + async workers = pattern phổ biến.

## Next Lesson

`lesson06-persistence-touchpoints.md` — database/file touchpoints, không đào sâu DB engineering.
