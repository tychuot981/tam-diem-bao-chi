# TÂM ĐIỂM — Ứng Dụng Tổng Hợp Báo Chí Chính Thống Việt Nam (Android APK)

## 1. Cấu trúc gói mã nguồn
- `www/index.html`: Mã nguồn ứng dụng hoàn chỉnh (16 cơ quan báo chí chính thống Việt Nam, tự động cập nhật mỗi 5 phút, tự động loại bỏ tin cũ quá 3 ngày, mở trực tiếp trang báo gốc, lưu bài & ghi chú offline).
- `package.json` & `capacitor.config.json`: Cấu hình đóng gói ứng dụng Android chuẩn Capacitor.
- `.github/workflows/build-apk.yml`: Kịch bản tự động biên dịch file `.apk` trên GitHub Actions.

## 2. Cách tạo file `.apk` tự động trên GitHub (Không cần cài Android Studio)
1. Giải nén file ZIP này.
2. Tạo một kho (Repository) mới trên GitHub và tải toàn bộ các tệp/thư mục bên trong lên nhánh `main` (đảm bảo giữ nguyên thư mục `.github/workflows/build-apk.yml` và `www/index.html`).
3. Vào tab **Actions** trên kho GitHub → chọn workflow **Build Android Release APK** (nếu chưa tự chạy thì bấm **Run workflow**).
4. Chờ khoảng 3–4 phút cho đến khi hiện dấu tích xanh, kéo xuống mục **Artifacts** và tải về **`TamDiem-BaoChi-APK`**, giải nén lấy file `app-debug.apk` cài trực tiếp lên điện thoại Android.
