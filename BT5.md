# BT5: Phân tích App Giao Đồ Ăn Online

## Tình huống

Xây dựng app giao đồ ăn online (ví dụ: Grab Food, ShopeeFood, Baemin, GoFood)

## 1. Danh sách Actor có liên quan

### Actor chính (Primary Actors)

1. **Khách hàng** - Người đặt đồ ăn
2. **Nhà hàng/Quán ăn** - Người bán đồ ăn
3. **Tài xế giao hàng (Shipper)** - Người vận chuyển đồ ăn

### Actor phụ (Secondary Actors)

1. **Hệ thống thanh toán** - Xử lý giao dịch thanh toán
2. **Hệ thống định vị (GPS)** - Cung cấp thông tin vị trí và chỉ đường
3. **Quản trị viên hệ thống (Admin)** - Quản lý và điều hành hệ thống

## 2. Phân loại Actor

| STT | Actor | Loại | Lý do phân loại |
|-----|-------|------|-----------------|
| 1 | Khách hàng | Primary | Người dùng chính, trực tiếp tương tác với hệ thống để đặt đồ ăn và sử dụng dịch vụ |
| 2 | Nhà hàng/Quán ăn | Primary | Đối tác chính cung cấp sản phẩm, quản lý menu và nhận đơn hàng |
| 3 | Tài xế giao hàng | Primary | Người thực hiện dịch vụ giao hàng, tương tác trực tiếp với quy trình vận chuyển |
| 4 | Hệ thống thanh toán | Secondary | Hệ thống hỗ trợ, không tương tác trực tiếp mà cung cấp dịch vụ xử lý thanh toán |
| 5 | Hệ thống định vị GPS | Secondary | Hệ thống hỗ trợ, cung cấp dữ liệu vị trí và định tuyến |
| 6 | Quản trị viên | Secondary | Người quản lý hệ thống, không tham gia trực tiếp vào quy trình giao dịch chính |

## 3. Bảng Actor / Loại / Use Case phục vụ

### Khách hàng (Primary Actor)

- Tìm kiếm nhà hàng/món ăn
- Đặt đồ ăn
- Thanh toán đơn hàng
- Theo dõi đơn hàng
- Đánh giá nhà hàng/tài xế
- Quản lý địa chỉ giao hàng
- Xem lịch sử đơn hàng
- Áp dụng mã giảm giá

### Nhà hàng/Quán ăn (Primary Actor)

- Đăng ký/Đăng nhập tài khoản
- Quản lý thực đơn (thêm/sửa/xóa món)
- Nhận đơn hàng
- Xác nhận/Từ chối đơn hàng
- Cập nhật trạng thái món ăn
- Xem báo cáo doanh thu
- Quản lý thời gian mở cửa

### Tài xế giao hàng (Primary Actor)

- Đăng ký/Đăng nhập tài khoản
- Nhận đơn giao hàng
- Cập nhật trạng thái giao hàng
- Xác nhận lấy hàng
- Xác nhận giao hàng thành công
- Xem lịch sử giao hàng
- Bật/Tắt chế độ sẵn sàng

### Hệ thống thanh toán (Secondary Actor)

- Xử lý thanh toán online
- Xác thực giao dịch
- Hoàn tiền
- Gửi thông báo thanh toán

### Hệ thống định vị GPS (Secondary Actor)

- Cung cấp vị trí thời gian thực
- Tính toán khoảng cách và phí ship
- Đề xuất tuyến đường tối ưu
- Theo dõi vị trí tài xế

### Quản trị viên (Secondary Actor)

- Quản lý tài khoản người dùng
- Xử lý khiếu nại/tranh chấp
- Quản lý khuyến mãi
- Xem báo cáo thống kê hệ thống
- Kiểm duyệt nhà hàng mới

## 4. Chi tiết 4 Use Case chính

### Use Case 1: Đặt đồ ăn

- **Actor chính**: Khách hàng
- **Mô tả**: Khách hàng chọn nhà hàng, chọn món ăn, thêm vào giỏ hàng và đặt đơn
- **Luồng chính**:
  1. Khách hàng tìm kiếm và chọn nhà hàng
  2. Khách hàng xem thực đơn và chọn món ăn
  3. Khách hàng thêm món vào giỏ hàng
  4. Khách hàng xác nhận địa chỉ giao hàng
  5. Hệ thống tính phí ship (sử dụng GPS)
  6. Khách hàng chọn phương thức thanh toán
  7. Khách hàng xác nhận đặt hàng
  8. Hệ thống gửi đơn hàng đến nhà hàng

### Use Case 2: Nhận và xử lý đơn hàng

- **Actor chính**: Nhà hàng/Quán ăn
- **Mô tả**: Nhà hàng nhận thông báo đơn hàng mới và xử lý
- **Luồng chính**:
  1. Hệ thống gửi thông báo đơn hàng mới
  2. Nhà hàng xem chi tiết đơn hàng
  3. Nhà hàng xác nhận nhận đơn
  4. Nhà hàng chuẩn bị món ăn
  5. Nhà hàng cập nhật trạng thái "Đã hoàn thành"
  6. Hệ thống tìm tài xế giao hàng

### Use Case 3: Giao hàng

- **Actor chính**: Tài xế giao hàng
- **Mô tả**: Tài xế nhận đơn, lấy hàng và giao đến khách hàng
- **Luồng chính**:
  1. Hệ thống đề xuất đơn hàng cho tài xế
  2. Tài xế chấp nhận đơn hàng
  3. Hệ thống định vị chỉ đường đến nhà hàng
  4. Tài xế đến nhà hàng và xác nhận lấy hàng
  5. Hệ thống định vị chỉ đường đến khách hàng
  6. Tài xế giao hàng và xác nhận hoàn thành
  7. Hệ thống cập nhật trạng thái đơn hàng

### Use Case 4: Thanh toán đơn hàng

- **Actor chính**: Khách hàng
- **Actor phụ**: Hệ thống thanh toán
- **Mô tả**: Khách hàng thanh toán cho đơn hàng
- **Luồng chính**:
  1. Khách hàng chọn phương thức thanh toán (tiền mặt/online)
  2. Nếu thanh toán online:
     - Hệ thống chuyển đến cổng thanh toán
     - Hệ thống thanh toán xử lý giao dịch
     - Hệ thống thanh toán xác nhận kết quả
  3. Hệ thống cập nhật trạng thái thanh toán
  4. Hệ thống gửi thông báo xác nhận

## 5. Sơ đồ Use Case tổng quan

```text
┌─────────────┐                                           ┌──────────────────┐
│  Khách hàng │                                           │   Nhà hàng       │
└──────┬──────┘                                           └────────┬─────────┘
       │                                                            │
       │ Đặt đồ ăn                                                 │ Nhận đơn hàng
       │ Thanh toán                    ┌──────────────────┐       │ Quản lý thực đơn
       │ Theo dõi đơn hàng             │                  │       │ Cập nhật trạng thái
       │ Đánh giá                      │   Hệ thống App   │       │
       └──────────────────────────────►│   Giao đồ ăn     │◄──────┘
                                       │                  │
       ┌──────────────────────────────►│                  │◄──────┐
       │ Nhận đơn giao hàng            └────────┬─────────┘       │
       │ Cập nhật trạng thái                    │                 │
       │ Xác nhận giao hàng                     │                 │
       │                                        │                 │
┌──────┴──────┐                                │          ┌──────┴─────────┐
│  Tài xế     │                                │          │ Quản trị viên  │
│  giao hàng  │                                │          └────────────────┘
└─────────────┘                                │
                                               │
                           ┌───────────────────┼───────────────────┐
                           │                   │                   │
                    ┌──────▼─────┐      ┌─────▼──────┐    ┌──────▼──────┐
                    │ Hệ thống   │      │ Hệ thống   │    │ Hệ thống    │
                    │ thanh toán │      │ định vị GPS│    │ thông báo   │
                    └────────────┘      └────────────┘    └─────────────┘
                    (Secondary)         (Secondary)        (Secondary)
```

## 6. Kết luận

Hệ thống app giao đồ ăn online có:

- **3 Primary Actors**: Trực tiếp tương tác và tạo ra giá trị chính của hệ thống
- **3 Secondary Actors**: Hỗ trợ hoạt động của hệ thống
- Mỗi actor có các use case riêng phục vụ nhu cầu và vai trò của họ trong hệ thống
- Các use case có mối quan hệ chặt chẽ với nhau tạo thành quy trình nghiệp vụ hoàn chỉnh
