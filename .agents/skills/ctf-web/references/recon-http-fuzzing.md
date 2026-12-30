# Web Recon: `curl`, Raw HTTP & `ffuf` Fuzzing

## 1. Các lệnh `curl` nền tảng cho người mới
- **Xem cả Header và HTML:** `curl -i http://target:port/`
- **Xem chi tiết request gửi đi & response nhận về:** `curl -v http://target:port/`
- **Giả mạo Header (`Host`, `User-Agent`, `X-Forwarded-For`):**
  `curl -i -H "Host: dev.example.local" -H "User-Agent: Admin Browser" http://target:port/`
- **Gửi Cookie & Form POST:**
  `curl -i -X POST -b "admin=true" -d "userid=admin" http://target:port/admin`
- **Theo dõi redirect (`301`/`302`):** Thêm `-L` (nhưng lúc tìm flag ẩn trong trang redirect, **bỏ `-L`** hoặc dùng `-i` để không bỏ lỡ header `Location:` hoặc body trước khi chuyển trang).

## 2. Quy trình `ffuf` đúng chuẩn (không đoán mò)
### Bước A: Dò thư mục / file ẩn
1. Chạy thử với wordlist nhỏ (như `/usr/share/wordlists/dirb/common.txt`):
   `ffuf -u http://target:port/FUZZ -w /usr/share/wordlists/dirb/common.txt`
2. Nếu mọi đường dẫn không tồn tại đều trả về cùng một kích thước (ví dụ `Size: 512`), chạy lại kèm `-fs 512` (*Filter Size*).
3. Muốn tìm file có đuôi cụ thể (`.php`, `.bak`, `.txt`, `.zip`): thêm `-e .php,.bak,.txt,.zip`.

### Bước B: Dò Virtual Host (`Host: FUZZ.domain`)
1. **Đo baseline trước:** Gửi 1 tên miền chắc chắn không tồn tại:
   `curl -i -H "Host: khongtontai123.domain.local" http://target:port/`
   → Ghi lại `Content-Length` (ví dụ `896` bytes) hoặc số từ/dòng.
2. **Chạy `ffuf` có lọc baseline:**
   `ffuf -w /usr/share/wordlists/dirb/common.txt -u http://target:port -H "Host: FUZZ.domain.local" -fs 896`
3. **Kiểm chứng bằng `curl`:** Khi `ffuf` báo ra `dev` có `Size` khác biệt, chạy `curl -i -H "Host: dev.domain.local" http://target:port/` để đọc nội dung thật.

## 3. Các file & đường dẫn hay giấu manh mối
- `/robots.txt`, `/sitemap.xml`, `/.well-known/`
- `/.git/HEAD` (rò rỉ mã nguồn Git), `/.env`, `/backup.zip`, `/index.php.bak`, `/.DS_Store`
- `/api/docs`, `/swagger`, `/graphql`, `/debug`, `/metrics`, `/console`
