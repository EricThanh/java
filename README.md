# ⚽ Hệ thống quản lý sân bóng đá

Ứng dụng desktop quản lý sân bóng đá, xây dựng cho đồ án môn **IS210**.

## Giới thiệu

Ứng dụng giúp chủ sân quản lý sân, khách hàng, nhân viên, đặt sân và thanh toán. Giao diện viết bằng JavaFX, dữ liệu lưu trên Oracle Database.

## Chức năng chính

- Đăng nhập, đăng ký tài khoản
- Dashboard tổng quan
- Quản lý sân bóng
- Quản lý nhân viên (mã nhân viên tự sinh theo dạng NVx)
- Quản lý khách hàng
- Quản lý đặt sân, thanh toán và hóa đơn

## Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ | Java |
| Giao diện | JavaFX, CSS |
| Cơ sở dữ liệu | Oracle Database, PL/SQL |
| Quản lý mã nguồn | Git, GitHub |



## Cài đặt và chạy

### 1. Yêu cầu
- JDK 17 trở lên
- JavaFX SDK
- Oracle Database
- IDE: IntelliJ IDEA hoặc Eclipse

### 2. Tải mã nguồn
```bash
git clone https://github.com/EricThanh/java.git
cd java
```

### 3. Cài đặt cơ sở dữ liệu
1. Mở Oracle SQL Developer và kết nối vào database.
2. Chạy file SQL của dự án để tạo bảng, trigger, procedure và function.

### 4. Cấu hình kết nối
Sửa thông tin kết nối Oracle (URL, user, password) trong class kết nối database của dự án.

### 5. Chạy ứng dụng
Mở project bằng IDE, cấu hình JavaFX SDK, rồi chạy class `Main` của ứng dụng.

## Giao diện

- Sidebar màu xanh đậm `#0f4c3a`, điểm nhấn màu xanh lá
- Các trang: Dashboard, Sân bóng, Nhân viên, Khách hàng, Đặt sân

