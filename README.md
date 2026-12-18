# Azura APK

Aplikasi Android WebView untuk membuka UI server Azura di Termux (`http://127.0.0.1:5000/`).

- Package: `com.r9k.azura`
- minSdk: 24
- targetSdk / compileSdk: 34
- Label: **Azura**

## Fitur

- WebView fullscreen dengan JavaScript dan DOM storage aktif.
- Memuat `http://127.0.0.1:5000/`.
- Jika server lokal gagal diakses, otomatis menampilkan halaman offline `SERVER OFFLINE`.
- Tombol **BUKA TERMUX** membuka aplikasi Termux (`azura://open-termux`).
- Tombol **COBA LAGI** memuat ulang server lokal.
- Saat kembali ke aplikasi, halaman offline akan mencoba memuat ulang server.

## Build via GitHub Actions

1. Upload/simpan project ini ke repository GitHub (tidak perlu upload ke MediaFire).
2. Buka repository di GitHub, masuk ke tab **Actions**.
3. Pilih workflow **Build Azura APK**.
4. Klik **Run workflow** dan pilih branch utama.
5. Tunggu job selesai.
6. Buka hasil run, unduh artifact bernama **azura-apk**.
7. Ekstrak artifact tersebut untuk mendapatkan `app-debug.apk`.

Workflow menggunakan:

- Ubuntu runner terbaru
- JDK 17 (Temurin)
- Android SDK (`platforms;android-34`, `build-tools;34.0.0`)
- Gradle 8.7
- Perintah build: `gradle :app:assembleDebug --no-daemon`

## Cara pakai di HP

1. Install **Termux** dari F-Droid (gunakan Termux native, bukan proot).
2. Siapkan server Azura di Termux:
   ```bash
   bash ~/azura/setup.sh
   ```
   Script akan menyiapkan tool dan `~/azura.py` jika belum ada.
3. Jalankan server:
   ```bash
   python3 ~/azura.py
   ```
4. Install file `app-debug.apk` dari artifact GitHub Actions ke HP (izinkan instalasi dari sumber tidak dikenal bila diminta).
5. Buka aplikasi **Azura**.
6. Jika server sudah berjalan, UI Azura akan tampil di WebView.
7. Jika muncul halaman **SERVER OFFLINE**, tekan **BUKA TERMUX**, jalankan `python3 ~/azura.py`, lalu kembali ke aplikasi dan tekan **COBA LAGI**.

## Catatan

- APK ini adalah build debug dan hanya di-build melalui GitHub Actions.
- Jangan compile APK di Termux.
- Aplikasi mengizinkan HTTP cleartext khusus untuk kebutuhan server lokal `127.0.0.1`/`localhost`.
