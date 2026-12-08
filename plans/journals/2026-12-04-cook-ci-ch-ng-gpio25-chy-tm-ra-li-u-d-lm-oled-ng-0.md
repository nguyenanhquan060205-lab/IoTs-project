---
title: "Cook: còi chủ động GPIO25 chạy, tìm ra lỗi đầu dò làm OLED đứng ở 0"
date: 2026-12-04
summary: "Nạp firmware còi chủ động nhắc lại 32 giây, nhóm nghe rõ; dò lỗi OLED đứng ở 0 ra đầu dò hoặc dây đầu dò hỏng, không phải GPIO34"
---

# Cook: còi chủ động GPIO25 chạy, tìm ra lỗi đầu dò làm OLED đứng ở 0

## What happened
- `firmware/src/main.cpp`: thêm `BUZZER_ACTIVE 1` (bật còi bằng `digitalWrite`, giữ nhánh PWM khi đặt 0), `ALARM_REPEAT_INTERVAL = 30000`, nhánh nhắc lại và log `het bao`. Build đạt cả 2 nhánh, Flash 84.1%.
- Nạp qua COM7. `log/thu-coi.txt`: kêu lúc 18:46:12, nhắc lại đúng mỗi 32 giây (vòng đo 4 giây), MQTT 25/25. Nhóm nghe rõ 3 tiếng.
- Nhóm báo OLED đứng ở 0. ADC ngoài không khí khoảng 1 870, thấp hơn mốc khô 2 033 (lưu ngày 26/11), nên độ ẩm 0% và EC, N, P, K = 0.
- Dò lỗi (`log/kiem-tra-dau-do.txt`): chập 2 càng đầu dò thì ADC không đổi (khoảng 1 790); D34 nối GND ra 0; thay dây AO không đổi; chập thẳng 2 chân đầu dò trên mạch LM393 ra khoảng 2 990. Chỗ hỏng là đầu dò hoặc 2 dây đầu dò. Giả thiết ngày 26/11 "GPIO34 không nhận tín hiệu" là sai chỗ.

## Decision
- Sửa tài liệu ngay khi còi đã được nghe trên mạch thật, không đợi thử hết báo. Hành vi còi không phụ thuộc đầu dò.
- Che tên WiFi và IP trong log mới, giống các log cũ.

## Next steps
- Nhóm thay 2 dây đầu dò hoặc thay đầu dò, lưu lại cả 2 mốc trên App, rồi thử `het bao` (phase 3 bước 7).
- Nhóm chèn lại Hình 3.1, 3.3 và sửa câu về còi trong báo cáo trên Drive.

> Historical work record — not durable authority. Prefer docs/specs/ADRs for current decisions.
