# AuraFlix Mobile — Kênh phát hành

APK chính thức cho **điện thoại Android** của AuraFlix (cài song song với bản TV).

🌐 **Trang giới thiệu & tải nhanh:** <https://haokiet97.github.io/auraflix_mobile_release/>

📘 **Hướng dẫn phát hành:** [`RELEASE_GUIDE.md`](RELEASE_GUIDE.md)

## Tải bản mới nhất

➡️ **https://github.com/haokiet97/auraflix_mobile_release/releases/latest**

| Phiên bản | APK | Dung lượng |
|---|---|---|
| 1.3.1 | `AuraFlixMobile-1.3.1.apk` | 3.17 MB |
| 1.3.0 | `AuraFlixMobile-1.3.0.apk` | 3.16 MB |
| 1.2.0 | `AuraFlixMobile-1.2.0.apk` | 3.16 MB |
| 1.1.0 | `AuraFlixMobile-1.1.0.apk` | 3.13 MB |
| 1.0.3 | `AuraFlixMobile-1.0.3.apk` | 3.07 MB |
| 1.0.2 | `AuraFlixMobile-1.0.2.apk` | 3.07 MB |
| 1.0.1 | `AuraFlixMobile-1.0.1.apk` | 3.07 MB |
| 1.0.0 | `AuraFlixMobile-1.0.0.apk` | 3.07 MB |

## Có gì mới ở v1.3.1

- **Ký bằng release keystore riêng** thay cho debug keystore; giảm cảnh báo “debug certificate”.
- Giữ nguyên tính năng v1.3.0: tự kết nối lại TV, nhớ nhiều TV, quản lý TV đã lưu.
- **Phải gỡ app cũ trước khi cài** vì đổi chữ ký; dữ liệu cục bộ sẽ mất.
- Xem chi tiết: [`docs/RELEASE_NOTES_mobile_v1.3.1.md`](docs/RELEASE_NOTES_mobile_v1.3.1.md) và [`CAST.md`](CAST.md)

## Mã Downloader

Mã rút gọn: **`6988906`** (hoặc `aftv.news/6988906`).

> Mã này trỏ tới APK **AuraFlix TV** để cài trên TV box. Trên điện thoại, hãy tải APK Mobile ở mục **Releases** bên dưới.

## Cài đặt

1. Tải APK ở mục **Releases**.
2. **Nếu đang dùng bản cũ (debug key): gỡ app AuraFlix Mobile trước.** Bản v1.3.1 đổi chữ ký nên không cài đè được; dữ liệu cục bộ sẽ mất.
3. Mở tệp trên điện thoại; nếu bị chặn, bật *Cài đặt → Bảo mật → Cài đặt ứng dụng không rõ nguồn gốc*.
4. Từ v1.3.1 trở đi, các bản sau cài đè giữ nguyên dữ liệu.

Hoặc qua ADB:

```bash
adb uninstall com.auraflix.mobile   # chỉ cần khi nâng từ bản debug key
adb install AuraFlixMobile-1.3.1.apk
```

## Cập nhật trong ứng dụng

AuraFlix Mobile tự kiểm tra repo này trong **Cài đặt → Cập nhật ứng dụng**, tải APK có tiến độ,
xác thực SHA-256 rồi mở trình cài đặt hệ thống.

- Package: `com.auraflix.mobile`
- Yêu cầu: Android 5.0 (API 21) trở lên
- Ký bằng release keystore riêng (không dùng debug key)

## Lưu ý

Ứng dụng chỉ là trình duyệt nội dung, không lưu trữ hay phát tán phim.
Toàn bộ nội dung và bản quyền thuộc về các nhà cung cấp gốc.
