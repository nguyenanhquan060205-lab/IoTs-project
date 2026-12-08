---
phase: 3
title: "Nạp lại code và thử còi"
status: in-progress
priority: P1
effort: "20m"
dependencies: [1, 2]
---

# Phase 3: Nạp lại code và thử còi

## Goal

ESP32 chạy firmware mới, còi kêu 3 tiếng khi đất dưới 35%, nhắc lại sau khoảng 30 giây và im khi độ ẩm về lại 38 – 77%.

## Files to Create / Modify

- Không sửa code. Nếu Claude chạy Serial thì lưu log vào `docs/thuc-nghiem/log/thu-coi.txt` để làm bằng chứng.

## Tasks & Steps

1. **Đóng Serial Monitor** đang mở (VS Code, Arduino IDE) để không giữ cổng COM.
2. **Cắm ESP32** vào máy tính bằng cáp USB truyền dữ liệu. Windows nhận board thành `Silicon Labs CP210x ... (COM7)`.
3. **Nạp code** từ thư mục gốc dự án (Claude chạy được bước này khi board đã cắm):
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\flash_esp32.ps1 -Port COM7
   ```
   Script build, nạp, rồi mở Serial Monitor 115200. Kẹt ở `Connecting....` thì giữ nút **BOOT** trên ESP32 tới khi bắt đầu ghi.
4. **Chờ khởi động**: trạm nối WiFi (tối đa khoảng 25 giây), rồi in `[SENSOR] ...` 4 giây một lần.
5. **Thử đất khô** (cần tay): rút đầu dò ra, lau khô, để ngoài không khí.
   - Thấy `[CANH BAO] Dat qua kho (xx.x%) -> coi bao 3 tieng` và nghe **3 tiếng bíp**, đèn đỏ sáng.
   - Chờ khoảng 30 giây: thấy `[CANH BAO] Dat van qua kho (...) -> coi nhac lai 3 tieng` và nghe lại 3 tiếng.
6. **Đo mốc ướt trên App** (cần tay): trạm vẫn dùng mốc ướt mặc định 3000, nên % độ ẩm chưa đúng. Mở App, vào **Hiệu chuẩn**, nhúng đầu dò vào cốc nước tới vạch, chờ số đứng yên rồi bấm **Lưu mốc ướt**. Serial in `=> DA LUU MOC UOT: ADC ...`.
7. **Thử hết báo** (cần tay): cắm đầu dò vào đất ẩm (hoặc nhúng một phần vào nước) sao cho `Am` nằm trong khoảng 38 – 77%.
   - Thấy `[CANH BAO] Do am ve lai xx.x% -> het bao`, còi im, sau 1 phút vẫn không kêu lại.
8. **Thử ngập úng** (tùy chọn): nhúng đầu dò ngập nước. Nếu `Am` trên 80% thì thấy `Dat ngap ung ... coi bao 3 tieng`.
9. Muốn tắt tiếng khi demo mà trạm vẫn chạy: rút dây ở chân D25.

## Xử lý khi không như mong đợi

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Có log `[CANH BAO]` nhưng không nghe gì | Kiểm tra dây D25 và GND, chiều chân còi. Thử nhanh bằng 3V3 như phase 2 |
| Chỉ nghe "tạch" nhỏ | Còi thụ động: đổi `BUZZER_ACTIVE` thành `0` trong `main.cpp`, mắc nối tiếp điện trở 100Ω, nạp lại |
| Kêu nhỏ quá | Còi loại 5V: mắc qua transistor như phase 2, code giữ nguyên |
| Còi kêu liên tục không dứt | Chân dài đang nối 3V3 hoặc 5V thay vì D25 |
| Không thấy log `[CANH BAO]` dù đầu dò khô | Xem `Am` trên dòng `[SENSOR]`: nếu trên 35% thì mốc khô lệch. Lưu lại mốc khô trên App (bước 1 màn Hiệu chuẩn) |
| ESP32 tự khởi động lại khi còi kêu | Chân còi chập xuống GND (2 chân chung một hàng breadboard). Rút USB, cắm lại 2 hàng khác nhau |

## Verification

- Serial in `[SENSOR]` 4 giây một lần và `=> Da gui MQTT thanh cong` (MQTT không bị còi làm gián đoạn).
- Đầu dò khô: log `coi bao 3 tieng`, khoảng 30 giây sau log `coi nhac lai 3 tieng`, nhóm xác nhận nghe được cả 2 lần.
- Đầu dò trong đất ẩm 38 – 77%: log `het bao`, không kêu thêm trong 1 phút.
- App vẫn nhận số đo thời gian thực.

## Kết quả (2026-12-04)

- Nạp firmware qua COM7 lúc 18:45 (chip ESP32-D0WD-V3). `nm` trên `firmware.elf` không còn `ledcAttach` / `ledcWriteTone`, tức là bản còi chủ động.
- `docs/thuc-nghiem/log/thu-coi.txt`: `coi bao 3 tieng` lúc 18:46:12, `coi nhac lai 3 tieng` lúc 18:46:44, 18:47:16, 18:47:48 (cách nhau đúng 32 giây). Nhóm xác nhận nghe rõ 3 tiếng.
- Nhóm báo OLED đứng ở 0. Nguyên nhân không phải firmware: ADC ngoài không khí khoảng 1 870, thấp hơn mốc khô 2 033 lưu ngày 2026-11-26, nên độ ẩm 0% và EC, N, P, K cũng 0. Dò lỗi từng bước (`docs/thuc-nghiem/log/kiem-tra-dau-do.txt`):

  | Bước | ADC | Kết luận |
  |---|---|---|
  | Đầu dò trong đất ẩm | khoảng 2 018 | Gần như không đổi |
  | Chập 2 càng đầu dò bằng kim loại | khoảng 1 790 | Không đổi: tín hiệu không qua đầu dò |
  | Nối hàng D34 xuống GND | 0 | Chân GPIO34 và hàng breadboard tốt |
  | Thay dây AO mới, chập 2 càng | khoảng 1 865 | Không phải do dây AO |
  | Chập thẳng 2 chân đầu dò trên mạch LM393 | khoảng 2 990 (99%) | Mạch LM393 và dây AO tốt |

  Chỗ hỏng: đầu dò 2 càng hoặc 2 dây nối đầu dò với mạch LM393. Thay 2 dây đó, cạo sạch chân cắm trên đầu dò; vẫn không được thì thay đầu dò.
- 19:11, sau khi nhóm thay 2 dây đầu dò: chập 2 càng thì ADC lên khoảng 2 840, tức là dây đã thông. Nhưng cắm trong đất ADC khoảng 1 791, ngập trong nước máy khoảng 1 760, bằng lúc để hở. Bề mặt 2 càng không dẫn điện với nước: càng bị gỉ, mòn lớp mạ hoặc bị phủ lớp cách điện.
- 20:02 – 20:07, nhóm thay đầu dò mới: ngoài không khí 1 790 – 1 850, ngập nước máy khoảng 1 837, vẫn bằng lúc để hở. Hai đầu dò cho cùng kết quả, nên lỗi nằm ở mạch LM393: chỉ chập kim loại mới làm AO đổi, điện trở cỡ kilo-ohm của nước và đất không làm đổi. Cần thay mạch LM393 hoặc đổi sang cảm biến điện dung.
- Còn lại (cũ): cạo sạch hoặc thay đầu dò (nên dùng cảm biến điện dung, firmware xử lý được cả 2 chiều), lưu lại cả 2 mốc trên App (mốc khô cũ 2 033 không còn đúng), rồi thử `het bao` ở bước 7.

## Todo

- [x] Nạp firmware mới qua COM7
- [x] Đầu dò khô: nghe 3 tiếng và nghe nhắc lại sau khoảng 30 giây
- [ ] Sửa đầu dò hoặc 2 dây nối đầu dò với mạch LM393 (xem Kết quả)
- [ ] Lưu lại mốc khô (ngoài không khí) và mốc ướt (nhúng nước) trên App
- [ ] Đầu dò trong đất ẩm: thấy `het bao`, còi im
- [x] MQTT vẫn gửi đều (25/25 bản tin trong `log/thu-coi.txt`)
- [ ] App vẫn nhận số đo (chưa xem)
