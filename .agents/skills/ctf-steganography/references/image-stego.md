# Steganography: Ảnh (`PNG`, `JPG`, `GIF`, `BMP`)

## 1. Ảnh `PNG` & `BMP`
1. **Kiểm tra cấu trúc & chunk lỗi:**
   - `pngcheck -v image.png`
   - Nếu thấy `CRC error` hoặc có dữ liệu sau `IEND`, kiểm tra bằng `xxd` hoặc sửa kích thước `IHDR` (4 byte Width tại offset `0x10`, 4 byte Height tại offset `0x14`, 4 byte CRC ngay sau `IHDR` data).
2. **Quét LSB tự động (rất phổ biến trong CTF):**
   - `zsteg -a image.png` (thử tất cả thứ tự kênh `rgb`, `bgr`, `rgba`, thứ tự bit `lsb`/`msb`, chiều đọc `xy`/`yx`).
   - Nếu thấy payload ở 1 kênh cụ thể (ví dụ `b1,rgb,lsb,xy`), trích riêng ra file:
     `zsteg -E "b1,rgb,lsb,xy" image.png > extracted.bin` rồi chạy `file extracted.bin`.
3. **Soi trực quan bằng GUI (`StegSolve` / `GIMP`):**
   - Mở **StegSolve** → bấm mũi tên `<` / `>` duyệt qua các lớp: *Red/Green/Blue/Alpha plane 0, 1, 2*, *Colour Inversion*, *Random Colour Map* (rất hiệu quả với ảnh palette/GIF hoặc chữ trùng màu nền).
   - Nếu đề cho **2 ảnh gần giống nhau** (ảnh gốc + ảnh đã sửa): dùng **ImageMagick** `compare orig.png stego.png diff.png` hoặc **StegSolve → Image Combiner (XOR / Sub)**.

## 2. Ảnh `JPEG` (`JPG`)
- JPEG nén mất dữ liệu (DCT), nên **không** dùng `zsteg` được.
- Checklist theo thứ tự:
  1. `exiftool img.jpg` (chú ý `Comment`, `XPComment`, `ThumbnailImage`).
  2. `binwalk -e img.jpg` (tìm file ghép sau marker kết thúc `FF D9`).
  3. `steghide info img.jpg`:
     - Thử rỗng passphrase: `steghide extract -sf img.jpg -p ""`
     - Nếu cần mật khẩu: `stegseek img.jpg /usr/share/wordlists/rockyou.txt`
  4. Kiểm tra các công cụ cũ hơn nếu `steghide` báo không có gì: `outguess -r img.jpg out.txt`, `stegoveritas img.jpg`.

## 3. Ảnh động `GIF` & Ảnh `SVG` / `WEBP`
- **GIF:** Tách từng khung hình để xem có frame nào giấu chữ hoặc delay giữa các frame mã hóa nhị phân/morse không:
  - `identify -format "%T " anim.gif` (xem thời gian delay từng frame).
  - `gifsicle --explode anim.gif` hoặc `convert anim.gif frame_%03d.png`.
- **SVG:** Thực chất là file XML text — mở đọc trực tiếp bằng `cat` / `grep`, soi tọa độ path ẩn, comment `<!-- ... -->`, hoặc thuộc tính trùng màu nền.
