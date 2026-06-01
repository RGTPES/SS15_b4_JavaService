# Quản lý người dùng thư viện với CustomUserDetailsService và PasswordEncoder

## Phần 1: Phân tích logic

Trong Spring Security, `UserDetailsService` là thành phần dùng để lấy thông tin người dùng khi đăng nhập. Khi người dùng nhập `username` và `password`, Spring Security sẽ gọi hàm `loadUserByUsername()` để tìm user trong database. Kết quả trả về thường gồm username, mật khẩu đã mã hóa và danh sách quyền như `USER`, `LIBRARIAN`, `ADMIN`.

Với hệ thống thư viện số EduLibrary, việc xây dựng `CustomUserDetailsService` là cần thiết vì dữ liệu người dùng không nên bị cấu hình cứng trong code. Khi lấy user trực tiếp từ database, hệ thống có thể thêm, sửa, khóa hoặc phân quyền người dùng linh hoạt hơn mà không cần sửa lại chương trình.

`PasswordEncoder` là thành phần dùng để xử lý mật khẩu an toàn. Khi đăng ký hoặc tạo tài khoản, mật khẩu gốc sẽ được mã hóa trước khi lưu vào database. Khi đăng nhập, Spring Security không giải mã mật khẩu mà sẽ dùng `PasswordEncoder.matches()` để so sánh mật khẩu người dùng nhập với chuỗi hash đang lưu.

Việc lưu mật khẩu dạng plain text là rất nguy hiểm. Nếu database bị lộ, toàn bộ mật khẩu thật của người dùng sẽ bị lấy trực tiếp. Kẻ tấn công có thể dùng các mật khẩu đó để đăng nhập vào hệ thống hoặc thử trên các dịch vụ khác nếu người dùng dùng lại mật khẩu.

`NoOpPasswordEncoder` cũng không an toàn vì nó gần như không mã hóa mật khẩu. Nó chỉ phù hợp cho ví dụ học tập rất đơn giản, không nên dùng trong ứng dụng thật. Ngay cả khi database được bảo vệ bằng firewall, phân quyền hoặc mạng nội bộ, vẫn có rủi ro từ lỗi cấu hình, backup bị lộ, nhân viên nội bộ, SQL injection hoặc tài khoản quản trị bị chiếm quyền.

`BCryptPasswordEncoder` được khuyến nghị vì BCrypt là thuật toán hash mật khẩu hiện đại và có salt tự động. Mỗi lần mã hóa cùng một mật khẩu có thể tạo ra chuỗi hash khác nhau, làm cho việc dò mật khẩu khó hơn. BCrypt cũng có cơ chế tăng độ phức tạp tính toán, giúp chống lại tấn công brute force tốt hơn khi phần cứng ngày càng mạnh.

## Phần 2: Thực thi - Sơ đồ luồng xác thực

Hệ thống nên bỏ cấu hình user cứng trong bộ nhớ và thay bằng luồng xác thực dựa trên database. Các thành phần chính gồm: form đăng nhập, Spring Security Filter, AuthenticationManager, DaoAuthenticationProvider, CustomUserDetailsService, UserRepository, database users/roles và BCryptPasswordEncoder.

```mermaid
graph TD
    A["Người dùng gửi username/password"] --> B["Login Form"]
    B --> C["Spring Security Filter"]
    C --> D["AuthenticationManager"]
    D --> E["DaoAuthenticationProvider"]

    E --> F["CustomUserDetailsService"]
    F --> G["UserRepository"]
    G --> H["Database: users, roles"]
    H --> G
    G --> F
    F --> I["UserDetails: username, password hash, authorities"]

    I --> E
    E --> J["BCryptPasswordEncoder.matches()"]
    J --> K{"Mật khẩu hợp lệ?"}

    K -->|Không| L["Đăng nhập thất bại"]
    K -->|Có| M["Tạo Authentication"]
    M --> N["Lưu vào SecurityContext"]
    N --> O["Cho phép truy cập theo role"]
```

Luồng hoạt động cơ bản là: người dùng gửi thông tin đăng nhập, Spring Security nhận request và chuyển cho `AuthenticationManager`. Sau đó `DaoAuthenticationProvider` gọi `CustomUserDetailsService` để lấy user từ database. Nếu user tồn tại, hệ thống lấy mật khẩu hash và danh sách role của user, rồi dùng `BCryptPasswordEncoder` để kiểm tra mật khẩu. Nếu đúng, Spring Security tạo đối tượng xác thực và lưu vào `SecurityContext`. Từ đó hệ thống có thể phân quyền truy cập theo vai trò như `USER`, `LIBRARIAN` hoặc `ADMIN`.

Kết luận, giải pháp này giúp hệ thống quản lý người dùng linh hoạt hơn, an toàn hơn và phù hợp với ứng dụng web thực tế. Việc dùng `CustomUserDetailsService` giúp lấy dữ liệu thật từ database, còn `BCryptPasswordEncoder` giúp bảo vệ mật khẩu người dùng ngay cả khi có sự cố rò rỉ dữ liệu.
