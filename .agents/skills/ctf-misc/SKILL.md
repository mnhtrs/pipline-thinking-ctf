---
name: ctf-misc
description: Beginner-to-advanced Misc CTF thinking pipeline covering multi-layer encoding chains, barcodes/QR, esoteric languages, broken files, OSINT basics, and pyjail/bash-jail escapes.
when_to_use: "When solving or explaining Misc CTF challenges that don't fit cleanly into pure Web/Crypto/Pwn/Reverse/Stego (encoding puzzles, QR codes, OSINT, esoteric code, pyjail/bash jail, weird network services). NOT for dedicated disk/EVTX forensics (use ctf-forensics) or image/audio LSB (use ctf-steganography)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Misc — Quy trình Tiếp Cận Mảng Tổng Hợp (Cơ Bản → Nâng Cao)

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: tách rõ từng dấu hiệu nhận dạng, giải thích bản chất encoding/công cụ, và thử từ hướng đơn giản nhất trước.

## 1. Kiến thức nền tảng cần nắm
- **Encoding ≠ Encryption:** `Base64`, `Base32`, `Base58`, `Base85`, `Hex`, `URL encoding`, `Binary`, `Morse` là **mã hóa biểu diễn (encoding)** — không cần khóa bí mật, ai cũng giải ngược lại được.
- **Nhận diện qua bảng ký tự (Alphabet Fingerprinting):** Nhìn ký tự xuất hiện trong chuỗi là đoán được tới 80% loại mã hóa (xem bảng chi tiết ở [encodings-files-jails.md](./references/encodings-files-jails.md)).
- **Misc thường là "lai" nhiều mảng:** Một bài Misc có thể bắt đầu bằng QR code hỏng → giải mã Base64 nhiều tầng → nối mạng `nc` trả lời câu hỏi → hoặc thoát khỏi sandbox (`bash jail` / `pyjail`).

## 2. Quy trình xử lý chuẩn
1. **Nếu đề cho file:** Chạy triage chuẩn như Forensics (`file`, `strings`, `xxd`, `exiftool`, `binwalk`) để biết file thật sự là gì.
2. **Nếu đề cho chuỗi ký tự lạ:** Soi bảng chữ cái → đưa vào **CyberChef** (*Magic* hoặc xếp từng lớp *From Hex / From Base64 / From Base32 / ROT13*).
3. **Nếu đề cho ảnh QR / Barcode:** Quét bằng `zbarimg <img.png>`; nếu QR bị cắt/xóa góc hoặc đảo màu trắng-đen, phục hồi các ô vuông định vị (`Finder Patterns` ở 3 góc) trước khi quét lại.
4. **Nếu đề cho cổng `nc host port` (netcat):** Kết nối thử bằng `nc host port`, đọc kỹ prompt của server xem nó yêu cầu giải đố tự động, thực thi biểu thức, hay đang nhốt mình trong **shell/Python bị giới hạn (Jail)**.
5. **Nếu đề là OSINT / GeoINT:** Kiểm tra metadata (`exiftool` GPS/tác giả), tìm ngược ảnh (reverse image search), soi biển hiệu/kiến trúc/múi giờ/username trên GitHub/social.

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Công dụng |
|---|---|---|
| **Cơ bản** | `base64`, `xxd -r -p`, `tr`, `rev`, `zbarimg` | Giải mã nhanh trên Linux CLI, đọc QR/Barcode |
| **Cơ bản (Web)** | **CyberChef**, **dCode.fr** | Giải mã đa tầng, nhận dạng cipher/esolang tự động |
| **Trung bình** | `nc` / `ncat`, `socat`, `jq`, `git` (`git log -p`) | Tương tác dịch vụ mạng, đào lịch sử commit Git ẩn |
| **Nâng cao** | `pwntools` (cho tương tác `nc` hàng trăm vòng), `z3` (giải ràng buộc logic) | Tự động hóa khi server đòi giải 100+ câu trong 5 giây hoặc giải hệ ràng buộc |

## 4. Mẹo thực chiến
- **Kiểm tra lịch sử Git (`git log`):** Nếu bài Misc đưa thư mục chứa `.git`, luôn chạy `git log --all --oneline` và `git diff` / `git show <commit>` hoặc `git branch -a` / `git stash list` — flag rất hay nằm trong commit cũ bị tác giả "xóa đi".
- **Đừng bỏ qua dấu kết thúc dòng (`\r\n` vs `\n`) và khoảng trắng:** Nhiều bài Misc giấu bit `0`/`1` bằng dấu cách vs tab cuối dòng (`cat -A file.txt`) hoặc dùng ngôn ngữ **Whitespace / Brainfuck / Ook! / Malbolge**.
- **Xem kỹ [encodings-files-jails.md](./references/encodings-files-jails.md)** để tra nhanh dấu hiệu nhận biết bảng mã và mẹo thoát `pyjail`/`bash jail`.
