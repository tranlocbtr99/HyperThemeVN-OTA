# HyperThemeVN-OTA (Public OTA Repository)

Kho lưu trữ **công khai** chỉ dùng để phát hành bản cập nhật OTA (`ota.json` và GitHub Releases APK) cho ứng dụng **Hyper Theme VN**.
Toàn bộ mã nguồn ứng dụng được giữ riêng tư tại repo Private.

## Quy trình phát hành bản cập nhật mới
1. Build APK release từ repo riêng tư (`./gradlew assembleRelease`).
2. Tính `sha256sum app-release.apk`.
3. Tạo GitHub Release mới trên repo công khai này (ví dụ tag `v1.0.1`) và đính kèm `HyperThemeVN-v1.0.1.apk`.
4. Cập nhật `versionCode`, `versionName`, `apkUrl`, `sha256`, `changelog` vào `ota.json` và push lên nhánh `main`.
