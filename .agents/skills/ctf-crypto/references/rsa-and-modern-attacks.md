# Crypto Reference: RSA & Modern Attacks (Cơ Bản → Nâng Cao)

## 1. Công thức cốt lõi của RSA (nhớ trong 30 giây)
- Chọn 2 số nguyên tố lớn `p`, `q` → `n = p * q`.
- Tính `phi(n) = (p - 1) * (q - 1)`.
- Khóa công khai `(n, e)` (thường `e = 65537`), khóa bí mật `d = e^(-1) mod phi(n)`.
- Mã hóa: `c = m^e mod n` — Giải mã: `m = c^d mod n` — Đổi số `m` sang chữ bằng `long_to_bytes(m)`.

## 2. Checklist tấn công RSA theo thứ tự từ dễ đến khó

### Mức Cơ bản (Phân tích được `n` hoặc `e` nhỏ)
1. **Kiểm tra `n` đã có sẵn trên Factordb chưa:** Dán `n` vào `factordb.com` (hoặc `RsaCtfTool`). Nếu tách được `p, q`, tính ngay `phi = (p-1)*(q-1)`, `d = pow(e, -1, phi)`, `m = pow(c, d, n)`.
2. **Small `e` Attack (`e = 3` và `m^e < n`):** Nếu `m^3` chưa vượt quá `n` (không bị phép `mod n` cắt cụt), chỉ cần lấy **căn bậc 3 nguyên** trực tiếp của `c` (`gmpy2.iroot(c, 3)`).
3. **Fermat Factorization (`p` và `q` quá gần nhau):** Nếu `|p - q|` nhỏ, bắt đầu từ `a = isqrt(n) + 1` tăng dần cho tới khi `a^2 - n` là số chính phương `b^2` → `p = a - b`, `q = a + b`.
4. **Pollard's `p - 1`:** Nếu `p - 1` chỉ có toàn thừa số nguyên tố nhỏ (*smooth*), `gcd(a^(B!) - 1, n)` sẽ tách được `p`.
5. **Common Factor (`gcd(n1, n2) > 1`):** Đề cho nhiều khóa công khai `n1, n2` dùng chung 1 số nguyên tố `p` → tính `p = gcd(n1, n2)` là phá được cả 2 khóa.

### Mức Trung bình (Lỗi ở `e`, `d`, hoặc gửi nhiều bản mã)
6. **Common Modulus Attack:** Cùng 1 thông điệp `m` được mã hóa bằng **cùng `n`** nhưng **2 số mũ `e1, e2` nguyên tố cùng nhau** (`gcd(e1, e2) == 1`) → dùng thuật toán Euclid mở rộng tìm `a, b` sao cho `a*e1 + b*e2 = 1`, suy ra `m = (c1^a * c2^b) mod n`.
7. **Hastad's Broadcast Attack:** Cùng 1 `m` gửi cho `e` người khác nhau (`(n1, e), (n2, e), (n3, e)` với `e=3`) → dùng **Định lý Thặng dư Trung Hoa (CRT)** ghép `c1, c2, c3` thành `C = m^3 mod (n1*n2*n3)`, rồi lấy căn bậc 3 nguyên.
8. **Wiener's Attack (`d` quá nhỏ):** Khi `e` rất lớn (gần bằng `n`), khóa bí mật `d` thường rất nhỏ (`d < n^0.25 / 3`) → khôi phục `d` bằng **liên phân số (Continued Fractions)** của `e/n` (có sẵn trong `RsaCtfTool --attack wiener`).

### Mức Nâng cao
9. **Coppersmith / Stereotyped Messages:** Biết trước một phần lớn thông điệp `m` hoặc một phần bit của `p` (khi `e` nhỏ) → dùng SageMath `small_roots()`.
10. **LSB / Parity Oracle:** Nếu server nhận `c` và trả về bit cuối của `m` (`m % 2`), dùng tìm kiếm nhị phân nhân `c * (2^e)^k mod n` để thu hẹp khoảng giá trị của `m` trong `log2(n)` lần hỏi.
11. **Diffie-Hellman / ECC (Elliptic Curve):** Kiểm tra nhóm con nhỏ (*Small Subgroup Attack* / Pohlig-Hellman khi bậc đường cong có thừa số nhỏ), tham số đường cong yếu (*Singular curve* / *Invalid Curve Attack*), hoặc tái sử dụng nonce `k` trong chữ ký **ECDSA** (từ 2 chữ ký cùng `r` suy ra ngay `k` và khóa bí mật `d`).
