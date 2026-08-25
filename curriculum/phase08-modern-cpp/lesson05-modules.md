# Bài 5 — Modules: vấn đề được giải quyết, lợi ích thật, và độ chín ecosystem hiện nay

> Phase 8 · Modern C++ Deep Dive · Độ khó ★★★☆☆

## Mục tiêu học tập

Sau bài này bạn sẽ:

1. Hiểu vì sao header/include model truyền thống gây chậm build, dễ rò macro, và khó quản lý phụ thuộc.
2. Nắm được mental model cơ bản của C++ modules ở mức thực dụng.
3. Biết khác nhau giữa `export module`, `import`, và header cũ.
4. Hiểu vì sao modules **đáng học** nhưng **chưa nên xem là mặc định production mọi nơi**.
5. Biết cách đánh giá support thực tế trên Windows/macOS/Linux và trong VS Code/CMake/compiler toolchains.

## Điều kiện tiên quyết

- Đã học headers, translation units, ODR ở Phase 1.
- Đã học build basics ở mức đủ dùng.
- Không cần viết system modules phức tạp; bài này chỉ practical level.

## Khái niệm

C++ truyền thống dựa vào `#include`.
Điều đó nghĩa là preprocessor **copy-paste văn bản** trước khi compiler thực sự phân tích C++.

Hệ quả:

- build chậm vì cùng header bị parse lại nhiều lần
- macro có thể rò và phá ngữ cảnh nơi khác
- include order đôi khi ảnh hưởng kết quả
- dependency graph khó kiểm soát

Modules cố gắng thay mô hình đó bằng mô hình rõ hơn:

```text
header world:
  preprocessor copy text everywhere

module world:
  compile interface once
  import compiled interface where needed
```

## Mental Model

### 1) `#include` là dán văn bản

```text
main.cpp
   #include "math.h"

=> preprocessor tạo ra file tạm như thể nội dung math.h được chèn thẳng vào
```

### 2) `import` là dùng giao diện đã biên dịch

```text
math module interface  --compile-->  BMI / compiled module info
main.cpp  import math; --uses----->  interface đã xử lý trước
```

### 3) Modules không xóa mọi vấn đề build ngay lập tức

Bạn vẫn phải quan tâm:

- toolchain support
- build system support (đặc biệt CMake/version/compiler)
- third-party library support
- integration với header world hiện có

## Cú pháp

### Module interface tối thiểu

```cpp
export module math;

export int add(int a, int b) {
    return a + b;
}
```

### Sử dụng module

```cpp
import math;
#include <iostream>

int main() {
    std::cout << add(2, 3) << '\n';
}
```

### Tách implementation khỏi interface (chỉ minh họa khái niệm)

```cpp
export module math;
export int add(int a, int b);
```

và implementation unit tương ứng sẽ thuộc module đó.

## Ví dụ 1 — Beginner

**Giải thích ngắn:** Ví dụ nhỏ nhất chỉ để thấy `export module` và `import` trông ra sao.

`math.ixx`

```cpp
export module math;

export int add(int a, int b) {
    return a + b;
}
```

`main.cpp`

```cpp
import math;
#include <iostream>

int main() {
    std::cout << add(10, 20) << '\n';
}
```

Phân tích:

- Thay vì `#include "math.h"`, caller `import math;`.
- Interface được export rõ ràng.
- Những thứ không `export` sẽ không lộ ra public API module.

## Ví dụ 2 — Real World

**Giải thích ngắn:** Modules đặc biệt hấp dẫn với codebase lớn có nhiều thư viện nội bộ và build time nặng.

Giả sử project game server có các subsystem:

```text
net
serialization
entity
logging
config
```

Với headers truyền thống:

- mỗi file include chồng chéo nhiều header
- template/utils/common header bị parse lặp lại
- macro hoặc include order có thể tạo lỗi khó đoán

Với modules nội bộ, bạn có thể hướng tới:

```text
export module net;
export module entity;
export module config;
```

Lợi ích thực tế:

- public surface rõ hơn
- compile dependency sạch hơn
- build incremental trong tương lai dễ tối ưu hơn nếu toolchain hỗ trợ tốt

## Ví dụ 3 — Common Mistake

**Giải thích ngắn:** Sai lầm lớn nhất hiện nay là nghĩ modules đã “xong xuôi tuyệt đối” trên mọi compiler/build system như headers truyền thống.

Nhận định sai:

```text
"C++20 có modules rồi, vậy từ nay cứ bỏ hết header và chuyển toàn bộ project ngay lập tức."
```

Điều gì sai?

- Tooling giữa MSVC / Clang / GCC chưa đồng đều hoàn toàn.
- CMake/modules workflow đã tiến bộ nhưng vẫn chưa “frictionless” như tutorial đơn giản thường hứa.
- Third-party libs đa số vẫn header/source style.
- Team mới có thể tốn chi phí build/dev-tool/debug trước khi thu lợi.

Compiler có bắt lỗi không?

- Không. Đây là sai lầm chiến lược/tooling, không phải syntax bug.

Runtime UB không?

- Không trực tiếp. Đây là risk về build, portability, maintenance.

## Ví dụ 4 — Professional

**Giải thích ngắn:** Thái độ chuyên nghiệp là dùng modules có chọn lọc, không thần tượng hóa.

Một chiến lược thực tế cho project nội bộ mới:

1. Giữ phần lớn third-party libs ở header/source style.
2. Thử modules cho một internal library nhỏ, ít phụ thuộc.
3. Đo build time, độ ổn định IDE, CI portability.
4. Chỉ mở rộng khi toolchain thật sự trơn tru với target platform của team.

Ví dụ ứng viên tốt:

- `math`
- `config`
- `logging interface`
- utility library ổn định, ít macro

Ứng viên kém cho bước đầu:

- subsystem build rất phức tạp
- code dính nhiều third-party headers chưa tương thích workflow
- cross-platform CI chưa ổn định

## Những lỗi thường gặp

1. Tưởng modules chỉ là `#include` phiên bản đẹp hơn.
2. Quên rằng preprocessor/macro model và module model khác bản chất.
3. All-in modules quá sớm khi build system/team chưa sẵn sàng.
4. Kỳ vọng support ngang nhau trên mọi compiler/IDE.
5. Không đo build/system complexity trước và sau khi thử nghiệm.

## Deep Dive

### Modules giải quyết vấn đề gì?

- textual inclusion
- parse lặp lại
- leakage của macro/implementation details
- public/private boundary kém rõ

### Modules không giải quyết mọi thứ gì?

- architecture tệ
- dependency graph business tệ
- template-heavy code luôn compile cực nhanh (không bảo đảm)
- tooling mismatch giữa ecosystem

### Tình trạng ecosystem thực dụng

Ở thời điểm thực hành curriculum này, hãy nghĩ như sau:

- **MSVC**: thường là hệ có trải nghiệm modules sớm và khả dụng nhất trong nhiều case.
- **Clang**: có support đáng kể nhưng workflow/cờ build/tích hợp có thể khác theo version/platform.
- **GCC**: có tiến triển nhưng đừng giả định parity hoàn hảo với toolchain khác.
- **CMake**: đã hỗ trợ ngày càng tốt hơn, nhưng version/compiler combo rất quan trọng.
- **VS Code**: là editor; trải nghiệm thật phụ thuộc extension + compiler + CMake integration bên dưới.

Bài học không phải “đừng dùng modules”.
Bài học là: **dùng bằng thái độ đo lường, thí điểm, và xác minh trên target platform thật**.

### Ghi chú cross-platform/VS Code

Trong project thực tế:

- Windows: thường thử với MSVC trước nếu ưu tiên modules.
- macOS: Clang version và CMake workflow cần kiểm tra kỹ.
- Linux: GCC/Clang đều cần verify version cụ thể trong CI/dev machines.
- VS Code: nên dùng CMake Tools hoặc workflow build rõ ràng; đừng trông chờ editor tự làm phép màu.

## Thực hành

### Level 1 — Basic (~5)

1. Viết một module `math` export hàm `add`.
2. Viết `main.cpp` import module đó.
3. So sánh mental model `#include` vs `import` bằng lời của bạn.
4. Liệt kê 3 vấn đề của header model.
5. Liệt kê 2 lý do chưa nên all-in modules ngay.

### Level 2 — Understanding (~5)

1. Vì sao `#include` gọi là textual inclusion?
2. Modules giúp public/private boundary rõ hơn như thế nào?
3. Vì sao build system support quan trọng ngang syntax support?
4. Kể một loại internal library phù hợp để thử modules đầu tiên.
5. Kể một loại subsystem không nên migrate sớm.

### Level 3 — Application (~3)

1. Thiết kế kế hoạch pilot modules cho project cá nhân 5 module nội bộ.
2. Viết bảng đánh giá Windows/macOS/Linux cho quyết định dùng modules.
3. Mô tả cách bạn verify modules support trong VS Code + compiler + CMake stack.

### Level 4 — Challenge (~2)

1. Đề xuất chiến lược migration từ header/source sang modules theo từng bước cho một codebase server nhỏ.
2. Phân tích trade-off nếu team 3 người, dùng Windows + Linux CI, có nhiều thư viện bên thứ ba header-only.

### Level 5 — Expert Challenge

1. Viết memo kỹ thuật 1 trang: “Có nên dùng modules cho internal engine utility library của team lúc này không?” với tiêu chí build time, portability, CI cost, IDE stability, onboarding cost.

## SPOILER — Lời giải

> Chỉ đọc sau khi đã tự làm.

### Bài 1 — Module `math`

**Problem:** Viết module `math` export hàm `add`.

**Hint:** `export module math;` và `export int add...`.

**Expected Result:** Caller import được và gọi `add`.

**Solution:**

`math.ixx`

```cpp
export module math;

export int add(int a, int b) {
    return a + b;
}
```

`main.cpp`

```cpp
import math;
#include <iostream>

int main() {
    std::cout << add(2, 3) << '\n';
}
```

**Step-by-step:** Tạo interface module, export symbol, rồi import ở caller.

**Why this solution:** Đây là ví dụ tối thiểu nhất để thấy syntax.

**Alternative:** Tách declaration/implementation unit khi project lớn hơn.

**Complexity:** `O(1)` ở mức logic chương trình.

**Common Mistakes:** Quên `export` nên caller import mà không thấy symbol public.

**Better Version:** Thêm build instructions cụ thể cho compiler đang dùng nếu biến ví dụ thành repo thật.

### Bài 2 — So sánh `#include` vs `import`

**Problem:** Diễn giải khác biệt mental model.

**Hint:** Nhấn mạnh preprocessor vs compiled interface.

**Expected Result:** Nêu được textual inclusion đối lập với module interface compiled.

**Solution:**

```text
#include:
- preprocessor chèn văn bản header vào file nguồn
- compiler parse lại nhiều lần ở nhiều translation unit

import:
- dùng interface module đã được biên dịch/chuẩn bị
- public surface rõ hơn, ít lệ thuộc textual inclusion hơn
```

**Step-by-step:** So sánh bản chất xử lý, không chỉ so cú pháp.

**Why this solution:** Đúng vấn đề modules cố giải quyết.

**Alternative:** Vẽ sơ đồ build pipeline.

**Complexity:** Không áp dụng.

**Common Mistakes:** Nói “import chỉ là include ngắn hơn”.

**Better Version:** Gắn thêm ví dụ build-time pain trong codebase thật.

### Bài 3 — 3 vấn đề của header model

**Problem:** Liệt kê ba vấn đề chính.

**Hint:** Build, macro, phụ thuộc.

**Expected Result:** Đúng ba nhóm vấn đề cốt lõi.

**Solution:**

```text
1. Cùng một header bị parse lặp lại ở nhiều translation unit -> build chậm.
2. Macro và implementation detail có thể rò ra ngoài -> bug khó đoán.
3. Include graph và include order phức tạp -> maintenance khó.
```

**Step-by-step:** Mỗi ý gắn với một pain thực tế.

**Why this solution:** Đây là động lực lịch sử chính của modules.

**Alternative:** Nêu thêm ODR friction nhưng ba ý trên đủ cốt lõi.

**Complexity:** Không áp dụng.

**Common Mistakes:** Chỉ nói “header dài” mà không nói đúng bản chất.

**Better Version:** Lấy ví dụ từ project của chính bạn.

### Bài 4 — 2 lý do chưa all-in modules

**Problem:** Nêu hai lý do thực dụng.

**Hint:** Toolchain và third-party.

**Expected Result:** Thể hiện được góc nhìn ecosystem maturity.

**Solution:**

```text
1. Toolchain/build-system/IDE support chưa đồng đều hoàn toàn giữa compiler và platform.
2. Nhiều thư viện bên thứ ba vẫn hoạt động tốt nhất trong mô hình header/source truyền thống.
```

**Step-by-step:** Tập trung vào chi phí migration và risk thực tế.

**Why this solution:** Đây là lý do quan trọng nhất trong production.

**Alternative:** Thêm CI/onboarding cost.

**Complexity:** Không áp dụng.

**Common Mistakes:** Dựa vào một tutorial thành công trên một máy để suy ra mọi nơi đều ổn.

**Better Version:** Kèm ma trận version cụ thể cho compiler/team của bạn.

### Bài 5 — Internal library phù hợp cho pilot

**Problem:** Kể một internal library nên thử modules đầu tiên.

**Hint:** Ít phụ thuộc, API ổn định.

**Expected Result:** Chọn subsystem đơn giản như `math`/`config`.

**Solution:**

```text
Một library như config hoặc math utility là ứng viên tốt vì:
- ít phụ thuộc vào third-party
- public API nhỏ, ổn định
- dễ đo build impact
- failure cost thấp hơn subsystem network/gameplay lớn
```

**Step-by-step:** Xác định tiêu chí rồi gắn vào ví dụ.

**Why this solution:** Pilot tốt phải rủi ro thấp.

**Alternative:** Logging interface đơn giản.

**Complexity:** Không áp dụng.

**Common Mistakes:** Chọn subsystem phức tạp nhất để “thử sức”.

**Better Version:** Chọn library có test tốt để migration an toàn hơn.

### Bài 6 — Kế hoạch pilot modules

**Problem:** Thiết kế pilot cho project cá nhân.

**Hint:** Làm nhỏ, đo đạc, rollback dễ.

**Expected Result:** Có từng bước cụ thể.

**Solution:**

```text
1. Chọn một internal library nhỏ (vd: config).
2. Xác minh compiler + CMake version trên Windows/macOS/Linux.
3. Tạo nhánh thử nghiệm riêng.
4. Viết module interface cho public API nhỏ nhất.
5. Chạy build local + CI trên cả 3 platform.
6. So sánh build time, lỗi IDE, lỗi CI, effort review.
7. Chỉ mở rộng nếu kết quả rõ ràng tích cực.
```

**Step-by-step:** Pilot trước, đo sau, mở rộng cuối cùng.

**Why this solution:** Giảm rủi ro migration lớn.

**Alternative:** Không dùng modules nếu team/platform chưa ổn định.

**Complexity:** Không áp dụng.

**Common Mistakes:** Đổi quá nhiều biến cùng lúc nên không biết lỗi do đâu.

**Better Version:** Ghi dashboard ngắn cho metrics build và CI pass rate.

## Debugging Challenge

Tình huống:

```text
Bạn tạo một demo modules chạy tốt trên máy Windows với MSVC.
Sau đó CI Linux dùng compiler/version khác fail build.
```

Yêu cầu:

1. Nêu 5 giả thuyết kỹ thuật hợp lý.
2. Giải thích vì sao đây là ví dụ “tooling maturity” chứ không phải “language syntax đơn giản”.
3. Đề xuất quy trình debug cross-platform.
4. Cho biết có phải UB không.
5. Sanitizer có giúp không.

Gợi ý phân tích:

- Có thể khác version compiler.
- Có thể khác support CMake/module scanning.
- Có thể khác extension file / flags / generator behavior.
- Đây là build/toolchain portability issue, không phải runtime UB.
- Sanitizer không giải quyết lỗi build configuration.

## Quiz

1. Modules giải quyết pain nào của header world?
2. Vì sao `#include` gọi là textual inclusion?
3. `import` khác gì về mental model?
4. Vì sao modules đáng học dù ecosystem chưa hoàn hảo?
5. Khi nào team nên pilot modules?
6. Vì sao third-party library support quan trọng trong quyết định migration?
7. VS Code có tự đảm bảo modules chạy tốt không?
8. Compiler nào thường được xem là thuận lợi sớm hơn cho modules trong thực tế?
9. Một public API module được xác định bằng cái gì?
10. Vì sao cần thái độ “measure, verify, pilot” với modules?

## Homework

1. Viết một note ngắn 1 trang: “Nếu project của tôi dùng Windows/macOS/Linux, tôi sẽ đánh giá modules ra sao?”.
2. Tạo một demo repo thử modules rất nhỏ và ghi lại những gì chạy được/chưa chạy được trên máy bạn.
3. Liệt kê 5 internal libraries trong project tưởng tượng và xếp hạng library nào nên pilot modules trước.
4. So sánh mô hình headers và modules bằng sơ đồ ASCII của riêng bạn.

## Điều bạn phải nhớ

- Modules giải quyết vấn đề thật của `#include`/header world.
- `import` không chỉ là cú pháp đẹp hơn, mà là mô hình biên dịch khác.
- Ecosystem support hiện tại cần được kiểm tra thực tế trên toolchain của bạn.
- Đừng all-in modules chỉ vì language feature mới.
- Chiến lược đúng là pilot nhỏ, đo build/tooling, rồi mới quyết định mở rộng.

## Bài tiếp theo

Bài 6 giới thiệu **Coroutines** ở mức practical tối thiểu: chúng giải quyết bài toán gì, và cách viết một **generator** nhỏ để hiểu mental model mà không lạc vào framework nặng.
