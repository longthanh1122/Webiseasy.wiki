## User Story 2

## 1.6 Giới thiệu Laravel

Laravel là một trong những framework PHP phổ biến nhất hiện nay, được phát triển theo mô hình MVC (Model – View – Controller). Laravel mang đến một cách tiếp cận đơn giản và dễ dàng để xây dựng các ứng dụng web phức tạp.

### Ưu điểm nổi bật:

-Cú pháp rõ ràng, dễ đọc, dễ bảo trì: Laravel sử dụng cú pháp gần gũi với ngôn ngữ PHP thông thường, giúp các lập trình viên dễ dàng làm quen và duy trì mã nguồn.

-Tích hợp sẵn các tính năng quan trọng: Laravel cung cấp các tính năng tích hợp mạnh mẽ như Authentication (Xác thực người dùng), Routing (Định tuyến), Eloquent ORM (Object Relational Mapping), Migration (Di chuyển cơ sở dữ liệu), Middleware (Lớp xử lý trung gian).

-Hệ sinh thái phong phú: Laravel có một hệ sinh thái lớn bao gồm các công cụ như Laravel Forge (quản lý server), Nova (quản lý admin panel), và Vapor (hệ thống hosting cho Laravel).

-Cộng đồng lớn và tài liệu phong phú: Với cộng đồng lớn và nhiều tài liệu sẵn có, Laravel giúp lập trình viên có thể dễ dàng tìm kiếm sự hỗ trợ khi gặp khó khăn.

-Nhiều gói mở rộng: Laravel hỗ trợ nhiều gói mở rộng để dễ dàng mở rộng và tối ưu hóa ứng dụng, tiết kiệm thời gian và công sức phát triển.

Ứng dụng trong các dự án:
-Trong các dự án thương mại điện tử, Laravel được sử dụng để xây dựng hệ thống quản lý người dùng, sản phẩm, giỏ hàng và đơn hàng một cách có tổ chức và dễ dàng mở rộng.

## User Story 3

## 1.7 Cài đặt môi trường phát triển Laravel
Yêu cầu hệ thống:

-PHP: Phiên bản 8.0 trở lên.

-Composer: Công cụ quản lý thư viện PHP.

-Cơ sở dữ liệu: MySQL hoặc PostgreSQL.

-Web server: Apache hoặc Nginx.

**Các bước cài đặt:**

-Cài Composer:

-Truy cập vào getcomposer.org để tải và cài đặt Composer.

**Tạo dự án Laravel mới:**

Mở terminal và chạy lệnh sau để tạo một dự án Laravel mới:
<pre>
composer create-project laravel/laravel ecommerce

</pre>
Chạy server phát triển:

Di chuyển vào thư mục dự án và chạy server phát triển:
<pre>
cd ecommerce
php artisan serve
</pre>

Cấu hình kết nối database:

Mở file .env trong thư mục gốc của dự án và cấu hình kết nối cơ sở dữ liệu:
<pre>
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce
DB_USERNAME=root
DB_PASSWORD=
</pre>

Sau khi hoàn thành các bước trên, bạn có thể truy cập ứng dụng Laravel của mình qua địa chỉ http://127.0.0.1:8000.

## User Story 4

## 1.8 Cấu trúc code Laravel

Cấu trúc thư mục của một ứng dụng Laravel được tổ chức một cách khoa học và dễ hiểu. Dưới đây là một ví dụ về cấu trúc thư mục trong dự án Laravel:
<pre>
ecommerce/
│
├── app/             
│   ├── Http/           # Controllers, Middleware
│   └── Models/         # Các model đại diện cho bảng trong DB
│
├── bootstrap/          # Khởi động framework
├── config/             # Các file cấu hình
├── database/           # Migration, Seeder, Factory
├── public/             # index.php và tài nguyên tĩnh (ảnh, CSS, JS)
├── resources/          
│   ├── views/          # Blade templates
│   └── js, css         # File frontend chưa build
├── routes/             # web.php, api.php định nghĩa route
├── storage/            # Log, cache, file upload
├── tests/              # Unit test
└── vendor/             # Thư viện cài bằng Composer

</pre>