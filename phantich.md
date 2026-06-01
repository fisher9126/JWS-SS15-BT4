1. Vai trò của UserDetailsService trong Spring Security

UserDetailsService là thành phần chịu trách nhiệm lấy thông tin người dùng từ nguồn dữ liệu (Database, LDAP, API,...).

Spring Security không biết người dùng được lưu ở đâu. Khi có yêu cầu đăng nhập, nó sẽ gọi:

loadUserByUsername(String username)

để lấy thông tin:

Username
Password đã mã hóa
Danh sách quyền (Authorities/Roles)
Trạng thái tài khoản

Ví dụ:

@Service
public class CustomUserDetailsService
implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(
            String username
    ) throws UsernameNotFoundException {

        User user = userRepository
                .findByUsername(username)
                .orElseThrow(() ->
                    new UsernameNotFoundException(
                        "User not found"));

        return org.springframework.security.core.userdetails.User
                .builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRoles().split(","))
                .build();
    }
}

Vai trò chính:

Tìm người dùng trong database.
Chuyển dữ liệu thành đối tượng UserDetails.
Cung cấp thông tin cho Spring Security xác thực.
2. Vai trò của PasswordEncoder

PasswordEncoder chịu trách nhiệm:

Khi đăng ký

Mã hóa mật khẩu trước khi lưu:

String hash =
passwordEncoder.encode("123456");

Database:

$2a$10$NhNfPn8V7Vj....
Khi đăng nhập

Người dùng nhập:

123456

Spring Security thực hiện:

passwordEncoder.matches(
"123456",
"$2a$10$NhNfPn8V7Vj..."
);

Nếu khớp:

Authentication Success

Nếu không khớp:

Bad Credentials
3. Tại sao lưu mật khẩu dạng Plain Text rất nguy hiểm?

Ví dụ database:

username	password
admin	123456
huy	qwerty
librarian	password

Nếu hacker truy cập được database:

SELECT * FROM users;

họ sẽ thấy toàn bộ mật khẩu thật.

Hậu quả:

Chiếm đoạt tài khoản.
Đăng nhập trái phép.
Truy cập dữ liệu người dùng.
Leo thang đặc quyền.
Tấn công các hệ thống khác do người dùng thường dùng lại mật khẩu.

Ngay cả khi:

Firewall mạnh.
VPN an toàn.
Database đặt trong mạng nội bộ.

thì vẫn tồn tại rủi ro:

SQL Injection.
Rò rỉ bản sao lưu (backup).
Nhân viên nội bộ truy cập trái phép.
Malware trên server.

Vì vậy không bao giờ được lưu mật khẩu dạng Plain Text.

4. Tại sao NoOpPasswordEncoder nguy hiểm?

Ví dụ:

@Bean
public PasswordEncoder passwordEncoder() {
return NoOpPasswordEncoder.getInstance();
}

Khi đó:

123456

được lưu nguyên vẹn:

123456

Không có:

Hashing
Salting
Bảo vệ mật khẩu

Nó chỉ phù hợp cho:

Demo
Thử nghiệm nhanh
Môi trường học tập

Không được dùng trong môi trường thực tế.

5. Tại sao BCryptPasswordEncoder được khuyến nghị?
   Một chiều (One-way Hash)

Không thể giải mã ngược:

123456

→

$2a$10$7zE1W....

Không thể khôi phục lại mật khẩu gốc.

Tự động Salt

Hai người cùng dùng mật khẩu:

123456

Kết quả:

User A:
$2a$10$ABC...

User B:
$2a$10$XYZ...

Hash khác nhau hoàn toàn.

Ngăn chặn:

Rainbow Table Attack
Dictionary Attack
Chậm có chủ đích

BCrypt được thiết kế để tốn tài nguyên tính toán.

Ví dụ:

new BCryptPasswordEncoder(12)

Mỗi lần hash cần nhiều phép tính.

Điều này khiến việc brute-force hàng triệu mật khẩu trở nên cực kỳ khó khăn.

Được hỗ trợ trực tiếp bởi Spring Security
@Bean
public PasswordEncoder passwordEncoder() {
return new BCryptPasswordEncoder();
}

Dễ triển khai và được sử dụng rộng rãi trong thực tế.