# Trả lời bài tập S11-N2 — Hai điểm ngắt cho phần đầu trang của nhà thi đấu cầu lông

## 1. Chiều cao phần đầu trang (`.site-header`)

Với `1rem = 16 px`, `line-height: 1.6`, `padding: 1rem` (`16 px` trên và dưới), `gap: 1rem` (`16 px`), `.site-name` cao `24 × 1.6 = 38.4 px`, `.search-form` cao `40 px` (theo nút và ô nhập đo trên cả ba ảnh mẫu) và `.site-nav` cao `16 × 1.6 = 25.6 px`:

| Khung nhìn | Chiều cao (CSS box model) | Đối chiếu đề bài | Đo trên ảnh mẫu trong `N2/mau/` |
| --- | --- | --- | --- |
| 390 px | 168.0 px | 168 px | `mau_390.png` (2× DPR): vùng nền `#14365d` từ `y=82..415` (`334 px / 2 = 167.0 px`; viền khung `y=80..81` chồng lên mép trên `1 px` CSS) |
| 768 px | 113.6 px | 113.6 px | `mau_768.png` (1× DPR): vùng nền `#14365d` từ `y=41..153` (`113 px`; viền khung `y=40` chồng lên mép trên `1 px`) |
| 1024 px | 72.0 px | 72 px | Không có ảnh riêng; ở `1024 px`, `.site-nav` giãn thêm `3 × 16 = 48 px` nên tổng bề rộng một hàng là khoảng `845–849 px` (`< 1024 px`), cả ba khối nằm trên một hàng nên chiều cao bằng `16 + 40 + 16 = 72.0 px` |
| 1280 px | 72.0 px | — | `mau_1280.png` (1× DPR): vùng nền `#14365d` từ `y=41..111` (`71 px`; viền khung `y=40` chồng lên mép trên `1 px`) |

Công thức chi tiết:
- `390 px` (xếp cột 3 hàng): `16 + 38.4 + 16 + 40 + 16 + 25.6 + 16 = 168.0 px`.
- `768 px` (2 hàng do `.site-nav` xuống dòng): `16 + max(38.4, 40) + 16 + 25.6 + 16 = 113.6 px`.
- `1024 px` và `1280 px` (1 hàng): `16 + max(38.4, 40, 25.6) + 16 = 72.0 px`.

## 2. Bề rộng nhỏ nhất (từ 768 px) để ba khối nằm gọn một hàng

Vì môi trường thực thi không có Chromium và phông Google Fonts `Manrope` trực tuyến để kéo trực tiếp thanh Responsive trong DevTools, ngưỡng dưới đây được xác định từ phép đo điểm ảnh thực tế các khối đã kết xuất bằng `Manrope` trên `N2/mau/mau_768.png` và `N2/mau/mau_1280.png` kết hợp ràng buộc `justify-content: space-between`:

- `padding` trái và phải của `.site-header` (`1rem × 2`): `32 px`.
- Hai khe `gap: 1rem` tối thiểu giữa ba khối con: `32 px`.
- `.site-name` (`Lông Vũ`): vùng mực `x=17..107` (`91 px`), tính cả lề bên ký tự khoảng `91.5–92.5 px`.
- `.search-form`:
  - Nhãn `Ngày`: vùng mực `39 px` (`mau_768.png`, `x=402..440`) đến `40 px` (`mau_1280.png`, `x=341..380`).
  - Khe `gap: 0.5rem` giữa nhãn và ô nhập: `8 px`.
  - Ô nhập `<input type="text">`: `200 px` nền trắng cộng `2 × 1 px` viền `#9fb3c8` = `202 px` (giống nhau trên cả `mau_768.png` và `mau_1280.png`).
  - Khe `gap: 0.5rem` giữa ô nhập và nút: `8 px`.
  - Nút `Tìm sân`: `94 px` (`x=658..751` ở `mau_768.png`; `x=598..691` ở `mau_1280.png`).
  - Tổng bề rộng `.search-form`: khoảng `350–352 px`.
- `.site-nav` (khi bề rộng `< 1024 px`, `gap: 1rem = 16 px`):
  - Bốn liên kết có tổng vùng mực `240 px` (`Bảng giá` `65 px`, `Lớp học` `60 px`, `Giải đấu` `61 px`, `Liên hệ` `54 px`).
  - Trên `mau_768.png`: vùng mực từ `x=17..307` (`291 px`). Kiểm tra chéo từ `mau_1280.png` (`x=925..1263`, rộng `339 px` với `gap: 2rem`): trừ `3 × 16 = 48 px` chênh lệch giữa `2rem` và `1rem` cũng được `291 px`.
  - Tổng hộp `.site-nav` khoảng `290.5–292.5 px`.
- **Ngưỡng bề rộng nhỏ nhất để ba khối nằm gọn một hàng:** khoảng **`797–801 px`** (nghiệm đối xứng khớp trực tiếp `mau_1280.png` là **`800 px`**: `16 + 92 + 16 + 352 + 16 + 292 + 16 = 800 px`). Sai số ±`2 px` đến từ chống răng cưa dưới mức điểm ảnh ở mép ký tự trên ảnh PNG.

### Vì sao số này khác 768 px?

1. Tại `768 px`, khối `@media (min-width: 768px)` đã kích hoạt (`flex-direction: row; flex-wrap: wrap;`), nhưng tổng bề rộng tối thiểu của ba khối cùng `padding` và `gap` (`797–801 px`) vượt `768 px` khoảng **`29–33 px`**.
2. Thẻ `<input type="text">` tuy có `flex: 1` nhưng quy tắc gốc không đặt `min-width: 0`, nên trong Flexbox ô nhập giữ kích thước nội tại tối thiểu theo mặc định trình duyệt (`size="20"`, thực đo `202 px` gồm viền) và không co nhỏ thêm được.
3. Do `.site-header` bật `flex-wrap: wrap`, khi thiếu `29–33 px`, khối cuối (`.site-nav`) tự xuống hàng thứ hai (làm chiều cao đầu trang tăng thành `113.6 px` thay vì `72 px`). Vì vậy, mốc điểm ngắt quy ước `768 px` không trùng với điểm ngắt tự nhiên theo nội dung thực tế (`797–801 px`).

## 3. Kết quả tự kiểm

- Script cấu trúc `python3 kiem_tra.py` (chạy trong `N2/`, giữ `cong_cu/` nằm cạnh): **44/44 mục đạt**.
