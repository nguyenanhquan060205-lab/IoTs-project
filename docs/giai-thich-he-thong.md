# GIẢI THÍCH CHI TIẾT HỆ THỐNG: ĐẤU NỐI, CƠ CHẾ VÀ KỸ THUẬT

Tài liệu này giải thích **từng mối nối** trên mạch (nối từ đâu sang đâu, vì sao chọn chân đó mà không chọn chân khác) và **từng cơ chế, kỹ thuật** dùng trong đề tài: firmware ESP32, MQTT và broker EMQX, App Flutter, trang web đánh giá sai số, trình giả lập. Mọi con số đều lấy từ code hiện tại của repo, có ghi tên file để tra lại.

Đọc kèm: [`HARDWARE_CHECKLIST.md`](../HARDWARE_CHECKLIST.md) (đấu nối nhanh), [`SPECIFICATION.md`](../SPECIFICATION.md) (đặc tả), [`firmware/README.md`](../firmware/README.md) (nạp code, lỗi thường gặp).

---

## Mục lục

0. [Bức tranh tổng thể](#0-bức-tranh-tổng-thể)
1. [Phần cứng và đấu nối](#1-phần-cứng-và-đấu-nối)
2. [Firmware ESP32](#2-firmware-esp32)
3. [MQTT và broker EMQX](#3-mqtt-và-broker-emqx)
4. [Định dạng bản tin JSON](#4-định-dạng-bản-tin-json)
5. [App Flutter](#5-app-flutter)
6. [Trang web đánh giá sai số](#6-trang-web-đánh-giá-sai-số)
7. [Trình giả lập và script kiểm thử](#7-trình-giả-lập-và-script-kiểm-thử)
8. [Các luồng hoạt động đầu-cuối](#8-các-luồng-hoạt-động-đầu-cuối)
9. [Tổng hợp các lớp bảo mật](#9-tổng-hợp-các-lớp-bảo-mật)
10. [Hạn chế đã biết và hướng cải tiến](#10-hạn-chế-đã-biết-và-hướng-cải-tiến)
11. [Câu hỏi hay gặp khi bảo vệ](#11-câu-hỏi-hay-gặp-khi-bảo-vệ)
12. [Thuật ngữ](#12-thuật-ngữ)

---

## 0. Bức tranh tổng thể

Hệ thống theo kiến trúc IoT 3 tầng:

| Tầng | Thành phần | Việc làm |
|---|---|---|
| Thiết bị (Perception) | ESP32 + cảm biến độ ẩm + OLED + 3 LED + còi | Đo độ ẩm, ước lượng EC, N, P, K, pH ngay trên chip (edge computing), báo tại chỗ |
| Truyền thông (Network) | WiFi 2.4 GHz → Internet → broker MQTT riêng EMQX Serverless (TLS) | Chuyển bản tin giữa trạm và App/web, kiểm tra tài khoản và quyền (ACL) |
| Ứng dụng (Application) | App Flutter, trang web `evaluation.html` | Hiển thị, chẩn đoán bằng hệ chuyên gia, lưu lịch sử, gửi lệnh, đánh giá sai số |

```mermaid
flowchart LR
    S[Cảm biến độ ẩm<br/>LM393] -- analog AO --> E[ESP32<br/>GPIO34 ADC1]
    E -- I2C --> O[OLED SSD1306]
    E -- GPIO --> L[LED đỏ/vàng/xanh + còi]
    E -- "MQTT/TLS :8883<br/>soil_station" --> B[(EMQX Serverless<br/>broker riêng)]
    B -- "telemetry, status" --> A[App Flutter<br/>soil_app]
    A -- "command" --> B
    B -- "command" --> E
    B -- "WSS :8084 /mqtt<br/>telemetry, status" --> W[Trang web<br/>soil_web]
```

Điểm cốt lõi cần nhớ: **trạm chỉ đo thật một đại lượng là độ ẩm**. EC, N, P, K, pH là số **ước lượng** bằng công thức thực nghiệm, phụ thuộc vào loại đất người dùng chọn trên App.

---

## 1. Phần cứng và đấu nối

### 1.1. Linh kiện

| Linh kiện | Vai trò |
|---|---|
| ESP32 DevKit (module ESP32-WROOM-32) | Bộ não: đọc ADC, tính toán, WiFi, TLS, MQTT |
| Cảm biến độ ẩm đất kiểu điện trở: đầu dò 2 càng + mạch so sánh LM393 (loại FC-28/YL-69) | Biến độ ẩm thành điện áp analog |
| OLED 0.96" SSD1306, giao tiếp I2C, địa chỉ `0x3C` | Hiển thị số đo tại trạm |
| LED đỏ, vàng, xanh + 3 điện trở 220 Ω | Đèn báo 3 mức |
| Còi chủ động (active buzzer) | Báo động khi đất quá khô hoặc ngập úng |
| Breadboard MB102, dây cắm | Cắm mạch không cần hàn |
| Cáp USB + sạc dự phòng | Nạp code và cấp nguồn 5 V |

### 1.2. Sơ đồ nối dây tổng

```
                        +-----------------------------+
   USB 5V (máy tính /   |        ESP32 DevKit         |
   sạc dự phòng) ------>| USB -> LDO -> 3V3           |
                        |                             |
 CẢM BIẾN ĐỘ ẨM         |                             |
   VCC  ----------------| 3V3                         |
   GND  ----------------| GND                         |
   AO   ----------------| GPIO34 (D34, ADC1_CH6)      |
   DO   (để trống)      |                             |
                        |                             |
 OLED SSD1306 (I2C)     |                             |
   VCC  ----------------| 3V3                         |
   GND  ----------------| GND                         |
   SDA  ----------------| GPIO21 (SDA mặc định)       |
   SCL  ----------------| GPIO22 (SCL mặc định)       |
                        |                             |
 LED ĐỎ   (+) --[220Ω]--| GPIO32      (-) -> GND      |
 LED VÀNG (+) --[220Ω]--| GPIO19      (-) -> GND      |
 LED XANH (+) --[220Ω]--| GPIO33      (-) -> GND      |
                        |                             |
 CÒI CHỦ ĐỘNG           |                             |
   chân dài (+) --------| GPIO25 (D25)                |
   chân ngắn (-) -------| GND                         |
                        +-----------------------------+
   Mọi chân GND của linh kiện nối chung về GND của ESP32
```

Chân trong code: [`firmware/src/main.cpp`](../firmware/src/main.cpp) dòng 51 – 55:

```cpp
#define PIN_WATER_SENSOR  34   // ADC1 đọc cảm biến
#define PIN_BUZZER        25   // Còi chủ động
#define PIN_LED_ALERT     32   // LED đỏ
#define PIN_LED_WARNING   19   // LED vàng
#define PIN_LED_NORMAL    33   // LED xanh
```

OLED không có `#define` vì dùng bus I2C mặc định `Wire` (SDA 21, SCL 22).

### 1.3. Kiến thức nền: không phải chân nào của ESP32 cũng dùng được như nhau

Muốn hiểu "vì sao chân này mà không phải chân khác" thì phải biết các nhóm chân bị hạn chế của ESP32-WROOM-32. Toàn bộ lựa chọn chân trong đề tài đều là **tránh các nhóm dưới đây**:

| Nhóm chân | Chân | Hạn chế | Hậu quả nếu dùng sai |
|---|---|---|---|
| Nối với bộ nhớ flash | GPIO6 – GPIO11 | Đã nối sẵn với chip flash SPI bên trong module | Đụng vào là treo chip, không chạy được chương trình |
| UART0 (cổng nạp code và Serial) | GPIO1 (TX), GPIO3 (RX) | Dùng cho USB-Serial | Mất Serial Monitor, nạp code lỗi |
| Chân strapping (đọc lúc khởi động để chọn chế độ boot) | GPIO0, GPIO2, GPIO5, GPIO12, GPIO15 | Mức điện áp lúc cấp nguồn quyết định chế độ boot, điện áp flash | Linh kiện kéo chân lên/xuống sai lúc khởi động làm board không boot, hoặc không vào được chế độ nạp. GPIO12 bị kéo lên cao lúc boot sẽ đặt flash 1,8 V và board không chạy |
| Chỉ vào (input-only) | GPIO34, 35, 36, 39 | Không xuất được tín hiệu, không có điện trở kéo lên/xuống bên trong | Không dùng được cho LED, còi |
| ADC2 | GPIO0, 2, 4, 12, 13, 14, 15, 25, 26, 27 | Driver WiFi chiếm bộ ADC2. Khi WiFi bật, `analogRead()` trên các chân này không đọc được | Chỉ ảnh hưởng **đọc analog**. Dùng làm ngõ ra số (bật/tắt) thì vẫn bình thường |
| ADC1 | GPIO32 – GPIO39 | Không bị WiFi chiếm | Đây là nhóm duy nhất đọc analog được khi trạm đang dùng WiFi |

Ngoài ra chân GPIO của ESP32 **không chịu được 5 V**: điện áp tối đa trên chân khoảng 3,6 V (3,3 V + 0,3 V). Đây là lý do mọi linh kiện nối tín hiệu với ESP32 đều được cấp nguồn 3V3.

### 1.4. Từng mối nối và lý do

#### a) Cảm biến độ ẩm đất

Cảm biến gồm 2 phần: **đầu dò 2 càng** cắm vào đất và **mạch LM393**. Đầu dò là một điện trở thay đổi: đất càng ướt, nước và ion trong đất dẫn điện càng tốt, điện trở giữa 2 càng càng nhỏ. Mạch LM393 ghép điện trở này với một điện trở cố định thành **cầu phân áp**, cho ra điện áp ở chân AO. Với module này, **đất càng ướt thì AO càng thấp**, nên ADC giảm khi ướt (mốc khô lớn hơn mốc ướt). Firmware xử lý được cả 2 chiều nhờ hiệu chuẩn 2 điểm (mục 2.3).

| Chân cảm biến | Nối vào | Lý do | Vì sao không nối chỗ khác |
|---|---|---|---|
| **VCC** | **3V3** | Điện áp ra ở AO tối đa xấp xỉ điện áp nguồn của cảm biến. Cấp 3,3 V thì AO luôn ≤ 3,3 V, nằm trong khoảng ESP32 đọc được | **Không nối 5V/VIN**: AO có thể lên gần 5 V, vượt mức tối đa khoảng 3,6 V của chân GPIO, làm hỏng bộ ADC hoặc cả chip. Ngoài ra ADC của ESP32 (mức suy hao mặc định 11 dB của Arduino) chỉ đo được tới khoảng 3,1 V, phần trên đó bị bão hòa ở 4095, mất thông tin |
| **GND** | **GND** của ESP32 | Điện áp AO được đo **so với GND**. Cảm biến và ESP32 phải chung mốc 0 V thì số đọc mới có nghĩa | Không chung GND thì AO "lơ lửng", ADC đọc ra số ngẫu nhiên |
| **AO** (analog out) | **GPIO34** (in trên board là `D34`) | (1) GPIO34 thuộc **ADC1** nên vẫn đọc được khi WiFi bật. (2) GPIO34 là chân **chỉ vào**: dù code có lỗi cũng không thể vô tình xuất điện áp ra chân này và chập với cảm biến. (3) Không phải chân strapping, không ảnh hưởng lúc boot | **Không dùng chân ADC2** (4, 12 – 15, 25 – 27, 0, 2): trạm luôn bật WiFi để gửi MQTT nên các chân này đọc không được. GPIO35 cũng tương đương GPIO34, chọn chân nào trong 2 chân đều được. GPIO36/39 (VP/VN) cũng là ADC1 nhưng có ghi chú lỗi phần cứng (errata) của Espressif: ngõ vào bị kéo xuống thấp chớp nhoáng khi bật bộ ADC hoặc WiFi, nên tránh cho gọn. GPIO32/33 cũng là ADC1 nhưng để dành làm ngõ ra cho LED |
| **DO** (digital out) | **Để trống** | DO là ngõ ra của bộ so sánh LM393: chỉ báo 0/1 theo một ngưỡng chỉnh bằng biến trở trên module. Đề tài cần **giá trị liên tục** của độ ẩm để tính %, EC, N, P, K nên chỉ dùng AO | Nối DO thì chỉ biết "khô" hay "ướt", không tính được phần trăm |

Trong code, chân này được khai báo `pinMode(PIN_WATER_SENSOR, INPUT)` và đọc bằng `analogRead()`, ADC 12 bit cho giá trị 0 – 4095.

#### b) Màn hình OLED SSD1306 (I2C)

I2C là bus nối tiếp 2 dây: **SDA** (dữ liệu, 2 chiều) và **SCL** (xung nhịp, do ESP32 phát). Nhiều thiết bị dùng chung bus, mỗi thiết bị có một địa chỉ. OLED này có địa chỉ `0x3C`.

| Chân OLED | Nối vào | Lý do | Vì sao không nối chỗ khác |
|---|---|---|---|
| **VCC** | **3V3** | Module OLED có sẵn điện trở kéo lên (pull-up) trên SDA/SCL, nối lên chính VCC của module. Cấp 3,3 V thì bus I2C chạy ở mức logic 3,3 V, an toàn cho ESP32 | Cấp 5 V thì điện trở kéo lên kéo SDA/SCL lên 5 V, vượt mức chịu đựng của chân ESP32 |
| **GND** | **GND** | Chung mốc 0 V cho tín hiệu I2C | |
| **SDA** | **GPIO21** | Là chân SDA **mặc định** của thư viện `Wire` trên board `esp32dev`. Code gọi `display.begin(SSD1306_SWITCHCAPVCC, 0x3C)` với `&Wire` mà không cần khai báo chân | ESP32 có ma trận GPIO nên về lý thuyết đưa I2C ra chân nào cũng được, nhưng phải gọi `Wire.begin(sda, scl)` riêng. Dùng chân mặc định thì code ngắn, ít sai, mọi tài liệu và ví dụ đều khớp. Tránh chân strapping vì điện trở kéo lên của OLED sẽ kéo chân đó lên cao lúc boot |
| **SCL** | **GPIO22** | Là chân SCL mặc định của `Wire` | Như trên |

Nếu không cắm OLED, `display.begin()` trả về `false`, firmware đặt `hasOLED = false` và bỏ qua toàn bộ phần vẽ màn hình (`updateOLED()` thoát ngay), nên trạm vẫn chạy bình thường, không bị treo vì bus I2C.

#### c) Ba đèn LED

Mỗi LED nối: **GPIO → điện trở 220 Ω → chân dài (+, anode) của LED → chân ngắn (−, cathode) → GND**. GPIO xuất `HIGH` (3,3 V) thì LED sáng, `LOW` (0 V) thì tắt.

**Vì sao cần điện trở 220 Ω**: LED là linh kiện bán dẫn, khi đã dẫn thì gần như không tự giới hạn dòng. Nối thẳng vào 3,3 V thì dòng tăng vọt, có thể làm hỏng LED và chân GPIO. Với điện trở 220 Ω:

```
I = (3,3 V − Vf) / 220 Ω
LED đỏ   (Vf ≈ 2,0 V): I ≈ 1,3 / 220 ≈ 6 mA
LED vàng/xanh (Vf ≈ 2,0 – 2,2 V): I ≈ 5 – 6 mA
```

Khoảng 5 – 6 mA là đủ sáng để nhìn rõ, nằm xa giới hạn của chân GPIO ESP32 (khuyến nghị khoảng 20 mA, tối đa khoảng 40 mA).

| LED | Chân | Lý do chọn chân | Vì sao không chân khác |
|---|---|---|---|
| **Đỏ** (nguy hiểm) | **GPIO32** | Chân vào/ra bình thường, không phải strapping, không nối flash, xuất được tín hiệu. GPIO32/33 trên chip là chân để gắn thạch anh 32 kHz tùy chọn, nhưng board DevKit không gắn thạch anh này nên 2 chân để trống | Không dùng GPIO34 – 39 (chỉ vào, không bật được LED). Không dùng chân strapping: LED + điện trở xuống GND có thể kéo chân xuống thấp lúc boot (ví dụ GPIO2, GPIO12). GPIO2 trên nhiều board còn đang nối LED có sẵn trên board |
| **Xanh** (tốt) | **GPIO33** | Như GPIO32, nằm ngay cạnh GPIO32 trên board nên đi dây gọn | Như trên |
| **Vàng** (cần chú ý) | **GPIO19** | Chân vào/ra bình thường, không phải strapping. Trên ESP32, GPIO19 là chân MISO mặc định của bus SPI (VSPI), nhưng đề tài không dùng thiết bị SPI nào nên chân này rảnh | **Lý do lịch sử**: lúc thêm LED vàng (commit `96ed6f0`), GPIO26 và GPIO27 đang dùng cho module rơ-le điều khiển bơm và van, nên LED vàng được đặt sang GPIO19. Sau đó rơ-le, bơm, van bị bỏ (commit `9e37561`), GPIO26/27 rảnh nhưng LED vàng vẫn giữ ở GPIO19 để không phải đấu lại mạch và sửa tài liệu |

Cả 3 LED được khai báo `OUTPUT` trong `setup()`, lúc khởi động chỉ LED xanh sáng. Logic bật đèn xem mục 2.5.

#### d) Còi chủ động

| Chân còi | Nối vào | Lý do |
|---|---|---|
| **Chân dài (+)** | **GPIO25** (in trên board `D25`) | Chân vào/ra bình thường, không phải strapping, xuất được tín hiệu |
| **Chân ngắn (−)** | **GND** | Khép mạch |

**Còi chủ động và còi thụ động khác nhau thế nào**:

- **Còi chủ động** (đáy kín nhựa đen, 2 chân dài ngắn khác nhau) có **mạch dao động bên trong**. Chỉ cần cấp điện một chiều là tự kêu ở tần số cố định. Vì vậy firmware chỉ cần `digitalWrite(PIN_BUZZER, HIGH)` để kêu, `LOW` để tắt (`#define BUZZER_ACTIVE 1`).
- **Còi thụ động** (đáy hở thấy mạch xanh) giống một cái loa nhỏ, phải cấp **sóng vuông** mới kêu. Khi đó đổi `BUZZER_ACTIVE` thành `0`, firmware dùng bộ PWM của ESP32 (LEDC) phát sóng 2700 Hz (gần tần số cộng hưởng của đa số còi nhỏ, kêu to nhất) và mắc nối tiếp điện trở 100 Ω.
- Nếu cấp PWM cho còi chủ động thì PWM sẽ liên tục bật tắt mạch dao động bên trong còi, tiếng nhỏ và rè. Trước đây firmware phát PWM cho mọi loại còi, nay đã đổi sang bật/tắt chân cho còi chủ động.

**Vì sao 2 chân còi phải cắm 2 hàng breadboard khác nhau**: 5 lỗ trên cùng một hàng của breadboard được nối thông với nhau bên trong. Cắm 2 chân còi chung một hàng là chập (+) với (−), còi không bao giờ kêu.

**Câu hỏi hay bị hỏi: GPIO25 thuộc ADC2, tài liệu lại cấm dùng ADC2, sao còi vẫn cắm vào GPIO25?**
Lệnh cấm ADC2 chỉ áp dụng cho việc **đọc analog** (`analogRead`): WiFi chiếm bộ chuyển đổi ADC2 chứ không chiếm chân. Còi chỉ cần **xuất số** (`digitalWrite` HIGH/LOW), việc này dùng khối GPIO thông thường, hoàn toàn không đụng tới ADC2. Vì vậy GPIO25 làm ngõ ra cho còi vẫn chạy đúng khi WiFi bật. GPIO25 còn là chân DAC1 (bộ chuyển số sang tương tự) nhưng đề tài không dùng DAC.

#### e) Nguồn và GND chung

- ESP32 nhận **5 V từ cổng USB** (máy tính hoặc sạc dự phòng). Ổn áp (LDO) trên board hạ xuống **3,3 V** nuôi chip và đưa ra chân `3V3`. Cảm biến và OLED lấy nguồn từ chân `3V3` này.
- **Tất cả GND phải nối chung**: mọi tín hiệu (AO, SDA, SCL, LED, còi) đều là điện áp so với GND. Hai linh kiện khác GND thì "3,3 V" của bên này không phải "3,3 V" của bên kia.
- **Rút USB trước khi cắm hoặc rút dây**: tránh chạm chập lúc đang có điện.
- **Nạp code khi board chưa đấu gì**: để nếu nạp lỗi thì biết chắc là lỗi USB/driver, không lẫn với lỗi đấu dây.

### 1.5. Bảng tổng hợp

| Linh kiện | Chân linh kiện | Chân ESP32 | Kiểu tín hiệu | Lý do chính |
|---|---|---|---|---|
| Cảm biến | VCC | 3V3 | Nguồn | AO không vượt 3,3 V, bảo vệ ADC |
| Cảm biến | GND | GND | Mốc 0 V | Chung mốc đo |
| Cảm biến | AO | GPIO34 | Analog vào | ADC1 (đọc được khi WiFi bật), chân chỉ vào |
| Cảm biến | DO | — | — | Chỉ cho 0/1, không cần |
| OLED | VCC / GND | 3V3 / GND | Nguồn | Bus I2C ở mức 3,3 V |
| OLED | SDA | GPIO21 | I2C dữ liệu | Chân I2C mặc định của `Wire` |
| OLED | SCL | GPIO22 | I2C xung nhịp | Chân I2C mặc định của `Wire` |
| LED đỏ | (+) qua 220 Ω | GPIO32 | Số ra | Chân ra tự do, không strapping |
| LED vàng | (+) qua 220 Ω | GPIO19 | Số ra | Chân ra tự do; lúc thêm LED, GPIO26/27 đang bận cho rơ-le |
| LED xanh | (+) qua 220 Ω | GPIO33 | Số ra | Chân ra tự do, cạnh GPIO32 |
| Còi chủ động | (+) chân dài | GPIO25 | Số ra | Chân ra tự do; ADC2 không ảnh hưởng ngõ ra số |
| Mọi linh kiện | (−) / GND | GND | Mốc 0 V | Chung mốc |

### 1.6. Mạch mô phỏng Wokwi

[`firmware/diagram.json`](../firmware/diagram.json) dựng mạch ảo trên Wokwi để chạy thử firmware khi chưa có board:

- **Biến trở** (potentiometer) thay cho cảm biến độ ẩm, chân SIG nối GPIO34, VCC nối 3V3. Vặn biến trở giống như đổi độ ẩm.
- OLED SSD1306 địa chỉ `0x3c` nối GPIO21/22.
- Chỉ có 1 LED xanh ở GPIO33 (mạch mô phỏng tối giản).

Mạng ảo của Wokwi tên `Wokwi-GUEST` không bắt tay TLS được, nên trên Wokwi trạm dùng MQTT không mã hóa cổng 1883. Broker riêng không mở cổng 1883, nên chạy Wokwi thì build khi chưa có `secrets.h` (trạm nối broker công cộng `broker.emqx.io`).

### 1.7. Kiểm tra đấu nối bằng số liệu

Cách kiểm tra (trong [`plans/261125-0323-esp32-hardware-bringup/phase-04-wiring.md`](../plans/261125-0323-esp32-hardware-bringup/phase-04-wiring.md)):

- Mở Serial Monitor, để đầu dò khô ngoài không khí đọc `ADC`, rồi nhúng vào cốc nước đọc lại. Hai số phải chênh nhau **hơn 300**.
- Số trong ngoặc `(+-x.x)` sau ADC là độ nhiễu. Dưới 15 là tốt, từ 50 trở lên thì kiểm tra lại dây và nguồn.
- Ví dụ trong [`docs/thuc-nghiem/log/kiem-tra-dau-do.txt`](thuc-nghiem/log/kiem-tra-dau-do.txt): nối thẳng hàng D34 xuống GND thì ADC = 0, đúng như mong đợi, chứng tỏ chân GPIO34 và bộ ADC hoạt động; lỗi nằm ở dây AO hoặc đầu dò.

---

## 2. Firmware ESP32

Mã nguồn trong [`firmware/`](../firmware/), build bằng PlatformIO, framework Arduino.

| File | Nội dung |
|---|---|
| `src/main.cpp` | WiFi, MQTT, đọc cảm biến, LED, còi, OLED, xử lý lệnh |
| `src/soil_estimator.h` | Công thức độ ẩm, EC, N, P, K, pH, so sánh với mức bình thường |
| `src/adc_filter.h` | Bộ lọc trung bình cắt tỉa |
| `src/root_ca.h` | Chứng chỉ gốc để xác thực broker TLS |
| `src/secrets.example.h` | Mẫu cấu hình WiFi và tài khoản MQTT |
| `platformio.ini` | Ghim phiên bản platform và thư viện |
| `test_native/test_soil_estimator.cpp` | Kiểm thử công thức chạy trên máy tính |

### 2.1. Vòng đời chương trình: `setup()` và `loop()` không chặn

**`setup()`** chạy 1 lần khi cấp điện:

1. Mở Serial 115200 baud.
2. Khai báo chân: GPIO34 vào, còi và 3 LED ra; bật LED xanh.
3. Đọc loại đất và 2 mốc hiệu chuẩn đã lưu trong flash (NVS).
4. Khởi động OLED (không có thì bỏ qua).
5. Kết nối WiFi (thử tối đa 2 lần, mỗi lần chờ 8 giây).
6. Bật đồng bộ giờ NTP chạy nền.
7. Nạp chứng chỉ gốc cho TLS, đặt hàm xử lý lệnh MQTT, nâng bộ đệm MQTT lên 768 byte.

**`loop()`** chạy lặp liên tục. Kỹ thuật quan trọng là **lập lịch bằng `millis()` thay cho `delay()`**: mỗi việc có một mốc thời gian lần cuối, đến hạn mới làm, nên không việc nào chặn việc khác:

| Việc | Chu kỳ | Hằng số |
|---|---|---|
| Đo, tính, báo đèn, vẽ OLED, gửi telemetry | 4 giây | `TELEMETRY_INTERVAL = 4000` |
| Thử nối lại MQTT khi mất kết nối | 5 giây | `MQTT_RETRY_INTERVAL = 5000` |
| Dò lại WiFi khi mất mạng | 15 giây | `WIFI_RETRY_INTERVAL = 15000` |
| Gửi lại trạng thái `online` | 30 giây | `STATUS_REFRESH_INTERVAL = 30000` |
| Còi nhắc lại khi đất vẫn quá khô/úng | 30 giây | `ALARM_REPEAT_INTERVAL = 30000` |

Nhờ vậy khi mất WiFi hay broker lỗi, trạm **vẫn đo, vẫn báo đèn, còi và OLED đúng nhịp**. Mỗi vòng `loop()` cũng gọi `mqttClient.loop()` để thư viện nhận bản tin lệnh và gửi gói giữ kết nối.

Mẹo nhỏ: muốn gửi telemetry **ngay lập tức** (sau khi nhận lệnh), code đặt `lastTelemetryTime = 0`, vòng lặp kế tiếp thấy điều kiện `lastTelemetryTime == 0` nên đo và gửi luôn.

### 2.2. Đọc ADC và bộ lọc trung bình cắt tỉa (Trimmed Mean)

Tín hiệu analog luôn có nhiễu (nhiễu nguồn, nhiễu do WiFi phát sóng, tiếp xúc dây). Hàm `readFilteredADC()`:

1. Đọc **21 mẫu**, mỗi mẫu cách nhau 3 ms (tổng khoảng 63 ms).
2. Tính **độ lệch chuẩn** của 21 mẫu thô → gửi lên trong trường `adc.noise` để biết mức nhiễu thật.
3. **Sắp xếp tăng dần** (sắp xếp chèn: chỉ 21 phần tử nên đủ nhanh, không cần bộ nhớ phụ).
4. **Bỏ 5 mẫu nhỏ nhất và 5 mẫu lớn nhất**, lấy trung bình **11 mẫu giữa**.

$$ADC_{filtered} = \frac{1}{11} \sum_{i=6}^{16} ADC_{sorted}(i)$$

**Vì sao không lấy trung bình thường**: một gai nhiễu lớn (chạm dây) sẽ kéo lệch trung bình. Bộ lọc cắt tỉa **loại hẳn** các gai này. So với lấy trung vị (chỉ 1 mẫu giữa), trung bình 11 mẫu giữa vẫn giữ được tác dụng làm mượt của phép trung bình. Đây là cách kết hợp ưu điểm của cả trung bình và trung vị.

### 2.3. Hiệu chuẩn 2 điểm và lưu vào flash (NVS)

Mỗi cảm biến cho số ADC khác nhau, nên phải đo 2 mốc:

- **Mốc khô** (`adcDry`): đầu dò lau khô, để ngoài không khí.
- **Mốc ướt** (`adcWet`): đầu dò nhúng vào cốc nước tới vạch.

Độ ẩm tính bằng nội suy tuyến tính giữa 2 mốc, kẹp trong 0 – 100%:

$$\theta = \text{constrain}\left( \frac{ADC - ADC_{DRY}}{ADC_{WET} - ADC_{DRY}} \times 100,\ 0,\ 100 \right)$$

Hàm `calculateMoisture()` tự xử lý cả 2 chiều: nếu mốc khô lớn hơn mốc ướt (module LM393, ADC giảm khi ướt) thì đảo công thức. Giá trị mặc định 200 / 3000 chỉ để chạy thử.

**Lệnh hiệu chuẩn** `CALIBRATE` gửi từ App: trạm lấy ADC đang đọc làm mốc. Có một lớp bảo vệ: nếu mốc còn lại **đã được đo thật** mà mốc mới cách nó dưới 300 (`MIN_CALIBRATION_GAP`) thì từ chối, vì 2 mốc quá gần thì độ ẩm không còn ý nghĩa (thường do quên lau khô hoặc quên nhúng nước). Không so với số mặc định, vì đầu dò điện dung có ADC lúc khô khoảng 2800, so với mặc định 3000 sẽ bị chặn nhầm.

**NVS (Non-Volatile Storage)** là vùng flash dạng khóa – giá trị, dùng qua thư viện `Preferences`. Namespace `"soil"`, 3 khóa:

| Khóa | Kiểu | Nội dung |
|---|---|---|
| `type` | `uint8_t` | Loại đất (0 đóng bao, 1 đất vườn, 2 bạc màu) |
| `adc_dry` | `int` | Mốc khô |
| `adc_wet` | `int` | Mốc ướt |

Rút điện rồi cắm lại, trạm đọc lại các giá trị này nên không phải hiệu chuẩn lại. Hàm `prefs.isKey()` cho biết mốc đã được đo thật hay vẫn là mặc định.

### 2.4. Thuật toán ước lượng (edge computing)

Chạy ngay trên ESP32, độ phức tạp O(1), không cần máy chủ. Chuỗi tính: **ADC → độ ẩm → EC → N, P, K**, và **độ ẩm → pH**.

**Bảng hệ số theo loại đất** (`SoilEstimator::profile()`):

| Loại đất | Mã | $k_{EC}$ (µS/cm mỗi 1% ẩm) | $pH_0$ | Mức bình thường N / P / K (mg/kg) |
|---|---|---|---|---|
| Đất đóng bao | `potting` | 20.0 | 6.2 | 95 / 50 / 135 |
| Đất vườn (mặc định) | `garden` | 13.5 | 6.5 | 65 / 33 / 90 |
| Đất bạc màu | `barren` | 4.0 | 5.8 | 20 / 10 / 30 |

**Công thức**:

- EC: $EC = \theta \times k_{EC}$, kẹp trong 0 – 2200. Ý nghĩa vật lý: nước hòa tan muối khoáng thành ion, nên đất càng ẩm EC càng cao; đất giàu dinh dưỡng có nhiều ion nên EC tăng nhanh hơn.
- N, P, K: $N = 0.08 \times EC$, $P = 0.04 \times EC$, $K = 0.11 \times EC$. Ý nghĩa: cây chỉ hút được phần dinh dưỡng đã hòa tan vào nước, mà chính phần hòa tan đó làm EC tăng. Hệ số chọn sao cho ở độ ẩm lý tưởng 60%, mỗi loại đất cho đúng mức bình thường của nó. Ví dụ đất vườn 60%: EC = 810 → N = 64.8, P = 32.4, K = 89.1.
- pH: $pH = pH_0 - (\theta - 50) \times 0.012$, kẹp trong 4.5 – 8.5. Đất úng nước hơi chua, đất khô hơi kiềm.

**So với mức bình thường của loại đất** (`compareToNormal()`): lệch không quá ±20% là `normal`, thấp hơn 80% là `low`, cao hơn 120% là `high`. Gộp 3 chất thành 1 mức (`overallLevel()`): có chất thấp thì báo thấp (thiếu dinh dưỡng quan trọng hơn), không thì có chất cao thì báo cao, còn lại là bình thường. OLED hiện `Chuan:65/33/90 OK` / `THAP` / `CAO`.

Trong enum không đặt tên `LOW` / `HIGH` (dùng `BELOW` / `ABOVE`) vì Arduino đã định nghĩa 2 tên đó cho mức điện áp chân GPIO.

### 2.5. Đèn báo 3 mức

Tính mỗi 4 giây trong `loop()`:

| Đèn | Điều kiện |
|---|---|
| 🔴 Đỏ (nguy hiểm) | Độ ẩm < 35% hoặc > 80%, hoặc EC > 1800, hoặc EC < 300, hoặc pH < 5.5 |
| 🟡 Vàng (cần chú ý) | Không đỏ, và: độ ẩm < 50% hoặc > 70%, hoặc có chất N/P/K thấp hơn mức bình thường của loại đất |
| 🟢 Xanh (tốt) | Không đỏ, không vàng |

Ba trạng thái loại trừ nhau, mỗi lúc chỉ 1 đèn sáng.

### 2.6. Còi: máy trạng thái có vùng trễ và nhắc lại

Còi không kêu liên tục mà dùng **máy trạng thái** với biến `moistureAlarm`:

```mermaid
stateDiagram-v2
    [*] --> BinhThuong
    BinhThuong --> DangBao: độ ẩm < 35% hoặc > 80%<br/>(kêu 3 tiếng)
    DangBao --> DangBao: vẫn < 35% hoặc > 80%<br/>và đã qua 30 giây (kêu lại 3 tiếng)
    DangBao --> BinhThuong: độ ẩm về trong 38 – 77%<br/>(hết báo, không kêu)
```

- **Kích theo cạnh** (edge-triggered): chỉ kêu lúc **vừa chuyển** sang quá khô/úng, không kêu mỗi 4 giây.
- **Nhắc lại**: đất vẫn ở đó thì khoảng 30 giây kêu lại 3 tiếng. Vòng đo chạy theo nhịp 4 giây nên thực tế là khoảng 32 giây.
- **Vùng trễ (hysteresis) 3%**: báo khi vượt 35%/80%, nhưng phải về hẳn 38 – 77% mới hết báo. Nếu không có vùng trễ, độ ẩm dao động quanh 35% (ví dụ 34.9 → 35.1 → 34.9) sẽ làm còi bật tắt liên tục.
- Mỗi lần kêu: 3 tiếng, mỗi tiếng 120 ms, nghỉ 100 ms (tổng khoảng 0,6 giây). Còi kêu **sau khi gửi MQTT** để bản tin đi đúng giờ.

### 2.7. Màn hình OLED

Dùng thư viện Adafruit SSD1306 + Adafruit GFX, màn 128 × 64 điểm, chữ cỡ 1 (khoảng 21 ký tự mỗi dòng). Bố cục:

```
DAT VUON  WIFI OK          <- loại đất + WiFi
---------------------
Am: 55.0%  EC: 742         <- độ ẩm, EC
N:59  P:30  K:82           <- N, P, K
Chuan:65/33/90 OK          <- mức bình thường + so sánh
pH: 6.4  UOC LUONG         <- pH, nhắc là số ước lượng
---------------------
MQTT  14:32                <- trạng thái MQTT + giờ thực
```

Chữ không dấu vì phông mặc định của thư viện không có dấu tiếng Việt. Giờ hiện `--:--` khi chưa đồng bộ NTP.

### 2.8. WiFi: WiFiMulti và thử lại

- `WiFi.mode(WIFI_STA)`: ESP32 làm máy trạm, kết nối vào một điểm phát có sẵn.
- `WiFiMulti` nhận một danh sách mạng (`Wokwi-GUEST` và WiFi trong `secrets.h`), tự dò sóng và nối mạng nào có. Nhờ đó cùng một firmware chạy được cả trên Wokwi và mạch thật.
- Lúc khởi động thử tối đa 2 lần × 8 giây, nên sai mật khẩu hay không có mạng cũng chỉ chặn khoảng 25 giây, sau đó trạm vẫn đo bình thường.
- Đang có WiFi thì không gọi `wifiMulti.run()` (lệnh dò sóng chặn vài giây). Mất WiFi thì 15 giây mới dò lại 1 lần.
- **ESP32 chỉ bắt được WiFi 2.4 GHz**, không bắt được 5 GHz. Dùng điểm phát từ iPhone thì bật "Tối đa hóa tương thích".

### 2.9. Đồng bộ giờ thực NTP

ESP32 không có pin giữ giờ, mỗi lần cấp điện đồng hồ bắt đầu từ năm 1970. Muốn bản tin có giờ thật phải hỏi giờ qua mạng bằng giao thức **NTP/SNTP**:

```cpp
configTzTime("ICT-7", "pool.ntp.org", "time.google.com");
```

- 2 máy chủ NTP: `pool.ntp.org` (chính) và `time.google.com` (dự phòng).
- `"ICT-7"` là chuỗi múi giờ kiểu POSIX nghĩa là **UTC+7** (giờ Đông Dương). Dấu trong chuẩn POSIX bị đảo: `-7` nghĩa là sớm hơn UTC 7 giờ.
- SNTP chạy nền và tự đồng bộ lại định kỳ. Hàm `onTimeSynced()` ghi lại lúc có giờ lần đầu để đo thời gian (log `[NTP] Da co gio sau ... ms`, trung vị đo được khoảng 16,2 giây kể từ khi có WiFi).
- **Kiểm tra giờ hợp lệ**: nếu `time(nullptr)` chưa qua mốc `1700000000` (tháng 11/2023) thì coi như chưa đồng bộ. Khi đó bản tin **bỏ trống `timestamp`** và App dùng giờ điện thoại nhận được bản tin.

### 2.10. TLS và chứng chỉ gốc (Root CA)

**TLS** (giao thức đứng sau HTTPS) làm 2 việc:

1. **Mã hóa** đường truyền: người nghe lén trên WiFi không đọc được bản tin, mật khẩu MQTT.
2. **Xác thực máy chủ**: trạm kiểm tra chứng chỉ của broker có được ký bởi một tổ chức cấp chứng chỉ (CA) đáng tin hay không, chống kẻ giả mạo broker (tấn công xen giữa, man-in-the-middle).

Cách làm trên ESP32:

```cpp
WiFiClientSecure secureClient;
secureClient.setCACert(ROOT_CA_BUNDLE);   // chỉ tin các Root CA trong root_ca.h
secureClient.setHandshakeTimeout(10);     // bắt tay TLS tối đa 10 giây
PubSubClient mqttClient(secureClient);    // MQTT chạy bên trên lớp TLS
```

[`root_ca.h`](../firmware/src/root_ca.h) chứa 2 chứng chỉ gốc:

- **DigiCert Global Root G2** (hết hạn 2038): chuỗi chứng chỉ của broker riêng EMQX Serverless (`*.emqxsl.com`) và của `broker.emqx.io` kết thúc ở chứng chỉ này.
- **ISRG Root X1** (Let's Encrypt, hết hạn 2035): dự phòng cho các broker dùng chứng chỉ Let's Encrypt (ví dụ HiveMQ Cloud).

**Vì sao không dùng `setInsecure()`** (bỏ qua kiểm tra chứng chỉ): như vậy vẫn mã hóa nhưng không biết mình đang nói chuyện với ai, kẻ giả mạo dựng broker giả là lấy được mật khẩu.

Bắt tay TLS tốn RAM và thời gian trên ESP32 (log in `Thanh cong! (... ms, heap trong ... byte)` để đo).

### 2.11. MQTT trên trạm (thư viện PubSubClient)

**Kết nối** (`tryConnectMqtt()`):

```cpp
mqttClient.connect(clientId,               // "ESP32_Soil_xxxx", ngẫu nhiên mỗi lần
                   "soil_station", "<mật khẩu>",
                   "soil_station/1/status", // topic di chúc (LWT)
                   1,                       // QoS của di chúc
                   true,                    // giữ lại (retain) di chúc
                   "{\"status\":\"offline\"}");
```

- **Client ID ngẫu nhiên**: broker chỉ cho mỗi client ID một phiên. Trùng ID thì phiên cũ bị đá ra, 2 thiết bị trùng ID sẽ đá nhau liên tục.
- **Tài khoản**: lấy từ `secrets.h`. Không có tài khoản (broker công cộng) thì truyền `nullptr`.
- **LWT (Last Will and Testament, di chúc)**: lúc kết nối, trạm gửi kèm một bản tin "di chúc" cho broker giữ. Nếu trạm **mất kết nối đột ngột** (rút điện, mất mạng), broker tự đăng di chúc `{"status":"offline"}` lên topic status. Nhờ vậy App/web biết trạm đã tắt mà trạm không cần gửi gì.
- **Keep-alive 15 giây** (mặc định của PubSubClient): trạm phải gửi gói giữ kết nối (PINGREQ) trong mỗi 15 giây. Broker không nhận được gì trong 1,5 lần keep-alive (khoảng 22 giây) thì coi như trạm đã chết và đăng LWT.
- **Mã lỗi**: `rc=-2` không mở được kết nối (sai host/cổng, mạng chặn 8883, chứng chỉ không khớp); `rc=4`/`rc=5` sai tài khoản hoặc không có quyền.

**Sau khi kết nối thành công**:

1. `subscribe("soil_station/1/command")`: đăng ký nhận lệnh.
2. Đăng `{"status":"online","device":...}` lên topic status với cờ **retain**.

**Vì sao cứ 30 giây gửi lại `online`**: khi trạm khởi động lại nhanh, phiên MQTT cũ vẫn còn "treo" trên broker khoảng 22 giây. Hết thời gian đó, broker đăng LWT `offline` của **phiên cũ**, đè lên `online` của **phiên mới**, làm App/web tưởng trạm đã tắt dù trạm đang chạy. Gửi lại `online` định kỳ để topic status trở về đúng sau tối đa 30 giây.

**Gửi telemetry**: mỗi 4 giây `publish("soil_station/1/telemetry", json)`, QoS 0, không retain.

**Bộ đệm 768 byte**: PubSubClient mặc định chỉ có bộ đệm 256 byte cho cả topic lẫn nội dung. Bản tin telemetry khoảng 450 byte, nếu không nâng `setBufferSize(768)` thì `publish()` thất bại âm thầm.

**Làm tròn bằng `double`** (`round1()`): số `float` như 7.1 khi ghi ra JSON sẽ thành `7.099999905` do cách máy tính lưu số thực. Làm tròn bằng `double` cho ra `7.1` gọn gàng.

### 2.12. Xử lý lệnh từ App

Hàm `onMqttMessage()` được gọi khi có bản tin ở topic command:

1. Ghép payload thành chuỗi, parse JSON bằng ArduinoJson (`StaticJsonDocument<256>`, cấp phát tĩnh trên stack, không phân mảnh bộ nhớ heap).
2. JSON lỗi thì in lỗi và bỏ qua, trạm không bị treo.
3. Theo trường `action`:
   - `SET_SOIL_TYPE`: kiểm tra mã `soil_type` hợp lệ (`potting`/`garden`/`barren`), lưu NVS, đặt `lastTelemetryTime = 0` để gửi ngay bản tin theo loại đất mới.
   - `CALIBRATE`: lưu mốc `dry`/`wet` như mục 2.3, cũng gửi ngay bản tin.
4. **Bản tin telemetry ngay sau lệnh chính là "xác nhận"**: App nhìn trường `soil_type` hoặc `adc.dry`/`adc.wet` trong bản tin để biết trạm đã làm theo lệnh. Đây là cách xác nhận ở tầng ứng dụng, không cần thêm topic phản hồi.

### 2.13. Cấu hình bí mật, Wokwi và ghim phiên bản

- **`secrets.h`**: WiFi và mật khẩu MQTT nằm riêng trong file này, đã thêm vào `.gitignore` nên không bị đẩy lên git. Code dùng `#if __has_include("secrets.h")`: có file thì dùng broker riêng, không có thì build vẫn chạy (kèm `#warning`) với broker công cộng.
- **Wokwi**: `useTls = WiFi.SSID() != "Wokwi-GUEST"`. Trên mạng ảo Wokwi đổi sang `WiFiClient` thường, cổng 1883; ở mạng thật luôn TLS.
- **Ghim phiên bản** trong `platformio.ini`: `espressif32 @ 8.0.0` (Arduino-ESP32 3.3.12) và từng thư viện (`PubSubClient 2.8.0`, `ArduinoJson 6.21.6`...). Không ghim thì PlatformIO tự lấy bản mới nhất, API có thể đổi (Arduino-ESP32 2.x sang 3.x đã đổi hàm PWM), máy khác build ra firmware khác.
- **`esp32_exception_decoder`**: trạm bị lỗi khởi động lại thì Serial Monitor in tên hàm và dòng code gây lỗi.

---

## 3. MQTT và broker EMQX

### 3.1. MQTT là gì

**MQTT** là giao thức nhắn tin nhẹ theo mô hình **xuất bản/đăng ký (publish/subscribe)**, thiết kế cho thiết bị yếu và mạng chập chờn. Các bên **không nói chuyện trực tiếp với nhau** mà đều nối tới một máy chủ trung gian gọi là **broker**:

- Bên gửi **publish** bản tin lên một **topic** (giống tên kênh).
- Bên nhận **subscribe** topic đó, broker chuyển bản tin tới mọi bên đã đăng ký.

**Vì sao dùng MQTT mà không dùng HTTP**:

| | MQTT | HTTP |
|---|---|---|
| Kết nối | Giữ 1 kết nối lâu dài | Mỗi yêu cầu mở/đóng kết nối (hoặc keep-alive ngắn) |
| Chiều | 2 chiều: broker đẩy lệnh xuống trạm bất kỳ lúc nào | Máy khách phải hỏi (polling) mới biết có lệnh |
| Phần đầu gói tin | Tối thiểu 2 byte | Hàng trăm byte header |
| Trạng thái thiết bị | Có sẵn LWT, retained | Phải tự làm |
| Địa chỉ | Trạm không cần IP công khai, chỉ cần đi ra Internet | Muốn gửi lệnh tới trạm thì trạm phải có địa chỉ truy cập được |

Điểm cuối rất quan trọng: ESP32 nằm sau WiFi nhà hoặc điểm phát 4G (sau NAT), không ai từ ngoài Internet gọi vào được. Với MQTT, chính trạm chủ động nối ra broker và giữ kết nối, nên lệnh từ App vẫn tới được trạm.

### 3.2. Thiết kế topic

| Topic | Ai gửi | Ai nhận | Nội dung | QoS | Retain |
|---|---|---|---|---|---|
| `soil_station/1/telemetry` | Trạm (4 giây/lần) | App, web | Số đo JSON | 0 | Không |
| `soil_station/1/command` | App | Trạm | Lệnh JSON | App gửi QoS 1, trạm đăng ký QoS 0 | Không |
| `soil_station/1/status` | Trạm (và broker qua LWT) | Web | `online` / `offline` | 1 khi qua LWT | Có |

Topic có cấu trúc phân cấp `tên_hệ_thống/mã_trạm/loại_bản_tin`. Số `1` là mã trạm, sau này thêm trạm 2 chỉ cần dùng `soil_station/2/...`, App có thể đăng ký `soil_station/+/telemetry` (`+` khớp 1 cấp) để nhận mọi trạm. Ký tự `#` khớp mọi cấp (ACL cấm dùng `#` để đọc toàn bộ broker).

### 3.3. Các cơ chế MQTT dùng trong bài

| Cơ chế | Giải thích | Dùng ở đâu |
|---|---|---|
| **QoS 0** (gửi tối đa 1 lần) | Gửi đi rồi quên, không xác nhận. Nhanh, nhẹ, có thể mất bản tin khi mạng lỗi | Telemetry: 4 giây có bản mới, mất 1 bản không sao |
| **QoS 1** (gửi ít nhất 1 lần) | Bên nhận phải trả PUBACK, chưa có thì gửi lại. Không mất nhưng có thể trùng | App gửi lệnh tới broker; LWT. Lệnh có trùng cũng vô hại vì chọn cùng loại đất 2 lần vẫn ra cùng kết quả (idempotent) |
| QoS 2 (đúng 1 lần) | Bắt tay 4 bước | Không dùng, tốn tài nguyên |
| **Retained message** (giữ lại) | Broker giữ bản tin cuối cùng của topic, ai đăng ký sau sẽ nhận ngay bản đó | Topic status: mở trang web là biết ngay trạm đang online hay offline, không phải chờ |
| **LWT** (di chúc) | Bản tin broker tự đăng khi client mất kết nối bất thường | Báo trạm `offline` khi rút điện |
| **Keep-alive** | Client hứa gửi gói tin trong mỗi N giây, broker dựa vào đó phát hiện client chết | Trạm 15 giây, App 20 giây, web 30 giây |
| **Clean session** | Kết nối mới không giữ đăng ký và bản tin chờ của phiên cũ | App (`startClean()`), web (`cleanSession: true`) |
| **Client ID** | Định danh phiên, phải duy nhất | Trạm `ESP32_Soil_xxxx`, App `flutter_soil_client_xxxxx`, web `soil_eval_xxxxxxxx`, đều có phần ngẫu nhiên |

### 3.4. EMQX Serverless: broker riêng

EMQX là một broker MQTT mã nguồn mở rất phổ biến. **EMQX Serverless** là bản chạy sẵn trên đám mây của EMQX: không phải tự dựng máy chủ, gói miễn phí đủ cho đề tài. Broker riêng của nhóm:

- Địa chỉ: `y0601019.ala.asia-southeast1.emqxsl.com` (vùng Đông Nam Á, gần Việt Nam nên độ trễ thấp).
- Chỉ mở **2 cổng, đều có TLS**:
  - **8883**: MQTT qua TLS, dùng cho ESP32, App, script Python.
  - **8084**: MQTT qua **WebSocket có TLS** (WSS), đường dẫn `/mqtt`, dùng cho trang web và trình giả lập chạy trong trình duyệt.
- **Không mở cổng 1883** (MQTT không mã hóa) và **không cho đăng nhập ẩn danh**.

**Vì sao trang web phải dùng WebSocket**: trình duyệt không cho JavaScript mở kết nối TCP thô tới cổng 8883. Trình duyệt chỉ nói được HTTP và WebSocket. MQTT over WebSocket bọc gói MQTT bên trong khung WebSocket, broker gỡ ra và xử lý như MQTT bình thường. Vì vậy trạm (cổng 8883) và web (cổng 8084) vẫn nói chuyện được với nhau qua cùng một broker.

### 3.5. Xác thực và phân quyền (ACL)

**Xác thực (authentication)**: mỗi bên đăng nhập bằng username/mật khẩu riêng, lưu trong cơ sở dữ liệu tài khoản của EMQX.

**Phân quyền (ACL, Access Control List)**: đăng nhập được rồi cũng chỉ được làm đúng việc của mình. Trên trang quản lý EMQX, mỗi tài khoản có các luật **Allow** ở tab Username, và cuối cùng một luật **Deny `#`** ở tab All Users chặn mọi thứ không khớp. Đây là nguyên tắc **"chặn mặc định, chỉ mở cái cần" (deny by default, least privilege)**.

| Tài khoản | Dùng cho | Được publish | Được subscribe |
|---|---|---|---|
| `soil_station` | ESP32, `simulate_station.py`, `simulator/index.html` | telemetry, status | command |
| `soil_app` | App Flutter | command | telemetry, status |
| `soil_web` | `web/evaluation.html` | không có | telemetry, status |

**Ý nghĩa của từng ô**:

- App **không gửi được telemetry**: lộ mật khẩu App thì kẻ xấu cũng không bơm được số đo giả.
- Trạm **không gửi được command**: trạm bị chiếm cũng không ra lệnh cho trạm khác được.
- Web **chỉ đọc**: trang mở trên máy chiếu, lộ mật khẩu cũng không điều khiển được trạm.
- Không ai **subscribe `#`** được: không ai đọc trộm toàn bộ broker.

Mật khẩu chỉ nằm trong `firmware/src/secrets.h` và `mobile/mqtt_config.json` (đều đã `.gitignore`), trang web thì gõ tay mỗi lần mở.

### 3.6. Broker công cộng dự phòng

Thiếu file cấu hình thì trạm và App dùng broker công cộng `broker.emqx.io` (có TLS nhưng không có tài khoản: ai biết topic cũng đọc và gửi được). Chỉ dùng để thử nhanh. Trạm nối broker công cộng thì App/web đang nối broker riêng sẽ không thấy số đo, vì 2 broker là 2 máy chủ khác nhau.

### 3.7. Kiểm tra ACL bằng script

`python scripts/test_broker_acl.py` đăng nhập lần lượt bằng từng tài khoản và thử cả việc được phép lẫn việc bị cấm: không có tài khoản hay sai mật khẩu thì bị từ chối; trạm đăng ký command được nhưng không đăng ký telemetry được; App không đăng ký `#` được; App không gửi được số đo giả; LWT vẫn tới App... Script chỉ tin Root CA trong `root_ca.h`, giống ESP32, và không in mật khẩu. Tất cả phải báo **ĐẠT**.

---

## 4. Định dạng bản tin JSON

**JSON** là định dạng văn bản dạng khóa – giá trị, người đọc được, mọi ngôn ngữ (C++, Dart, JavaScript, Python) đều có thư viện đọc ghi. Dễ thêm trường mới mà bên cũ không bị lỗi (bên nhận bỏ qua trường lạ).

**Telemetry** (trạm → App/web):

```json
{
  "device_id": "esp32_soil_station_01",
  "timestamp": 1764000000,
  "soil_type": "garden",
  "telemetry": { "nitrogen": 59.4, "phosphorus": 29.7, "potassium": 81.7,
                 "ph": 6.4, "ec": 742.5, "moisture": 55.0 },
  "npk_normal": { "nitrogen": 65, "phosphorus": 33, "potassium": 90 },
  "npk_level":  { "nitrogen": "normal", "phosphorus": "normal", "potassium": "normal" },
  "adc": { "raw": 1740, "noise": 6.2, "dry": 200, "wet": 3000 }
}
```

| Trường | Ý nghĩa |
|---|---|
| `timestamp` | Giờ Unix (số giây từ 1/1/1970 UTC) lấy từ NTP. Bỏ trống khi chưa có giờ |
| `soil_type` | Loại đất trạm đang áp dụng, App dùng để xác nhận lệnh đổi loại đất |
| `telemetry` | 6 chỉ số, làm tròn 1 chữ số lẻ |
| `npk_normal` | Mức N, P, K bình thường của loại đất (không phải số đo) |
| `npk_level` | Từng chất đang `low` / `normal` / `high` so với mức bình thường |
| `adc` | ADC sau lọc, độ nhiễu, 2 mốc hiệu chuẩn: phục vụ màn Hiệu chuẩn và đo nhiễu |

**Command** (App → trạm), App tự thêm `timestamp`:

```json
{"action": "SET_SOIL_TYPE", "soil_type": "barren", "timestamp": 1764000123}
{"action": "CALIBRATE", "point": "dry", "timestamp": 1764000200}
```

**Status** (trạm hoặc broker → web):

```json
{"status": "online", "device": "ESP32_Soil_3f2a"}
{"status": "offline"}
```

---

## 5. App Flutter

Mã nguồn trong [`mobile/`](../mobile/). **Flutter** là bộ công cụ giao diện của Google, viết bằng ngôn ngữ **Dart**, một mã nguồn build ra Android, iOS, Windows, macOS, Linux.

### 5.1. Cấu trúc và quản lý trạng thái

```
lib/
├── main.dart                     # Khởi động App, theme, chuẩn bị SQLite cho Windows/Linux
├── core/constants/               # Hằng số MQTT, màu sắc
├── models/                       # SoilTelemetry, SoilType, SoilStandard (dữ liệu thuần)
├── services/                     # MqttService, AgronomicEngine, HistoryRepository, SoilStatus
├── providers/soil_data_provider.dart  # Trạng thái chung của App
├── screens/                      # Tổng quan, Chỉ số, Loại đất, Hiệu chuẩn, Lịch sử
└── widgets/                      # Đồng hồ đo, biểu đồ radar, thẻ, thanh điều hướng
```

**Mô hình**: tách 3 lớp **Dữ liệu (models) – Xử lý (services) – Giao diện (screens/widgets)**, nối với nhau bằng **Provider**:

- `SoilDataProvider` kế thừa `ChangeNotifier`, giữ số đo hiện tại, 30 số đo gần nhất, trạng thái kết nối, loại đất đang chờ xác nhận.
- Có dữ liệu mới thì gọi `notifyListeners()`, mọi màn hình đang `context.watch<SoilDataProvider>()` tự vẽ lại.
- Màn hình không gọi MQTT trực tiếp, chỉ gọi hàm của provider (`selectSoilType()`, `calibrate()`), nên đổi cách truyền thông không phải sửa giao diện.

### 5.2. Cấu hình bằng `--dart-define-from-file`

```
flutter run --dart-define-from-file=mqtt_config.json
```

Các giá trị trong `mqtt_config.json` (host, cổng, TLS, username, mật khẩu) được **nhúng vào lúc build** và đọc bằng `String.fromEnvironment(...)` trong [`mqtt_constants.dart`](../mobile/lib/core/constants/mqtt_constants.dart). Mật khẩu không nằm trong mã nguồn, file cấu hình thật đã `.gitignore`. Không truyền file thì App dùng giá trị mặc định: broker công cộng, không tài khoản.

### 5.3. `MqttService`: kết nối, tự nối lại, luồng dữ liệu

[`mqtt_service.dart`](../mobile/lib/services/mqtt_service.dart), thư viện `mqtt_client`:

- **TLS**: `client.secure = true`. App xác thực chứng chỉ broker bằng **kho CA của hệ điều hành** (Android/iOS/Windows đã có sẵn DigiCert), không cần nhúng chứng chỉ như ESP32.
- **Keep-alive 20 giây**, **clean session**, client ID có phần ngẫu nhiên.
- **Tự nối lại 2 tầng**:
  - Đã kết nối rồi rớt mạng: `autoReconnect = true`, thư viện tự nối lại và đăng ký lại topic.
  - Lần kết nối **đầu tiên** thất bại (chưa có mạng): thư viện không tự thử, nên `_failAndRetry()` hẹn giờ 5 giây thử lại.
- **Chống client cũ**: mỗi lần `connect()` tạo client mới; mọi callback kiểm tra `identical(_client, client)` để bỏ qua sự kiện của client cũ, tránh 2 client cùng nhận một bản tin.
- **Stream**: bản tin nhận được được parse thành `SoilTelemetry` rồi đẩy vào `telemetryStream` (`StreamController.broadcast`), trạng thái kết nối đẩy vào `stateStream`. Provider lắng nghe 2 luồng này. Đây là mô hình lập trình **bất đồng bộ hướng sự kiện** (reactive).
- **Đăng ký**: telemetry với QoS 1. **Gửi lệnh**: `publishCommand()` gửi QoS 1, trả về `false` nếu chưa kết nối để giao diện báo người dùng.

Lưu ý: App hiện chỉ đăng ký topic telemetry. Chấm trạng thái trên App là trạng thái **kết nối App ↔ broker**; trạng thái online/offline của **trạm** (topic status) hiện được dùng trên trang web. ACL vẫn cho App đọc status nếu sau này muốn hiển thị.

**Parse dữ liệu an toàn** (`SoilTelemetry.fromJson()`): thiếu trường thì dùng giá trị mặc định, không làm App sập. `timestamp` thiếu hoặc nhỏ hơn mốc `1600000000` (firmware cũ gửi số giây từ lúc khởi động) thì dùng giờ điện thoại.

### 5.4. Đổi loại đất: cập nhật lạc quan và chờ xác nhận

Đây là kỹ thuật **optimistic UI + xác nhận từ thiết bị**:

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant A as App (Provider)
    participant B as Broker EMQX
    participant E as ESP32
    U->>A: Chọn "Bạc màu"
    A->>A: _pendingSoilType = barren<br/>(giao diện hiện ngay, kèm "đang đồng bộ")
    A->>B: publish command SET_SOIL_TYPE barren (QoS 1)
    B->>B: ACL: soil_app được gửi command? Có
    B->>E: chuyển lệnh
    E->>E: Lưu NVS, lastTelemetryTime = 0
    E->>B: publish telemetry (soil_type = "barren")
    B->>A: chuyển telemetry
    A->>A: soil_type khớp pending → xóa pending<br/>(hết "đang đồng bộ")
```

- Giao diện đổi ngay khi bấm (người dùng không phải chờ), nhưng có dấu hiệu "đang đồng bộ" cho tới khi **trạm thật sự báo về** đúng loại đất.
- Mất mạng lúc vừa chọn: khi kết nối lại, provider tự gửi lại lệnh đang chờ.
- Loại đất hiển thị = loại đang chờ, nếu không có thì loại trạm báo về, nếu không có nữa thì mặc định đất vườn.

### 5.5. Hiệu chuẩn trên App

Màn Hiệu chuẩn là trình hướng dẫn từng bước (wizard): bước 1 lưu mốc khô, bước 2 lưu mốc ướt, bước 3 hoàn tất. Thẻ tín hiệu hiện ADC sau lọc, 2 mốc đang lưu và mức nhiễu lấy từ khối `adc` trong telemetry:

| `adc.noise` | Nhãn |
|---|---|
| < 15 | Tín hiệu ổn định |
| 15 – 50 | Tín hiệu hơi nhiễu |
| ≥ 50 | Nhiễu nhiều, kiểm tra dây cắm và nguồn |

Mốc mới hiện lên thẻ khi trạm gửi bản tin xác nhận (mục 2.12).

### 5.6. Hệ chuyên gia nông học (Rule Engine)

[`agronomic_engine.dart`](../mobile/lib/services/agronomic_engine.dart) là **hệ chuyên gia dựa trên luật**: một chuỗi luật "NẾU điều kiện THÌ kết luận + khuyến nghị", viết theo tri thức thổ nhưỡng. Mỗi luật vi phạm trừ điểm:

| Luật | Điều kiện | Mức | Trừ điểm | Khuyến nghị |
|---|---|---|---|---|
| Đất chua phèn | pH < 5.5 | Nguy hiểm | 25 | Bón vôi / Dolomite |
| Đất kiềm | pH > 7.5 | Cảnh báo | 15 | Phân hữu cơ, lưu huỳnh |
| Đất nghèo kiệt | EC < 300 | Cảnh báo | 25 | Phân chuồng, phân vi sinh |
| Đất quá mặn | EC > 2000 | Nguy hiểm | 35 | Ngừng bón phân, tưới xả |
| Thiếu đạm | N < 50 | Cảnh báo | 15 | Urê / NPK giàu N |
| Thừa đạm | N > 150 | Cảnh báo | 10 | Giảm đạm |
| Thiếu lân | P < 30 | Cảnh báo | 15 | Super Lân |
| Thiếu kali | K < 80 | Cảnh báo | 15 | Kali Sunfat |
| Khô hạn | Ẩm < 50% | Cảnh báo | 15 | Tưới thêm |
| Ngập úng | Ẩm > 80% | Cảnh báo | 15 | Ngưng tưới, thoát nước |

**Điểm sức khỏe đất** = 100 − tổng điểm trừ, kẹp 0 – 100. ≥ 80: màu mỡ; 50 – 79: trung bình; < 50: suy thoái.

**Vì sao chọn hệ luật mà không dùng học máy**: không có tập dữ liệu đo thật để huấn luyện; luật minh bạch, giải thích được từng kết luận ("vì pH 5.2 < 5.5 nên đất chua"), chạy tức thì trên điện thoại, không cần máy chủ.

Hệ chuyên gia dùng **một bộ ngưỡng chung** cho mọi loại đất ([`soil_standard.dart`](../mobile/lib/models/soil_standard.dart): N 50 – 100, P 30 – 70, K 80 – 150, pH 6.0 – 7.2, EC 500 – 1500, ẩm 50 – 70%), còn trạm so N, P, K với **mức bình thường riêng của từng loại đất**. Vì vậy đất bạc màu có thể "OK" trên OLED (đúng mức của đất bạc màu) nhưng bị App chấm điểm thấp (thấp so với chuẩn nông nghiệp chung). Hai cách nhìn này bổ sung cho nhau.

### 5.7. Nhãn trạng thái từng chỉ số

[`soil_status.dart`](../mobile/lib/services/soil_status.dart) đổi số thành chữ dễ hiểu (Thiếu / Đủ / Dư, Khô / Vừa / Ướt, Chua / Tốt / Kiềm, Nghèo / Tốt / Mặn) và chọn màu. Ngưỡng "nguy hiểm" (độ ẩm 35%/80%, pH 5.5, EC 300/2000) được chọn **trùng với đèn đỏ của trạm và luật của hệ chuyên gia**, để trạm, App và hệ chuyên gia không báo mâu thuẫn nhau.

### 5.8. Lịch sử đo bằng SQLite

[`history_repository.dart`](../mobile/lib/services/history_repository.dart):

- **SQLite** là cơ sở dữ liệu SQL nhúng, nằm trong 1 file trên điện thoại (`soil_history.db`), không cần máy chủ. Thư viện `sqflite` (Android/iOS/macOS); trên Windows/Linux dùng `sqflite_common_ffi` gọi thẳng thư viện SQLite của máy.
- Bảng `readings(ts, soil_type, moisture, ec, nitrogen, phosphorus, potassium, ph)`, có **chỉ mục (index) trên `ts`** để truy vấn theo thời gian nhanh.
- **Lấy mẫu thưa**: trạm gửi 4 giây/lần nhưng chỉ lưu **1 bản ghi mỗi phút** (khoảng 1.440 dòng/ngày). Mốc lưu cuối được ghi **trước** khi chờ ghi CSDL, để bản tin 4 giây sau không lọt qua trong lúc đang ghi.
- **Giữ 30 ngày**: mỗi lần mở CSDL xóa bản ghi cũ hơn 30 ngày.
- **Gom nhóm bằng SQL**: biểu đồ 24 giờ lấy trung bình mỗi 10 phút, 7 ngày mỗi giờ, 30 ngày mỗi 6 giờ (`GROUP BY (ts / bucket) * bucket`). Bảng trung bình theo ngày dùng `date(ts/1000, 'unixepoch', 'localtime')` để chia theo ngày giờ Việt Nam, tách theo loại đất.
- Chỉ lưu số đo thật từ trạm, **không lưu dữ liệu nút Demo**.
- Hạn chế: App chỉ ghi khi **đang mở**. Muốn ghi liên tục 24/7 cần một máy chủ đăng ký topic telemetry và lưu CSDL (thư mục `backend/` mới chỉ có mô tả, chưa có code).

---

## 6. Trang web đánh giá sai số

[`web/evaluation.html`](../web/evaluation.html) + [`web/metrics.js`](../web/metrics.js). Hướng dẫn dùng chi tiết ở [`web/README.md`](../web/README.md).

### 6.1. Kỹ thuật

- **Trang tĩnh, mở thẳng bằng `file://`**: bấm đúp là chạy, không cần cài máy chủ web.
- **Thư viện Paho MQTT JavaScript** tải từ cdnjs, nối broker riêng bằng **WSS cổng 8084, đường dẫn `/mqtt`**, tài khoản `soil_web` (chỉ đọc). Tùy chọn kết nối: `useSSL: true`, `keepAliveInterval: 30`, `cleanSession: true`, đăng ký telemetry và status với QoS 0.
- **Không lưu mật khẩu**: mỗi lần mở trang gõ mật khẩu rồi bấm Kết nối. Chưa có mật khẩu thì không thử kết nối liên tục.
- **Tự nối lại sau 5 giây** khi mất kết nối, trừ khi người dùng chủ động ngắt.
- Sai mật khẩu thì broker đóng WebSocket ngay và Paho chỉ báo "Socket error", nên trang nhắc kiểm tra mật khẩu.
- **`metrics.js` viết dạng script thường, không phải ES module**: Chrome chặn `import` module khi mở trang bằng `file://`. Cuối file tự nhận môi trường: chạy trong trình duyệt thì gắn vào `window.SoilMetrics`, chạy trong Node thì xuất qua `module.exports` để kiểm thử bằng `node --test "web/*.test.js"`.
- **Lưu mẫu trong `localStorage`** của trình duyệt; **xuất/nhập CSV** (UTF-8 có BOM để Excel đọc đúng dấu tiếng Việt; nhập được cả tệp Excel kiểu Việt Nam dùng dấu chấm phẩy ngăn cột, dấu phẩy thập phân).

### 6.2. Chức năng và công thức

- **Trạng thái trạm** từ topic status, có ghi bản tin là retained hay mới.
- **Độ lệch giờ** = giờ máy tính lúc nhận − `timestamp` của trạm (gồm cả độ trễ mạng; `timestamp` chỉ chính xác tới giây).
- **Lấy mẫu**: trung bình 5 bản tin kế tiếp (khoảng 20 giây) làm giá trị ước lượng; cột tham chiếu N, P, K điền sẵn bằng `npk_normal`. Loại đất đổi giữa chừng thì bỏ mẫu.
- **Sai số** với $e = \text{ước lượng} - \text{tham chiếu}$:

$$MAE = \frac{1}{n}\sum |e_i| \qquad RMSE = \sqrt{\frac{1}{n}\sum e_i^2} \qquad MAPE = \frac{100}{n}\sum \left|\frac{e_i}{ref_i}\right|$$

  MAE cho sai số trung bình theo đơn vị gốc; RMSE phạt nặng sai số lớn; MAPE cho sai số theo phần trăm (bỏ mẫu có tham chiếu bằng 0). Mỗi chỉ số tính riêng theo đơn vị của nó.
- **Đo nhiễu bộ lọc**: gom M bản tin (mặc định 100) trên cốc đất đứng yên.
  - Không lọc: trung bình `adc.noise` (độ lệch chuẩn của 21 mẫu thô).
  - Có lọc: độ lệch chuẩn mẫu (chia M − 1) của `adc.raw` giữa các bản tin.
  - Đổi ra % độ ẩm: $SD \times 100 / |dry - wet|$.

Lưu ý khi đọc kết quả: nhóm không có bộ kit thử đất, nên tham chiếu là **mức chuẩn nhóm đặt cho loại đất**, sai số ở đây là **độ lệch so với mức chuẩn**, không phải độ chính xác so với số đo thật.

---

## 7. Trình giả lập và script kiểm thử

| Công cụ | Việc làm |
|---|---|
| [`simulator/index.html`](../simulator/index.html) | Trạm giả trong trình duyệt: OLED ảo, thanh trượt độ ẩm. Nối broker qua WSS 8084 bằng tài khoản `soil_station`, gửi telemetry 3,5 giây/lần, nghe lệnh từ App |
| [`scripts/simulate_station.py`](../scripts/simulate_station.py) | Trạm giả bằng Python (paho-mqtt, TLS), cùng công thức với firmware, gửi 4 giây/lần (`--interval`), xử lý được lệnh đổi loại đất và hiệu chuẩn |
| [`scripts/test_broker_acl.py`](../scripts/test_broker_acl.py) | Kiểm tra tài khoản và ACL (mục 3.7) |
| [`scripts/test_mqtt_e2e.py`](../scripts/test_mqtt_e2e.py) | Kiểm thử đầu-cuối luồng MQTT |
| [`scripts/report_measure.py`](../scripts/report_measure.py), `report_stats.js` | Đo trạm thật và tính số liệu cho báo cáo |
| [`scripts/flash_esp32.ps1`](../scripts/flash_esp32.ps1) / `.sh` | Build, tự tìm cổng ESP32 (bỏ qua cổng Bluetooth), nạp code, mở Serial Monitor |
| `firmware/test_native/` | Kiểm thử công thức ước lượng chạy trên máy tính, không cần board |
| `mobile/test/` | Kiểm thử model, hệ chuyên gia, lịch sử, MQTT service của App |

Trạm giả và trạm thật dùng chung topic. **Tắt trạm giả trước khi đo bằng mạch thật** để số đo không bị lẫn.

---

## 8. Các luồng hoạt động đầu-cuối

### 8.1. Khởi động trạm

```mermaid
flowchart TD
    A[Cấp điện] --> B[Serial, khai báo chân, LED xanh]
    B --> C[Đọc loại đất + mốc hiệu chuẩn từ NVS]
    C --> D{Có OLED?}
    D -- có --> D1[Hiện màn chào] --> E
    D -- không --> E[Bỏ qua OLED]
    E --> F[WiFiMulti: thử 2 lần x 8 giây]
    F --> G[Bật SNTP chạy nền, múi giờ ICT-7]
    G --> H[Nạp Root CA, đặt callback MQTT, bộ đệm 768 byte]
    H --> I[loop]
    I --> J{Có WiFi và chưa nối MQTT<br/>và đã qua 5 giây?}
    J -- có --> K[Bắt tay TLS + CONNECT kèm tài khoản và LWT]
    K -- thành công --> L[Subscribe command, publish online retained]
    K -- thất bại --> I
    J -- không --> M[Đến 4 giây: đo, tính, đèn, OLED, publish telemetry, còi]
    L --> M --> I
```

### 8.2. Một chu kỳ đo (4 giây)

21 mẫu ADC → lọc cắt tỉa → độ ẩm (2 mốc) → EC, N, P, K, pH theo loại đất → so N, P, K với mức bình thường → bật 1 trong 3 LED → vẽ OLED → in Serial → đóng gói JSON → publish telemetry → xét còi.

### 8.3. Đổi loại đất

Xem sơ đồ tuần tự ở mục 5.4.

### 8.4. Mất điện, mất mạng

| Sự cố | Trạm | Broker | App / web |
|---|---|---|---|
| Rút điện trạm | Tắt | Sau khoảng 22 giây không nhận gói giữ kết nối thì đăng LWT `offline` (retained) | Web hiện offline; App ngừng nhận số mới |
| Cắm điện lại | Đọc lại loại đất, mốc từ NVS, nối lại | Nhận `online` mới; LWT của phiên cũ có thể đè lên trong khoảng 22 giây đầu | Tối đa 30 giây sau status về `online` nhờ gửi lại định kỳ |
| Mất WiFi | Vẫn đo, đèn, còi, OLED (`NO WIFI`); 15 giây dò lại 1 lần | Đăng LWT `offline` | Như trên |
| Broker lỗi | 5 giây thử lại 1 lần, vẫn đo bình thường | | App tự nối lại; web 5 giây thử lại |
| Chưa có giờ NTP | Bản tin bỏ trống `timestamp`, OLED hiện `--:--` | | App dùng giờ nhận bản tin |

---

## 9. Tổng hợp các lớp bảo mật

| Lớp | Biện pháp |
|---|---|
| Đường truyền | TLS cho mọi kết nối (8883, 8084); không mở cổng 1883 |
| Xác thực máy chủ | ESP32 kiểm tra chứng chỉ broker bằng Root CA nhúng sẵn; App dùng kho CA của hệ điều hành |
| Xác thực client | Mỗi bên một tài khoản riêng, không cho đăng nhập ẩn danh |
| Phân quyền | ACL theo nguyên tắc ít quyền nhất, chặn mặc định bằng Deny `#` |
| Bí mật | Mật khẩu không nằm trong git (`secrets.h`, `mqtt_config.json` trong `.gitignore`); trang web không lưu mật khẩu |
| Dữ liệu vào | Trạm kiểm tra JSON lỗi, mã loại đất lạ, mốc hiệu chuẩn quá gần: đều bỏ qua thay vì chạy sai |
| Kiểm chứng | `test_broker_acl.py` kiểm tra lại toàn bộ tài khoản và quyền |

---

## 10. Hạn chế đã biết và hướng cải tiến

- **N, P, K, EC, pH là số ước lượng từ độ ẩm**: đất khô báo thấp, đất ẩm báo cao dù lượng phân không đổi. Muốn số đo thật cần cảm biến NPK/pH/EC chuyên dụng (ví dụ loại RS485), nằm ngoài phạm vi đề tài.
- **Đầu dò điện trở bị ăn mòn**: dòng điện một chiều chạy liên tục qua 2 càng trong đất ẩm gây điện phân, càng kim loại bị oxy hóa dần. Cải tiến: cấp nguồn cảm biến từ một chân GPIO và chỉ bật lúc đo, hoặc thay bằng cảm biến điện dung (không có kim loại tiếp xúc đất).
- **Còi lấy điện thẳng từ chân GPIO**: còi chủ động loại 5 V chạy ở 3,3 V kêu nhỏ hơn và có thể kéo dòng đáng kể từ chân GPIO. Cải tiến: đóng ngắt còi qua transistor NPN (ví dụ S8050 hoặc 2N2222 với điện trở nền khoảng 1 kΩ), cấp còi từ 5 V.
- **ADC của ESP32 không tuyến tính hoàn toàn**, nhất là gần 0 V và gần 3,3 V. Hiệu chuẩn 2 điểm bù được phần lớn sai lệch trong khoảng đo.
- **Lịch sử chỉ ghi khi App đang mở**; chưa có máy chủ lưu 24/7.
- **App chưa hiển thị trạng thái online/offline của trạm** (topic status mới dùng trên web).
- Hình [`docs/hinh/hinh-3-2-so-do-noi-chan.png`](hinh/hinh-3-2-so-do-noi-chan.png) còn ghi "PWM 2,7 kHz" ở chân còi, trong khi firmware hiện bật/tắt chân cho còi chủ động.

---

## 11. Câu hỏi hay gặp khi bảo vệ

**Vì sao cảm biến phải cắm GPIO34 mà không cắm GPIO4, GPIO25...?**
Trạm luôn bật WiFi để gửi MQTT. Trên ESP32, WiFi chiếm bộ ADC2 (GPIO0, 2, 4, 12 – 15, 25 – 27), nên đọc analog trên các chân đó không được. GPIO34 thuộc ADC1, không bị ảnh hưởng, lại là chân chỉ vào nên an toàn cho cảm biến.

**Vì sao cấp 3V3 cho cảm biến mà không cấp 5V cho mạnh?**
Điện áp AO có thể lên gần bằng điện áp nguồn. Chân ESP32 chỉ chịu khoảng 3,6 V, cấp 5 V có thể cháy ADC. Ngoài ra ADC chỉ đo được tới khoảng 3,1 V, cấp 5 V thì phần trên bị bão hòa.

**GPIO25 thuộc ADC2, sao còi cắm vào đó vẫn được?**
Hạn chế ADC2 chỉ áp dụng khi đọc analog. Còi chỉ cần bật/tắt (ngõ ra số), không dùng ADC.

**Vì sao LED cần điện trở 220 Ω?**
Để giới hạn dòng khoảng 5 – 6 mA, bảo vệ LED và chân GPIO.

**Vì sao OLED nối GPIO21/22?**
Đó là chân I2C mặc định của thư viện `Wire` trên ESP32, không cần cấu hình thêm.

**Vì sao không dùng GPIO0, 2, 12, 15 cho LED?**
Đó là chân strapping, mức điện áp lúc khởi động quyết định chế độ boot. Gắn LED + điện trở xuống GND có thể làm board không boot hoặc không vào chế độ nạp code.

**Lọc trung bình cắt tỉa hơn gì trung bình thường?**
Loại hẳn gai nhiễu (5 mẫu cao nhất, 5 mẫu thấp nhất) thay vì để chúng kéo lệch kết quả, mà vẫn giữ tác dụng làm mượt của trung bình 11 mẫu giữa.

**Vì sao cần hiệu chuẩn?**
Mỗi đầu dò, mỗi nguồn cho số ADC khác nhau. 2 mốc khô/ướt đưa ADC về thang 0 – 100% cho đúng cảm biến đang dùng.

**Vì sao dùng MQTT mà không dùng HTTP?**
Nhẹ, 2 chiều, broker đẩy lệnh xuống trạm được dù trạm nằm sau NAT; có sẵn QoS, retained, LWT cho bài toán IoT.

**QoS 0 có làm mất dữ liệu không?**
Có thể mất 1 bản tin khi mạng lỗi, nhưng 4 giây sau đã có bản mới nên chấp nhận được. Lệnh dùng QoS 1 vì cần chắc chắn tới broker.

**Làm sao App biết trạm đã nhận lệnh?**
Sau mỗi lệnh trạm gửi ngay một bản tin telemetry; App so `soil_type` (hoặc mốc `adc`) trong bản tin với giá trị vừa gửi.

**Làm sao biết trạm mất kết nối?**
LWT: broker tự đăng `offline` khi không nhận được gói giữ kết nối của trạm trong khoảng 22 giây.

**Vì sao trang web dùng cổng 8084 còn ESP32 dùng 8883?**
Trình duyệt không mở được kết nối TCP thô, chỉ dùng được WebSocket. 8084 là MQTT bọc trong WebSocket có TLS. Cả hai cùng vào một broker.

**Nếu lộ mật khẩu App thì sao?**
ACL chỉ cho `soil_app` gửi lệnh và đọc số đo. Không gửi được số đo giả, không đọc được topic khác.

**Vì sao cần NTP?**
ESP32 không có pin giữ giờ. NTP cho giờ thật để gắn `timestamp` vào bản tin và hiện giờ trên OLED.

**Vì sao dùng hệ luật mà không dùng AI/học máy?**
Không có dữ liệu đo thật để huấn luyện; luật minh bạch, giải thích được, chạy ngay trên điện thoại.

**Trạm đo thật được những gì?**
Chỉ độ ẩm. EC, N, P, K, pH là số ước lượng theo công thức thực nghiệm và loại đất.

---

## 12. Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| ADC | Bộ chuyển đổi tương tự – số, đổi điện áp thành số (ESP32: 12 bit, 0 – 4095) |
| ADC1 / ADC2 | 2 bộ ADC của ESP32; ADC2 bị WiFi chiếm |
| GPIO | Chân vào/ra đa năng |
| Strapping pin | Chân được đọc lúc khởi động để chọn chế độ boot |
| I2C | Bus nối tiếp 2 dây SDA/SCL, nhiều thiết bị theo địa chỉ |
| Pull-up | Điện trở kéo đường tín hiệu lên mức cao khi không ai kéo xuống |
| PWM / LEDC | Điều chế độ rộng xung; LEDC là bộ PWM của ESP32 |
| NVS | Vùng flash lưu khóa – giá trị, giữ được khi mất điện |
| Edge computing | Tính toán ngay trên thiết bị, không gửi dữ liệu thô về máy chủ |
| Hysteresis | Vùng trễ: ngưỡng bật và ngưỡng tắt khác nhau để tránh bật tắt liên tục |
| MQTT | Giao thức nhắn tin publish/subscribe qua broker |
| Broker | Máy chủ trung gian chuyển bản tin MQTT |
| Topic | Tên kênh bản tin, phân cấp bằng `/` |
| QoS | Mức đảm bảo giao bản tin (0, 1, 2) |
| Retained | Bản tin broker giữ lại cho người đăng ký sau |
| LWT | Bản tin di chúc broker đăng khi client mất kết nối bất thường |
| Keep-alive | Chu kỳ client phải gửi gói tin để broker biết còn sống |
| ACL | Danh sách quyền: ai được publish/subscribe topic nào |
| TLS | Giao thức mã hóa và xác thực máy chủ (đứng sau HTTPS) |
| Root CA | Chứng chỉ gốc của tổ chức cấp chứng chỉ, dùng để kiểm tra chứng chỉ máy chủ |
| WSS | WebSocket có TLS |
| NTP / SNTP | Giao thức đồng bộ giờ qua mạng |
| Unix timestamp | Số giây tính từ 00:00 ngày 1/1/1970 UTC |
| JSON | Định dạng dữ liệu văn bản khóa – giá trị |
| Provider / ChangeNotifier | Cách quản lý trạng thái trong Flutter: đổi dữ liệu thì giao diện tự vẽ lại |
| Stream | Luồng sự kiện bất đồng bộ trong Dart |
| Optimistic UI | Giao diện cập nhật ngay khi bấm, rồi chờ xác nhận từ thiết bị |
| SQLite | Cơ sở dữ liệu SQL nhúng trong 1 file |
| Rule engine | Hệ chuyên gia dựa trên tập luật NẾU – THÌ |
| MAE / RMSE / MAPE | Sai số tuyệt đối trung bình / căn trung bình bình phương / phần trăm tuyệt đối trung bình |
