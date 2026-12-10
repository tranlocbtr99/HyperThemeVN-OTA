# Hyper Theme VN — Kho Theme Việt Hóa & Tương Thích HyperOS 1/2/3/4

> **Tác giả:** Trần Minh Lộc (LTM) • **Bản quyền:** © 2026 Hyper Theme VN.  
> Kho lưu trữ phát hành chính thức & cập nhật OTA công khai cho ứng dụng **Hyper Theme VN**. *(Toàn bộ mã nguồn ứng dụng được bảo mật tại repo riêng tư).*

---

## Tải về phiên bản mới nhất (`v1.0.1-HyperOS`)

- **Tải trực tiếp APK (`~28 MB`, đã ký chuẩn Release)**:  
  👉 [HyperThemeVN-v1.0.1.apk](https://github.com/tranlocbtr99/HyperThemeVN-OTA/releases/download/v1.0.1/HyperThemeVN-v1.0.1.apk)
- **Thư mục kho 14 file `.mtz` Việt hóa 100% (Google Drive)**:  
  👉 [HyperThemeVN_Themes](https://drive.google.com/drive/folders/1c_GQq9V3_y9bOYg5ZuZOca-i0deP6zlD)

---

## Giới thiệu chi tiết

**Hyper Theme VN** là ứng dụng hỗ trợ cài đặt, quản lý và bảo vệ gói giao diện (`.mtz`) dành riêng cho thiết bị **Xiaomi / Redmi / POCO** chạy **HyperOS 1, 2, 3, 4** (hỗ trợ cả ROM Nội địa Trung Quốc lẫn ROM Quốc tế) **không cần Root** thông qua **Shizuku (UID 2000)**.

### Tính năng nổi bật
1. **Việt hóa 100% toàn hệ thống**:
   - Phủ tiếng Việt đầy đủ cho **29 gói hệ thống**: Cài đặt (`com.android.settings`), Tùy chọn nhà phát triển, Trung tâm điều khiển, Thanh trạng thái, Màn hình khóa, Taplus (`com.miui.contentextension`), Bảo mật, Chủ đề...
   - Hỗ trợ đầy đủ cả **Chế độ Sáng** lẫn **Chế độ Tối (Dark Mode)**.
2. **Tương thích sâu HyperOS 1 / 2 / 3 / 4**:
   - Chuẩn hóa `uiVersion = 17`, `miuiAdapterVersion = 3.3`, đồng bộ cả Launcher nội địa & Quốc tế (`com.miui.home` & `com.mi.android.globallauncher`).
   - Sửa lỗi crash SystemUI khi cắm sạc (`%s`), bảo toàn Đảo thông minh (Dynamic Island), chuyển nền ô Wi-Fi/4G sang chuẩn 9-patch viên thuốc iOS, chuẩn hóa giao diện tùy chỉnh màn hình khóa.
3. **Bảo vệ chống reset theme bất tử**:
   - Tự động chặn tác vụ kiểm tra dùng thử (`job 32/64/128`), khóa chạy nền `com.android.thememanager`, duy trì dịch vụ bảo vệ sống sót ngay cả khi xóa đa nhiệm.
   - Cơ chế **Nạp ngầm Cài đặt (`pre-warm`)** qua Shizuku giúp mở mục Cài đặt gần như tức thì (~0.2s) mà vẫn giữ nguyên 100% tiếng Việt.
4. **Cộng đồng, Dùng thử & Báo lỗi trực tiếp**:
   - Tài khoản cá nhân (khôi phục mật khẩu dễ dàng qua **PIN 6 số / Gmail / SĐT**), điểm danh hằng ngày đóng góp tiến trình cộng đồng & bảng xếp hạng.
   - Cho phép **Dùng thử 30 phút nhiều lần** đối với các theme chưa mở khóa, hoặc kích hoạt Key VIP / ủng hộ tác giả.
   - Gửi **Báo lỗi trực tiếp kèm ảnh chụp màn hình** cho từng theme và theo dõi xác nhận từ quản trị viên.
   - Cập nhật ứng dụng trực tiếp qua **OTA** có kiểm tra chữ ký `SHA-256`.

---

## Yêu cầu thiết bị
- Thiết bị Xiaomi / Redmi / POCO chạy **Android 10+ (HyperOS 1 / 2 / 3 / 4 / MIUI)**.
- Đã cài đặt và kích hoạt **Shizuku** (qua Gỡ lỗi không dây hoặc ADB).

---

## Công bố bản quyền tác giả & Miễn trừ trách nhiệm

1. **Bản quyền tác giả**:
   - Toàn bộ mã nguồn ứng dụng, thiết kế giao diện Liquid Glass, bộ gói Việt hóa hệ thống (`vi_ui_pack`) và quy trình đóng gói tương thích thuộc bản quyền của **Trần Minh Lộc (LTM) — Hyper Theme VN © 2026**.
   - Nghiêm cấm mọi hành vi sao chép, chỉnh sửa APK, xóa thông tin tác giả, bẻ khóa hệ thống hoặc phân phối lại với mục đích thương mại trái phép khi chưa có sự đồng ý của tác giả.
   - Quyền sở hữu gốc đối với từng bộ theme, biểu tượng (icon) và hình nền thuộc về các tác giả / nhà thiết kế tương ứng; bản Việt hóa chỉ nhằm phục vụ trải nghiệm ngôn ngữ và tương thích cho cộng đồng người dùng Việt Nam.
   - Nếu bạn là tác giả gốc của tài nguyên và có yêu cầu ghi nhận bổ sung hoặc gỡ bỏ, vui lòng liên hệ trực tiếp quản trị viên.

2. **Tuyên bố quyền sử dụng**:
   - **Shizuku (UID 2000)**: Chỉ dùng để nạp tệp `.mtz` vào thư mục Chủ đề Xiaomi, hủy tác vụ kiểm tra dùng thử và nạp ngầm Cài đặt.
   - **Dịch vụ nền & Thông báo**: Duy trì lớp bảo vệ chống reset theme.
   - **Internet & Thư viện ảnh**: Tải kho theme, đồng bộ tài khoản/OTA và đính kèm ảnh chụp màn hình khi bạn chủ động gửi báo lỗi theme.

3. **Miễn trừ trách nhiệm**:
   - **Hyper Theme VN** là dự án độc lập, không liên kết hoặc đại diện cho Xiaomi / MIUI / HyperOS.
   - Người dùng tự chịu trách nhiệm khi lựa chọn và áp dụng các gói giao diện lên thiết bị của mình. Trong mọi trường hợp, bạn luôn có thể khôi phục về theme mặc định trong ứng dụng Chủ đề Xiaomi.
