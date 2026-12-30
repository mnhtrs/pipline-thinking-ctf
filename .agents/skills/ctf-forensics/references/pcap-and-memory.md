# Forensics: Network (`PCAP`/`PCAPNG`) & Memory Dump (`Volatility 3`)

## 1. Phân tích gói tin mạng (`PCAP` / `PCAPNG`)
### Quy trình chuẩn (`tshark` + **Wireshark**)
1. **Tổng quan giao thức:**
   - `tshark -r capture.pcap -q -z io,phs` — xem có giao thức nào xuất hiện (HTTP, DNS, ICMP, SMB, USB, TLS...).
2. **Thống kê hội thoại IP/Port:**
   - `tshark -r capture.pcap -q -z conv,tcp`
3. **Trích xuất nhanh theo từng giao thức hay giấu dữ liệu:**
   - **HTTP:** Trong Wireshark dùng *File → Export Objects → HTTP*; hoặc CLI:
     `tshark -r capture.pcap -Y "http.request || http.response" -T fields -e http.request.method -e http.request.uri`
   - **Follow Stream:** Trên Wireshark chuột phải vào 1 gói tin → *Follow → TCP Stream* (hoặc CLI: `tshark -r capture.pcap -q -z follow,tcp,ascii,0`).
   - **DNS Exfiltration:** Lọc tên miền dài bất thường chứa hex/base64 trước domain:
     `tshark -r capture.pcap -Y "dns.qry.name" -T fields -e dns.qry.name | sort -u`
   - **ICMP Tunnel:** Kiểm tra payload trong gói ping (`data.data`):
     `tshark -r capture.pcap -Y "icmp.type == 8" -T fields -e data.data`
   - **USB HID (Bàn phím / Chuột):** Lọc `usb.capdata` / `usbhid.data` (`8` byte mỗi keystroke với byte thứ 3 là HID keycode; nếu gặp keycode bàn phím hoặc tọa độ chuột vẽ hình, chuyển đổi bảng mã USB HID scan code).
   - **HTTPS / TLS có file keylog:** Nếu đề cho `sslkey.log`, nạp vào Wireshark (*Edit → Preferences → Protocols → TLS → Pre-Master-Secret log filename*) để giải mã toàn bộ HTTPS.

## 2. Phân tích bộ nhớ RAM (`Memory Forensics` — `Volatility 3`)
### Tư duy cốt lõi
Ảnh RAM (`.raw`, `.dmp`, `.vmem`) chụp lại trạng thái đang chạy tại thời điểm sự cố: tiến trình đang sống, dòng lệnh đã gõ, kết nối mạng, mật khẩu/clipboard và file chưa kịp ghi ra đĩa.

### Pipeline lệnh `vol` (`Volatility 3`)
1. **Nhận diện hệ điều hành:**
   - `vol -f mem.raw windows.info` (hoặc `banners.Banners` cho Linux).
2. **Cây tiến trình & dòng lệnh (tìm tiến trình lạ / parent-child bất thường):**
   - `vol -f mem.raw windows.pstree`
   - `vol -f mem.raw windows.cmdline`
   - `vol -f mem.raw windows.consoles` / `windows.cmdscan` (lịch sử gõ cmd).
3. **Kết nối mạng lúc chụp RAM:**
   - `vol -f mem.raw windows.netscan`
4. **Tìm file & trích xuất từ bộ nhớ:**
   - `vol -f mem.raw windows.filescan | grep -iE "flag|secret|txt|zip|desktop|downloads"`
   - Dump file theo offset tìm được: `vol -f mem.raw -o ./dump windows.dumpfiles --virtaddr <offset>` (hoặc `--physaddr <offset>`).
5. **Nâng cao (Credential / Registry / Process Injection):**
   - `windows.hashdump` (trích NTLM hash), `windows.envars` (biến môi trường), `windows.malfind` (tìm vùng nhớ có quyền Đọc-Ghi-Thực thi `RWX` — dấu hiệu tiến trình bị tiêm mã độc/shellcode).
