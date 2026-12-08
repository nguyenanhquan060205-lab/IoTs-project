---
phase: 2
title: "Lắp còi vào mạch"
status: completed
priority: P1
effort: "15m"
dependencies: []
---

# Phase 2: Lắp còi vào mạch

## Goal

Còi chủ động cắm trên breadboard, chân dài nối GPIO25, chân ngắn nối GND, 2 chân ở 2 hàng khác nhau.

## Files to Create / Modify

- Không sửa file. Việc này nhóm làm bằng tay.

## Cần chuẩn bị

- 1 còi chủ động (tròn, đáy kín nhựa đen, 1 chân dài 1 chân ngắn).
- 2 dây cắm đực – đực.
- Mạch đang có: ESP32 trên breadboard, cảm biến độ ẩm ở GPIO34, OLED, 3 LED.

## Tasks & Steps

1. **Rút cáp USB khỏi ESP32** trước khi cắm hoặc rút bất kỳ dây nào.

2. **Nhận chân còi**:

   | Chân | Cực | Nối vào |
   |---|---|---|
   | Chân **dài** (mặt trên còi thường có dấu `+` ở phía chân này) | Dương (+) | **D25** trên ESP32 (in là `D25`, `IO25` hoặc `25`) |
   | Chân **ngắn** | Âm (−) | **GND** của ESP32 |

   Nếu 2 chân đã bị cắt bằng nhau: nhìn dấu `+` trên mặt còi.

3. **Tìm chân D25 trên ESP32**: cùng dãy chân với `D34` (cảm biến), ngay sau `D32` (đèn đỏ) và `D33` (đèn xanh). Thứ tự dãy đó: `VP, VN, D34, D35, D32, D33, D25, D26, D27, D14, D12...`. Chân `GND` gần nhất nằm cùng dãy, gần cuối, cạnh `D12` / `D13` (vị trí đúng tùy loại board 30 hay 38 chân, xem chữ in trên board).

4. **Cắm còi lên breadboard**:
   - Cắm chân dài vào một hàng, chân ngắn vào **một hàng khác** (2 chân còi thường cách nhau 3 lỗ).
   - **Không được** để 2 chân nằm chung một hàng 5 lỗ: như vậy GPIO25 nối thẳng xuống GND, lúc còi kêu chân bị chập.

5. **Nối dây**:
   - Dây 1: từ hàng của chân `D25` sang hàng của **chân dài**.
   - Dây 2: từ hàng của **chân ngắn** sang thanh GND chung (dải `−` xanh), nơi cảm biến, OLED và LED đang nối GND.

   ```
        ESP32                           Breadboard
   ┌──────────────┐
   │  D33 ● ──────┼── (đèn xanh, đã có)
   │  D25 ● ──────┼── dây 1 ───────►  hàng A ──── chân DÀI  (+) ┐
   │  D26 ●       │                                             │ CÒI
   │   ...        │                   hàng B ──── chân NGẮN (−) ┘
   │  GND ● ──────┼── thanh GND (−) ◄── dây 2 ── hàng B
   └──────────────┘
   ```

6. **Kiểm tra bằng mắt trước khi cắm USB**: chân dài ở hàng có dây từ D25, chân ngắn ở hàng có dây về GND, 2 hàng khác nhau, không dây nào chạm chân `3V3` hay `5V`/`VIN`.

7. **Tem dán** (tùy chọn): miếng tem trắng trên mặt còi (thường ghi "REMOVE SEAL AFTER WASHING") bóc ra thì còi kêu to hơn.

## Thử nhanh còi trước khi nạp code (tùy chọn, 2 giây)

Cắm USB. Lấy 1 dây, tạm rút đầu dây 1 khỏi D25 và chạm vào chân `3V3` khoảng 1 – 2 giây:
- Kêu liên tục: đúng còi chủ động, đúng chiều. Cắm dây về lại **D25**.
- Không kêu: kiểm tra lại chiều chân (dài vào dây 1, ngắn về GND).
- Chỉ nghe "tạch" một tiếng: đây là còi thụ động. Báo lại để đổi `BUZZER_ACTIVE` thành `0` và mắc thêm điện trở 100Ω nối tiếp với chân dài.

## Nếu còi kêu quá nhỏ

Nhiều còi chủ động trong kit là loại 5V, chạy 3,3V từ chân GPIO vẫn kêu nhưng nhỏ hơn. Muốn to hơn thì mắc qua transistor NPN (S8050, 2N2222 hoặc C1815), **không cần sửa code**:

```
VIN (5V) ──── chân DÀI (+) còi
              chân NGẮN (−) còi ──── C (collector)
D25 ──── điện trở 1kΩ ──── B (base)        transistor NPN
                            E (emitter) ──── GND
```

Không nối thẳng chân còi vào `VIN` mà không qua transistor: còi sẽ kêu liên tục và GPIO25 không điều khiển được.

## Verification

- 2 chân còi ở 2 hàng khác nhau, chân dài nối D25, chân ngắn nối GND.
- (Nếu thử nhanh) chạm 3V3 thì còi kêu liên tục.

## Todo

- [x] Rút USB
- [x] Cắm còi, chân dài và chân ngắn ở 2 hàng khác nhau
- [x] Dây D25 → chân dài, chân ngắn → GND
- [x] Kiểm tra bằng mắt trước khi cắm USB
