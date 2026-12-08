---
phase: 4
title: "Đồng bộ tài liệu và hình báo cáo"
status: completed
priority: P2
effort: "30m"
dependencies: [3]
---

# Phase 4: Đồng bộ tài liệu và hình báo cáo

## Goal

Mọi chỗ nói về còi trong repo ghi đúng: còi chủ động ở GPIO25 (chân dài vào GPIO25), kêu 3 tiếng khi độ ẩm vừa ra ngoài 35 – 80%, nhắc lại mỗi khoảng 30 giây khi vẫn ở ngoài, về lại 38 – 77% mới hết báo.

## Files to Create / Modify

| File | Chỗ sửa | Nội dung mới |
|---|---|---|
| `firmware/README.md` | Bảng chân GPIO, dòng GPIO25 | Còi chủ động: chân dài (+) vào GPIO25, chân ngắn (−) xuống GND. Còi thụ động: đổi `BUZZER_ACTIVE` thành `0` và mắc nối tiếp điện trở 100Ω |
| `firmware/README.md` | Mục Hoạt động, gạch đầu dòng **Còi** | Thêm nhắc lại khoảng 30 giây khi vẫn quá khô hoặc ngập úng. Câu cuối: chưa hiệu chuẩn đủ 2 mốc thì độ ẩm lệch, còi có thể nhắc mỗi 30 giây |
| `HARDWARE_CHECKLIST.md` | Bảng phần 1 dòng 4, sơ đồ phần 2 dòng còi | Kêu 3 tiếng và nhắc lại mỗi 30 giây. Chân dài (+) → GPIO25, chân ngắn (−) → GND, 2 chân cắm 2 hàng khác nhau |
| `SPECIFICATION.md` | Dòng 30 (bảng linh kiện), dòng 48 (sơ đồ chân) | Bỏ "phát PWM, chủ động hay thụ động đều được", thay bằng "còi chủ động", thêm nhắc lại 30 giây |
| `docs/thuc-nghiem/so-lieu-bao-cao.md` | Dòng 85, hàng **Còi** | Kêu 3 tiếng khi độ ẩm vừa xuống dưới 35% hoặc lên trên 80%, vẫn ở ngoài thì khoảng 30 giây kêu lại, về lại 38 – 77% mới hết báo. Còi chủ động, GPIO25 bật mức cao |
| `docs/hinh/ve_hinh.py` | `hinh_3_1()` dòng 123 | `("Còi", "GPIO25, còi chủ động")` |
| `docs/hinh/ve_hinh.py` | `hinh_3_3()` dòng 147 | `"Khởi tạo Serial, chân LED, chân còi"` |
| `docs/hinh/ve_hinh.py` | `hinh_3_3()` dòng 204 | 2 dòng chữ: `"Còi 3 tiếng khi độ ẩm ra ngoài"`, `"35 – 80%, 30 giây nhắc lại"` (giữ vừa ô 380 px, cỡ chữ 15) |
| `docs/hinh/hinh-3-1-kien-truc.html` / `.png` | Sinh lại | |
| `docs/hinh/hinh-3-3-luu-do-khoi-dong.html` / `.png` | Sinh lại | |
| `plans/261126-0110-bao-cao-gd2-bo-sung/phase-03-dong-bo-bao-cao-voi-code.md` | Dòng 121, câu về còi | Thêm "vẫn ở ngoài thì khoảng 30 giây kêu lại" để nhóm sửa báo cáo cho khớp |

## Tasks & Steps

1. Sửa các dòng trong bảng trên. Giữ giọng văn và định dạng sẵn có của từng file.
2. Sinh lại hình:
   ```bash
   python docs/hinh/ve_hinh.py
   ```
   Lệnh in kích thước từng hình. Xuất PNG cho Hình 3.1 và 3.3 bằng Chrome chạy ẩn, theo hướng dẫn ở đầu `ve_hinh.py`:
   ```bash
   chrome --headless=new --hide-scrollbars --force-device-scale-factor=2 \
          --window-size=<rộng>,<cao> --screenshot=docs/hinh/hinh-3-1-kien-truc.png docs/hinh/hinh-3-1-kien-truc.html
   ```
   Làm tương tự cho `hinh-3-3-luu-do-khoi-dong`.
3. Xem lại 2 ảnh PNG: chữ trong ô còi không tràn, không bị cắt.
4. Chỉ commit đúng các file này. `git diff --stat` không được có `hinh-3-2`, `hinh-3-4`, `hinh-3-6` (sinh lại phải ra y hệt; nếu khác thì bỏ thay đổi ở các file đó).

## Verification

- `grep -rn "phát bằng PWM\|phát PWM\|còi PWM\|chủ động hay thụ động đều" --include=*.md --include=*.py . | grep -v "^./plans/"` không còn kết quả.
- `grep -rn "30 giây" firmware/README.md HARDWARE_CHECKLIST.md SPECIFICATION.md docs/thuc-nghiem/so-lieu-bao-cao.md` thấy câu về còi nhắc lại ở cả 4 file.
- Hình 3.1 có chữ "GPIO25, còi chủ động", Hình 3.3 có "30 giây nhắc lại".

## Việc nhóm tự làm

Báo cáo nằm trên Drive, Claude không sửa được bản `.docx`. Sau phase này nhóm chèn lại Hình 3.1 và 3.3 mới vào báo cáo, và sửa câu mô tả còi (Chương 3) theo hàng **Còi** trong `docs/thuc-nghiem/so-lieu-bao-cao.md`.

## Todo

- [x] Sửa `firmware/README.md`
- [x] Sửa `HARDWARE_CHECKLIST.md`
- [x] Sửa `SPECIFICATION.md`
- [x] Sửa `docs/thuc-nghiem/so-lieu-bao-cao.md`
- [x] Sửa `docs/hinh/ve_hinh.py`, sinh lại Hình 3.1 và 3.3
- [x] Sửa câu về còi trong plan báo cáo GĐ2
- [x] Grep không còn chữ "phát bằng PWM" ngoài thư mục `plans/`
