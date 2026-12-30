---
name: ctf-forensics
description: Comprehensive beginner-to-advanced Digital Forensics CTF skill covering file triage, archives/ZIP, disk/NTFS ($MFT), Windows Event Logs (.evtx), PCAP network captures, and RAM memory dumps.
when_to_use: "When learning or solving CTF Forensics challenges (unknown files, corrupted ZIP/archives, disk images, $MFT, .evtx logs, PCAP/PCAPNG, memory dumps). NOT for pure image/audio steganography (use ctf-steganography) or live OS malware response (use dfir-host-audit)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Forensics — Quy trình Chuẩn Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: giải thích mọi thuật ngữ tại chỗ, ưu tiên lệnh Linux CLI + công cụ GUI CTF chuẩn trước khi đụng script, và đi đúng tư duy điều tra từ số 0.

## 1. Kiến thức nền tảng cần nắm
- **Tệp thực chất là chuỗi byte:** Phần mở rộng (`.txt`, `.jpg`, `.zip`) chỉ là tên gọi; cấu trúc thật nằm ở **magic bytes** (vài byte đầu tiên định danh định dạng) và phần cuối file (**EOF / footer**).
- **Little-endian vs Big-endian:** Thứ tự sắp xếp byte của số nguyên trong bộ nhớ/file (Intel/Windows/ZIP/NTFS thường lưu ngược từ byte thấp trước — ví dụ `0x4000` ghi thành `00 40`).
- **Triage trước, đào sâu sau:** Trong Forensics không đoán mò offset. Luôn đi từ kiểm tra vỏ ngoài (định dạng, chuỗi chữ, metadata) → kiểm tra cấu trúc nội bộ → trích xuất và giải mã từng lớp.
- **Ba mảng chính từ dễ đến khó:**
  1. **Cơ bản:** File signature sửa lỗi, chuỗi ẩn (`strings`), metadata, ghép/cắt file ẩn sau EOF, giải nén ZIP lồng nhau hoặc sửa byte header.
  2. **Trung bình:** Phân tích mạng (`PCAP` / HTTP / DNS / USB HID), nhật ký hệ thống Windows (`.evtx`), Registry hive (`SAM`, `SYSTEM`, `SOFTWARE`).
  3. **Nâng cao:** Hệ thống tệp NTFS (`$MFT`, `$LogFile`, `$UsnJrnl`, Alternate Data Streams, Timestomping) và điều tra bộ nhớ RAM (`Volatility 3`).

## 2. Quy trình Triage Chuẩn (60 giây đầu cho mọi file lạ)
1. **Cô lập môi trường:** Tạo thư mục/môi trường ảo riêng, kiểm tra hash `sha256sum <file>`, không bao giờ sửa trực tiếp file gốc.
2. **Định danh thật:** `file <target>` (xem magic bytes thật) và `ls -lh <target>` (ước lượng độ lớn).
3. **Quét chữ dễ thấy:** `strings -n 6 <target> | grep -iE "flag|ctf|pass|key|http|secret"` (tìm chuỗi ASCII in được tối thiểu 6 ký tự).
4. **Soi đầu & đuôi file:** `xxd <target> | head -n 15` và `xxd <target> | tail -n 15` (xem header có bị sửa sai không, hoặc có dữ liệu thừa nhét sau EOF không).
5. **Metadata & file nhúng:** `exiftool <target>` rồi `binwalk <target>` (tìm file khác ghép nối bên trong).

## 3. Phân nhánh điều tra chuyên sâu (đọc `references/` tương ứng)
- **Archives (`ZIP`/`GZ`/`TAR`) & Disk/NTFS (`$MFT`, `.dd`, `.img`):** Đọc [archives-and-disk.md](./references/archives-and-disk.md).
- **Windows Event Logs (`.evtx`):** Đọc [evtx-windows-logs.md](./references/evtx-windows-logs.md).
- **Network (`PCAP`/`PCAPNG`) & RAM Memory Dump (`.raw`/`.vmem`):** Đọc [pcap-and-memory.md](./references/pcap-and-memory.md).

## 4. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Công dụng chính |
|---|---|---|
| **Cơ bản** | `file`, `strings`, `grep`, `xxd` / `hexdump` | Định danh file, tìm text ẩn, soi hex đầu/cuối |
| **Cơ bản** | `exiftool`, `binwalk`, `foremost` | Xem metadata, phát hiện & tách file lồng nhau |
| **Cơ bản** | `unzip`, `7z`, `zipdetails`, `dd`, `printf`, `zlib-flate` | Kiểm tra header ZIP, cắt ghép byte không cần code |
| **Cơ bản (GUI)** | **CyberChef**, **ImHex** / **HxD** | Giải mã nhiều lớp (Base64/Hex/XOR/Raw Inflate), soi cấu trúc hex |
| **Trung bình** | `tshark` / **Wireshark**, `evtx_dump`, `fcrackzip` / `bkcrack` | Soi gói tin mạng, xuất log `.evtx`, phá mật khẩu ZIP / Known-Plaintext |
| **Nâng cao** | `Hayabusa` / `Chainsaw`, `MFTECmd` / `analyzeMFT`, `RegRipper` | Săn sự kiện `.evtx` theo luật Sigma, đọc NTFS `$MFT` & Registry |
| **Nâng cao** | `Volatility 3` (`vol`) | Điều tra tiến trình, lệnh, mạng và file từ RAM dump |

## 5. Mẹo thực chiến & Bẫy thường gặp
- **File không mở được chưa chắc hỏng:** Rất nhiều bài chỉ sửa 4 byte magic bytes đầu file (ví dụ đổi `50 4B 03 04` của ZIP thành `00 00 00 00`) hoặc đổi đuôi `.png` thành `.txt`.
- **Soi cả đuôi file lẫn khoảng trống giữa các header:** Với ZIP, luôn đối chiếu **LFH** (đầu file) và **CDH** (cuối file) bằng `zipdetails`; nếu `Flags` Data Descriptor = `0` mà `Compressed Length` 2 nơi lệch nhau thì chắc chắn có payload giấu ở giữa.
- **Đừng quên chuỗi UTF-16LE trên Windows:** Lệnh `strings` mặc định chỉ tìm ASCII (`1 byte/ký tự`), hay bỏ sót chuỗi Windows/PowerShell; thêm `-e l` (`strings -e l <file>`) để quét chuỗi Unicode UTF-16 Little-Endian.
- **Lỗi `invalid distance too far back` khi Raw Inflate:** Dữ liệu DEFLATE bị tách khỏi luồng trước đó và đang tham chiếu ngược tối đa `32 KB` lịch sử giải nén cũ — cần ghép thêm block dữ liệu nền phía trước (kèm 5 byte header Stored block) rồi mới giải nén.

## 6. Lộ trình tự học Forensics
1. **Bước 1:** Thành thạo `file`, `strings`, `xxd`, `exiftool`, `binwalk`, `dd`, `CyberChef`, `ImHex` qua các bài file-carving & ZIP cơ bản (picoCTF).
2. **Bước 2:** Luyện `Wireshark`/`tshark` (lọc HTTP/DNS/TCP stream, USB keyboard capture) và đọc `.evtx` đơn giản.
3. **Bước 3:** Luyện Blue Team / DFIR (`Hayabusa`, Registry hives, NTFS `$MFT`/ADS/Timestomping, `Volatility 3` trên RAM dump).
