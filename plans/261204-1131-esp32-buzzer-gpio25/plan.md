---
title: "Lắp còi chủ động vào GPIO25, báo khi đất quá khô và nhắc lại mỗi 30 giây"
description: "Đấu còi chủ động (chân dài vào GPIO25, chân ngắn xuống GND), sửa firmware để bật còi bằng mức điện thay vì PWM và kêu nhắc lại mỗi 30 giây khi đất vẫn dưới 35% hoặc trên 80%, nạp lại vào ESP32 rồi đồng bộ tài liệu và hình báo cáo."
status: in-progress
priority: P1
effort: "1h35m"
branch: main
tags: [iot, esp32, firmware, buzzer, hardware, gpio]
blockedBy: []
blocks: []
created: 2026-12-04
---

# Lắp còi vào GPIO25 và nạp lại code

## Overview

Nhóm muốn có còi báo khi đất có độ ẩm dưới mức ổn định. Còi trong kit là loại tròn, 2 chân, một chân dài một chân ngắn, đáy kín nhựa đen: đây là **còi chủ động** (tự kêu khi được cấp điện).

Firmware **đã có sẵn còi ở GPIO25** từ trước: kêu 3 tiếng một lần khi độ ẩm vừa xuống dưới 35% hoặc vừa lên trên 80%. Còi chưa từng được cắm và thử trên mạch thật (plan `261125-0323-esp32-hardware-bringup`, mục "Chưa kiểm tra: còi"). Kế hoạch này sửa 2 điểm trong code, hướng dẫn đấu còi, nạp lại và cập nhật tài liệu.

## Quyết định đã chốt (2026-12-04)

| Câu hỏi | Quyết định | Hệ quả |
|---|---|---|
| "Dưới mức ổn định" là bao nhiêu | **Dưới 35%**, giữ như code, trùng đèn đỏ, App và báo cáo | Không đổi ngưỡng |
| Khi đất vẫn khô thì kêu thế nào | **Nhắc lại mỗi khoảng 30 giây** cho tới khi độ ẩm về lại | Thêm bộ đếm thời gian nhắc lại trong `main.cpp` |
| Có báo ngập úng (trên 80%) không | **Giữ** | Nhắc lại 30 giây áp dụng cho cả quá khô và ngập úng |
| Loại còi | **Chủ động** (đáy kín nhựa đen) | Bật/tắt chân GPIO25 bằng `digitalWrite` thay cho PWM 2,7 kHz. Giữ đường PWM sau cờ `BUZZER_ACTIVE 0` cho còi thụ động |

Vì sao bỏ PWM cho còi chủ động: còi chủ động có sẵn mạch dao động bên trong. Cấp sóng PWM 2,7 kHz sẽ bật tắt mạch đó liên tục, tiếng nhỏ và rè. Cấp mức HIGH ổn định thì còi kêu to và rõ nhất.

## Hiện trạng (đọc từ code và log ngày 2026-11-26)

| Thành phần | Tình trạng |
|---|---|
| `firmware/src/main.cpp` | `PIN_BUZZER 25`, phát bằng LEDC PWM 2,7 kHz, kêu 3 tiếng một lần khi vừa ra ngoài 35 – 80%, hết báo khi về lại 38 – 77% (trễ 3%) |
| Mốc hiệu chuẩn trên trạm | `kho=2033` (đã đo), `uot=3000 (mac dinh)` (chưa đo), theo `docs/thuc-nghiem/log/khoi-dong-broker-rieng.txt`. Nạp lại code **không xóa** NVS nên mốc vẫn giữ |
| Độ ẩm lúc đầu dò để ngoài không khí | Khoảng 15%, tức là dưới 35%. Sau khi nạp firmware mới, đầu dò để khô thì còi sẽ nhắc mỗi 30 giây: đây là hành vi đúng |
| Cổng COM | Lúc lập kế hoạch ESP32 chưa cắm (chỉ có COM3 – COM6 Bluetooth). Lần trước board nhận ở **COM7** (chip CP2102) |
| Trình biên dịch C++ trên máy | Không có `g++`/`clang`, nên không chạy được `firmware/test_native`. Kiểm tra bằng build PlatformIO và thử trên mạch |

## Goals

| # | Goal | Priority |
|---|------|----------|
| 1 | Còi chủ động đấu đúng: chân dài vào GPIO25, chân ngắn xuống GND | P1 |
| 2 | Đất dưới 35% (hoặc trên 80%): còi kêu 3 tiếng, rồi khoảng 30 giây kêu lại 3 tiếng | P1 |
| 3 | Độ ẩm về lại 38 – 77%: còi im, không kêu lại | P1 |
| 4 | Nạp lại firmware thành công, MQTT vẫn gửi đều 4 giây một lần | P1 |
| 5 | Tài liệu và hình báo cáo nói đúng cách còi hoạt động | P2 |

## Phases

| # | Phase | Ai làm | Status |
|---|-------|---|--------|
| 1 | [Phase 1: Sửa firmware cho còi chủ động và nhắc lại 30 giây](./phase-01-firmware-coi.md) | Claude | Completed: build thành công (Flash 84.1%), nhánh `BUZZER_ACTIVE 0` cũng build được |
| 2 | [Phase 2: Lắp còi vào mạch](./phase-02-lap-coi.md) | Nhóm (cần tay) | Completed: nhóm đã đấu còi, nghe rõ 3 tiếng |
| 3 | [Phase 3: Nạp lại code và thử còi](./phase-03-nap-code-thu-coi.md) | Claude nạp, nhóm nghe còi và đổi đầu dò | In progress: đã nạp, còi kêu và nhắc lại đúng 32 giây. Còn thử hết báo: bị chặn vì đầu dò hoặc dây đầu dò hỏng (ADC không đổi khi chập 2 càng) |
| 4 | [Phase 4: Đồng bộ tài liệu và hình báo cáo](./phase-04-dong-bo-tai-lieu.md) | Claude | Completed: sửa 4 tài liệu, sinh lại Hình 3.1 và 3.3, plan báo cáo GĐ2 |

Phase 1 và phase 2 làm song song được. Phase 3 cần cả hai xong. Phase 4 làm sau khi đã nghe còi kêu đúng trên mạch thật.

## Sơ đồ

```
 Cảm biến độ ẩm ──AO──> GPIO34
                          │
              ┌───────────▼──────────────────────────────┐
              │ ESP32, mỗi 4 giây:                        │
              │  đọc ADC → % độ ẩm → đèn, OLED, MQTT      │
              │  ẩm < 35% hoặc > 80% ?                    │
              │   ├ vừa mới ra ngoài  → kêu 3 tiếng       │
              │   ├ vẫn ở ngoài, đã ≥ 30 s từ lần kêu     │
              │   │   trước           → kêu lại 3 tiếng   │
              │   └ về lại 38 – 77%   → hết báo           │
              └───────────┬──────────────────────────────┘
                          │ GPIO25 = HIGH khi kêu
                          ▼
                 (+) chân DÀI  ┌──────┐
                               │ CÒI  │  còi chủ động
                 (−) chân NGẮN └──┬───┘
                                  ▼
                                 GND
```

## Rủi ro

| # | Rủi ro | Cách xử lý |
|---|---|---|
| 1 | Cắm 2 chân còi vào cùng một hàng 5 lỗ của breadboard: GPIO25 bị nối thẳng xuống GND, lúc kêu chân bị chập | Phase 2 bắt buộc 2 chân ở 2 hàng khác nhau, kiểm tra trước khi cắm USB |
| 2 | Còi loại 5V kêu nhỏ khi chạy 3,3V từ chân GPIO | Phase 2 có cách mắc thêm transistor S8050/2N2222 lấy nguồn 5V, code giữ nguyên |
| 3 | Còi nhắc mỗi 30 giây gây ồn khi demo hoặc khi đầu dò để ngoài không khí | Cắm đầu dò vào đất ẩm, hoặc rút dây ở chân D25 để tắt tiếng mà trạm vẫn chạy |
| 4 | Mốc ướt chưa đo (vẫn 3000 mặc định) làm % độ ẩm lệch, còi kêu sai lúc | Phase 3 đo lại mốc ướt trên App |
| 5 | Mỗi lần kêu 3 tiếng chặn vòng lặp khoảng 0,6 giây | Không ảnh hưởng: keep-alive MQTT 15 giây, bản tin vẫn đi đều 4 giây. Giống code hiện tại |
| 6 | Thực ra là còi thụ động (chỉ nghe "tạch" chứ không kêu) | Đổi `BUZZER_ACTIVE` thành `0`, mắc nối tiếp điện trở 100Ω, nạp lại |

## Ngoài phạm vi

- Không đổi ngưỡng 35% / 80% và khoảng trễ 3%.
- Không gửi trạng thái còi lên App hay trang web, không thêm nút tắt còi từ xa.
- Không thêm còi vào mạch mô phỏng Wokwi (`firmware/diagram.json`). Mạch đó cũng chưa có đèn đỏ, vàng.
- Không cài trình biên dịch C++ chỉ để chạy `firmware/test_native`.

## Success Criteria

- [x] `scripts\flash_esp32.ps1 -BuildOnly` build thành công
- [x] Nạp lại được qua COM7, Serial in `[SENSOR]` 4 giây một lần và `Da gui MQTT thanh cong`
- [x] Đầu dò khô: nghe 3 tiếng và thấy `[CANH BAO] Dat qua kho`, khoảng 30 giây sau nghe lại và thấy `Dat van qua kho ... nhac lai`
- [ ] Đầu dò trong đất ẩm (38 – 77%): thấy `het bao`, còi im
- [x] README, HARDWARE_CHECKLIST, SPECIFICATION, số liệu báo cáo, Hình 3.1 và 3.3 nói đúng: còi chủ động, kêu 3 tiếng và nhắc lại mỗi 30 giây

<!-- slug: esp32-buzzer-gpio25 -->
