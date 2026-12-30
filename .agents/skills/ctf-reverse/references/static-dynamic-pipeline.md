# Reverse Engineering: Static, Dynamic & Advanced Solving

## 1. Quy trình Ghidra (Người mới dùng trong 5 phút)
1. Tạo project → import file binary → mở trong CodeBrowser → đồng ý **Analyze** (chọn mặc định).
2. Mở *Symbol Tree → Functions → `main`* (nếu file bị `strip` mất tên hàm, tìm `entry` → xem hàm đầu tiên truyền vào `__libc_start_main`).
3. Nếu không thấy `main`, vào *Search → For Strings...*, tìm `"Correct"`, `"flag"`, `"Password"` → bấm vào địa chỉ chuỗi → xem **XREF** để tìm hàm đang dùng chuỗi đó.
4. Trong cửa sổ **Decompile** (mã giả C): bấm phím **`L`** để đổi tên biến (`local_28` → `user_input`), phím **`R`** hoặc chuột phải *Convert* để đổi số hex `0x41` sang ký tự `'A'`.

## 2. Quy trình Debug động với `gdb` + `pwndbg`
- Mở binary: `gdb ./chall`
- Đặt breakpoint tại `main` hoặc địa chỉ cụ thể: `b main` hoặc `b *0x401234`
- Chạy chương trình: `r` (hoặc `r < input.txt`)
- Chạy từng dòng (bỏ qua hàm con / đi sâu vào hàm con): `ni` (next instruction) / `si` (step instruction)
- Xem nội dung tại thanh ghi/địa chỉ:
  - `x/s $rdi` (in chuỗi tại thanh ghi `rdi`)
  - `x/16gx $rsp` (in 16 giá trị hex 64-bit ở đỉnh stack)
  - `set $rax = 0` (ép kết quả so sánh thành đúng để kiểm tra nhánh tiếp theo)
- **Dump payload tự giải mã trong RAM (Self-modifying / Packed code):** Đặt breakpoint ngay sau vòng lặp giải mã (hoặc tại `VirtualProtect` / `mprotect`), chạy đến đó rồi dump vùng nhớ bằng `dump memory decrypted.bin 0xstart 0xend`.

## 3. Nhận diện & Vượt Anti-Debug cơ bản
- **`ptrace(PTRACE_TRACEME, ...)` trả về `-1` khi chạy trong `gdb`:**
  - *Cách 1 (GDB):* Đặt `catch syscall ptrace` → khi dừng sau syscall, chạy `set $rax = 0` rồi `c`.
  - *Cách 2 (Patch binary):* Trong Ghidra/Hex editor, đổi lệnh nhảy `JZ`/`JNZ` kiểm tra kết quả `ptrace` hoặc vá lệnh `call ptrace` thành `NOP` (`0x90`).
- **Kiểm tra thời gian (`rdtsc`, `clock`, `IsDebuggerPresent` trên Windows):** Đặt breakpoint sau hàm kiểm tra và sửa giá trị trả về hoặc dùng plugin **ScyllaHide** trên `x64dbg`.

## 4. Khi nào dùng Z3 Solver (Nâng cao)
Khi chương trình kiểm tra input bằng 20–100 phương trình số học/bit đan xen nhau:
1. Sao chép các biểu thức ràng buộc từ mã giả Ghidra.
2. Khai báo mảng `flag = [BitVec(f'f_{i}', 8) for i in range(N)]` (dùng `BitVec` 8-bit để hỗ trợ đầy đủ phép `^`, `&`, `<<`, `>>` chính xác như C).
3. Thêm ràng buộc ký tự in được (`0x20 <= f <= 0x7e`) + prefix flag đã biết (`flag[0] == ord('p')`...) + toàn bộ phương trình kiểm tra → gọi `solver.check()` và `solver.model()`.
