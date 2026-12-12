# Kasirin untuk Android (Play Store)

Proyek ini membungkus web Kasirin (https://maliknazif123.github.io/Kasirin/) jadi aplikasi Android pakai **Trusted Web Activity** (cara resmi Google, library `androidbrowserhelper`). Jadi kalau web di-update, aplikasi di HP ikut ter-update tanpa upload ulang.

- Package: `io.github.maliknazif123.kasirin` (nggak bisa diganti setelah rilis)
- minSdk 24 (Android 7+), targetSdk 35, AGP 8.9.1, Gradle 8.11.1

## 0. Cara paling cepat nyoba di HP (tanpa Android Studio)
Tiap ada perubahan di folder `android/`, GitHub otomatis build APK tes dan taruh di
https://github.com/Maliknazif123/Kasirin/releases/tag/android-tes
Buka link itu di HP Android → download `kasirin-tes.apk` → izinkan "instal dari sumber tidak dikenal" → buka.
(APK tes ini bukan buat Play Store; Play Store butuh AAB yang ditandatangani, lihat langkah 1.)

## 1. Build di Android Studio
1. Buka Android Studio → **Open** → pilih folder `android/` ini.
2. Tunggu Gradle sync selesai (pertama kali agak lama, download library).
3. Coba di HP: colok HP (USB debugging nyala) → tombol ▶ Run.
4. Buat file buat Play Store: **Build → Generate Signed App Bundle / APK → Android App Bundle**.
   - Bikin keystore baru (`kasirin.jks`). **Simpan file + password-nya baik-baik, jangan di-upload ke GitHub.** Hilang = nggak bisa update aplikasi.
   - Pilih `release`. Hasilnya `app/release/app-release.aab`.

**Opsional, AAB tanda tangan otomatis dari GitHub:** isi 4 secret di repo (Settings → Secrets and variables → Actions): `KEYSTORE_BASE64` (isi file .jks di-base64), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Habis itu AAB di tab Actions → artifact `kasirin-release-aab` udah siap upload.

## 2. Hilangkan address bar (Digital Asset Links)
Tanpa langkah ini aplikasi tetap jalan, tapi di atas muncul bar alamat kayak browser.

1. Di Play Console: **Setup → App signing**, salin **SHA-256 certificate fingerprint** (App signing key).
2. Bikin repo GitHub baru bernama persis `Maliknazif123.github.io` (public), aktifkan Pages.
3. Isi file `.well-known/assetlinks.json` di repo itu (template ada di `assetlinks.json` folder ini), ganti `SHA256_DARI_PLAY_CONSOLE`.
4. Tambah file kosong `.nojekyll` di root repo itu (biar folder `.well-known` ikut ke-publish).
5. Cek: https://maliknazif123.github.io/.well-known/assetlinks.json harus kebuka.

Kalau mau tes di HP sebelum upload, tambahin juga SHA-256 dari keystore kamu sendiri (Android Studio → Gradle → signingReport, atau `keytool -list -v -keystore kasirin.jks`).

## 3. Upload ke Play Store
1. Daftar akun developer di https://play.google.com/console (bayar sekali, sekitar $25).
2. **Create app** → nama "Kasirin - Kasir Gratis UMKM", bahasa Indonesia, Gratis.
3. Isi Store listing pakai bahan di `promo/playstore/` dan teks di `promo/PROMOSI.md`.
4. Isi Data safety: data disimpan di HP pengguna, tidak dikumpulkan server. URL kebijakan privasi: https://maliknazif123.github.io/Kasirin/privacy/
5. Akun pribadi baru: **tes tertutup minimal 12 tester selama 14 hari** (Testing → Closed testing), baru bisa ajukan Production.
6. Tiap update kode Android: naikkan `versionCode` di `app/build.gradle`.

Catatan: fitur AI Momo hanya jalan di versi Claude artifact. Di aplikasi Android, Momo pakai mode sederhana (tetap paham "jual 2 kopi susu").
