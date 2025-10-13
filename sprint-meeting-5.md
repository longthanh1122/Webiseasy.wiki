# user story 10
## 1.APi
API (Application Programming Interface) là giao diện lập trình ứng dụng, giúp các hệ thống/phần mềm khác nhau có thể giao tiếp và trao đổi dữ liệu với nhau.
- Phương thức (Method): POST

Dùng để gửi dữ liệu mới lên server.

Thường được dùng để tạo mới một bản ghi trong cơ sở dữ liệu.

- Mục đích

Nhằm thêm dữ liệu mới vào hệ thống, ví dụ: tạo người dùng, thêm sản phẩm, gửi đơn hàng...

 - URL ví dụ

/api/products

Đây là địa chỉ endpoint nơi dữ liệu sẽ được gửi đến.

Thường đi kèm với domain, ví dụ: https://example.com/api/products.

 - Body (Payload)

Chứa dữ liệu cần gửi lên server.

Dạng thường gặp là JSON hoặc form data.