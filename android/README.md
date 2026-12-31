# pypath Android

Aplikasi Android untuk pypath — Belajar Python dari Nol.

## Implementasi

- Kotlin + Android WebView.
- Website asli dipindahkan ke `app/src/main/assets/index.html` tanpa mengubah konten HTML/CSS/JavaScript.
- Pyodide tetap menggunakan distribusi CDN resmi yang direferensikan oleh website.
- JavaScript dan DOM Storage aktif agar interpreter dan LocalStorage tetap berfungsi.
- Splash screen native dan launcher icon bertema pypath.
- Package: `com.pypath.app`.

## Build lokal

1. Siapkan JDK 17, Android SDK 35, dan Gradle 8.9.
2. Buka folder `android/` di Android Studio.
3. Jalankan `gradle assembleDebug` atau `gradle assembleRelease`.

APK release berada di `app/build/outputs/apk/release/app-release.apk`.

## GitHub Actions

Workflow mengikuti pola CI/release KeepLife:
- Push ke `main` yang mengubah `android/**` atau workflow ini akan menjalankan build APK.
- Pull request membangun APK preview sebagai Actions Artifact.
- Build push yang berhasil memperbarui GitHub Release `latest` dan melampirkan APK `PyPath-<version>.apk`.
- Build menggunakan debug signing key untuk distribusi preview. Gunakan keystore privat dan GitHub Actions Secrets sebelum distribusi production.

## Catatan kompatibilitas

Pyodide dan Google Fonts membutuhkan koneksi internet saat pertama kali dimuat. Progres dan draf tetap menggunakan LocalStorage WebView pada perangkat. Pengujian runtime di perangkat Android fisik tetap diperlukan untuk memastikan interpreter Python, clipboard, penyimpanan, dan rotasi bekerja sesuai harapan.
