# Steganography: Âm Thanh (`WAV`, `MP3`) & Văn Bản

## 1. Âm thanh (`WAV`, `MP3`, `OGG`, `FLAC`)
### Quy trình kiểm tra chuẩn
1. **Lớp vỏ & Metadata:**
   - `file audio.wav`, `exiftool audio.mp3`, `strings -n 6 audio.wav`, `binwalk audio.wav`.
2. **Xem Âm phổ (Spectrogram — phổ biến nhất):**
   - **GUI:** Mở trong **Audacity** → bấm mũi tên cạnh tên track → chọn **Spectrogram** (chỉnh *Spectrogram Settings*: tăng *Window Size* lên `2048` hoặc `4096` và *Max Frequency* lên `22000 Hz` để chữ hiện nét hơn).
   - **CLI:** `sox audio.wav -n spectrogram -o spec.png` (với MP3, đổi sang WAV trước bằng `ffmpeg -i audio.mp3 audio.wav`).
3. **Kênh trái/phải & Đảo ngược (Stereo / Phase / Reverse):**
   - Trong Audacity: tách stereo (*Split Stereo Track*) → đảo pha 1 kênh (*Effect → Invert*) rồi trộn lại để triệt tiêu nhạc nền giống nhau, chỉ giữ lại phần tín hiệu giấu thêm.
   - Thử *Effect → Reverse* (nếu nghe có tiếng nói bị tua ngược) hoặc giảm tốc độ (*Change Speed*).
4. **Kỹ thuật nâng cao (Morse, DTMF, SSTV, LSB WAV):**
   - **Mã Morse:** Nghe có tiếng tít/tè đều đặn → nhìn sóng âm (Waveform) trong Audacity để đọc chấm/gạch hoặc dùng bộ giải mã Morse audio.
   - **DTMF (tiếng phím bấm điện thoại):** Dùng `multimon-ng -a DTMF -t wav audio.wav` để ra dãy số rồi đối chiếu bảng ASCII/T9.
   - **SSTV (truyền ảnh qua sóng âm, tiếng rè đặc trưng kiểu máy fax):** Dùng **QSSTV** / **RX-SSTV** để thu lại bức ảnh.
   - **LSB trong `.wav` (PCM không nén):** Giống LSB ảnh, giấu dữ liệu vào bit cuối của từng audio sample (kiểm tra với `deepsound` hoặc `stegolsb`).

## 2. Văn bản & Ký tự tàng hình (Text / Whitespace Stego)
- **Dấu trắng cuối dòng (`SNOW` / Space & Tab):**
  - `cat -A file.txt` (`-A` hiển thị `$` ở cuối dòng, `^I` cho Tab, dấu cách thừa trước `$`).
  - Thử giải bằng `stegsnow -C file.txt` (hoặc thêm `-p <pass>` nếu có mật khẩu).
- **Zero-Width Characters (ký tự rộng 0 Unicode như `U+200B`, `U+200C`, `U+200D`, `U+FEFF`):**
  - Nhìn mắt thường không thấy nhưng `wc -c` lớn hơn số ký tự hiển thị rất nhiều; chạy `xxd file.txt` sẽ thấy chuỗi byte lặp `e2 80 8b` / `e2 80 8c` / `ef bb bf`.
- **Acrostic / First-letter / Font/Case:** Ghép chữ cái đầu mỗi dòng, chữ viết hoa bất thường, hoặc khoảng trắng kép giữa các từ thành bit `0`/`1`.
