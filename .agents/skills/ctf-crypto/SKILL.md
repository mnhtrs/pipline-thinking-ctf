---
name: ctf-crypto
description: Beginner-to-advanced Cryptography CTF skill covering classical ciphers, XOR, hashing, AES block modes (ECB/CBC), PRNGs, and RSA attacks.
when_to_use: "When solving or learning Cryptography CTF challenges (Caesar, Vigenere, XOR, Hash cracking, AES ECB/CBC, RSA, LCG/MT19937 PRNG). NOT for pure encoding puzzles without keys/math (use ctf-misc)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Cryptography — Quy trình Giải Mã Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: tách bạch rõ **Encoding vs Hashing vs Encryption**, giải thích trực giác toán học bằng ngôn từ dễ hiểu trước khi tính toán.

## 1. Kiến thức nền tảng cần nắm
- **3 khái niệm hay bị nhầm:**
  1. **Encoding** (`Base64`, `Hex`): đổi cách viết dữ liệu, **không có khóa**, giải ngược 100%.
  2. **Hashing** (`MD5`, `SHA-1`, `SHA-256`): hàm băm một chiều (độ dài cố định, không có hàm "giải mã" ngược — chỉ dò bằng từ điển/rainbow table hoặc tấn công Length Extension).
  3. **Encryption** (`XOR`, `AES`, `RSA`): dùng **khóa (key)** để giấu thông tin; gồm **Đối xứng** (chung 1 khóa mã hóa & giải mã như AES/XOR) và **Bất đối xứng** (khóa công khai `n, e` để mã hóa, khóa bí mật `d` để giải mã như RSA).
- **Tính chất vàng của phép `XOR` (`^`):** Nếu `A ^ B = C` thì chắc chắn `C ^ B = A` và `A ^ C = B`. Biết một phần văn bản gốc (*Known-Plaintext*, ví dụ đầu flag luôn là `picoCTF{` hoặc `flag{`) là tìm ngược lại được key XOR ngay.
- **Lỗ hổng trong CTF Crypto hiếm khi là phá thuật toán toán học thuần túy:** Thường là do **chọn tham số yếu** (RSA `e` nhỏ, `p` và `q` quá gần nhau, `n` phân tích được), **tái sử dụng key/nonce** (OTP/CTR/Stream cipher), hoặc **dùng sai chế độ** (AES-ECB lộ mẫu lặp).

## 2. Quy trình phân tích chuẩn mọi bài Crypto
1. **Phân loại đề bài:** Đề chỉ đưa chuỗi ciphertext (tìm cipher cổ điển / hash / XOR) hay đưa kèm **source code tạo ciphertext** (`.py` — tìm lỗ hổng toán/tham số)?
2. **Nếu không có source code:**
   - Kiểm tra độ dài & bảng ký tự → nếu giống hash (32 ký tự hex = MD5, 64 ký tự hex = SHA-256), tra thử hoặc crack wordlist.
   - Nếu là chữ cái tiếng Anh bị xáo trộn → thử Caesar/ROT, Substitution, Vigenère (phân tích tần suất chữ cái).
   - Nếu là hex/binary nhị phân → thử **Single-byte / Repeating-key XOR** với prefix flag đã biết (`flag{`, `picoCTF{`, `AJCCBC{`).
3. **Nếu có source code (`chall.py`):**
   - Đọc ngay **hàm `encrypt()`** và cách **sinh khóa (`p, q, e, iv, key, random`)**.
   - Đối chiếu với danh sách lỗ hổng ở [classical-symmetric-hash.md](./references/classical-symmetric-hash.md) và [rsa-and-modern-attacks.md](./references/rsa-and-modern-attacks.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Thư viện | Công dụng chính |
|---|---|---|
| **Cơ bản** | **CyberChef**, **dCode.fr**, **quipqiup** | Giải Caesar/ROT/Vigenère/Substitution, XOR brute-force, Magic |
| **Cơ bản–TB** | `hashcat`, `john`, `xortool` | Crack hash bằng wordlist (`rockyou.txt`), tìm độ dài khóa & giải XOR lặp |
| **Trung bình** | **Factordb** (`factordb.com`), **RsaCtfTool** | Tra cứu phân tích thừa số `n`, tự động chạy các tấn công RSA kinh điển |
| **Nâng cao** | **Python (`pycryptodome`, `sympy`, `gmpy2`)**, **SageMath** | Viết script giải căn bậc thấp, Wiener/Coppersmith, CBC Padding Oracle, Lattice (LLL) |

*(Lưu ý: Với Crypto trung bình/nâng cao cần tính số nguyên lớn hàng trăm chữ số, dùng Python/SageMath hoặc Factordb/RsaCtfTool là bước hợp lệ — luôn giải thích từng bước toán học vì sao làm vậy.)*

## 4. Mẹo thực chiến
- **Known-Plaintext là vũ khí mạnh nhất cho người mới:** Luôn thử XOR những byte đầu của ciphertext với format flag của giải (`picoCTF{`, `idk{`, `NVR{`, `AJCCBC{`) — nếu ra chuỗi ASCII lặp lại hoặc có nghĩa thì bạn vừa tìm ra key.
- **Nhìn thấy `AES.MODE_ECB` là nghi ngay:** ECB mã hóa từng block 16 byte độc lập, nên 2 block plaintext giống nhau sẽ cho 2 block ciphertext giống hệt nhau (có thể cắt ghép block hoặc dò từng byte một với ECB Byte-at-a-time Oracle).
- **Nhìn thấy `random` của Python (`import random`):** `random` dùng bộ sinh số giả ngẫu nhiên **MT19937** — **không an toàn cho mật mã**; nếu thu được `624` số 32-bit liên tiếp là đoán được toàn bộ tương lai & quá khứ.
