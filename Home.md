Tài liệu API

Xác thực

Đăng nhập

Endpoint: POST /post-login
Mô tả: Xác thực người dùng.
Dữ liệu gửi:

{
  "email": "user@example.com",
  "password": "password123"
}

Phản hồi:

{
  "message": "Đăng nhập thành công",
  "token": "your_auth_token"
}

Đăng ký

Endpoint: POST /post-registration
Mô tả: Đăng ký người dùng mới.
Dữ liệu gửi:

{
  "name": "John Doe",
  "email": "johndoe@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}

Phản hồi:

{
  "message": "Đăng ký thành công"
}

Đăng xuất

Endpoint: GET /logout
Mô tả: Đăng xuất người dùng hiện tại.

Sản phẩm

Lấy danh sách sản phẩm

Endpoint: GET /products
Mô tả: Lấy danh sách tất cả sản phẩm.

Chi tiết sản phẩm

Endpoint: GET /products/{id}
Mô tả: Lấy thông tin chi tiết của một sản phẩm.

Mua sản phẩm

Endpoint: GET /products/{id}/buy
Mô tả: Mua một sản phẩm cụ thể.

Mua và chuyển hướng đến danh sách sản phẩm

Endpoint: GET /products/{id}/buy-products
Mô tả: Mua một sản phẩm và chuyển hướng đến danh sách sản phẩm.

Xem sản phẩm dưới quyền admin

Endpoint: GET /products/admin
Mô tả: Xem danh sách sản phẩm dành cho admin.

Xem chi tiết sản phẩm nâng cao

Endpoint: GET /products/showdetail2/{id}
Mô tả: Hiển thị chi tiết nâng cao của sản phẩm.

Đơn hàng

Danh sách đơn hàng

Endpoint: GET /orders
Mô tả: Lấy danh sách tất cả đơn hàng.

Tạo đơn hàng

Endpoint: POST /orders
Mô tả: Tạo đơn hàng mới.

Cập nhật đơn hàng

Endpoint: PATCH /orders/{order}
Mô tả: Cập nhật đơn hàng hiện có.

Xóa đơn hàng

Endpoint: DELETE /orders/{id}
Mô tả: Xóa một đơn hàng.

Thanh toán đơn hàng

Endpoint: POST /orders/checkout
Mô tả: Tiến hành thanh toán.

Tìm kiếm đơn hàng

Endpoint: GET /orders/search
Mô tả: Tìm kiếm đơn hàng.

Danh sách đơn hàng của người dùng

Endpoint: GET /listorder
Mô tả: Lấy danh sách đơn hàng của người dùng.

Xem bảng điều khiển

Endpoint: GET /dashboard
Mô tả: Hiển thị bảng điều khiển.

Danh mục

Lấy danh sách danh mục

Endpoint: GET /categories
Mô tả: Lấy tất cả danh mục.

Tạo danh mục

Endpoint: POST /categories
Mô tả: Tạo danh mục mới.

Xem sản phẩm trong danh mục

Endpoint: GET /categories/{categoryId}/showProducts
Mô tả: Hiển thị sản phẩm thuộc danh mục cụ thể.

Tạo sản phẩm trong danh mục

Endpoint: GET /categories/{categoryId}/create/product
Mô tả: Tạo sản phẩm trong danh mục cụ thể.

Lưu sản phẩm vào danh mục

Endpoint: POST /categories/{categoryId}/products
Mô tả: Lưu sản phẩm vào danh mục.

Giao dịch

Xóa giao dịch

Endpoint: DELETE /transactions/{id}
Mô tả: Xóa giao dịch.

Người dùng

Lấy danh sách người dùng

Endpoint: GET /user
Mô tả: Lấy thông tin người dùng.