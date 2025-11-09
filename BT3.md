# BT3: Phân tích Use Case và Mối quan hệ

## Yêu cầu

- Cho 4 Use Case: **Đặt hàng**, **Kiểm tra giỏ hàng**, **Xem danh giá**, **Đề xuất hoá đơn**
- Xác định mối quan hệ giữa các Use Case (association, include hay extend)

## Phân tích các Use Case

### 1. Đặt hàng (Place Order)

- Use case chính của hệ thống
- Cho phép khách hàng thực hiện đặt hàng
- Yêu cầu kiểm tra giỏ hàng trước khi hoàn tất

### 2. Kiểm tra giỏ hàng (Check Cart)

- Use case bắt buộc trong quá trình đặt hàng
- Xác nhận các sản phẩm trong giỏ hàng trước khi thanh toán
- Luôn được thực hiện khi đặt hàng

### 3. Xem danh giá (View Pricing)

- Use case phụ trợ
- Cho phép khách hàng xem giá sản phẩm
- Có thể được thực hiện độc lập hoặc trong quá trình kiểm tra giỏ hàng

### 4. Đề xuất hoá đơn (Generate Invoice)

- Use case mở rộng
- Chỉ được thực hiện khi đặt hàng thành công
- Không phải lúc nào cũng cần thiết (khách hàng có thể không yêu cầu hoá đơn)

## Bảng Mối quan hệ giữa các Use Case

| Use Case A | Use Case B | Mối quan hệ | Giải thích |
|------------|------------|-------------|------------|
| Đặt hàng | Kiểm tra giỏ hàng | `<<include>>` | Khi đặt hàng, hệ thống **bắt buộc phải** kiểm tra giỏ hàng để xác nhận sản phẩm và số lượng. Đây là bước không thể bỏ qua trong quy trình đặt hàng. |
| Kiểm tra giỏ hàng | Xem danh giá | `<<include>>` | Khi kiểm tra giỏ hàng, hệ thống **tự động hiển thị** giá của từng sản phẩm và tổng giá trị đơn hàng. Xem danh giá là một phần không tách rời của việc kiểm tra giỏ hàng. |
| Đặt hàng | Đề xuất hoá đơn | `<<extend>>` | Sau khi đặt hàng thành công, khách hàng **có thể lựa chọn** yêu cầu hệ thống tạo hoá đơn. Đây là chức năng tùy chọn, chỉ xảy ra trong một số trường hợp nhất định. |
| Khách hàng | Đặt hàng | association | Khách hàng là actor chính tương tác với use case Đặt hàng. Đây là mối quan hệ cơ bản giữa actor và use case. |

## Sơ đồ Use Case Diagram

```text
                    ┌──────────────────┐
                    │   Khách hàng     │
                    └────────┬─────────┘
                             │
                             │ (association)
                             │
                             ▼
                    ┌──────────────────┐
                    │   Đặt hàng       │◄────────┐
                    └────────┬─────────┘         │
                             │                    │
                             │ <<include>>        │ <<extend>>
                             │                    │
                             ▼                    │
                    ┌──────────────────┐   ┌─────┴──────────┐
                    │ Kiểm tra giỏ hàng│   │ Đề xuất hoá đơn│
                    └────────┬─────────┘   └────────────────┘
                             │
                             │ <<include>>
                             │
                             ▼
                    ┌──────────────────┐
                    │  Xem danh giá    │
                    └──────────────────┘
```

## Giải thích chi tiết các mối quan hệ

### `<<include>>` (Bao gồm - Quan hệ bắt buộc)

- **Đặt hàng —`<<include>>`→ Kiểm tra giỏ hàng**: Không thể đặt hàng nếu không kiểm tra giỏ hàng trước
- **Kiểm tra giỏ hàng —`<<include>>`→ Xem danh giá**: Khi kiểm tra giỏ hàng, việc hiển thị giá là bắt buộc

### `<<extend>>` (Mở rộng - Quan hệ tùy chọn)

- **Đặt hàng ←`<<extend>>`— Đề xuất hoá đơn**: Chỉ khi khách hàng yêu cầu hoặc đáp ứng điều kiện nào đó, hệ thống mới tạo hoá đơn

### Association (Liên kết)

- **Khách hàng → Đặt hàng**: Mối quan hệ cơ bản giữa actor và use case, thể hiện khách hàng có thể thực hiện chức năng đặt hàng

## Kết luận

Các mối quan hệ giữa các use case được xác định dựa trên:

- **`<<include>>`**: Sử dụng khi chức năng B là một phần bắt buộc của chức năng A
- **`<<extend>>`**: Sử dụng khi chức năng B là phần mở rộng tùy chọn của chức năng A
- **association**: Sử dụng để thể hiện mối quan hệ giữa actor và use case
