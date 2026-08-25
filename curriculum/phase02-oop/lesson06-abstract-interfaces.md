# Bài 6 — Abstract Classes & Interfaces trong C++

> Phase 2 · Object-Oriented C++ · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Dùng **pure virtual** (`= 0`) tạo **abstract class** không instantiate được.
2. Thiết kế **interface** C++ (class abstract chỉ virtual + dtor).
3. Phân biệt **interface segregation** vs “god base class”.
4. Implement nhiều concrete class cùng contract — test với mock/stub.
5. Kết hợp **unique_ptr** tới interface (ownership preview Phase 3).

## Điều kiện tiên quyết

- Bài 5: inheritance, virtual, virtual destructor.
- Phase 1: `#include`, forward declaration.

## Khái niệm

**Abstract class:** có ít nhất một **pure virtual** function — không thể tạo object trực tiếp:

```cpp
Shape s;  // LỖI biên dịch
Shape* p = new Circle{};  // OK
```

**Interface trong C++** không phải keyword riêng — thường là class:

- Mọi method virtual pure (hoặc defaulted optional C++11+).
- Virtual destructor.
- Không data members (quy ước; có thể vi phạm nếu cần).

```
        ILogger  (interface)
            ▲
    ┌───────┼───────┐
 Console   File    Null (tests)
```

Client phụ thuộc **`ILogger&`** hoặc **`unique_ptr<ILogger>`**, không phụ thuộc concrete.

## Mental Model

Abstract = **contract** + **vtable slot** chưa có implementation. Derived **fill in** behavior.

```
compile time:  IAudio* không biết OpenAL vs XAudio
runtime:       vtable trỏ AudioOpenAL::play()
```

## Syntax

```cpp
class IAudio {
public:
    virtual ~IAudio() = default;
    virtual void play(const char* name) = 0;
    virtual void setVolume(float v) = 0;
};

class AudioNull : public IAudio {
public:
    void play(const char*) override {}
    void setVolume(float) override {}
};
```

**Default implementation** cho virtual (C++11):

```cpp
class IWidget {
public:
    virtual void render() { /* default no-op */ }
    virtual ~IWidget() = default;
};
```

Vẫn abstract nếu còn pure virtual khác.

## Ví dụ 1 — Beginner

```cpp
#include <iostream>
#include <memory>
#include <string>

class IGreeter {
public:
    virtual ~IGreeter() = default;
    virtual std::string greet(const std::string& name) const = 0;
};

class EnglishGreeter : public IGreeter {
public:
    std::string greet(const std::string& name) const override {
        return "Hello, " + name;
    }
};

class VietnameseGreeter : public IGreeter {
public:
    std::string greet(const std::string& name) const override {
        return "Xin chao, " + name;
    }
};

void say(const IGreeter& g, const std::string& name) {
    std::cout << g.greet(name) << '\n';
}

int main() {
    EnglishGreeter en;
    VietnameseGreeter vi;
    say(en, "An");
    say(vi, "Binh");
}
```

## Ví dụ 2 — Real World

Game **network transport** — swap TCP/UDP/mock:

```cpp
class ITransport {
public:
    virtual ~ITransport() = default;
    virtual bool send(const void* data, std::size_t len) = 0;
    virtual int receive(void* buffer, std::size_t cap) = 0;
};

class LoopbackTransport : public ITransport {
public:
    bool send(const void* data, std::size_t len) override {
        buf_.assign(static_cast<const char*>(data),
                    static_cast<const char*>(data) + len);
        return true;
    }
    int receive(void* buffer, std::size_t cap) override {
        const auto n = std::min(cap, buf_.size());
        std::memcpy(buffer, buf_.data(), n);
        buf_.erase(0, n);
        return static_cast<int>(n);
    }
private:
    std::string buf_;
};
```

Unit test server logic không cần socket thật.

## Ví dụ 3 — Common Mistake

**God interface:**

```cpp
class IGameObject {
    virtual void update() = 0;
    virtual void render() = 0;
    virtual void serialize() = 0;
    virtual void playSound() = 0;
    // mọi entity buộc implement hết → empty stubs
};
```

**Fix:** tách `IUpdatable`, `IRenderable`, … — hoặc **composition** components (ECS Phase 14).

## Ví dụ 4 — Professional

Factory trả **`std::unique_ptr<ITransport>`**:

```cpp
#include <memory>

std::unique_ptr<ITransport> createLoopback() {
    return std::make_unique<LoopbackTransport>();
}

void runServer(ITransport& transport) {
    // chỉ dùng interface
}
```

Header interface **không** include concrete impl — giảm coupling compile-time.

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|----------|
| Quên implement pure virtual | Derived abstract → không instantiate |
| Interface có heavy data members | Coupling, slicing risk |
| Non-virtual dtor trên interface | UB delete qua base |
| Một interface quá lớn | Implement rỗng, vi phạm LSP |

## Deep Dive

- **LSP (Liskov):** derived phải thay base không phá contract — Bài 7/12.
- **`final` class** on concrete — document không inherit thêm.
- **Mixin templates** (Phase 7) alternative cho interface CRTP.

## Practice

### Level 1 — Basic (~5)

1. `ISerializer` với `serialize(string)`.
2. `JsonSerializer`, `PlainSerializer` implement.
3. Hàm `dump(const ISerializer&, data)` polymorphic.
4. Mock `ISerializer` ghi vào buffer string.
5. Giải thích vì sao không `ISerializer s;`.

### Level 2 — Understanding (~5)

6. Pure virtual vs virtual có body default?
7. Interface có ctor không? (có, nhưng thường protected/default)
8. Khi nào dùng abstract class có **một ít** shared state hợp lệ?
9. `unique_ptr<I>` cần dtor interface virtual — vì sao?
10. So sánh interface vs template policy (preview).

### Level 3 — Application (~3)

11. `IClock` `now()` — `SystemClock`, `FakeClock` test.
12. `IPlayerDatabase` load/save — memory impl cho dev.
13. Tách god interface thành 2 interface nhỏ.

### Level 4 — Challenge (~2)

14. Thiết kế plugin loader: `IPlugin` `name()`, `registerHooks()`.
15. Viết test plan: mock transport gửi packet, assert server state.

<details>
<summary>SPOILER — Solutions</summary>

### Level 1–2
- Pure virtual = 0 → derived bắt buộc override (trừ derived cũng abstract).
- `unique_ptr<Base>` delete cần virtual ~Base để gọi ~Derived.
- Abstract class có state: ví dụ `Shape` base lưu `color_` chung — OK nếu LSP giữ.

### Level 3–4
- FakeClock: tăng thủ công `advance(ms)`.
- IPlugin: factory `createPlugin()` trả `unique_ptr<IPlugin>`.

</details>

## Debugging Challenge

```cpp
class IWorker { public: virtual void work() = 0; };
class Worker : public IWorker { void work() override {} };
IWorker w = Worker{};  // ?
```

<details>
<summary>SPOILER — Debugging</summary>

Không compile hoặc slice nếu ép — `IWorker` abstract, không default construct object complete. Dùng `Worker w;` hoặc `unique_ptr<IWorker>`.

</details>

## Quiz

1. Dấu hiệu class abstract?
2. Interface C++ khác Java `interface` keyword thế nào?
3. Mock object phục vụ mục đích gì?
4. God interface vi phạm nguyên tắc nào?
5. `= 0` trên destructor được không? (trường hợp đặc biệt)

## Homework

1. Hoàn thiện `ITransport` loopback + test server nhỏ.
2. Vẽ diagram interface → 2 impl cho subsystem game chọn.
3. Refactor 1 switch lớn thành interface + registry (đơn giản).

## Điều cần nhớ

- **Abstract = không instantiate; pure virtual = bắt buộc override.**
- **Interface nhỏ, virtual dtor, depend on abstraction.**
- Tránh god base — **composition** thường scale hơn (Bài 7).
- Mock/stub giúp test không phụ thuộc I/O thật.

## Bài tiếp theo

**Bài 7 — Composition vs Inheritance: decision framework**
