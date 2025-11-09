# Use Case: Đăng nhập hệ thống

## Actor

- Người dùng
- Hệ thống

## Mục tiêu

Người dùng đăng nhập vào hệ thống để truy cập và sử dụng các chức năng được phân quyền (như quản lý, mua hàng, hoặc xem nội dung cá nhân).

## Luồng chính

1. Người dùng mở giao diện đăng nhập.
2. Người dùng nhập tên đăng nhập và mật khẩu.
3. Hệ thống tiếp nhận thông tin và kiểm tra tính hợp lệ.
4. Nếu thông tin chính xác, hệ thống xác thực và chuyển người dùng đến trang chủ hoặc bảng điều khiển tương ứng.
5. Hệ thống hiển thị thông báo đăng nhập thành công.

## Luồng lỗi

- **Sai tên đăng nhập hoặc mật khẩu:** Hệ thống hiển thị thông báo “Tên đăng nhập hoặc mật khẩu không đúng”, yêu cầu nhập lại.
- **Tài khoản bị khóa:** Hệ thống thông báo “Tài khoản đã bị khóa, vui lòng liên hệ quản trị viên.”
- **Kết nối lỗi:** Nếu hệ thống không thể kiểm tra thông tin (mất mạng, lỗi server), hiển thị “Không thể kết nối đến hệ thống, vui lòng thử lại sau.”
