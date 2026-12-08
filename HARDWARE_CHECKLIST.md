# DANH SÁCH LINH KIỆN & HƯỚNG DẪN ĐẤU NỐI PHẦN CỨNG
## ĐỀ TÀI: HỆ THỐNG IoT PHÂN TÍCH DINH DƯỠNG ĐẤT: ƯỚC LƯỢNG NPK TỪ ĐỘ ẨM ĐẤT

---

### PHẦN 1: TẬN DỤNG 100% TỪ BỘ KIT SẴN CÓ (CHI PHÍ 0 VNĐ)
Bạn mở hộp kit Starter Kit / ESP32 có sẵn ra và sử dụng đúng các món sau:

| STT | Tên linh kiện trong hộp | Số lượng | Vai trò trong đề tài |
|:---:|---|:---:|---|
| 1 | **Board ESP32 (WROOM-32)** | 1 cái | "Bộ não" trung tâm: Đọc cảm biến ADC, chạy thuật toán ước lượng NPK, phát WiFi/MQTT |
| 2 | **Cảm biến độ ẩm đất / Cảm biến nước** | 1 cái | Đầu dò cắm vào đất/nước để đo điện trở/điện dung tương quan |
| 3 | **Màn hình OLED 0.96 inch I2C (SSD1306)** | 1 cái | Hiển thị tức thời các chỉ số: Ẩm, EC, N-P-K, pH, trạng thái MQTT và giờ |
| 4 | **Còi Buzzer + Đèn LED (Đỏ/Vàng/Xanh)** | 1 bộ | Còi kêu 3 tiếng ngắn khi đất vừa chuyển sang quá khô (< 35%) hoặc ngập úng (> 80%), còn ở đó thì 30 giây kêu lại; đèn đỏ nguy hiểm, vàng cần chú ý, xanh tốt |
| 5 | **Breadboard MB102 & Bó dây cắm** | 1 bộ | Cắm mạch thử nghiệm không cần hàn |
| 6 | **Cáp Micro-USB / Type-C nạp code** | 1 sợi | Cắm vào máy tính nạp firmware C++ vào ESP32 |

> 📌 **Ưu điểm lớn nhất**: **KHÔNG CẦN MUA THÊM CẢM BIẾN 7-IN-1 RS485 ĐẮT TIỀN**. Đề tài tập trung vào sức mạnh thuật toán xử lý tín hiệu và mô hình suy diễn nông học trên vi điều khiển.

---

### PHẦN 2: SƠ ĐỒ ĐẤU NỐI DÂY AN TOÀN (WIRING PINOUT)

```
[ CẢM BIẾN ĐỘ ẨM / NƯỚC ]
   - Chân VCC  ------------> Chân 3V3 trên ESP32  <--- (BẮT BUỘC 3V3 ĐỂ AN TOÀN ADC!)
   - Chân GND  ------------> Chân GND trên ESP32
   - Chân SIG / AO -------> Chân GPIO34 trên ESP32 (Nhóm ADC1, không bị WiFi ngắt)
   - Chân DO (nếu có) ----> Để trống, firmware không dùng

[ MÀN HÌNH OLED 0.96" I2C ]
   - Chân VCC  ------------> Chân 3V3 trên ESP32
   - Chân GND  ------------> Chân GND trên ESP32
   - Chân SDA  ------------> Chân GPIO21 trên ESP32
   - Chân SCL  ------------> Chân GPIO22 trên ESP32

[ CÒI BUZZER & ĐÈN LED ]
   - Chân dài (+) Còi chủ động -> Chân GPIO25 trên ESP32 (chân ngắn nối GND, 2 chân cắm 2 hàng breadboard khác nhau)
   - Cực Dương (+) LED Đỏ -> Chân GPIO32 trên ESP32 (qua trở 220Ω, Âm nối GND)
   - Cực Dương (+) LED Vàng-> Chân GPIO19 trên ESP32 (qua trở 220Ω, Âm nối GND)
   - Cực Dương (+) LED Xanh-> Chân GPIO33 trên ESP32 (qua trở 220Ω, Âm nối GND)
```

> [!CAUTION]
> **2 NGUYÊN TẮC BẢO VỆ CHIP**:
> 1. Dây VCC của cảm biến độ ẩm **CHỈ NỐI VÀO CHÂN 3V3** của ESP32. Nếu cắm vào chân 5V sẽ gây quá áp làm cháy cổng đọc Analog ADC của ESP32!
> 2. Luôn cắm cảm biến vào chân **GPIO34** (thuộc bộ ADC1). Tuyệt đối không cắm vào các chân thuộc ADC2 (GPIO2, 4, 12, 13, 14, 15, 25, 26, 27) để tránh bị vô hiệu hóa khi bật WiFi.
>
> Rút cáp USB trước khi cắm hoặc rút dây.

#### Nạp code
Nạp code khi board **chưa đấu gì** để tách lỗi USB/driver khỏi lỗi đấu dây, rồi mới rút USB và đấu cảm biến:
- Windows PowerShell: `powershell -ExecutionPolicy Bypass -File scripts\flash_esp32.ps1`
- macOS, Linux, Git Bash: `./scripts/flash_esp32.sh`

Chi tiết và cách xử lý lỗi xem [`firmware/README.md`](firmware/README.md).

---

### PHẦN 3: NÂNG CẤP ĐỢT 2

#### 3.1. Quy trình đo trên đất thật
1. Mở App, vào **Hiệu chuẩn**. Bước 1: rút đầu dò khỏi đất, lau khô, chờ số tín hiệu đứng yên rồi bấm **Lưu mốc khô**.
2. Bước 2: nhúng đầu dò vào cốc nước tới vạch giới hạn, chờ số tín hiệu đứng yên rồi bấm **Lưu mốc ướt**.
3. Xem dòng trạng thái tín hiệu: "Tín hiệu ổn định" là đạt; "Nhiễu nhiều" thì kiểm tra lại dây cắm và nguồn.
4. Ở màn hình chính, chọn đúng loại đất, cắm đầu dò ngập vào mẫu đất, chờ khoảng 1 phút. Mỗi mẫu đo ít nhất 3 vị trí.
5. Xem lại kết quả theo ngày ở màn **Lịch sử đo** (App chỉ ghi khi đang mở).

#### 3.2. Đăng nhập broker riêng
Trạm, App và trang web nối broker riêng EMQX Serverless qua TLS, mỗi bên có tài khoản riêng (bảng tài khoản và quyền xem mục 4 của [`SPECIFICATION.md`](SPECIFICATION.md)). Mật khẩu không có trong repo, hỏi người quản lý broker.
1. Nạp code cho trạm: chép `firmware/src/secrets.example.h` thành `secrets.h`. Địa chỉ broker và username `soil_station` đã điền sẵn, chỉ cần điền WiFi 2.4 GHz và mật khẩu `soil_station`.
2. Chạy App: chép `mobile/mqtt_config.example.json` thành `mqtt_config.json`, điền mật khẩu `soil_app`, rồi chạy `flutter run --dart-define-from-file=mqtt_config.json` trong thư mục `mobile`. Chạy `flutter run` không kèm file này thì App nối broker công cộng và không thấy số đo của trạm.
3. Kiểm tra: `python scripts/test_broker_acl.py` phải báo tất cả các mục **ĐẠT**. Serial Monitor của trạm in `Dang ket noi MQTT y0601019.ala.asia-southeast1.emqxsl.com:8883 (TLS)... Thanh cong!`. Nếu in `rc=4` hoặc `rc=5` thì sai mật khẩu.
4. Trạm giả khi chưa có mạch: `python scripts/simulate_station.py --broker y0601019.ala.asia-southeast1.emqxsl.com --username soil_station --password <mật khẩu>`. Nhớ tắt trạm giả trước khi đo bằng mạch thật để số đo không bị lẫn.
