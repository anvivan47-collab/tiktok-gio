# Đồng hồ Cộng / Trừ Giờ TikTok LIVE (1 Điện thoại, 100% Miễn phí)

Bộ mã nguồn nền đen OLED siêu nhẹ, tối ưu cho điện thoại cấu hình thấp (như **Tecno Spark Go 2**) — **không cần PC**, **không cần nhập mật khẩu hay cookie TikTok**.

## Cách 1 (Khuyên dùng — Bền & mát máy nhất): GitHub + Render Free
Điện thoại **không phải chạy Termux ngầm**, toàn bộ việc nghe quà TikTok do server miễn phí trên Render đảm nhận.

1. Tạo 1 repository mới trên **GitHub** (để Public hoặc Private đều được) rồi tải toàn bộ các file trong thư mục này lên.
2. Mở file `config.json`, sửa `"tiktok_username"` thành tên kênh TikTok của bạn (không cần dấu `@`) và chỉnh luật quà cộng/trừ giờ nếu muốn.
3. Đăng nhập **Render.com** bằng tài khoản GitHub → chọn **New +** → **Web Service** → chọn repo vừa tạo.
4. Render sẽ tự nhận cấu hình từ `render.yaml` (gói **Free**). Điền biến môi trường `TIKTOK_USERNAME` = username kênh TikTok của bạn rồi bấm **Deploy**.
5. Khi deploy xong, Render cấp cho bạn 1 link dạng `https://tiktok-cong-tru-gio.onrender.com`:
   - Mở thẳng link này trên trình duyệt điện thoại. Nó **tự động nối WebSocket** vào bridge, không cần điền gì thêm!
   - (Mẹo giữ bền không ngủ đông): Dán link `https://ten-app.onrender.com/health` vào **UptimeRobot** (free) ping mỗi 5–10 phút trong giờ live.
6. Vào **TikTok → LIVE → Chia sẻ màn hình (Mobile Gaming)** → chuyển sang tab trình duyệt. Chạm đúp màn hình để ẩn thanh cài đặt cho gọn.

## Cách 2 (Chạy nội bộ, không dùng cloud): Termux trên điện thoại
```bash
pkg update && pkg upgrade -y
pkg install python git -y
pip install -r bridge/requirements.txt
TIKTOK_USERNAME=ten_kenh_cua_ban python bridge/server.py
```
Sau đó mở trình duyệt điện thoại truy cập: `http://127.0.0.1:8765`

> Lưu ý trên máy Android RAM thấp: Tắt tối ưu hóa pin (Battery Optimization) cho Termux và khóa Termux trong màn hình đa nhiệm để không bị tự tắt khi live.

## Chỉnh luật quà cộng / trừ giờ (`config.json`)
- `initial_seconds`: Giờ bắt đầu (VD: `3600` = `01:00:00`).
- `gift_rules`: Gán quà cụ thể theo tên tiếng Anh/tiếng Việt (`delta_seconds` dương = cộng, âm = trừ).
- `coin_rule`: Luật dự phòng theo số xu nếu khách tặng món quà chưa có trong `gift_rules`.

## Lưu ý an toàn & giữ máy mát
- Chỉ dùng **Wi-Fi** ổn định khi live (tránh 4G dễ nóng máy).
- Giảm độ sáng màn hình vừa phải, đóng app nền không cần thiết.
- **Không bao giờ** nhập mật khẩu/cookie TikTok vào bên thứ ba. Bridge này chỉ đọc sự kiện công khai qua `@username`.
- Bộ đếm chỉ mang tính hiển thị giải trí, **không tự động tắt phòng LIVE** khi về `00:00:00`.
