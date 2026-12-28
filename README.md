# Nginx – HTTP Security Headers

## 1. Mục tiêu

Cấu hình HTTP Security Headers trên Nginx nhằm tăng cường bảo mật cho ứng dụng web.

## 2. Thông tin môi trường

- OS: Ubuntu
- Web Server: Nginx
- Domain: troviet.redamancy2303.me
- SSL Provider: Let's Encrypt
- HTTPS Port: 443

## 3. Cấu hình Security Headers

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

## 4. Giải thích

- **X-Frame-Options:** Hạn chế việc nhúng website vào iframe từ origin khác, giúp phòng chống Clickjacking.
- **X-Content-Type-Options:** Ngăn trình duyệt tự suy đoán kiểu MIME trong các trường hợp được hỗ trợ.
- **Strict-Transport-Security:** Yêu cầu trình duyệt sử dụng HTTPS trong thời gian 365 ngày.
- **includeSubDomains:** Áp dụng chính sách HSTS cho các tên miền con.
- **always:** Đảm bảo các header được trả về cả khi response có mã lỗi.

## 5. Kiểm tra và áp dụng cấu hình

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 6. Kiểm thử

```bash
curl -I https://troviet.redamancy2303.me
```

Kết quả mong đợi:

```http
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

## 7. Kết luận

Việc bổ sung HTTP Security Headers giúp tăng cường bảo mật ứng dụng web, hạn chế Clickjacking, MIME Sniffing và tấn công hạ cấp giao thức HTTPS.
