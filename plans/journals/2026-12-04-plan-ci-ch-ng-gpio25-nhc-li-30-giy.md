---
title: "Plan: còi chủ động GPIO25, nhắc lại 30 giây"
date: 2026-12-04
summary: "Lập kế hoạch lắp còi chủ động vào GPIO25, sửa firmware bật còi bằng mức điện và kêu nhắc lại mỗi 30 giây khi ẩm dưới 35% hoặc trên 80%"
---

# Plan: còi chủ động GPIO25, nhắc lại 30 giây

## What happened
- Nhóm xin lắp còi báo khi đất dưới mức ổn định, chân GPIO25. Đọc `firmware/src/main.cpp` thì thấy còi GPIO25 đã có sẵn: kêu 3 tiếng một lần khi ẩm vừa ra ngoài 35 – 80%, phát bằng LEDC PWM 2,7 kHz. Còi chưa từng được cắm thử trên mạch thật.
- Log `docs/thuc-nghiem/log/khoi-dong-broker-rieng.txt` (2026-11-26): mốc khô 2033 đã đo, mốc ướt vẫn 3000 mặc định, đầu dò để ngoài không khí ra khoảng 15%.
- Máy không có `g++`/`clang`, nên không chạy được `firmware/test_native`. Kiểm tra bằng build PlatformIO và thử trên mạch.

## Decision
- Giữ ngưỡng 35% / 80% và khoảng trễ 3% (38 – 77% mới hết báo).
- Thêm nhắc lại khoảng 30 giây khi vẫn ở ngoài ngưỡng, cho cả quá khô và ngập úng.
- Còi của nhóm là còi chủ động (đáy kín nhựa đen, chân dài ngắn): bật bằng `digitalWrite`, giữ nhánh PWM sau cờ `BUZZER_ACTIVE 0` cho còi thụ động.
- Không tách logic ra header riêng và không viết unit test vì trên máy không chạy được test native.

## Next steps
- `/ak:cook plans/261204-1131-esp32-buzzer-gpio25/plan.md`: sửa `main.cpp`, nhóm đấu còi (chân dài vào D25, chân ngắn xuống GND, 2 hàng breadboard khác nhau), nạp qua COM7, đo lại mốc ướt trên App, rồi đồng bộ README, HARDWARE_CHECKLIST, SPECIFICATION, số liệu báo cáo và Hình 3.1, 3.3.

> Historical work record — not durable authority. Prefer docs/specs/ADRs for current decisions.
