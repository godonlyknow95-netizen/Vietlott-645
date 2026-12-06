# Mega 6/45 – Chọn số thông minh

App web đóng gói thành APK bằng Capacitor, build tự động bằng GitHub Actions.

## Build APK
1. Tạo repo mới trên GitHub, upload toàn bộ nội dung thư mục này (giữ nguyên thư mục `.github`).
2. Vào tab **Actions** → workflow **Build APK** (tự chạy khi push, hoặc bấm *Run workflow*).
3. Chạy xong, mở lần chạy đó → mục **Artifacts** → tải `mega645-apk` (giải nén ra `app-debug.apk`).
4. Cài vào điện thoại Android (cho phép cài từ nguồn không xác định).

## Thêm dữ liệu lịch sử
Trong app, mục **Dữ liệu lịch sử** → **Chọn file .txt**. Xem `du-lieu-mau.txt` để biết định dạng.
Dữ liệu lưu trên máy; nút "Khôi phục dữ liệu gốc" đưa về bộ dữ liệu ban đầu.
