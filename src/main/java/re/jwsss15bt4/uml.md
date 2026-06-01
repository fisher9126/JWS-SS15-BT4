```mermaid
flowchart TD
    A[Client]
    B[Spring Security Filter]
    C[Authentication Manager]
    D[DaoAuthenticationProvider]
    E[CustomUserDetailsService]
    F[(Database Users)]
    G[BCryptPasswordEncoder]
    H[Authentication Success]
    I[BadCredentialsException]
    J[Security Context Holder]
    K[Access Granted]

    A -->|Username + Password| B
    B --> C
    C --> D
    D -->|loadUserByUsername()| E
    E -->|Query User| F
    F -->|User + Hash Password| E
    E --> D
    D -->|passwordEncoder.matches()| G

    G -->|YES| H
    G -->|NO| I

    H --> J
    J --> K
```

| Bước | Thành phần | Chức năng |
|------|------------|------------|
| 1 | Client | Gửi username và password |
| 2 | Spring Security Filter | Nhận request đăng nhập |
| 3 | Authentication Manager | Điều phối quá trình xác thực |
| 4 | DaoAuthenticationProvider | Thực hiện xác thực người dùng |
| 5 | CustomUserDetailsService | Tìm kiếm người dùng trong database |
| 6 | Database Users | Trả về username, password hash và roles |
| 7 | BCryptPasswordEncoder | So sánh mật khẩu nhập vào với mật khẩu đã mã hóa |
| 8 | Authentication Success | Xác thực thành công nếu mật khẩu đúng |
| 9 | BadCredentialsException | Trả lỗi nếu mật khẩu sai |
| 10 | Security Context Holder | Lưu thông tin người dùng đã đăng nhập |
| 11 | Access Granted | Cấp quyền truy cập tài nguyên |