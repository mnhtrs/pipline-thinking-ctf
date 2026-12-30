# Misc Reference: Encodings, Esoteric Languages & Jail Escapes

## 1. Bảng nhận dạng nhanh các loại Encoding phổ biến
| Dấu hiệu chuỗi | Loại khả nghi | Lệnh / Công cụ giải |
|---|---|---|
| Chỉ gồm `0-9`, `a-f` (hoặc `A-F`), độ dài chẵn | **Hex (Base16)** | `xxd -r -p` hoặc CyberChef `From Hex` |
| Chỉ gồm `0` và `1` (hoặc nhóm 8 bit) | **Binary** | CyberChef `From Binary` |
| `A-Z`, `a-z`, `0-9`, `+`, `/`, hay kết thúc bằng `=` / `==` | **Base64** | `base64 -d` |
| Chỉ gồm chữ HOA `A-Z` và số `2-7`, hay có `=` cuối | **Base32** | `base32 -d` |
| Gồm đủ ký tự ASCII in được, không có `0 O I l`, dài ngắn bất thường | **Base58** | CyberChef `From Base58` |
| Gồm ký tự đặc biệt (`!`, `$`, `@`, `<~ ... ~>`) | **Base85 / Ascii85** | CyberChef `From Base85` |
| Toàn `%XX` (`%7B`, `%7D`...) | **URL Encoding** | CyberChef `URL Decode` |
| Toàn dấu `.` và `-` phân cách bằng `/` hoặc khoảng trắng | **Morse Code** | CyberChef `From Morse Code` |
| Chỉ gồm `> < + - . , [ ]` | **Brainfuck** | Trình chạy Brainfuck trên **dCode.fr** |
| Chỉ toàn chữ `Ook.` / `Ook?` / `Ook!` | **Ook! (biến thể Brainfuck)** | **dCode.fr → Ook! Language** |

## 2. Jail Escapes (Cơ bản → Nâng cao)
### Bash / Restricted Shell (`rbash`)
- **Mục tiêu:** Đọc file `flag.txt` hoặc bật shell thường khi bị cấm dấu `/`, chữ `cat`, khoảng trắng, hoặc ký tự chữ.
- **Kỹ thuật thường dùng:**
  - Nếu cấm `cat`: dùng `head`, `tail`, `less`, `more`, `nl`, `tac`, `rev`, `sort`, `grep . flag.txt`, hoặc bash thuần `echo $(<flag.txt)`.
  - Nếu cấm khoảng trắng: dùng `${IFS}` hoặc chuyển hướng `{cat,flag.txt}`.
  - Nếu cấm tên lệnh trực tiếp: chèn dấu nháy đơn `c'a't flag.txt` hoặc backslash `c\at`, hoặc dùng wildcard `/?in/ca?`.
  - Nếu bị nhốt trong `less` / `man` / `vi` / `git`: gõ `!/bin/sh` ngay bên trong giao diện lệnh đó để thoát ra shell.

### Python Jail (`pyjail` — Trung bình → Nâng cao)
- **Mục tiêu:** Vượt qua bộ lọc từ khóa (cấm `import`, `os`, `eval`, `exec`, `open`, dấu chấm `.` hoặc dấu ngoặc).
- **Hướng tư duy theo cấp độ:**
  1. Nếu còn `breakpoint()` hoặc `help()`: gọi `breakpoint()` để rơi vào trình gỡ lỗi `pdb` rồi chạy lệnh tự do.
  2. Nếu bị xóa `__builtins__` hoặc cấm `import`: leo cây kế thừa object trong Python — xuất phát từ `().__class__.__base__.__subclasses__()` để tìm các lớp có quyền nạp module/mở file (`_frozen_importlib.BuiltinImporter`, `os._wrap_close`, `FileLoader`).
  3. Nếu bị lọc chuỗi `"os"` / `"flag"`: ghép chuỗi `"o"+"s"`, dùng chuỗi đảo `"so"[::-1]`, mã hóa hex/octal `"\x6f\x73"`, hoặc viết chữ cái Unicode tương đương (vì Python 3 tự chuẩn hóa các chữ cái đặc biệt kiểu `ｏｓ` về `os` trước khi chạy).
