# Forensics: Windows Event Logs (`.evtx`) Pipeline

## 1. 4 khái niệm tối thiểu trước khi gõ lệnh
1. **`.evtx` là file nhị phân:** Không thể `cat` hay `grep` trực tiếp như `/var/log` trên Linux; phải chuyển sang XML/JSON/CSV hoặc dùng công cụ chuyên đọc `.evtx`.
2. **Channel (Tên file log):** Windows tách log theo từng loại hoạt động, nhìn tên file là biết nên tìm gì bên trong.
3. **Event ID:** Mã số đại diện cho từng hành động trên Windows (đăng nhập, chạy tiến trình, chạy PowerShell, tạo dịch vụ, xóa log...).
4. **Tư duy Pivot (Lần theo dấu vết):** Nhiều bài `.evtx` không chứa trực tiếp flag mà chứa câu lệnh/đường dẫn/timestamp/key dẫn sang file chứng cứ khác (`$MFT`, Registry, file drop).

## 2. Channel & Event ID trọng tâm
| File / Channel | Hành vi thường gặp | Event ID cần lọc |
|---|---|---|
| `Security.evtx` | Đăng nhập thành công/thất bại, chạy lệnh tiến trình, xóa audit log | `4624`, `4625`, `4688` (`CommandLine`), `1102` (xóa log) |
| `System.evtx` | Cài đặt service mới (bám trụ), tắt/bật máy, xóa system log | `7045` (`ServiceName`, `ImagePath`), `104` (xóa log) |
| `Microsoft-Windows-PowerShell%4Operational.evtx` | Toàn bộ nội dung block script PowerShell đã chạy | `4104` (`ScriptBlockText`) |
| `Microsoft-Windows-TaskScheduler%4Operational.evtx` | Lên lịch chạy tự động (Scheduled Task) | `106` (tạo task), `200` (chạy task) |
| `Microsoft-Windows-Sysmon%4Operational.evtx` | Nhật ký chi tiết nhất: tiến trình + hash, mạng, tạo file, sửa Registry | `1` (Process), `3` (Network), `11` (FileCreate), `12/13` (Registry) |

## 3. Quy trình xử lý từ Cơ bản → Nâng cao
1. **Kiểm kê file log:** `ls -lh *.evtx` (ưu tiên xem các file có dung lượng bất thường hoặc `PowerShell Operational`, `Sysmon`, `Security`, `System`).
2. **Xuất sang text để `grep` (bài nhỏ/vừa):**
   - `evtx_dump Security.evtx > security.xml` (hoặc `-o jsonl` để lọc theo dòng dễ hơn).
   - `grep -iE "4104|4688|7045|1102|powershell|-enc|http|Users\\\\" security.xml`
3. **Quét tự động theo luật Sigma (bài lớn nhiều file `.evtx`):**
   - Chạy **Hayabusa** (`hayabusa csv-timeline -d ./evtx_dir -o timeline.csv`) hoặc **Chainsaw** (`chainsaw hunt ./evtx_dir -s sigma/ --mapping mappings/sigma-event-logs-all.yml`).
   - Đọc các cảnh báo mức `High`/`Critical` trước để khoanh vùng khung giờ sự cố, sau đó quay lại soi raw log quanh đúng mốc thời gian đó.
4. **Giải mã payload hay gặp trong `.evtx`:**
   - Lệnh PowerShell `-EncodedCommand` / `-enc`: Giải mã **Base64** (`base64 -d`) rồi giải mã **UTF-16LE** (hoặc dùng **CyberChef**: `From Base64` → `Decode text (UTF-16LE)`).
   - Chuỗi XOR hoặc khóa theo thời gian (`FILETIME` 64-bit little-endian): đối chiếu mốc thời gian sửa/tạo file hoặc Event TimeCreated.
