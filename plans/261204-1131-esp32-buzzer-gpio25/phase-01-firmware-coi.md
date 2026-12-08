---
phase: 1
title: "Sửa firmware cho còi chủ động và nhắc lại 30 giây"
status: completed
priority: P1
effort: "30m"
dependencies: []
---

# Phase 1: Sửa firmware cho còi chủ động và nhắc lại 30 giây

## Goal

Firmware bật còi chủ động bằng mức HIGH/LOW ở GPIO25, và khi đất vẫn dưới 35% hoặc trên 80% thì cứ khoảng 30 giây kêu lại 3 tiếng.

## Files to Create / Modify

- Modify: `firmware/src/main.cpp` (chỉ file này)

## Tasks & Steps

1. **Chú thích chân** (dòng 52): đổi thành
   `#define PIN_BUZZER 25 // Còi cảnh báo: chân dài (+) vào đây, chân ngắn (−) xuống GND`.

2. **Khối cấu hình còi** (dòng 72 – 78): thêm cờ loại còi và thời gian nhắc lại, giữ nguyên ngưỡng.
   ```cpp
   // Còi chủ động (đáy kín nhựa đen, 2 chân dài ngắn khác nhau) tự kêu khi được cấp điện: chỉ cần bật/tắt chân,
   // kêu to và rõ nhất. Còi thụ động (đáy hở thấy mạch xanh) cần sóng vuông: đổi thành 0 và mắc thêm điện trở 100Ω
   #define BUZZER_ACTIVE 1
   const uint32_t BUZZER_FREQ = 2700;   // Hz, chỉ dùng cho còi thụ động
   const uint8_t BUZZER_CHANNEL = 0;    // Kênh LEDC, chỉ cần cho còi thụ động trên Arduino-ESP32 bản 2.x
   // DRY_ALARM, WET_ALARM, ALARM_HYSTERESIS giữ nguyên
   const unsigned long ALARM_REPEAT_INTERVAL = 30000; // Đất vẫn quá khô hoặc ngập úng thì khoảng 30 giây kêu lại
   bool moistureAlarm = false;
   unsigned long lastAlarmBeep = 0;
   ```

3. **`buzzerTone()` và `setupBuzzer()`** (dòng 121 – 139): thêm nhánh còi chủ động lên đầu, giữ nguyên nhánh PWM.
   ```cpp
   void buzzerTone(uint32_t freq) {
   #if BUZZER_ACTIVE
       digitalWrite(PIN_BUZZER, freq > 0 ? HIGH : LOW);
   #elif ESP_ARDUINO_VERSION_MAJOR >= 3
       ledcWriteTone(PIN_BUZZER, freq);
   #else
       ledcWriteTone(BUZZER_CHANNEL, freq);
   #endif
   }

   void setupBuzzer() {
   #if BUZZER_ACTIVE
       pinMode(PIN_BUZZER, OUTPUT);
   #elif ESP_ARDUINO_VERSION_MAJOR >= 3
       ledcAttach(PIN_BUZZER, BUZZER_FREQ, 10);
   #else
       ledcSetup(BUZZER_CHANNEL, BUZZER_FREQ, 10);
       ledcAttachPin(PIN_BUZZER, BUZZER_CHANNEL);
   #endif
       buzzerTone(0);  // Tắt còi
   }
   ```
   Sửa chú thích phía trên 2 hàm cho đúng: còi chủ động bật/tắt chân, còi thụ động phát PWM. `beep()` giữ nguyên.

4. **Khối báo động trong `loop()`** (dòng 556 – 568): thêm nhánh nhắc lại và log hết báo. Dùng biến `now` đã có ở đầu khối đo.
   ```cpp
   // 6. Còi kêu 3 tiếng khi đất VỪA ra ngoài 35 - 80%, còn ở ngoài thì khoảng 30 giây kêu lại 3 tiếng
   //    (để sau khi gửi MQTT cho số liệu đi đúng giờ). Hết báo khi độ ẩm về hẳn khoảng 38 - 77%,
   //    nên độ ẩm dao động quanh ngưỡng không làm còi kêu liên tục
   bool moistureExtreme = soil.moisture < DRY_ALARM || soil.moisture > WET_ALARM;
   bool moistureBackToNormal = soil.moisture >= DRY_ALARM + ALARM_HYSTERESIS &&
                               soil.moisture <= WET_ALARM - ALARM_HYSTERESIS;
   const char* problem = soil.moisture < DRY_ALARM ? "qua kho" : "ngap ung";
   if (!moistureAlarm && moistureExtreme) {
       moistureAlarm = true;
       lastAlarmBeep = now;
       Serial.printf("[CANH BAO] Dat %s (%.1f%%) -> coi bao 3 tieng\n", problem, soil.moisture);
       beep(3);
   } else if (moistureAlarm && moistureExtreme && now - lastAlarmBeep >= ALARM_REPEAT_INTERVAL) {
       lastAlarmBeep = now;
       Serial.printf("[CANH BAO] Dat van %s (%.1f%%) -> coi nhac lai 3 tieng\n", problem, soil.moisture);
       beep(3);
   } else if (moistureAlarm && moistureBackToNormal) {
       moistureAlarm = false;
       Serial.printf("[CANH BAO] Do am ve lai %.1f%% -> het bao\n", soil.moisture);
   }
   ```
   Ghi chú hành vi:
   - Vòng đo chạy theo nhịp 4 giây, nên "30 giây" thực tế là lần đo đầu tiên sau 30 giây (khoảng 32 giây).
   - Độ ẩm trong vùng trễ 35 – 38% (hoặc 77 – 80%): vẫn đang báo nhưng không kêu lại, vì không còn dưới ngưỡng.
   - Phép trừ `now - lastAlarmBeep` kiểu `unsigned long` vẫn đúng khi `millis()` quay vòng sau 49 ngày.
   - Lệnh từ App đặt `lastTelemetryTime = 0` làm vòng đo chạy sớm, nhưng không làm còi kêu thêm vì nhắc lại tính theo thời gian.

5. Không đổi phần đèn LED, OLED, MQTT.

## Verification

- Build: `powershell -ExecutionPolicy Bypass -File scripts\flash_esp32.ps1 -BuildOnly` kết thúc `SUCCESS`, không có warning mới ngoài `#warning` về `secrets.h` (nếu thiếu file).
- `grep -n "ledcAttach\|digitalWrite(PIN_BUZZER" firmware/src/main.cpp`: thấy `digitalWrite(PIN_BUZZER` trong nhánh `#if BUZZER_ACTIVE`, các lệnh `ledc...` chỉ còn trong nhánh `#elif` / `#else`.
- Đổi tạm `BUZZER_ACTIVE` thành `0`, build lại vẫn thành công (nhánh PWM còn biên dịch được), rồi trả về `1`.
- Đọc lại khối báo động, đi qua 4 tình huống: 30% lần đầu → kêu; vẫn 30% sau 32 giây → kêu lại; 36% → im, vẫn đang báo; 40% → hết báo; 30% lần nữa → kêu.

## Todo

- [x] Sửa chú thích `PIN_BUZZER`
- [x] Thêm `BUZZER_ACTIVE`, `ALARM_REPEAT_INTERVAL`, `lastAlarmBeep`
- [x] Thêm nhánh còi chủ động vào `buzzerTone()` và `setupBuzzer()`
- [x] Thêm nhánh nhắc lại 30 giây và log hết báo trong `loop()`
- [x] Build thành công với `BUZZER_ACTIVE 1` và `0`
