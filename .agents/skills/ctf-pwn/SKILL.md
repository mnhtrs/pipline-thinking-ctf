---
name: ctf-pwn
description: Beginner-to-advanced Binary Exploitation (Pwn) CTF skill covering checksec protections, stack buffer overflows, ret2win, ROP chains, format string vulnerabilities, GOT overwrite, and pwntools/gdb-pwndbg workflow.
when_to_use: "When learning or solving Binary Exploitation (Pwn) CTF challenges involving memory corruption (stack overflow, ROP, ret2libc, format string, heap basics) on ELF binaries. NOT for pure static reverse engineering without exploitation (use ctf-reverse)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Binary Exploitation (Pwn) — Quy trình Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: luôn giải thích **bộ nhớ Stack/Heap và các lớp bảo vệ (`checksec`)** bằng hình dung rõ ràng trước khi tính offset hay ghép payload.

## 1. Kiến thức nền tảng cần nắm
- **Bố cục vùng nhớ tiến trình Linux (từ thấp lên cao):**
  - `.text` (mã máy lệnh thực thi — chỉ đọc/thực thi) → `.data`/`.bss` (biến toàn cục) → **Heap** (cấp phát động `malloc`, tăng lên trên) → ... → **Stack** (biến cục bộ & địa chỉ trả về `RIP`, tăng xuống địa chỉ thấp).
- **Cơ chế Stack Buffer Overflow:** Khi hàm nguy hiểm (`gets`, `scanf("%s")`, `strcpy`, `read` kích thước lớn hơn buffer) đọc nhiều byte hơn sức chứa của mảng trên Stack, dữ liệu tràn đè qua biến cục bộ khác, qua `Saved RBP` (con trỏ khung ngăn xếp cũ), và đè thẳng vào **Saved Return Address (`RIP`)** — giúp ta điều hướng chương trình nhảy tới hàm khác (`win()`) hoặc nối nhiều đoạn lệnh ngắn có sẵn kết thúc bằng `ret` (gọi là **gadget**, kỹ thuật này gọi là **ROP — Return-Oriented Programming**).
- **4 lớp bảo vệ cốt lõi (`checksec`):**
  1. **RELRO (`Partial` / `Full`):** Khóa bảng địa chỉ hàm thư viện (**GOT** — nơi lưu địa chỉ thật của `printf`, `system` sau khi nạp); `Partial` vẫn ghi đè GOT được, `Full` thì không.
  2. **Stack Canary:** Giá trị ngẫu nhiên đặt ngay trước `Saved RBP/RIP` — nếu bị tràn đè hỏng sẽ bị `*** stack smashing detected ***` (cần leak Canary trước khi ghi đè).
  3. **NX (No-Execute):** Cấm thực thi code nằm trên Stack/Heap (muốn chạy code phải dùng **ret2win / ret2libc / ROP** thay vì nhét shellcode trực tiếp vào stack).
  4. **PIE (Position Independent Executable):** Ngẫu nhiên hóa địa chỉ code của chính file binary mỗi lần chạy (cần leak 1 địa chỉ code để tính base address).
  *(Cộng thêm **ASLR** của hệ điều hành: ngẫu nhiên hóa địa chỉ `libc`, Stack và Heap mỗi lần chạy.)*

## 2. Quy trình giải chuẩn một bài Pwn
1. **Kiểm tra file & lớp bảo vệ (bắt buộc làm đầu tiên):**
   - `file ./vuln`, `checksec --file=./vuln`, `ldd ./vuln` (xem dùng `libc` nào nếu đề có phát kèm `libc.so.6` + `ld-linux`).
2. **Đọc logic tìm lỗ hổng (Ghidra/objdump):**
   - Tìm hàm đọc input (`gets`, `read`, `fgets`, `scanf`, `printf(buf)` không có format string `"%s"`), tìm hàm ẩn `win()`/`flag()`, và xem kích thước cấp phát buffer.
3. **Đo offset chính xác bằng `gdb` + `pwndbg`:**
   - Tạo chuỗi mẫu tuần hoàn `cyclic 200` → nhập vào khi chạy trong `gdb` → kiểm tra giá trị đè lên `RSP`/`RIP` → dùng `cyclic -l <value>` để lấy **đúng số byte padding** (không đoán mò).
4. **Chọn kỹ thuật khai thác khớp với `checksec`:** Xem bảng phân nhánh và mẫu từng kỹ thuật (ret2win → Format String → ret2libc / ROP → Stack alignment 16-byte) tại [binary-protections-and-exploits.md](./references/binary-protections-and-exploits.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Thư viện | Công dụng chính |
|---|---|---|
| **Cơ bản** | `file`, `checksec`, `strings`, `objdump -d` | Kiểm tra kiến trúc, lớp bảo vệ NX/Canary/PIE/RELRO, tìm địa chỉ hàm `win` |
| **Cơ bản–NC** | `gdb` + **pwndbg** (lệnh `cyclic`, `vmmap`, `got`, `canary`, `telescope`) | Đo offset tràn stack, xem bản đồ bộ nhớ, kiểm tra GOT & Stack live |
| **Cơ bản–NC** | **pwntools** (Python: `process`, `remote`, `p64`, `ELF`, `ROP`) | Đóng gói byte 64-bit little-endian (`p64`), kết nối local & server `nc` |
| **Trung bình** | `ROPgadget`, `ropper`, `readelf -s libc.so.6` | Tìm gadget (`pop rdi; ret`, `ret`) và offset hàm `system` / chuỗi `"/bin/sh"` |
| **Nâng cao** | `pwninit` / `patchelf`, `one_gadget`, `libc.blukat.me` | Gắn đúng `libc` + `ld` của đề bài để chạy local khớp 100% với server |

*(Lưu ý: Với Pwn, `pwntools` là công cụ chuẩn bắt buộc để gửi byte thô `0x00..0xff` mà bàn phím không gõ được — luôn giải thích từng bước bộ nhớ trước khi viết payload.)*

## 4. Mẹo thực chiến (Cứu 80% lỗi của người mới)
- **Lỗi `MOVAPS` Segfault trên Ubuntu 18+ (`x86-64`):** Khi nhảy thẳng vào `win()` hoặc `system()` mà bị crash ngay bên trong `printf`/`system`, nguyên nhân 99% là **Stack chưa căn thẳng hàng 16-byte** (`RSP % 16 != 0`). Cách sửa cực đơn giản: chèn thêm **1 gadget `ret;`** ngay trước địa chỉ hàm đích để dịch `RSP` đi 8 byte!
- **Luôn kiểm tra `libc` & `pwninit`:** Nếu đề cho kèm `libc.so.6`, đừng dùng `libc` mặc định của máy mình vì offset `system`/`puts` sẽ khác hoàn toàn trên server — chạy `pwninit` để tự động vá file binary dùng đúng `libc` + `ld` của đề.
- **Đừng quên `p.interactive()` sau khi mở shell:** Nếu payload đã gọi được `system("/bin/sh")` mà script Python tự thoát ngay, nghĩa là bạn quên giữ ống nhập/xuất bằng `p.interactive()`.
