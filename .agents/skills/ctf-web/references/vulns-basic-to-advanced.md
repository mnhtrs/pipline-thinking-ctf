# Web Vulnerabilities: Cơ Bản → Nâng Cao

## 1. Nhóm Cơ bản (Hay gặp ở PicoCTF / Cookie Arena nhập môn)
- **Authentication / Logic / IDOR (Lỗi phân quyền qua ID):** Server dựa trực tiếp vào mã định danh do client gửi mà không kiểm tra quyền sở hữu.
  - Thử đổi tham số `?id=1` → `?id=0` hoặc `?id=2`, đổi `role=user` trong Cookie/JWT, gửi `HTTP Method` khác (`GET` vs `POST` vs `HEAD` vs `PUT`), hoặc thêm header giả IP nội bộ (`X-Forwarded-For: 127.0.0.1`).
- **SQL Injection (SQLi — Chèn câu lệnh SQL):** Input người dùng bị ghép thẳng vào câu truy vấn cơ sở dữ liệu.
  - **Nhận diện:** Nhập `'` hoặc `"` vào ô tìm kiếm/login → xem có lỗi SQL (`500`, syntax error) hoặc kết quả thay đổi giữa `' OR '1'='1` và `' AND '1'='2`.
  - **Login bypass:** `' OR 1=1-- -` (chú ý comment `-- ` cần dấu cách sau `--` trong MySQL, hoặc `#`).
  - **UNION-based:** Tìm số cột bằng `ORDER BY 1-- -`, `ORDER BY 2-- -`... rồi `UNION SELECT 1,2,database()-- -` → truy vấn `information_schema.tables` / `columns`.
  - **Blind / Time-based:** Dùng `SUBSTR(...)` kết hợp điều kiện đúng/sai hoặc `SLEEP(3)` khi trang không in trực tiếp dữ liệu ra HTML.
- **LFI / Path Traversal (Đọc file trên server qua `../`):** Server ghép tên file người dùng nhập vào lệnh đọc file mà không chặn ký tự lùi thư mục.
  - Khi thấy `?file=about.html` hoặc `?page=home`, thử `../../../../etc/passwd` (hoặc `php://filter/convert.base64-encode/resource=index.php` để đọc source PHP dạng Base64 mà không bị chạy code).
- **Command Injection (CMDi — Chèn lệnh hệ thống):** Web đưa input vào shell hệ điều hành (`ping`, `nslookup`, `convert`).
  - Thử nối lệnh bằng `; id`, `&& id`, `| id`, `` `id` ``, `$(id)`. Nếu bị chặn dấu cách, thử `${IFS}` hoặc `%09` (tab).

## 2. Nhóm Trung bình
- **XSS (Cross-Site Scripting — Chèn JavaScript chạy trên trình duyệt nạn nhân):**
  - Kiểm tra input có phản chiếu vào HTML không (Reflected/Stored). Dùng `<script>alert(1)</script>`, `<img src=x onerror=alert(1)>`; nếu có bot admin đọc trang, mục tiêu thường là đánh cắp `document.cookie` hoặc gọi endpoint nội bộ của admin.
- **SSTI (Server-Side Template Injection — Chèn mã vào bộ dựng giao diện Template trên server):**
  - Thử nhập `{{7*7}}` hoặc `${7*7}`: nếu trang trả về `49` (đặc biệt với Jinja2: `{{7*'7'}}` ra `7777777`), ứng dụng đang chạy biểu thức người dùng nhập như code template → leo thang gọi `config` / `__subclasses__()` đọc file hoặc chạy lệnh hệ thống (**RCE**).
- **JWT Attacks (Tấn công token đăng nhập JSON Web Token):**
  - Decode 3 phần `header.payload.signature` bằng Base64URL: kiểm tra `alg: none` (bỏ ký), đổi `RS256` sang `HS256` (nếu có public key), crack secret yếu (`hashcat -m 16500` / `jwt_tool`), hoặc lỗi `kid` path traversal.

## 3. Nhóm Nâng cao
- **SSRF (Server-Side Request Forgery — Ép server tự gọi sang URL nội bộ):** Khi server nhận URL từ người dùng để tải ảnh/trang web, thử trỏ về `http://127.0.0.1:<port>/admin`, `http://[::1]/`, `file:///etc/passwd`, hoặc cloud metadata `http://169.254.169.254/latest/meta-data/`.
- **Insecure Deserialization / Prototype Pollution:** Nhận diện chuỗi serialize (`O:4:"User":...` của PHP, `rO0AB` của Java, `gASV...` của Python pickle) hoặc ghi đè `__proto__` trong Node.js để leo quyền / RCE.
- **Race Condition:** Gửi nhiều request song song cùng lúc (dùng Burp Turbo Intruder hoặc `xargs -P`) vào chức năng dùng voucher/rút tiền/tạo tài khoản để vượt qua bước kiểm tra trạng thái.
