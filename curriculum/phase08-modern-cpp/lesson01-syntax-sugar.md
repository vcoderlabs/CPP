# Bài 1 — Modern syntax sugar: `enum class`, structured bindings, `if`/`switch` với init-statement

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Phân biệt được `enum` cũ và `enum class`, hiểu vì sao `enum class` an toàn hơn.
2. Dùng được **structured bindings** với `pair`, `tuple`, struct, và vòng lặp map.
3. Dùng được `if`/`switch` với **init-statement** để giới hạn scope tạm thời.
4. Giải thích được chuyện gì xảy ra với kiểu, bản sao, tham chiếu, và lifetime trong các cú pháp “đẹp hơn”.
5. Đọc code C++17+ tự nhiên hơn thay vì thấy các cú pháp này là “ma thuật”.

## Điều kiện tiên quyết

- Đã học Phase 1–7: biến, scope, reference, `auto`, `const`, `switch`, `std::pair`, `std::tuple`, `std::map`.
- Hiểu copy vs reference ở mức thực hành.
- Có compiler hỗ trợ **C++17** trở lên.

## Khái niệm

Phase này không dạy “đồ chơi cú pháp”. Nó dạy cách **làm code ngắn hơn nhưng vẫn an toàn hơn**.

Ba công cụ trong bài:

1. `enum class`: enum có scope riêng, không convert ngầm sang số nguyên như enum cũ.
2. Structured bindings: tách một object nhiều phần thành nhiều tên cục bộ.
3. `if`/`switch` với init-statement: tạo biến tạm ngay trong câu điều kiện/phân nhánh để không làm bẩn scope bên ngoài.

Điểm quan trọng: “syntax sugar” tốt không chỉ để code đẹp. Nó giảm bug về:

- implicit conversion
- name pollution
- biến sống quá lâu
- quên giữ invariants của API

## Mental Model

### 1) `enum class` khóa implicit conversion nguy hiểm

```text
enum cũ:
  Color c = Red;     // tên Red chui vào scope ngoài
  int x = c;         // thường cho phép convert ngầm

enum class:
  Color c = Color::Red;
  int x = c;         // lỗi compile
```

```text
Mục tiêu của enum class:
  "Đây là một kiểu logic riêng"
  KHÔNG phải "một int có tên đẹp"
```

### 2) Structured bindings không tạo phép màu mới

```text
pair<int, int> p{10, 20};

auto [a, b] = p;        // a, b là bản sao của các phần tử
auto& [x, y] = p;       // x, y là alias/reference tới phần tử trong p
const auto& [m, n] = p; // reference chỉ đọc
```

Nếu bạn viết `auto [a, b]`, compiler suy ra hai biến mới.
Nếu bạn viết `auto& [a, b]`, compiler ràng buộc tới object gốc.

### 3) Init-statement rút ngắn lifetime

```text
if (auto it = map.find(key); it != map.end()) {
    // it sống ở đây
}
// ra khỏi if -> it chết
```

Đây là cùng tinh thần với RAII:

```text
Tài nguyên / biến tạm chỉ nên sống trong scope cần thiết.
```

## Cú pháp

### `enum class`

```cpp
#include <cstdint>

enum class Team {
    Red,
    Blue,
    Spectator,
};

enum class ErrorCode : std::uint32_t {
    Ok = 0,
    Timeout = 1001,
    Disconnected = 1002,
};
```

Ghi nhớ:

- Truy cập bằng `Team::Red`, không phải `Red`.
- Không convert ngầm sang `int`.
- Có thể chỉ rõ underlying type như `: std::uint32_t`.

### Structured bindings

```cpp
auto [x, y] = std::pair{10, 20};
const auto& [name, score] = player_record;
for (const auto& [id, player] : players) {
    // ...
}
```

### `if` / `switch` với init-statement

```cpp
if (auto it = players.find(id); it != players.end()) {
    // dùng it
}

switch (auto code = read_packet_type(); code) {
    case PacketType::Login:
        break;
    case PacketType::Move:
        break;
}
```

## Ví dụ 1 — Beginner

**Giải thích ngắn:** Ví dụ này cho thấy `enum class` buộc bạn gọi tên đầy đủ, nhờ đó tránh nhầm ý nghĩa kiểu dữ liệu.

```cpp
#include <iostream>

enum class Direction {
    Left,
    Right,
    Up,
    Down,
};

void move(Direction dir) {
    if (dir == Direction::Left) {
        std::cout << "Move left\n";
    }
}

int main() {
    Direction dir = Direction::Left;
    move(dir);
}
```

Phân tích:

- `dir` là object kiểu `Direction`, thường nằm trên stack trong `main`.
- Lifetime của `dir` bắt đầu khi khởi tạo và kết thúc khi `main` xong.
- Không có implicit conversion sang `int`, nên API `move(Direction)` khó bị gọi sai hơn.

## Ví dụ 2 — Real World

**Giải thích ngắn:** Structured bindings cực hữu ích khi duyệt `std::map`, vì ta lấy trực tiếp `key/value` thay vì đọc `.first/.second` lặp đi lặp lại.

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> players{
        {1, "Alice"},
        {2, "Bob"},
        {3, "Carol"},
    };

    for (const auto& [id, name] : players) {
        std::cout << id << " => " << name << "\n";
    }
}
```

Phân tích:

- `players` là object `std::map` trên stack; node của map cấp phát động bên trong heap.
- `const auto& [id, name]` nghĩa là `id` và `name` tham chiếu tới từng phần tử hiện tại của map, không copy từng chuỗi.
- Nếu bỏ `&`, bạn có thể vô tình copy `std::string` ở mỗi vòng lặp.

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Sai lầm phổ biến là tưởng structured bindings luôn là reference. Không phải; mặc định thường là copy.

```cpp
#include <iostream>
#include <utility>

int main() {
    std::pair<int, int> p{10, 20};

    auto [a, b] = p;
    a = 99;

    std::cout << p.first << ' ' << p.second << '\n';
}
```

Điều gì sai trong suy nghĩ?

- Nhiều người tưởng sửa `a` sẽ sửa `p.first`.
- Nhưng `auto [a, b] = p;` tạo **hai biến mới** bằng cách copy.

Compiler có bắt lỗi không?

- Không. Code hợp lệ.

Runtime UB không?

- Không. Đây là bug logic, không phải UB.

Cách đúng nếu muốn sửa object gốc:

```cpp
auto& [a, b] = p;
```

## Ví dụ 4 — Professional

**Giải thích ngắn:** `if` với init-statement rất hợp cho lookup, vì iterator không bị rò ra ngoài scope cần thiết.

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> sessions{
        {42, "connected"},
        {99, "idle"},
    };

    int session_id = 42;

    if (auto it = sessions.find(session_id); it != sessions.end()) {
        std::cout << "Session state: " << it->second << '\n';
    } else {
        std::cout << "Session not found\n";
    }
}
```

Tại sao chuyên nghiệp hơn?

- Iterator `it` chỉ sống trong `if/else`.
- Không ai vô tình dùng `it` sau khi logic lookup đã kết thúc.
- Scope nhỏ hơn -> code dễ reason hơn.

## Những lỗi thường gặp

1. Dùng `enum class` rồi quên prefix kiểu: viết `Red` thay vì `Color::Red`.
2. Ép `enum class` về số nguyên quá sớm và làm mất ý nghĩa domain.
3. Dùng `auto [a, b]` khi muốn sửa object gốc.
4. Structured binding vào temporary rồi giữ reference quá lâu.
5. Dùng init-statement nhưng lại cần biến đó ở bên ngoài `if`, dẫn tới viết sai scope.

## Deep Dive

### `enum class` và underlying type

Mỗi enum vẫn có một kiểu số nguyên nền.

```cpp
enum class PacketType : std::uint8_t {
    Ping = 1,
    Login = 2,
    Move = 3,
};
```

Hữu ích khi:

- dữ liệu cần ghi file/network theo kích thước cụ thể
- muốn kiểm soát layout tốt hơn
- cần tương thích giao thức nhị phân

Nhưng đừng nhầm:

```text
underlying type kiểm soát cách lưu giá trị
KHÔNG có nghĩa enum class trở thành "int thường"
```

### Structured bindings với lifetime

```cpp
const auto& [x, y] = std::pair{1, 2};
```

Ở đây compiler có thể kéo dài lifetime của temporary cho binding đó theo rules tương ứng của language construct. Nhưng với người học ở mức này, nguyên tắc an toàn là:

- Đừng cố giữ reference/binding tới temporary quá phức tạp nếu chưa thật chắc.
- Ưu tiên binding vào named object rõ ràng.

### `switch` với init-statement

Hay dùng khi parse packet:

```cpp
switch (auto type = read_type(); type) {
    // ...
}
```

Biến `type` được khởi tạo đúng một lần, rồi dùng cho điều kiện phân nhánh.

## Thực hành

### Level 1 — Basic (~5)

1. Tạo `enum class WeaponType { Sword, Bow, Staff };` rồi in thông báo theo từng loại.
2. Tạo `std::pair<int, int>` và dùng structured bindings để in hai phần tử.
3. Tạo `std::tuple<int, double, char>` và binding thành ba biến.
4. Dùng `if (auto value = ...; value > 10)` với một số nguyên tự tạo.
5. Dùng `switch (auto state = ...; state)` với một `enum class` trạng thái game.

### Level 2 — Understanding (~5)

1. Giải thích khác nhau giữa `auto [a, b] = p;` và `auto& [a, b] = p;`.
2. Vì sao `enum class` tốt hơn `enum` cũ cho public API?
3. Với `for (auto [k, v] : map)`, thứ gì bị copy?
4. Khi nào init-statement giúp giảm bug về scope?
5. Viết ví dụ một bug logic do dùng `.first/.second` kém rõ nghĩa hơn structured bindings.

### Level 3 — Application (~3)

1. Viết hàm tra cứu `player_id` trong `std::map<int, std::string>` bằng `if` init-statement.
2. Dùng `enum class PacketType` để viết một `switch` dispatch đơn giản.
3. Duyệt `std::map<std::string, int>` bằng structured bindings và cộng tổng giá trị.

### Level 4 — Challenge (~2)

1. Thiết kế `enum class ConnectionState : std::uint8_t` cho game server mini, gồm ít nhất 5 trạng thái, và viết hàm chuyển sang chuỗi.
2. Viết hàm nhận `std::vector<std::pair<std::string, int>>` và trả về cặp tên/điểm cao nhất bằng structured bindings, không dùng `.first/.second` trong logic chính.

### Level 5 — Expert Challenge

1. Mô phỏng packet router nhỏ: `enum class PacketType`, `switch` init-statement, và map `id -> handler name`; giải thích vì sao từng biến nên sống ở scope nào.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — `WeaponType`

**Problem:** Tạo `enum class WeaponType { Sword, Bow, Staff };` rồi in thông báo theo từng loại.

**Hint:** Dùng `switch`.

**Expected Result:** Mỗi loại vũ khí in một dòng khác nhau.

**Solution:**

```cpp
#include <iostream>

enum class WeaponType {
    Sword,
    Bow,
    Staff,
};

void describe(WeaponType type) {
    switch (type) {
        case WeaponType::Sword:
            std::cout << "Melee weapon\n";
            break;
        case WeaponType::Bow:
            std::cout << "Ranged weapon\n";
            break;
        case WeaponType::Staff:
            std::cout << "Magic weapon\n";
            break;
    }
}

int main() {
    describe(WeaponType::Bow);
}
```

**Step-by-step:**

1. Định nghĩa kiểu domain-specific thay vì dùng `int`.
2. So sánh bằng `WeaponType::...`.
3. `switch` cho intent rõ ràng khi enum có số case hữu hạn.

**Why this solution:** An toàn kiểu và dễ mở rộng.

**Alternative:** `if/else if` vẫn được nhưng kém rõ khi case nhiều.

**Complexity:** `O(1)`.

**Common Mistakes:** Viết `case Bow:` thay vì `case WeaponType::Bow:`.

**Better Version:** Thêm `default` chỉ khi xử lý giá trị không mong muốn là cần thiết.

### Bài 2 — Structured binding với `pair`

**Problem:** Tách `std::pair<int, int>` thành hai biến.

**Hint:** `auto [x, y] = ...;`

**Expected Result:** In đúng hai số.

**Solution:**

```cpp
#include <iostream>
#include <utility>

int main() {
    std::pair<int, int> p{3, 7};
    auto [x, y] = p;
    std::cout << x << ' ' << y << '\n';
}
```

**Step-by-step:**

1. `p` giữ hai giá trị.
2. Structured bindings tạo hai biến mới `x`, `y`.
3. Vì không có `&`, đây là copy.

**Why this solution:** Ngắn, rõ nghĩa hơn `.first/.second`.

**Alternative:** `std::cout << p.first << ' ' << p.second;`

**Complexity:** `O(1)`.

**Common Mistakes:** Tưởng `x` là alias của `p.first`.

**Better Version:** Nếu kiểu phần tử nặng, dùng `const auto& [x, y] = p;` khi chỉ đọc.

### Bài 3 — `tuple`

**Problem:** Binding `std::tuple<int, double, char>` thành ba biến.

**Hint:** include `<tuple>`.

**Expected Result:** In ba phần tử đúng thứ tự.

**Solution:**

```cpp
#include <iostream>
#include <tuple>

int main() {
    std::tuple<int, double, char> t{10, 2.5, 'A'};
    auto [id, ratio, tag] = t;
    std::cout << id << ' ' << ratio << ' ' << tag << '\n';
}
```

**Step-by-step:** Compiler dùng protocol hỗ trợ structured binding của tuple.

**Why this solution:** Đọc tự nhiên hơn `std::get<0>(t)`.

**Alternative:** `std::get` khi bạn chỉ cần một phần tử cụ thể.

**Complexity:** `O(1)`.

**Common Mistakes:** Nhầm thứ tự binding.

**Better Version:** Đặt tên biến phản ánh ý nghĩa business.

### Bài 4 — `if` init-statement với số nguyên

**Problem:** Khởi tạo số trong `if` rồi kiểm tra `> 10`.

**Hint:** `if (int value = ...; value > 10)`.

**Expected Result:** In nhánh đúng.

**Solution:**

```cpp
#include <iostream>

int main() {
    if (int value = 15; value > 10) {
        std::cout << "greater than 10\n";
    } else {
        std::cout << "not greater than 10\n";
    }
}
```

**Step-by-step:** `value` chỉ sống trong `if/else`.

**Why this solution:** Giảm scope dư thừa.

**Alternative:** Khai báo ngoài `if` nếu thật sự cần dùng lại.

**Complexity:** `O(1)`.

**Common Mistakes:** Cần dùng `value` bên ngoài nhưng quên scope.

**Better Version:** Dùng với iterator/result object thay vì số literal để có giá trị thực tế hơn.

### Bài 5 — `switch` với `enum class`

**Problem:** Dùng `switch` với trạng thái game.

**Hint:** `switch (state)` hoặc `switch (auto state = ...; state)`.

**Expected Result:** Mỗi trạng thái đi vào đúng case.

**Solution:**

```cpp
#include <iostream>

enum class GameState {
    Menu,
    Playing,
    Paused,
};

int main() {
    switch (auto state = GameState::Playing; state) {
        case GameState::Menu:
            std::cout << "Menu\n";
            break;
        case GameState::Playing:
            std::cout << "Playing\n";
            break;
        case GameState::Paused:
            std::cout << "Paused\n";
            break;
    }
}
```

**Step-by-step:** Init-statement tạo `state`, `switch` phân nhánh theo giá trị đó.

**Why this solution:** Giữ `state` trong scope nhỏ.

**Alternative:** Khai báo `GameState state` trước `switch` nếu cần reuse.

**Complexity:** `O(1)`.

**Common Mistakes:** Thiếu `break` trong enum logic phức tạp.

**Better Version:** Tách mapping enum->string thành hàm riêng nếu dùng nhiều nơi.

### Bài 6 — Lookup trong `map`

**Problem:** Tìm `player_id` trong `std::map<int, std::string>` bằng `if` init-statement.

**Hint:** `find` trả về iterator.

**Expected Result:** In tên người chơi nếu tìm thấy, ngược lại báo không tìm thấy.

**Solution:**

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> players{{1, "Alice"}, {2, "Bob"}};
    int player_id = 2;

    if (auto it = players.find(player_id); it != players.end()) {
        std::cout << it->second << '\n';
    } else {
        std::cout << "not found\n";
    }
}
```

**Step-by-step:**

1. Tạo iterator bằng `find`.
2. So sánh với `end()`.
3. Dùng `it->second` khi hợp lệ.

**Why this solution:** Không rò iterator ra scope ngoài.

**Alternative:** `contains` nếu chỉ cần biết có tồn tại hay không.

**Complexity:** `O(log n)` với `std::map`.

**Common Mistakes:** Dereference iterator trước khi kiểm tra `end()`.

**Better Version:** Dùng structured binding khi duyệt toàn map thay vì tra cứu đơn lẻ.

### Bài 7 — Packet dispatch với `enum class`

**Problem:** Viết `switch` dispatch đơn giản cho `PacketType`.

**Hint:** Mỗi `case` gọi một nhánh in log riêng.

**Expected Result:** Packet đúng đi vào đúng handler logic.

**Solution:**

```cpp
#include <iostream>

enum class PacketType {
    Login,
    Move,
    Ping,
};

void handle(PacketType type) {
    switch (type) {
        case PacketType::Login:
            std::cout << "handle login\n";
            break;
        case PacketType::Move:
            std::cout << "handle move\n";
            break;
        case PacketType::Ping:
            std::cout << "handle ping\n";
            break;
    }
}
```

**Step-by-step:** Enum mô tả domain packet; `switch` là dispatch rõ ràng nhất.

**Why this solution:** Rõ và đủ tốt cho router nhỏ.

**Alternative:** Bảng hàm/lookup table khi số loại packet lớn.

**Complexity:** `O(1)`.

**Common Mistakes:** Trộn `int` packet code khắp nơi.

**Better Version:** Tách parse raw byte -> `PacketType` khỏi dispatch business logic.

### Bài 8 — Cộng tổng map bằng structured bindings

**Problem:** Duyệt `std::map<std::string, int>` và cộng tổng giá trị.

**Hint:** `for (const auto& [name, score] : scores)`.

**Expected Result:** In tổng chính xác.

**Solution:**

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<std::string, int> scores{{"A", 10}, {"B", 20}, {"C", 15}};
    int total = 0;

    for (const auto& [name, score] : scores) {
        (void)name;
        total += score;
    }

    std::cout << total << '\n';
}
```

**Step-by-step:** `score` được đọc trực tiếp, `name` không dùng có thể bỏ qua logic.

**Why this solution:** Tự nhiên hơn `.second`.

**Alternative:** `std::accumulate` với lambda.

**Complexity:** `O(n)`.

**Common Mistakes:** Dùng `auto [name, score]` gây copy chuỗi.

**Better Version:** Nếu không dùng `name`, cân nhắc container khác nếu map không thật sự cần.

### Bài 9 — `ConnectionState`

**Problem:** Thiết kế `enum class ConnectionState : std::uint8_t` có ít nhất 5 trạng thái và hàm chuyển sang chuỗi.

**Hint:** Chọn các trạng thái phù hợp vòng đời kết nối.

**Expected Result:** Enum có ý nghĩa domain rõ ràng và hàm `to_string` đầy đủ case.

**Solution:**

```cpp
#include <cstdint>
#include <string_view>

enum class ConnectionState : std::uint8_t {
    Connecting,
    Handshaking,
    Authenticated,
    InWorld,
    Disconnecting,
    Disconnected,
};

std::string_view to_string(ConnectionState state) {
    switch (state) {
        case ConnectionState::Connecting:    return "Connecting";
        case ConnectionState::Handshaking:   return "Handshaking";
        case ConnectionState::Authenticated: return "Authenticated";
        case ConnectionState::InWorld:       return "InWorld";
        case ConnectionState::Disconnecting: return "Disconnecting";
        case ConnectionState::Disconnected:  return "Disconnected";
    }
    return "Unknown";
}
```

**Step-by-step:**

1. Chọn trạng thái bám vòng đời thật.
2. Chọn `std::uint8_t` nếu giao thức/network cần gọn.
3. Trả `std::string_view` để tránh cấp phát.

**Why this solution:** Rõ nghĩa và phù hợp server state machine đơn giản.

**Alternative:** Bảng lookup array nếu enum liên tục và ổn định.

**Complexity:** `O(1)`.

**Common Mistakes:** Đặt trạng thái quá mơ hồ như `State1`, `State2`.

**Better Version:** Tách state transition validation sang hàm riêng.

### Bài 10 — Điểm cao nhất bằng structured bindings

**Problem:** Tìm người có điểm cao nhất trong `std::vector<std::pair<std::string, int>>`.

**Hint:** Duyệt từng phần tử bằng `const auto& [name, score]`.

**Expected Result:** Trả đúng tên và điểm lớn nhất.

**Solution:**

```cpp
#include <string>
#include <utility>
#include <vector>

std::pair<std::string, int> best_player(
    const std::vector<std::pair<std::string, int>>& players) {
    std::pair<std::string, int> best{"", -1};

    for (const auto& [name, score] : players) {
        if (score > best.second) {
            best = {name, score};
        }
    }

    return best;
}
```

**Step-by-step:** Dùng binding để tên logic rõ; kết quả giữ bằng value riêng.

**Why this solution:** Dễ đọc hơn truy cập `.first/.second` khắp nơi.

**Alternative:** `std::max_element` với comparator lambda.

**Complexity:** `O(n)`.

**Common Mistakes:** Trả reference tới biến cục bộ.

**Better Version:** Xử lý vector rỗng bằng `std::optional` ở phase sau phù hợp hơn.

## Debugging Challenge

Đoạn code lỗi:

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> players{{1, "Alice"}};

    if (auto it = players.find(2); it != players.end()); {
        std::cout << it->second << '\n';
    }
}
```

Yêu cầu:

1. Tìm bug.
2. Giải thích vì sao compiler có thể báo lỗi hoặc hành vi sai.
3. Sửa lại.
4. Nói đây là compile-time bug, runtime bug, hay UB tiềm ẩn.
5. Sanitizer có giúp gì không?

Phân tích nhanh:

- Dấu `;` sau `if (...)` kết thúc câu `if` ngay lập tức.
- Block sau đó không còn thuộc `if`.
- `it` không còn trong scope block đó -> compiler thường báo `it` không tồn tại.
- Đây là **compile-time bug**, không phải UB runtime.
- Sanitizer không giúp vì code thường không compile.

## Quiz

1. Vì sao `enum class` an toàn hơn `enum` cũ?
2. `auto [a, b] = p;` là copy hay reference?
3. Khi nào nên dùng `auto& [a, b] = obj;`?
4. `if (auto it = ...; cond)` giúp gì cho scope?
5. `std::map` loop với `const auto& [k, v]` có copy `v` không?
6. Vì sao `enum class` phù hợp với protocol/game state?
7. Structured bindings có thay đổi layout object gốc không?
8. `switch` với init-statement khác gì `switch` thường?
9. Khi nào underlying type của enum đáng quan tâm?
10. Bug logic nào thường gặp nhất với structured bindings?

## Homework

1. Refactor 3 đoạn code cũ của bạn dùng `.first/.second` sang structured bindings.
2. Viết một `enum class` cho trạng thái nhân vật game và một hàm `to_string`.
3. Viết chương trình tra cứu player/session bằng `if` init-statement.
4. Tạo ví dụ cố ý sai giữa `auto [a, b]` và `auto& [a, b]`, rồi tự giải thích output.

## Điều bạn phải nhớ

- `enum class` = kiểu domain an toàn hơn, có scope riêng.
- Structured bindings mặc định **không phải** reference.
- `const auto& [k, v]` thường là lựa chọn tốt khi chỉ đọc.
- Init-statement giúp biến tạm sống đúng scope cần thiết.
- “Cú pháp đẹp” trong Modern C++ chỉ hữu ích khi bạn hiểu copy/reference/lifetime bên dưới.

## Bài tiếp theo

Bài 2 đi sâu vào **lambdas**: capture, generic lambda, `mutable`, và lúc nào nên/không nên nhét lambda vào `std::function`.
