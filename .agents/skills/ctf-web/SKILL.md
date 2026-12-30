---
name: ctf-web
description: Beginner-to-advanced Web Exploitation CTF skill covering HTTP inspection (curl), directory/VHost fuzzing (ffuf), Burp Suite proxy workflow, and common web vulnerabilities (SQLi, XSS, LFI, CMDi, SSTI, SSRF, JWT).
when_to_use: "When learning or solving Web CTF challenges, HTTP/API labs (e.g., Cookie Arena, PortSwigger, picoCTF Web), curl/ffuf debugging, or white-box web code audits. NOT for local binary reverse engineering (use ctf-reverse) or disk forensics (use ctf-forensics)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Web Exploitation — Quy trình Chuẩn Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: luôn giải thích từng bước HTTP (Request → Response → Calibration → Exploit), không nhảy cóc ra payload thắng ngay.

## 1. Kiến thức nền tảng cần nắm
- **HTTP Request & Response:** Trình duyệt hoặc `curl` gửi **Request** gồm Method (`GET`/`POST`), Path (`/login`), Headers (`Host`, `Cookie`, `User-Agent`, `Content-Type`) và Body; server trả về **Status Code** (`200`, `302`, `403`, `404`, `500`), Response Headers và Body.
- **Virtual Host (`Host:` header):** Một IP/port có thể phục vụ nhiều website khác nhau (`dev.site.local`, `admin.site.local`) tùy vào giá trị header `Host:` mà client gửi lên.
- **Client-side vs Server-side:** Mọi thứ chạy trên trình duyệt (HTML ẩn, JS kiểm tra mật khẩu, Cookie thường) người dùng đều đọc và sửa được; lỗ hổng thật xảy ra khi **Server tin tưởng dữ liệu từ Client mà không kiểm tra/lọc đúng cách**.
- **Mô hình Source → Filter → Sink (đọc code tìm lỗi):**
  - **Source:** Nơi dữ liệu người dùng đi vào (`GET/POST`, Header, Cookie, File upload).
  - **Filter:** Bộ lọc ở giữa (`escapeshellarg`, regex, blacklist/whitelist, prepared statement).
  - **Sink:** Hàm nguy hiểm thực thi dữ liệu đó (câu SQL, `system()`/`exec()`, `include()`, `eval()`, `render_template_string()`).

## 2. Quy trình tiếp cận chuẩn mọi bài Web CTF
1. **Recon bề mặt (Black-box):**
   - Xem mã nguồn trang (`Ctrl+U` / `curl -i`), kiểm tra `robots.txt`, `sitemap.xml`, `.git/`, comment HTML, file `.js` và tab Network/Headers trong DevTools.
   - Dò đường dẫn ẩn & Virtual Host bằng `ffuf` (luôn **đo baseline để lọc nhiễu** trước — xem [recon-http-fuzzing.md](./references/recon-http-fuzzing.md)).
2. **Đọc source code (White-box nếu đề cho file ZIP):**
   - Tìm file cấu hình route/auth/flag trước, rồi trace ngược **Sink → Filter → Source** để biết dữ liệu từ đâu vào hàm nguy hiểm.
3. **Thử nghiệm có kiểm soát:**
   - Gửi từng probe nhỏ bằng `curl` hoặc **Burp Suite Repeater** để xem server phản hồi lỗi gì (`200` vs `403`, lỗi SQL syntax, thời gian trễ, khác biệt độ dài response).
4. **Khai thác & Lấy flag:** Xem chi tiết kỹ thuật theo từng nhóm lỗ hổng trong [vulns-basic-to-advanced.md](./references/vulns-basic-to-advanced.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Công dụng chính |
|---|---|---|
| **Cơ bản** | Browser DevTools (`F12`), `curl -i/-v/-H/-b/-d` | Soi HTML/JS/Cookie/Headers, gửi request tùy biến bằng CLI |
| **Cơ bản** | **CyberChef** / `jwt.io` / `base64` | Giải mã Cookie, Base64, URL encoding, đọc cấu trúc JWT |
| **Cơ bản–TB** | `ffuf`, `gobuster`, `feroxbuster` | Fuzzing thư mục, file backup, tham số và Virtual Host (`Host: FUZZ...`) |
| **Trung bình** | **Burp Suite** (Proxy, Repeater, Intruder) | Bắt/chặn sửa gói tin HTTP, lặp thử payload nhanh |
| **Trung bình–NC** | `sqlmap`, `interactsh` / `webhook.site`, `ysoserial` / `phpggc` | Kiểm thử SQLi tự động (khi được phép), bắt kết nối SSRF/Blind OOB, Deserialization |

## 4. Mẹo thực chiến & Bẫy thường gặp
- **Gửi raw HTTP sai chuẩn:** Không bao giờ viết `http://` vào trong header `Host:` (`Host: 192.168.1.10:8080` mới đúng, không phải `Host: http://...`); chú ý lỗi chính tả tên header (`Cookie:`, `Authorization:`).
- **Đừng pipe `ffuf | grep "dev"` ngay:** Nếu server trả `200 OK` kích thước `896` bytes cho mọi subdomain rác, `ffuf` sẽ in cả nghìn dòng nhiễu — luôn đo kích thước trang mặc định rồi lọc bằng `-fs <size>` (hoặc `-fw`/`-fl`) trước.
- **Lỗ hổng ở Cookie / Header ẩn:** Nhiều bài Web cơ bản kiểm tra `Cookie: role=user` hoặc `X-Forwarded-For: 127.0.0.1` / `User-Agent: Admin` ngay trước khi vào chức năng chính.
