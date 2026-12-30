---
name: ctf-android-reverse
description: Beginner-to-advanced Android Reverse Engineering CTF skill covering APK structure, apktool, jadx-gui, AndroidManifest/Smali analysis, ADB debugging, native .so JNI libraries, and Frida dynamic hooking.
when_to_use: "When analyzing, learning, or solving Android APK/AAB CTF challenges (Java/Kotlin decompilation, Smali patching, native .so JNI checks, Frida hooking, SSL pinning bypass). NOT for desktop ELF/PE binaries (use ctf-reverse)."
allowed-tools: Read, Grep, Glob, Bash
---

# CTF Android Reverse Engineering — Quy trình Từ Cơ Bản Đến Nâng Cao

> Tuân thủ `.agents/rules/00-core-ctf-methodology.md`: hiểu bản chất file `.apk` là một file `.zip` có cấu trúc cố định trước khi mở `jadx-gui` hay viết hook Frida.

## 1. Kiến thức nền tảng cần nắm
- **Bản chất file `.apk`:** Thực chất là một file **ZIP** chứa:
  - `AndroidManifest.xml` (được nén dạng nhị phân — khai báo tên package, quyền, các màn hình `Activity`, `Service`, `BroadcastReceiver`, cờ `exported="true"`).
  - `classes.dex` (có thể có `classes2.dex`...): chứa bytecode Dalvik của code Java/Kotlin đã biên dịch.
  - `res/` & `assets/`: giao diện XML, ảnh, chuỗi `strings.xml`, file cấu hình/DB/flag nhúng sẵn.
  - `lib/` (`arm64-v8a`, `armeabi-v7a`, `x86_64`): thư viện code C/C++ biên dịch sẵn (`.so`) kết nối với Java qua **JNI (Java Native Interface)**.
- **Dịch ngược 2 hướng:**
  - **JADX (`jadx-gui`)** dịch `classes.dex` → **Java dễ đọc** (dùng để đọc hiểu logic và tìm flag).
  - **Apktool (`apktool d`)** giải nén `AndroidManifest.xml` thành XML đọc được + dịch `classes.dex` → mã trung gian **Smali** (dùng khi bạn muốn **sửa logic / bypass kiểm tra rồi đóng gói lại** thành APK mới).
- **JNI (Native `.so`):** Khi hàm trong Java khai báo `public native boolean checkFlag(String s);` và gọi `System.loadLibrary("native-lib")`, phần kiểm tra thật nằm trong `lib/<arch>/libnative-lib.so` — hàm C tương ứng thường đặt tên theo quy tắc `Java_<package>_<Class>_<method>`.

## 2. Quy trình phân tích APK chuẩn (Tĩnh → Động)
1. **Triage nhanh không cần chạy app:**
   - Giải nén thử xem cấu trúc (`unzip -l app.apk`) hoặc bung bằng `apktool d app.apk -o unpacked/`.
   - Kiểm tra `AndroidManifest.xml` (tìm `MAIN` Activity, các Activity/Receiver ẩn có `android:exported="true"`, deep links `scheme://...`).
   - Quét nhanh `res/values/strings.xml`, `assets/`, và `grep -riE "flag|ctf|secret|key|http"` trong thư mục vừa bung.
2. **Đọc code Java/Kotlin với `jadx-gui`:** Xem luồng từ `MainActivity` hoặc tìm chuỗi thông báo/API để lần ra hàm kiểm tra.
3. **Nếu gặp thư viện Native (`.so`):** Lấy file `.so` trong `lib/arm64-v8a/` (hoặc `x86_64/`) đưa sang **Ghidra** phân tích như skill `ctf-reverse`.
4. **Phân tích động / Bypass (`adb` + `Frida`):** Xem hướng dẫn chi tiết từng lệnh trong [apk-jadx-frida.md](./references/apk-jadx-frida.md).

## 3. Bộ công cụ & Lệnh phổ biến (Cơ bản → Nâng cao)
| Mức độ | Công cụ / Lệnh | Công dụng chính |
|---|---|---|
| **Cơ bản** | `unzip`, `strings`, `grep`, `adb` | Soi cấu trúc APK, tìm chuỗi trong `assets/`/`res/`, cài và xem log app (`adb logcat`) |
| **Cơ bản (GUI)** | **jadx-gui** | Đọc code Java/Kotlin dịch ngược, tìm kiếm chuỗi & XREF toàn dự án |
| **Trung bình** | `apktool`, `keytool`, `apksigner` / `uber-apk-signer` | Bung/sửa Smali & `AndroidManifest.xml`, build lại và ký APK mới |
| **Trung bình** | **Ghidra** / **IDA** (cho `lib/*.so`) | Dịch ngược hàm native C/C++ gọi qua JNI |
| **Nâng cao** | **Frida**, **Objection**, **Emulator (Android Studio / Genymotion / Waydroid)** | Hook sửa giá trị trả về lúc app đang chạy, bypass Root Detection / SSL Pinning / Anti-Frida |

## 4. Mẹo thực chiến
- **Kiểm tra `assets/`, `res/raw/` và `BuildConfig` trước khi đọc code phức tạp:** Nhiều bài nhập môn giấu khóa AES, URL backend hoặc file `.db`/`.json` chứa flag ngay trong `res/values/strings.xml` hoặc `assets/`.
- **Mẹo tìm nhanh trong `jadx-gui`:** Nhấn `Ctrl+Shift+F` (Text Search) tìm thông báo lỗi trên giao diện (như `"Invalid"`, `"Try again"`, `"Flag"`) hoặc tìm từ khóa `loadLibrary`, `Cipher`, `SecretKeySpec`, `MessageDigest`.
- **Không đoán tên hàm JNI:** Mở mục `Exports` trong Ghidra đối với file `.so`: hoặc nó mang tên dài `Java_com_example_app_MainActivity_check`, hoặc nó nằm trong `JNI_OnLoad` gọi `RegisterNatives` (khi hàm native bị ẩn tên).
- **Trình giả lập không cài được hoặc báo kiến trúc ARM:** Nếu PC dùng CPU x86_64 mà APK chỉ có `lib/armeabi-v7a` / `arm64-v8a` (không có `x86_64`), chọn ảnh hệ thống Android Emulator hỗ trợ **ARM translation** (hoặc chạy trên máy Android thật đã root / emulator ARM).
