# Android Reverse: `apktool`, `jadx`, Smali Patching & `Frida`

## 1. Bung, Sửa Smali & Ký lại APK (Trung bình)
### Bung & Đóng gói lại
1. Bung APK (giữ nguyên cấu trúc tài nguyên & Smali):
   `apktool d target.apk -o app_src`
2. Tìm và đọc các điểm nhạy cảm trong `app_src/`:
   - `AndroidManifest.xml`: xem `android:debuggable`, `exported="true"`, custom `scheme://` (deep link).
   - `smali*/.../*.smali`: nếu thấy kiểm tra điều kiện kiểu `if-nez v0, :cond_fail` (nhảy nếu khác 0), có thể đảo thành `if-eqz` hoặc xóa lệnh kiểm tra (*patching*).
3. Đóng gói lại APK sau khi sửa:
   `apktool b app_src -o patched.apk`
4. Căn chỉnh & Ký APK (Android **từ chối cài** APK chưa ký):
   - Cách gọn nhất: `java -jar uber-apk-signer.jar --apks patched.apk`
   - Hoặc thủ công: `zipalign -p -f 4 patched.apk aligned.apk` rồi `apksigner sign --ks debug.keystore aligned.apk`.

## 2. Lệnh `adb` cốt lõi khi test động
- Liệt kê thiết bị/emulator đang nối: `adb devices`
- Cài APK: `adb install -r app-aligned-debugSigned.apk`
- Xem log app đang chạy (rất hay lộ flag hoặc debug log): `adb logcat | grep -iE "flag|ctf|tag_name"`
- Mở thẳng 1 Activity bị ẩn (`exported="true"`):
  `adb shell am start -n com.example.app/.SecretActivity`
- Mở Deep Link ẩn:
  `adb shell am start -a android.intent.action.VIEW -d "ctf://open?admin=true"`
- Lấy dữ liệu app lưu trên máy (nếu có quyền root hoặc debuggable):
  `adb shell run-as com.example.app ls /data/data/com.example.app/shared_prefs/`

## 3. Frida Dynamic Hooking (Nâng cao)
### Mục đích
Thay vì sửa file APK rồi ký lại, **Frida** tiêm một đoạn JavaScript nhỏ trực tiếp vào tiến trình app đang chạy để:
- In ra tham số và kết quả của bất kỳ hàm Java/Native nào (như xem chuỗi đã giải mã trước khi so sánh).
- Ép hàm `isRooted()`, `isDebuggable()`, `verifyPin()` luôn trả về `false`/`true`.

### Quy trình chạy Frida cơ bản
1. Kiểm tra kiến trúc thiết bị: `adb shell getprop ro.product.cpu.abi` (ví dụ `arm64-v8a` hoặc `x86_64`).
2. Tải `frida-server` đúng phiên bản khớp với `frida --version` trên máy tính, đẩy vào `/data/local/tmp/` và chạy với quyền root (`chmod +x` → `./frida-server &`).
3. Tìm tên package app: `frida-ps -Uai`
4. Chạy script hook (`hook.js`) ngay lúc khởi động app:
   `frida -U -f com.example.app -l hook.js`

### Mẫu khung hook Java cơ bản (dễ đọc cho người mới)
```javascript
Java.perform(function () {
    // Trỏ tới đúng lớp trong jadx-gui
    var TargetClass = Java.use("com.example.app.Checker");
    // Ghi đè hàm check(String) để in đầu vào và ép kết quả trả về true
    TargetClass.check.implementation = function (input) {
        console.log("[+] Input passed to check(): " + input);
        var res = this.check(input);
        console.log("[+] Original return: " + res);
        return true;
    };
});
```
*(Nếu gặp bài kiểm tra SSL Pinning hoặc chống Frida ở tầng `.so`, dùng `objection -g com.example.app explore` → `android sslpinning disable`, hoặc hook `strstr`/`open` trong `libc.so` để ẩn chuỗi `"frida"` trong `/proc/self/maps`.)*
