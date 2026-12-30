---
name: ctf-steganography
description: Beginner-to-advanced CTF Steganography skill covering PNG/JPEG/BMP image hiding, LSB bit planes, IHDR/chunk tampering, WAV/MP3 audio spectrograms, and text/whitespace stego.
when_to_use: "When learning or solving CTF Steganography challenges involving images (PNG/JPG/GIF/BMP), audio (WAV/MP3), or hidden text/whitespace. NOT for disk/EVTX/memory/PCAP forensics (use ctf-forensics)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Steganography — Quy trình Phân Tích Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: không đoán mò công cụ cuối cùng, luôn kiểm tra từ lớp vỏ (metadata/strings/trailing bytes) vào lớp cấu trúc (chunks/IHDR) rồi mới tới lớp dữ liệu điểm ảnh/tần số (LSB/Spectrogram).

## 1. Kiến thức nền tảng cần nắm
- **Steganography vs Cryptography:** Mã hóa (*Cryptography*) biến dữ liệu thành dạng không đọc được, còn giấu tin (*Steganography*) giấu sự tồn tại của dữ liệu bên trong một vật mang bình thường (ảnh, âm thanh, văn bản).
- **LSB (Least Significant Bit — Bit ít ý nghĩa nhất):** Trong ảnh số, mỗi kênh màu (`R`, `G`, `B`, `Alpha`) có 8 bit (`0–255`). Thay đổi bit cuối cùng (bit `0`) chỉ làm màu lệch `1/255` — mắt người không phân biệt được, nhưng ghép các bit cuối đó lại sẽ ra chuỗi chữ hoặc file ẩn.
- **Cấu trúc Chunk (đặc biệt với PNG):** File PNG gồm chữ ký 8 byte đầu (`89 50 4E 47 0D 0A 1A 0A`) theo sau bởi các khối (*chunks*) như `IHDR` (kích thước ảnh), `IDAT` (dữ liệu pixel nén), `tEXt` (chú thích) và `IEND` (kết thúc ảnh). Mọi dữ liệu nhét sau `IEND` không hiển thị khi xem ảnh nhưng vẫn nằm trong file.
- **Spectrogram (Âm phổ):** Đồ thị biểu diễn **Thời gian (trục ngang) × Tần số (trục dọc) × Cường độ âm (độ sáng/màu)**; tác giả CTF hay vẽ trực tiếp chữ/QR code lên dải tần cao (`> 15 kHz`) mà tai thường khó nghe thấy.

## 2. Quy trình kiểm tra chuẩn theo 3 tầng
1. **Tầng 1 — Vỏ file & Metadata (làm trước cho mọi bài Stego):**
   - `file <target>`, `exiftool <target>`, `strings -n 6 <target>`, `binwalk <target>`, `xxd <target> | tail -n 20`.
2. **Tầng 2 — Cấu trúc định dạng:**
   - **Ảnh PNG:** `pngcheck -v <img.png>` (tìm lỗi CRC, chunk lạ, chiều cao/rộng `IHDR` bị thu nhỏ).
   - **Ảnh JPEG:** kiểm tra file dính sau marker kết thúc `FF D9` (`binwalk` / `xxd`).
   - **Âm thanh WAV/MP3:** kiểm tra số kênh (Mono/Stereo), sample rate, ID3 tags (`exiftool`).
3. **Tầng 3 — Dữ liệu giấu sâu bên trong:**
   - Xem chi tiết từng dạng trong [image-stego.md](./references/image-stego.md) và [audio-and-text-stego.md](./references/audio-and-text-stego.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Mục đích |
|---|---|---|
| **Cơ bản** | `file`, `exiftool`, `strings`, `binwalk` | Triage metadata, text, file nối đuôi |
| **Cơ bản (GUI)** | **StegSolve**, **GIMP**, **Audacity**, **CyberChef** | Soi bit plane R/G/B/A, đảo màu, xem Spectrogram, giải mã chuỗi |
| **Cơ bản–TB** | `pngcheck`, `zsteg`, `steghide`, `sox` | Kiểm tra PNG chunks, quét LSB PNG/BMP, tách dữ liệu JPG, xuất ảnh phổ âm |
| **Trung bình** | `stegseek`, `sonic-visualiser`, `gifsicle` / `ffmpeg` | Brute-force passphrase `steghide` tốc độ cao, soi phổ âm chi tiết, tách frame GIF/video |
| **Nâng cao** | `stegoveritas`, `outguess`, `jsteg`, `ImageMagick` (`compare`) | Quét đa kỹ thuật tự động, trừ 2 ảnh gốc vs ảnh nghi ngờ (`compare`), DCT coefficients |

## 4. Mẹo thực chiến
- **Mẹo "Ảnh bị cắt nửa dưới":** Nếu `pngcheck` hoặc ảnh trông cụt bất thường trong khi dung lượng lớn, kiểm tra 8 byte Width/Height trong chunk `IHDR` — tác giả thường giảm `Height` xuống để giấu phần ảnh chứa flag bên dưới (chỉ cần sửa Height lên và tính lại CRC của `IHDR`, hoặc mở bằng công cụ bỏ qua CRC).
- **Mẹo đọc đề bài chơi chữ:** Từ khóa kiểu *"plane", "bit", "LSB", "color", "channel"* → `zsteg` / **StegSolve**; *"listen closely", "frequency", "spectrum", "echo", "whisper"* → **Audacity Spectrogram**; *"shift in perspective", "contrast", "hidden in plain sight"* → chỉnh Level/Hue/Contrast hoặc soi từng kênh màu / ảnh 3D stereogram / góc nhìn nghiêng.
- **Đừng brute-force `steghide` ngay:** Kiểm tra `exiftool` và `strings` trước xem tác giả có để gợi ý passphrase hoặc tên tác giả không; nếu có wordlist mới dùng `stegseek <img.jpg> rockyou.txt`.
