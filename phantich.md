# Phân tích

Khi project chưa tích hợp Spring Security, request đến `/products` được Spring MVC chuyển trực tiếp vào `ProductController` và trả về danh sách sản phẩm. Không có filter bảo mật nào đứng trước controller để kiểm tra danh tính người dùng.

Nguyên nhân gốc rễ là project thiếu dependency `spring-boot-starter-security` và chưa có cấu hình xác thực. Vì vậy Spring Boot không tự tạo security filter chain, mọi endpoint mặc định được truy cập công khai. Sau khi thêm Spring Security và cấu hình rule, `/` được phép truy cập tự do, còn `/products` và các endpoint khác chỉ truy cập được khi đăng nhập bằng tài khoản hợp lệ.
