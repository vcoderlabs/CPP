# Bài 6 — Persistence Layer Touchpoints

> Phase 15 · Game Server · Độ khó ★★★★☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Xác định **dữ liệu nào** cần persist vs ephemeral simulation state.
2. Thiết kế **touchpoints**: login load, periodic save, logout flush, crash recovery policy.
3. Tách **game tick path** khỏi blocking I/O DB — async queue pattern.
4. So sánh file-based vs embedded SQL (SQLite) vs remote DB — trade-off cho capstone.
5. Tránh duplicate write, lost update, và persist giữa tick half-applied state.

## Điều kiện tiên quyết

- Phase 15 Bài 1–5.
- Phase 3: RAII, error handling.
- Phase 11: testing basics.

## Khái niệm

**Ephemeral state**: vị trí tạm combat, projectile — rebuild từ simulation. **Durable state**: inventory, quest progress, currency, level — survive restart.

Persistence **touchpoint** = ranh giới code game server gọi storage — không phải toàn bộ ORM/DB admin.

Nguyên tắc vàng:

```text
Tick loop KHÔNG blocking fsync()/SQL
         │
         ▼
   PersistQueue ──▶ Worker thread ──▶ Disk/DB
```

## Mental Model

```text
Login ──▶ LoadPlayerSnapshot ──▶ spawn InWorld
              (async before join)

Playing ──▶ dirty flags on inventory change
         ──▶ batch save every N sec OR on logout

Logout ──▶ SavePlayerSnapshot (blocking OK on disconnect path)
Crash   ──▶ last periodic save — chấp nhận mất vài giây (document RPO)
```

RPO = Recovery Point Objective; RTO = Recovery Time Objective — biết mất bao nhiêu progress là acceptable.

## Syntax

Dirty flag + async save job:

```cpp
struct PlayerPersistence {
    std::uint64_t player_id{};
    Inventory inventory{};
    bool dirty{false};
};

class PersistQueue {
public:
    void enqueue_save(PlayerPersistence snap) {
        std::lock_guard lock(mutex_);
        queue_.push(std::move(snap));
        cv_.notify_one();
    }

    void worker_loop() {
        while (running_) {
            auto job = pop_blocking();
            storage_.write(job);  // file or SQL — not on tick thread
        }
    }
private:
    std::queue<PlayerPersistence> queue_;
    std::mutex mutex_;
    std::condition_variable cv_;
    std::atomic<bool> running_{true};
};
```

Tick thread chỉ `enqueue_save` copy snapshot **immutable** đã serialize.

## Ví dụ 1 — Beginner

File save JSON cho prototype:

```cpp
void save_to_file(const PlayerData& p, const std::filesystem::path& path) {
    std::ofstream out(path);
    out << serialize_json(p);
}
```

Đủ capstone M07 — production cần atomic write (`write temp + rename`).

## Ví dụ 2 — Real World

Login flow:

1. Auth success → `LoadRequest(player_id)` vào DB worker.
2. Callback khi load xong → main/tick thread `spawn_player(data)`.
3. Không cho player control trước load complete.

## Ví dụ 3 — Common Mistake

```cpp
void on_gold_change(Player& p) {
    p.gold += 10;
    db.execute("UPDATE players SET gold=? WHERE id=?", p.gold, p.id);  // mỗi coin
}
```

- Blocking DB trong gameplay path → tick stall.
- Không transaction/consistency khi crash giữa chừng.
- Fix: mark dirty, batch save async.

## Ví dụ 4 — Professional

Atomic file write pattern:

```cpp
bool atomic_write(const std::filesystem::path& target, std::string_view content) {
    const auto temp = target.string() + ".tmp";
    {
        std::ofstream out(temp, std::ios::binary);
        if (!out) return false;
        out.write(content.data(), static_cast<std::streamsize>(content.size()));
    }
    std::error_code ec;
    std::filesystem::rename(temp, target, ec);
    return !ec;
}
```

Rename atomic trên cùng filesystem (POSIX/Windows semantics khác nhau một chút — document platform).

Version field trong save file cho migration schema.

## Common Mistakes

1. Persist pointer address thay vì logical data.
2. Save mid-tick trước khi combat resolve xong.
3. Không handle load failure — spawn player default broken state.
4. Two writers (two processes) cùng player file — need DB or file lock.
5. Log password/token trong persist debug.

## Deep Dive

### 1. Snapshot vs event sourcing

Snapshot: đơn giản, ghi whole player state. Event log: replay events — phức tạp hơn, audit tốt. Capstone dùng snapshot.

### 2. SQLite touchpoint

Embedded, một file, SQL transactions — phù hợp single-process capstone. Remote Postgres khi multi-shard shared storage (out of scope sâu).

### 3. Idempotency

Save job duplicate (retry) phải an toàn — ghi cùng version hoặc upsert keyed by player_id.

## Practice

### Level 1 — Basic (~5)

1. Ephemeral vs durable example mỗi loại 2 cái?
2. Vì sao tick không gọi DB trực tiếp?
3. Dirty flag là gì?
4. RPO nghĩa là gì (plain language)?
5. Atomic rename giúp gì?

### Level 2 — Understanding (~5)

1. Login load async sequence diagram.
2. Logout save vs periodic save trade-off?
3. Crash mất 30s progress — fix policy?
4. Snapshot copy nên deep copy gì?
5. SQLite vs JSON file cho capstone?

### Level 3 — Application (~3)

1. Implement `PersistQueue` + mock storage in-memory.
2. `PlayerData` serialize JSON + atomic file write.
3. Mark dirty on inventory change, flush every 60s worker.

### Level 4 — Challenge (~2)

1. Schema version migration: `version` field + upgrade path.
2. Prevent save while player in trade window (consistency).

### Level 5 — Expert Challenge

1. Thiết kế cross-shard player migration persist — ai owns write?

## SPOILER — Solutions

<details>
<summary>Xem lời giải</summary>

### Level 3 — Bài 3
Tick: if dirty && tick % (60s/tick_dt) == 0 → enqueue copy of PlayerData snapshot.

### Level 4 — Bài 2
Set `persist_locked` during trade; queue save after trade completes or cancel.

</details>

## Debugging Challenge

Save file corrupt vì crash giữa write. Player mất toàn bộ. Liệt kê fix layers (atomic write, backup, validation on load).

## Quiz

1. Ai trigger load — gateway hay zone server?
2. Immutable snapshot copy tại boundary nào?
3. Event sourcing vs snapshot one-liner?
4. Idempotent save nghĩa là gì?
5. Secret nào không được persist plain text?

## Homework

1. Wire persist queue vào capstone skeleton (M07 prep).
2. Test: crash simulator (kill mid-write) — verify atomic write.
3. Document RPO/RTO cho capstone project README.

## What You Should Remember

- Durable ≠ everything — chỉ persist cần thiết.
- Async queue decouple tick từ I/O.
- Atomic write + version field = minimum professional file persist.
- Load before play; flush on logout; periodic for crash window.

## Next Lesson

Phase 15 Review — `review.md` — ôn toàn phase trước Capstone/Phase 16.
