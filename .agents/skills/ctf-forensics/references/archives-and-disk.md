# Forensics: Archives (ZIP) & Disk / NTFS (`$MFT`)

## 1. Phân tích & sửa lỗi Archive (`ZIP`, `GZIP`, `TAR`)
### Quy trình chuẩn
1. Liệt kê nội dung & comment:
   - `unzip -l target.zip` hoặc `7z l target.zip` (xem file con, kích thước, phương thức nén, hoặc comment ẩn).
2. Kiểm tra cấu trúc nhị phân ZIP:
   - `zipdetails -v target.zip`
   - Đối chiếu **Local File Header (`PK\x03\x04`)** ở đầu với **Central Directory Header (`PK\x01\x02`)** ở cuối: `Compressed Length`, `Uncompressed Length` và `CRC` phải khớp (trừ khi bit 3 `Data Descriptor` trong `Flags` được bật).
   - Kiểm tra dữ liệu thừa dính sau **EOCD (`PK\x05\x06`)** ở cuối file bằng `xxd target.zip | tail -n 20`.
3. Cắt & ghép byte thuần CLI (không cần Python):
   - Cắt đúng đoạn byte ẩn: `dd if=target.zip bs=1 skip=<offset> count=<length> of=secret.bin`
   - Tạo 5 byte header **DEFLATE Stored block** (`00` + length 2 byte little-endian + 1's complement 2 byte): ví dụ cho `16384` (`0x4000`) bytes là `printf '\x00\x00\x40\xff\xbf' > header.bin`
   - Nối file: `cat header.bin data.bin secret.bin > combined.bin`
   - Giải nén luồng DEFLATE thô: `zlib-flate -uncompress < combined.bin` (hoặc dùng **CyberChef → Raw Inflate**).
4. Mật khẩu ZIP (Cơ bản → Trung bình):
   - **Từ điển:** `zip2john target.zip > hash.txt && john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt` (hoặc `fcrackzip -u -D -p rockyou.txt target.zip`).
   - **Known-Plaintext Attack (ZipCrypto cũ):** Nếu trong file ZIP có 1 file nhỏ mà bạn biết trước nội dung gốc (hoặc đoán được header PNG/PDF/XML), dùng `bkcrack` để phá khóa mà không cần brute-force mật khẩu.
   - **Pseudo-encrypted ZIP:** Cờ mã hóa (bit `0x01` của `General Purpose Bit Flag` trong LFH/CDH) bị bật giả dù dữ liệu bên trong không mã hóa — mở bằng `ImHex`/`HxD` sửa bit đó về `0` là giải nén được.

## 2. Disk Image (`.img`, `.dd`, `.E01`) & NTFS (`$MFT`)
### Cơ bản: Khôi phục file xóa & Mount an toàn
1. Kiểm tra phân vùng đĩa: `mmls disk.img` (Sleuth Kit) hoặc `fdisk -l disk.img`.
2. Mount **chỉ đọc (`ro`)** theo offset sector (`offset = start_sector * 512`):
   - `sudo mount -o ro,loop,offset=<bytes> disk.img /mnt/forensics`
3. Liệt kê cả file đã xóa trong phân vùng: `fls -r -o <start_sector> disk.img`
4. Trích file theo số inode: `icat -o <start_sector> disk.img <inode> > recovered_file`

### Nâng cao: NTFS Artifacts (`$MFT`, `ADS`, `Timestomping`)
- **`$MFT` (Master File Table):** Sổ cái quản lý mọi file/thư mục trên phân vùng NTFS của Windows (kể cả file nhỏ dưới ~700 byte có thể nằm *resident* trực tiếp trong bản ghi `$MFT`).
  - Dùng `MFTECmd.exe -f '$MFT' --csv out/` (hoặc `analyzeMFT`) để xuất thành CSV rồi `grep` tên file lạ, kích thước, và timestamp.
- **Alternate Data Streams (ADS):** Dữ liệu phụ ẩn sau dấu hai chấm trên NTFS (ví dụ `note.txt:secret.txt`) — dung lượng file nhìn bình thường là 0 hoặc vài byte nhưng luồng ẩn chứa payload. Kiểm tra cột `ADS` trong output `MFTECmd` hoặc trên Windows dùng `Get-Item -Path <file> -Stream *`.
- **Timestomping:** Kẻ tấn công sửa giả thời gian hiển thị của file (`$STANDARD_INFORMATION` — viết tắt `$SI`). Dấu hiệu phát hiện: so sánh **`$SI` (Created/Modified)** với **`$FILE_NAME` (`$FN`)** trong `$MFT` — nếu `$SI` cũ hơn `$FN` một cách bất thường (hoặc phần nano-giây bằng `0000000`), file đã bị chỉnh sửa timestamp.
