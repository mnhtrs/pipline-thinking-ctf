# `pipline-thinking-ctf`

Kho **Agent Skills, Rules & Thinking Pipelines** chuyên sâu cho **học và giải CTF / An ninh mạng từ cơ bản đến nâng cao**, tương thích đa mô hình AI (**Antigravity, Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode**).

## Triết lý cốt lõi
- **Đúng tư duy người chơi CTF:** Tách rõ *Kiến thức nền* → *Quy trình Triage từ con số 0* → *Công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)* → *Mẹo thực chiến & Bẫy hay gặp*.
- **Ưu tiên Linux CLI & công cụ CTF chuẩn trước code:** Dùng `file`, `strings`, `xxd`, `exiftool`, `binwalk`, `zipdetails`, `dd`, `zsteg`, `steghide`, `tshark`, `evtx_dump`, `curl`, `ffuf`, `jadx-gui`, `apktool`, `Ghidra`, `gdb-pwndbg`, `CyberChef`, `ImHex`... Chỉ dùng script (`pwntools`, `Z3`, `Frida`, `pycryptodome`) khi mảng đó bắt buộc hoặc khi bạn yêu cầu.
- **Dễ hiểu cho người mới nhập môn CNTT:** Giải thích thẳng bản chất kỹ thuật bằng tiếng Việt rõ ràng, không ẩn dụ vòng vo, không thả thuật ngữ suông.
- **An toàn mặc định:** File CTF chạy trong thư mục/venv cô lập; kiểm tra hệ thống (DFIR) chạy `READ-ONLY` và chỉ xóa khi có bảng đường dẫn được người dùng duyệt.

---

## Hướng dẫn gọi nhanh bằng Slash Command (`/skill`) & Ví dụ thực tế

Khi mở repo này (hoặc đã cài bộ skills vào máy), bạn chỉ cần gõ **`/<tên-skill>`** (trên Claude Code / Antigravity / OpenCode) hoặc **`@<tên-skill>`** (hoặc mô tả đúng dạng bài để agent tự nạp) kèm đề bài/file cần xử lý:

| Lệnh gọi nhanh | Mảng | Giải quyết vấn đề gì? | Ví dụ câu lệnh sử dụng |
|---|---|---|---|
| `/ctf-forensics` | **Forensics** | Triage file lạ (`file`, `strings`, `xxd`), sửa/tách ZIP (`zipdetails`, `dd`, `bkcrack`), đọc Disk/`$MFT`/`ADS`, phân tích log Windows `.evtx`, soi gói tin `PCAP` và RAM dump (`Volatility 3`). | `/ctf-forensics Phân tích file Zippet2.zip và hướng dẫn từng bước bằng CLI cho người mới` |
| `/ctf-steganography` | **Steganography** | Tìm tin giấu trong ảnh PNG/JPG/GIF (`pngcheck`, `zsteg`, `StegSolve`, `steghide`, `stegseek`), âm thanh WAV/MP3 (Spectrogram `Audacity`/`sox`, Morse/DTMF/SSTV) và text/Zero-Width. | `/ctf-steganography Soi ảnh badge.png và giải thích cách kiểm tra LSB từng kênh` |
| `/ctf-web` | **Web Exploitation** | Hướng dẫn `curl`, hiệu chỉnh baseline `ffuf -fs` dò thư mục & VHost, đọc raw HTTP trên Burp Suite, phân tích lỗ hổng (`SQLi`, `LFI`, `CMDi`, `XSS`, `SSTI`, `JWT`, `SSRF`) theo mô hình `Source → Filter → Sink`. | `/ctf-web Giải thích lỗi chạy ffuf VHost fuzzing và cách lọc kích thước response` |
| `/ctf-misc` | **Misc** | Nhận diện chuỗi Encoding đa tầng (Base64/32/58/85, Hex, Morse), đọc/sửa QR (`zbarimg`), moi lịch sử `.git`, tương tác dịch vụ `nc`, giải Esolang và thoát `rbash` / `pyjail`. | `/ctf-misc Giải mã chuỗi nhiều tầng này và giải thích dấu hiệu nhận biết từng lớp` |
| `/ctf-crypto` | **Cryptography** | Giải mã cổ điển (Caesar/ROT/Vigenère/Substitution), phá `XOR` bằng Known-Plaintext, crack Hash (`john`/`hashcat`), khai thác `AES-ECB/CBC` và chuỗi tấn công `RSA` (`Factordb` → Wiener/Hastad/Coppersmith). | `/ctf-crypto Phân tích file chall.py xem RSA đang yếu ở bước sinh khóa nào` |
| `/ctf-reverse` | **Reverse Engineering** | Triage ELF/PE (`ltrace`, `strace`, `upx -d`), dịch ngược bằng `Ghidra`/`dnSpy`/`.pyc`, debug động `gdb-pwndbg`, vượt Anti-debug (`ptrace`) và giải ràng buộc bằng `Z3`. | `/ctf-reverse Hướng dẫn tìm hàm check flag trong binary ELF này bằng Ghidra và gdb` |
| `/ctf-android-reverse` | **Android Reverse** | Bung & đọc code APK (`jadx-gui`, `apktool`), sửa Smali & ký lại APK, test qua `adb`, dịch ngược thư viện Native `.so` (JNI) và viết hook `Frida` bypass kiểm tra/SSL Pinning. | `/ctf-android-reverse Bung file app.apk, tìm logic kiểm tra flag và hướng dẫn hook Frida` |
| `/ctf-pwn` | **Binary Exploitation (Pwn)** | Đọc 4 lớp bảo vệ `checksec`, đo offset tràn Stack bằng `cyclic`, viết payload `ret2win`, khai thác Format String (`%p`/`%n`), `ret2libc`/ROP, xử lý lỗi căn lề `MOVAPS` và Heap cơ bản. | `/ctf-pwn Giải thích checksec của file vuln và từng bước tính offset để ret2win` |
| `/dfir-host-audit` | **DFIR / Host Security** | Rà soát máy tính Windows/Linux theo quy trình 5 bước `READ-ONLY`: file mới/lịch sử shell, tiến trình/LOLBins & mạng, Persistence, cấu hình Defender/`hosts`, Extension trình duyệt. | `/dfir-host-audit Kiểm tra máy Windows 48 giờ qua xem có mã độc hay persistence lạ không` |
| `/ctf-skill-authoring` | **Meta / Mở rộng skill** | Đóng gói lại một bài CTF/lab vừa giải xong hoặc một bộ công cụ mới thành skill / tài liệu `references/` chuẩn trong repo mà không trùng lặp. | `/ctf-skill-authoring Gom quy trình giải bài EVTX vừa rồi vào references của ctf-forensics` |

---

## Chi tiết tài liệu chuyên sâu trong `.agents/skills/`
- [ctf-forensics](.agents/skills/ctf-forensics/SKILL.md) → [archives-and-disk.md](.agents/skills/ctf-forensics/references/archives-and-disk.md), [evtx-windows-logs.md](.agents/skills/ctf-forensics/references/evtx-windows-logs.md), [pcap-and-memory.md](.agents/skills/ctf-forensics/references/pcap-and-memory.md)
- [ctf-steganography](.agents/skills/ctf-steganography/SKILL.md) → [image-stego.md](.agents/skills/ctf-steganography/references/image-stego.md), [audio-and-text-stego.md](.agents/skills/ctf-steganography/references/audio-and-text-stego.md)
- [ctf-web](.agents/skills/ctf-web/SKILL.md) → [recon-http-fuzzing.md](.agents/skills/ctf-web/references/recon-http-fuzzing.md), [vulns-basic-to-advanced.md](.agents/skills/ctf-web/references/vulns-basic-to-advanced.md)
- [ctf-misc](.agents/skills/ctf-misc/SKILL.md) → [encodings-files-jails.md](.agents/skills/ctf-misc/references/encodings-files-jails.md)
- [ctf-crypto](.agents/skills/ctf-crypto/SKILL.md) → [classical-symmetric-hash.md](.agents/skills/ctf-crypto/references/classical-symmetric-hash.md), [rsa-and-modern-attacks.md](.agents/skills/ctf-crypto/references/rsa-and-modern-attacks.md)
- [ctf-reverse](.agents/skills/ctf-reverse/SKILL.md) → [static-dynamic-pipeline.md](.agents/skills/ctf-reverse/references/static-dynamic-pipeline.md)
- [ctf-android-reverse](.agents/skills/ctf-android-reverse/SKILL.md) → [apk-jadx-frida.md](.agents/skills/ctf-android-reverse/references/apk-jadx-frida.md)
- [ctf-pwn](.agents/skills/ctf-pwn/SKILL.md) → [binary-protections-and-exploits.md](.agents/skills/ctf-pwn/references/binary-protections-and-exploits.md)
- [dfir-host-audit](.agents/skills/dfir-host-audit/SKILL.md)
- [ctf-skill-authoring](.agents/skills/ctf-skill-authoring/SKILL.md)

---

## Cấu trúc thư mục
```text
pipline-thinking-ctf/
├── AGENTS.md                  # Chuẩn chung cho mọi AI agent (Codex, Cursor, Copilot, Antigravity...)
├── CLAUDE.md                  # Entrypoint cho Claude Code
├── GEMINI.md                  # Entrypoint cho Antigravity / Gemini CLI
├── README.md
└── .agents/
    ├── memory/MEMORY.md       # Quy ước & danh mục skills đã chốt
    ├── rules/
    │   ├── 00-core-ctf-methodology.md
    │   ├── 01-dfir-read-only-safety.md
    │   └── 02-skill-authoring-standard.md
    └── skills/                # 10 thư mục skills tầng 1 + references/ chuyên sâu
```

---

## Cách cài đặt & sử dụng cho mọi Agent / Model

### Cách 1: Mở trực tiếp thư mục `pipline-thinking-ctf`
Clone repo về máy và mở làm workspace bằng **Antigravity, Claude Code, Codex, Cursor hoặc OpenCode** — agent sẽ tự đọc `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` cùng bộ rules & skills trong `.agents/`.

### Cách 2: Cài đặt dùng Global trên toàn máy (cho mọi thư mục/project khác)
- **Antigravity / Gemini:**
  - Copy `.agents/rules/*.md` vào `~/.gemini/config/rules/` (nếu đã có rule cùng chức năng thì giữ 1 bản tránh trùng lặp).
  - Copy các thư mục trong `.agents/skills/*` vào `~/.gemini/config/skills/` (hoặc `~/.agents/skills/`).
- **Codex CLI / OpenCode:**
  - Copy các thư mục trong `.agents/skills/*` vào `~/.agents/skills/`.
- **Claude Code (để dùng trực tiếp `/ctf-forensics`, `/ctf-web`... ở mọi nơi):**
  - Copy hoặc symlink các thư mục trong `.agents/skills/*` vào `~/.claude/skills/` (hoặc `.claude/skills/` trong project đích).
