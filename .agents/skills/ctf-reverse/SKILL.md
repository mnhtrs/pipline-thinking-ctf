---
name: ctf-reverse
description: Beginner-to-advanced Reverse Engineering CTF skill covering ELF/PE binary triage, Ghidra/IDA decompilation, GDB/pwndbg dynamic debugging, UPX unpacking, anti-debug bypass, and Z3 constraint solving.
when_to_use: "When analyzing or learning Reverse Engineering for desktop binaries (ELF, PE/.exe, Python .pyc, .NET, Go/Rust binaries). NOT for Android APK/DEX files (use ctf-android-reverse) or remote memory corruption exploitation (use ctf-pwn)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Reverse Engineering — Quy trình Phân Tích Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: không mở Ghidra mù quáng ngay từ giây đầu — luôn Triage bằng CLI (`file`, `strings`, `ltrace`, `strace`) để khoanh vùng đúng hàm kiểm tra trước.

## 1. Kiến thức nền tảng cần nắm
- **Static Analysis (Phân tích tĩnh):** Đọc cấu trúc và mã giả của chương trình **mà không chạy nó** (bằng `strings`, `objdump`, `Ghidra`, `IDA`).
- **Dynamic Analysis (Phân tích động):** Chạy chương trình trong môi trường kiểm soát để quan sát thư viện nó gọi (`ltrace`), lời gọi hệ thống tới nhân OS (`strace` — thấy lệnh mở file, đọc/ghi, in ra màn hình), hoặc đặt breakpoint soi thanh ghi & RAM (`gdb` + `pwndbg`).
- **Thanh ghi & Quy ước gọi hàm cơ bản (`x86-64` Linux System V ABI — quy tắc truyền tham số trên Linux 64-bit):**
  - Tham số truyền vào hàm lần lượt qua `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`.
  - Giá trị trả về của hàm nằm ở thanh ghi **`rax`** (ví dụ `strcmp` trả về `0` nếu 2 chuỗi khớp).
  - Con trỏ lệnh hiện tại là `rip`, đỉnh ngăn xếp là `rsp`, khung ngăn xếp là `rbp`.
- **Các dạng file hay gặp:** ELF (Linux), PE/`.exe` (Windows), `.pyc` (Python bytecode — dịch ngược ra `.py` bằng `pycdc`/`uncompyle6`), `.NET`/C# (dịch ngược gần như 100% source bằng **dnSpy** / **ILSpy**).

## 2. Quy trình tiếp cận chuẩn (Tĩnh → Động → Giải mã)
1. **Triage 30 giây:** `file <bin>`, `strings -n 6 <bin> | grep -iE "flag|correct|wrong|enter|pass"`, `upx -l <bin>` (kiểm tra xem file có bị đóng gói/nén bằng **UPX** không; nếu có, giải nén lại bằng `upx -d <bin>` trước khi phân tích).
2. **Theo dõi hành vi khi chạy (trên Linux VM/sandbox):**
   - `ltrace ./chall` (xem các hàm thư viện như `strcmp`, `strncmp`, `strlen`, `memcmp` — bài cơ bản lộ thẳng mật khẩu tại đây).
   - `strace ./chall` (xem file đang cố mở tệp nào hay đọc biến môi trường nào).
3. **Dịch ngược tìm hàm `main` / hàm kiểm tra:** Xem chi tiết quy trình **Ghidra / GDB / Anti-debug / Z3** trong [static-dynamic-pipeline.md](./references/static-dynamic-pipeline.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Công dụng chính |
|---|---|---|
| **Cơ bản** | `file`, `strings`, `nm`, `objdump -d -M intel`, `readelf -s` | Định danh, đọc chuỗi, xem bảng hàm & hợp ngữ Intel |
| **Cơ bản** | `ltrace`, `strace`, `upx -d` | Bắt chuỗi so sánh khi chạy (`strcmp`), theo dõi syscall, giải nén UPX |
| **Cơ bản (GUI)** | **Ghidra** / **IDA Free** / **Binary Ninja Free** | Dịch ngược hợp ngữ sang mã giả C dễ đọc |
| **Trung bình** | `gdb` + **pwndbg** / **GEF**, **x64dbg** (Windows) | Đặt breakpoint, sửa giá trị thanh ghi/cờ nhảy, dump vùng nhớ giải mã |
| **Trung bình** | **dnSpy** (`.NET`), `pyinstxtractor` + `pycdc` (Python exe) | Trích xuất & dịch ngược bytecode C# / Python |
| **Nâng cao** | **Z3 Solver** (Python), **angr** | Tự động giải hệ hàng chục phương trình ràng buộc ký tự của flag |

## 4. Mẹo thực chiến
- **Tìm từ thông báo trên màn hình (`"Correct!"` / `"Wrong!"`):** Trong Ghidra/IDA, nhấn tổ hợp tìm chuỗi (`Search → For Strings`), bấm vào chuỗi `"Wrong"` hoặc `"Correct"`, rồi nhấn **XREF** (Cross-Reference — tham chiếu chéo xem chỗ nào đang dùng chuỗi đó) để nhảy thẳng tới đúng hàm kiểm tra flag.
- **Nhận diện bài đổi dạng ngôn ngữ trước khi mất công soi asm:** Nếu `file` hoặc `strings` thấy `PyInstaller` → trích `.pyc`; thấy `.NET assembly` → mở `dnSpy`; thấy Go (`runtime.main`) hoặc Rust → ưu tiên bật tên hàm/symbols trong Ghidra thay vì đọc từng lệnh thô.
- **Bài làm phép tính ngược được vs không ngược được:** Nếu hàm check dùng phép toán đảo được (`XOR`, `+`, `-`, xoay bit `ROL/ROR`), viết đảo ngược phép toán từ cuối về đầu; nếu hàm check là một hệ điều kiện đan chéo phức tạp (`flag[0]*3 + flag[5]^flag[2] == ...`), đừng giải tay — đưa nguyên các điều kiện vào **Z3**.
