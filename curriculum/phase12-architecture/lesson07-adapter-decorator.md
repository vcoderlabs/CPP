# Bài 7 — Adapter & Decorator

> Phase 12 · Software Architecture & Design Patterns · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. **Adapter:** làm interface cũ/third-party **khớp** interface client mong đợi.
2. **Decorator:** bọc object, **thêm behavior** không đổi interface gốc.
3. Phân biệt Decorator vs inheritance vs composite.
4. Ví dụ: wrap OpenGL API, logging decorator stream, caching wrapper.
5. Tránh **decorator chain** khó debug và adapter **leaky abstraction**.

## Điều kiện tiên quyết

- Phase 2: composition, inheritance.
- Phase 4: iostreams, `std::streambuf` (optional).
- Phase 3: RAII wrapper.
- VS Code + C++17.

## Khái niệm

**Adapter (Wrapper):**

```
Client expects ITexture::load(path)
        │
        ▼
   TextureAdapter ──calls──▶ stb_image C API / third-party Lib
```

**Decorator:**

```
ILogger ──▶ FileLogger (core)
         ──▶ TimestampDecorator(FileLogger)  // same ILogger interface
         ──▶ FilterDecorator(...)           // adds filtering layer
```

| Pattern | Thay đổi interface? | Thay đổi behavior? |
|---------|---------------------|---------------------|
| Adapter | Có (translate) | Không thêm feature |
| Decorator | Không | Có (layer) |

## Mental Model

```
Decorator chain (stack of objects, heap)

Client ──▶ DecoratorA ──▶ DecoratorB ──▶ Core
           │ add ts       │ add filter
           └─ same ILogger& interface ─┘

Object adapter holds reference/pointer to adaptee (composition)
Class adapter: multiple inheritance (legacy, ít dùng Modern C++)
```

## Syntax

### Object Adapter

```cpp
class StbTextureAdapter : public ITexture {
public:
    explicit StbTextureAdapter(std::string path) : path_{std::move(path)} {}
    void bind() override { /* stbi_load + upload */ }
private:
    std::string path_;
    unsigned texId_{0};
};
```

### Decorator

```cpp
class LoggingDecorator : public ILogger {
public:
    explicit LoggingDecorator(ILogger& inner) : inner_{inner} {}
    void log(std::string_view msg) override {
        inner_.log(std::string("[log] ") + std::string(msg));
    }
private:
    ILogger& inner_;
};
```

## Ví dụ 1 — Beginner

Adapter — Celsius sensor to Fahrenheit interface:

```cpp
#include <iostream>

struct CelsiusSensor { double readC() const { return 25.0; } };

struct IFahrenheit {
    virtual double readF() const = 0;
    virtual ~IFahrenheit() = default;
};

struct SensorAdapter : IFahrenheit {
    explicit SensorAdapter(const CelsiusSensor& s) : s_{s} {}
    double readF() const override { return s_.readC() * 9.0 / 5.0 + 32.0; }
private:
    const CelsiusSensor& s_;
};

int main() {
    CelsiusSensor c;
    SensorAdapter a{c};
    std::cout << a.readF() << '\n';
}
```

## Ví dụ 2 — Real World

Engine audio: FMOD API → `IAudioSource` interface:

```cpp
class FmodAudioAdapter : public IAudioSource {
    FMOD::Channel* ch_;
public:
    void play() override { ch_->setPaused(false); }
    void setVolume(float v) override { ch_->setVolume(v); }
};
```

Swap mock adapter unit test without FMOD linked.

## Ví dụ 3 — Common Mistake

**Decorator** inherit core thay vì wrap — tight coupling, không compose runtime.

**Adapter** expose raw third-party type — leak `stbi_image` pointer qua public getter.

## Ví dụ 4 — Professional

`std::pmr` / streambufs — standard library dùng decorator cho buffering layers.

Policy: test double = **fake adapter** implements interface in-memory.

## Common Mistakes

1. Decorator **10 layers** — log không biết source.
2. Adapter **copy** heavy resource — should hold ref/handle.
3. Nhầm **Facade** (simplify subsystem) với Adapter (interface translate).
4. Decorator store **`unique_ptr` inner** vs reference — ownership confuse.
5. Virtual call chain perf — OK logging, bad inner physics loop.

## Deep Dive

### std::ranges views

Views là decorator functional style trên ranges — compose `filter | transform`.

### CRTP mixin decorator

Static decoration without virtual — template stack.

## Practice

### Level 1 — Basic (~5)

**L1.1** Adapter vs Facade một câu?

**L1.2** Decorator giữ interface nào?

**L1.3** Object vs class adapter?

**L1.4** Ví dụ adapter third-party lib?

**L1.5** Decorator thêm gì không đổi type client?

### Level 2 — Understanding (~5)

**L2.1** Decorator vs subclass override?

**L2.2** Multiple decorators order matter?

**L2.3** Adapter lifetime adaptee?

**L2.4** Khi wrap không cần pattern — direct call OK?

**L2.5** Mock for test — adapter or fake?

### Level 3 — Application (~3)

**L3.1** `IRandom` adapter wrap `<random>`.

**L3.2** `CountingDecorator` đếm `write()` calls trên `IOStream`.

**L3.3** Stack 2 decorators timestamp + level filter.

### Level 4 — Challenge (~2)

**L4.1** Decorator owning `unique_ptr<ILogger>` chain.

**L4.2** Adapter async API sync blocking — thread pool bridge.

### Level 5 — Expert Challenge

**L5.1** Type-erased decorator `any_logger` — trade-offs.

## SPOILER — Solutions

<details>
<summary>Mở đáp án</summary>

### L2.1
Subclass fixed at compile; decorator compose runtime layers same interface.

### L3.2
Override `write` delegate inner++, increment counter_.

### L5.1
`std::function` log — lose custom interface methods.

**Better version:** composition root owns `unique_ptr<ILogger>` built factory-style.

</details>

## Debugging Challenge

Double-free when adapter destroyed — adaptee owned twice.

1. Cause? 2. Fix ownership diagram?

<details>
<summary>SPOILER — Debugging</summary>

1. Adapter và client both delete same C resource.
2. Single owner RAII handle; adapter non-owning ref or unique ownership transfer.

</details>

## Quiz

1. Adapter purpose?
2. Decorator purpose?
3. Facade vs Adapter?
4. Object adapter composition?
5. Decorator chain risk?

## Homework

1. ILogger + 2 decorators + file core.
2. Wrap one C API (stb) RAII adapter.
3. Identify adapter in STL/iostream — note.

## What You Should Remember

- **Adapter** = translate interface; **Decorator** = add behavior, same interface.
- Prefer **composition** adapter over MI.
- Decorator **order** matters (filter before log vs after).
- Tests: **fake adapter** implements port.
- Don't decorate **hot inner loops** with virtual stacks.

## Next Lesson

**Bài 8 — Visitor:** double dispatch cho hierarchy ổn định, ops mở rộng.
