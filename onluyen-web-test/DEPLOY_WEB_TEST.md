# Hướng dẫn đẩy OnLuyen Studio lên Web Test

Thư mục này chứa phiên bản đã chuyển đổi từ `auto onluyen 2.0 - Copy - Copy - Copy.py` để chạy dưới dạng **Web App / Cloud Test**:
- Tự nhận biến môi trường `PORT`, `HOST=0.0.0.0`, `WEB_MODE=1`, `ONLUYEN_DATA_DIR`.
- Tự nhận Reverse Proxy HTTPS (`X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Forwarded-For`) và cung cấp `/healthz`.
- Mỗi trình duyệt máy tính truy cập web nhận `X-Device-Id` riêng (`PC-...` lưu trong `localStorage`) để kiểm thử khóa 1 thiết bị & chuyển thiết bị ngay trên web; điện thoại vẫn bị chặn kích hoạt/vào web theo cấu hình.
- Hỗ trợ Chromium headless trên Linux/Docker (`CHROME_BIN=/usr/bin/chromium`, `--headless=new`, `--no-sandbox`).

## Cách 1: Chạy chế độ Web Test ngay trên máy (hoặc kèm Cloudflare Tunnel / ngrok)
```powershell
$env:WEB_MODE="1"
$env:PORT="8765"
python "c:\Users\111\Documents\onluyen-web-test\app.py"
```
Truy cập: `http://127.0.0.1:8765/`

## Cách 2: Đẩy lên Render / Railway / Fly.io (Free Test)
1. Upload cả thư mục `c:\Users\111\Documents\onluyen-web-test\` lên một Git repo mới (GitHub) hoặc deploy trực tiếp bằng Docker / Railway.
2. Trên **Render**: chọn **New -> Blueprint** (dùng sẵn `render.yaml`) hoặc **Web Service** với Start Command `python app.py` và Health Check `/healthz`.
3. Trên **Railway / Koyeb / Fly.io**: dùng sẵn `Dockerfile` (có cài sẵn `chromium`) hoặc `Procfile`.
4. Nếu có tên miền test riêng, có thể đặt biến môi trường `PUBLIC_URL=https://ten-mien-cua-ban` (hoặc để server tự nhận qua header `Host` / `X-Forwarded-Host`).

## Tài khoản quản trị mặc định
- Tên đăng nhập: `admin`
- Mật khẩu: `Hoang123!!!`
