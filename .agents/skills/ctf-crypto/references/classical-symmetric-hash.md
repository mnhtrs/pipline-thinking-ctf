# Crypto Reference: Classical Ciphers, XOR, Hash & AES

## 1. Classical Ciphers (Cơ bản)
- **Caesar / ROT13:** Dịch mỗi chữ cái đi `k` bước (`ROT13` là dịch 13 bước, chạy 2 lần về nguyên bản). Dùng `tr 'A-Za-z' 'N-ZA-Mn-za-m'` hoặc **dCode.fr → Caesar Cipher** (bruteforce cả 25 khóa).
- **Atbash:** Đảo ngược bảng chữ cái (`A ↔ Z`, `B ↔ Y`).
- **Substitution Cipher (Thay thế đơn bảng):** Mỗi chữ cái đổi cố định sang 1 chữ khác — giải bằng phân tích tần suất (`E, T, A, O, I, N` phổ biến nhất tiếng Anh) trên **quipqiup.com**.
- **Vigenère:** Dùng 1 từ khóa lặp lại để dịch từng chữ — tìm độ dài khóa bằng trùng lặp (*Kasiski / Index of Coincidence*) trên **dCode.fr → Vigenere** hoặc **CyberChef**.
- **Rail Fence / Transposition:** Không đổi chữ cái mà đổi vị trí sắp xếp theo đường zic-zac hoặc theo cột.

## 2. XOR & Stream Cipher
- **Single-byte XOR:** Toàn bộ chuỗi XOR với 1 byte (`0..255`). Trong **CyberChef**, dùng `XOR Brute Force` để tự thử cả 256 khóa và lọc ra dòng chứa chữ `flag` / `{`.
- **Repeating-key XOR:** Khóa dài `k` byte lặp lại. Dùng `xortool -c 20 cipher.bin` (giả định ký tự phổ biến nhất là dấu cách `0x20` hoặc `0x00`) hoặc lấy đầu ciphertext XOR với prefix flag (`flag{`, `picoCTF{`).
- **Many-Time Pad (tái sử dụng Keystream trong OTP / AES-CTR / ChaCha20):** Nếu 2 ciphertext dùng chung 1 `key + nonce`: `C1 ^ C2 = (P1 ^ K) ^ (P2 ^ K) = P1 ^ P2` — triệt tiêu hoàn toàn khóa `K`, từ đó dùng *crib dragging* (đoán từ tiếng Anh/format flag) để khôi phục cả `P1` và `P2`.

## 3. Hashing (Nhận diện & Crack)
- **Nhận diện độ dài hex:** `32` hex = `MD5` / `NTLM`; `40` hex = `SHA-1`; `64` hex = `SHA-256`; `$2b$`/`$2a$` = `bcrypt`.
- **Lệnh crack nhanh bằng từ điển:**
  - `john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt`
  - `hashcat -m 0 hashes.txt /usr/share/wordlists/rockyou.txt` (`-m 0` là MD5, `-m 100` SHA-1, `-m 1400` SHA-256).
- **Length Extension Attack (Trung bình):** Nếu server dùng `MD5(secret || message)` hoặc `SHA256(secret || message)` để ký token (thay vì `HMAC`), dùng `hashpump` để nối thêm tham số mới vào chữ ký hợp lệ mà không cần biết `secret`.

## 4. Symmetric Block Ciphers (`AES`)
- **AES-ECB (Electronic Codebook):** Không dùng `IV`, 2 khối 16 byte giống nhau ra kết quả giống nhau.
  - *Block shuffling:* Tráo/cắt/dán các khối 16 byte ciphertext (ví dụ ghép khối chứa `"admin"` sang token của mình).
  - *ECB Byte-at-a-time Oracle:* Nếu server mã hóa `AES_ECB(user_input + secret, key)`, điều chỉnh độ dài `user_input` để đẩy từng byte của `secret` vào cuối 1 block rồi brute-force 256 khả năng.
- **AES-CBC (Cipher Block Chaining):** Mỗi khối XOR với khối ciphertext trước đó (khối đầu XOR với `IV`).
  - *Bit-flipping:* Sửa 1 byte ở ciphertext khối `i` sẽ làm hỏng plaintext khối `i` nhưng làm **đảo đúng bit tương ứng** ở plaintext khối `i+1` (hoặc sửa `IV` để đổi nội dung khối đầu tiên, ví dụ đổi `admin=0` thành `admin=1`).
  - *Padding Oracle Attack (Nâng cao):* Nếu server báo lỗi phân biệt *"sai padding PKCS#7"* vs *"sai dữ liệu"*, có thể giải mã toàn bộ ciphertext từng byte từ phải sang trái mà không cần khóa.
