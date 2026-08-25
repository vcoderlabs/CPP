# Bài 6 — Lifetime Trace: Visualize Copies/Moves trong Call Chain

> Phase 5 · Copy/Move Semantics & Value Categories · Độ khó ★★★★★

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. **Trace** copy/move/dtor qua chuỗi gọi hàm — vẽ timeline trên giấy hoặc debugger.
2. Dự đoán **số lần copy** trước khi chạy — verify bằng instrumented ctors.
3. Áp dụng **NRVO, elision, RVO** — không đếm copy ảo.
4. Phân tích **return-by-value**, **pass-by-value**, **pass-by-ref**, **sink** trong cùng pipeline.
5. Dùng **LLDB/GDB/MSVC debugger** + log trace cross-platform (Windows / macOS / Linux).

## Điều kiện tiên quyết

- Bài 1–5: value categories, copy/move, std::move, forward.
- Phase 1: scope, lifetime, stack frames.
- VS Code + debugger extension (CppTools).

## Khái niệm

Mỗi **full-expression** và **scope exit** kích hoạt ctor/dtor/copy/move theo thứ tự xác định (modulo optimizer elision).

### Trace notation (curriculum standard)

```
[C] copy ctor    [M] move ctor    [A] copy assign    [m] move assign
[D] dtor         [~] end scope    [E] elision note
```

Ví dụ:

```
std::string make() { return std::string{"x"}; }  // often [E] no [C]
void take(std::string s);
take(make());
```

Timeline:

```
1. make(): [C] or [E] temp "x"
2. take param init: [M] or [E] into s
3. ~take: [D] s
4. end full-expr: any remaining temps [D]
```

## Mental Model

### Stack frames + objects

```
main()
  │
  ├─ string a  ──────────────── lifetime ─────────────────┐
  │                                                         │
  └─ foo(a)  ──► frame foo                                   │
         │ param: copy or ref                                 │
         └─ bar(param) ──► frame bar                         │
                │                                             │
                └─ return ──► [M/C/E]                        │
                                                              ▼
                                                    ~dtors reverse order
```

### Call chain game server (toy)

```
Network::recv() → PacketBuffer (move) → Parser::parse(const&) 
    → GameState::apply(Packet&&) → discard
```

Mục tiêu: **zero copy** trên hot path sau parse; chỉ move unique ownership.

## Syntax

### Instrumentation class

```cpp
#include <iostream>
#include <string>
#include <utility>

class TraceString {
public:
    TraceString() : id_{++next_}, s_{} {
        log("default ctor");
    }
    explicit TraceString(std::string v) : id_{++next_}, s_{std::move(v)} {
        log("ctor from string");
    }
    TraceString(const TraceString& o) : id_{++next_}, s_{o.s_} {
        log("COPY ctor from #" + std::to_string(o.id_));
    }
    TraceString(TraceString&& o) noexcept
        : id_{++next_}, s_{std::move(o.s_)} {
        log("MOVE ctor from #" + std::to_string(o.id_));
    }
    TraceString& operator=(const TraceString& o) {
        log("COPY assign from #" + std::to_string(o.id_));
        s_ = o.s_;
        return *this;
    }
    TraceString& operator=(TraceString&& o) noexcept {
        log("MOVE assign from #" + std::to_string(o.id_));
        s_ = std::move(o.s_);
        return *this;
    }
    ~TraceString() { log("dtor"); }

    const std::string& get() const { return s_; }

private:
    static int next_;
    int id_;
    std::string s_;

    void log(const std::string& msg) const {
        std::cerr << "[#" << id_ << "] " << msg << '\n';
    }
};
int TraceString::next_{0};
```

### Debugger setup (VS Code)

**launch.json** (rút gọn — điều chỉnh path):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug trace",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/trace_demo",
      "args": [],
      "cwd": "${workspaceFolder}",
      "MIMode": "lldb",
      "preLaunchTask": "build"
    }
  ]
}
```

| OS | MIMode | Ghi chú |
|----|--------|---------|
| macOS | `lldb` | Xcode CLT |
| Linux | `gdb` hoặc `lldb` | `sudo apt install gdb` |
| Windows | `cppvsdbg` hoặc `gdb` (MinGW) | MSVC native debugger |

Đặt breakpoint trong **move ctor** — xem call stack: ai trigger move?

## Ví dụ 1 — Beginner

Predict then run:

```cpp
TraceString make() {
    TraceString local{"payload"};
    return local;           // NRVO / move
}

void sink(TraceString s) {}

int main() {
    sink(make());
}
```

**Bài tập:** viết timeline trước khi compile `-std=c++17 -O0 -fno-elide-constructors` (Clang/GCC) để **bật** copy/move rõ:

```bash
clang++ -std=c++17 -O0 -fno-elide-constructors trace.cpp -o trace && ./trace
```

Windows MSVC: `/Od` — elision flags khác; dùng log trace reliable hơn.

## Ví dụ 2 — Real World

Pipeline load asset:

```cpp
TraceString loadPathFromDisk();
TraceString normalize(TraceString path);
void registerAsset(TraceString path);

void pipeline() {
    registerAsset(normalize(loadPathFromDisk()));
}
```

**Thiết kế tốt:**

- `loadPathFromDisk()` return by value — [E]/[M].
- `normalize(TraceString path)` pass-by-value — một move/copy vào, mutate, return by value.
- `registerAsset(TraceString path)` sink move vào storage.

**Thiết kế xấu:**

- `const TraceString&` everywhere + copy assign vào map — extra copies.

## Ví dụ 3 — Common Mistake

**Alias + move trong chain:**

```cpp
TraceString global;

void broken(TraceString s) {
    global = std::move(s);  // move assign global
}

int main() {
    TraceString a{"data"};
    broken(a);
    use(a);    // a moved-from — OK legal, logic wrong
    use(global);
}
```

**Vector reallocation invalidates:**

```cpp
std::vector<TraceString> v;
v.emplace_back("a");
TraceString* p = &v[0];
v.emplace_back("b");  // may realloc — p dangling
```

Move trace **không** cứu iterator/pointer invalidate.

## Ví dụ 4 — Professional

Full trace exercise — 15 lines, ghi đáp án:

```cpp
TraceString id(TraceString{"x"});

TraceString wrap(TraceString v) {
    return v;
}

void store(TraceString s) {
    static TraceString cache = std::move(s);
}

int main() {
    TraceString a{"main"};
    store(wrap(TraceString{"tmp"}));
    store(a);
}
```

Phân tích:

1. Temp `"tmp"` prvalue lifetime.
2. `wrap` pass-by-value + return — moves/copies.
3. `static` init once — first `store` wins; second `store` move assign into cache?
4. Order of dtors at exit.

*(Chi tiết trong spoiler practice L4.1)*

## Common Mistakes

1. **Quên elision** — đếm copy không tồn tại ở `-O2`.
2. **Quên named rvalue ref là lvalue** trong thân hàm.
3. **static local** + move — chỉ init lần đầu.
4. **Multi-thread** — trace ctors không đủ; cần sync story (Phase 9).
5. **Optimizers** xóa ctors — dùng `-fno-elide-constructors` khi học.

## Deep Dive

### Guaranteed copy elision (C++17)

```cpp
Widget w = Widget(Widget(x));  // no copy/move Widget — elided
```

Trace vẫn hữu ích cho **non-elided** paths.

### Return slot / NRVO

Compiler reuse stack slot caller — không “move local” thực sự.

### Exception path

Copy/move during stack unwind — trace thêm `[D]` destructor calls from unwinding.

## Practice

### Level 1 — Basic (~5)

**L1.1** Ký hiệu [M] vs [m]?

**L1.2** Thứ tự dtor nested scopes?

**L1.3** Temp prvalue dtor khi nào?

**L1.4** Pass `const T&` — có [C] không?

**L1.5** `-fno-elide-constructors` mục đích?

### Level 2 — Understanding (~5)

**L2.1** Vẽ timeline `sink(std::move(a));` 3 bước.

**L2.2** `T&&` param + move into member — trace 4 events.

**L2.3** Return local `return v;` — [M] khi nào xảy ra thật?

**L2.4** `vector::push_back(x)` vs `push_back(std::move(x))`.

**L2.5** Forwarding wrapper — trace lvalue vs rvalue call.

### Level 3 — Application (~3)

**L3.1** Viết `trace_demo.cpp` 30 dòng — predict + verify log.

**L3.2** Refactor pipeline 3 hàm giảm 1 copy — show before/after trace.

**L3.3** Debugger: break move ctor, note call stack depth.

### Level 4 — Challenge (~2)

**L4.1** Trace full Ví dụ 4 — complete event list.

**L4.2** `optional<TraceString>` emplace vs assign — trace.

### Level 5 — Expert Challenge

**L5.1** Thiết kế packet flow zero-copy diagram + trace annotations cho MMO login burst.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L1.1
[M] move ctor; [m] move assign.

### L1.2
Inner scope dtors before outer; reverse construction order for members.

### L1.3
End of full-expression containing prvalue.

### L1.4
Không copy để bind ref; copy later if copy from ref.

### L1.5
Force visible copy/move for pedagogy.

### L2.1
[M] cast arg; [M] or [m] into param; [D] param end; a moved-from.

### L2.2
[C/M] into param; [M] to member; [D] param (empty); member lives.

### L2.3
If no NRVO slot — [M] from local to return; often elided [E].

### L2.4
First copy lvalue; second move xvalue into element.

### L2.5
lvalue: [C] or ref; rvalue: [M] chain.

### L3.1–L3.3
Student-specific logs; verify at least 2 call chains.

### L4.1 Example 4 trace (elision OFF, illustrative)

```
[#1] ctor from string "x"  (id line — may vary)
[#2] MOVE/copy ctor id(TraceString{"x"})  temp "x" dtor
...
wrap: MOVE/COPY into v, return MOVE/COPY
store: param MOVE into static (first call init only)
Second store(a): MOVE assign cache? static already init — move assign operator
main end: dtors reverse global order static, a, etc.
```

Exact IDs depend on implementation order — học viên so **pattern** not chỉ số.

### L4.2
`emplace` constructs in-place [ctor]; `assign` destroy+move/copy [D][M/C].

### L5.1
Recv buffer → unique_ptr span → parse view → move Packet to queue → worker consume move — no copy after recv.

**Complexity:** Trace O(events); optimize hot path O(1) moves.

**Better:** Compiler Explorer + debug build; release profile real perf.

</details>

## Debugging Challenge

Log thực tế:

```
[#1] ctor from string
[#2] COPY ctor from #1
[#3] dtor
[#4] MOVE ctor from #2
[#5] dtor
```

Code snippet nào có thể produce (elision off)?

```cpp
// A
TraceString f(TraceString{"a"});

// B
TraceString g = make();  // make returns local

// C
TraceString h;
h = TraceString{"a"};
```

1. Match log to scenario?
2. Explain #3 dtor — temp?
3. Reduce copies in C?
4. ASan relevant?
5. Production build?

<details>
<summary>SPOILER — Debugging</summary>

1. Closest A: temp ctor #1, copy to f #2, temp dtor #3, or variants with moves.
2. Temp full-expression ended.
3. `TraceString f{"a"};` direct init one object.
4. No unless use-after-move.
5. `-O2` elide — log disappears — use trace class carefully in prod (don't).

</details>

## Quiz

1. Ký hiệu trace [E] nghĩa gì?
2. Dtor order nested scopes?
3. Vì sao `-O2` khó trace?
4. Pass-by-value + move member — mấy move tối thiểu từ rvalue arg?
5. static local + move — lần gọi thứ hai?

## Homework

1. Viết 40-line `trace_demo` — nộp predicted timeline + actual log.
2. Debug một move ctor trong VS Code — screenshot call stack (optional).
3. Vẽ diagram packet flow cho project capstone (draft).

## What You Should Remember

- **Trace trước run** — kỹ năng interview + code review.
- Elision **ẩn** copy/move — vẫn hiểu semantics fallback.
- **Call chain** quyết định cost — API design matters.
- Dùng **TraceString** / `-fno-elide-constructors` khi học.
- Move **không** fix aliasing / iterator invalidate.

## Next Lesson

**Phase 5 Review + Checkpoint** — mở `review.md`.

Sau pass checkpoint → **Phase 6 — Data Structures & Algorithms**.
