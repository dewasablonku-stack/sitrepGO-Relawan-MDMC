# sitrepGO! Relawan-MDMC — Build APK via GitHub Actions

Paket proyek ini sudah siap dipakai untuk mem-build file **`sitrepGO-Relawan-MDMC.apk`** secara otomatis di GitHub Actions menggunakan Capacitor 6.

## Informasi Aplikasi
- **Nama Aplikasi**: `sitrepGO! Relawan-MDMC`
- **Package ID**: `id.mdmc.pekalongan.sitrepgo`
- **Versi Web App**: `2026.12.31.49`
- **Icon**: Sudah terpasang di `android-icons/` (semua ukuran mipmap + adaptive foreground) dan `www/icons/`

## Cara Build APK di GitHub
1. Buat repository baru di GitHub (Public atau Private).
2. Ekstrak seluruh isi file ZIP ini dan upload ke root repository (pastikan folder `.github/workflows/build-apk.yml` ikut ter-upload).
3. Buka tab **Actions** di repository GitHub Anda.
4. Workflow **Build Android APK (sitrepGO! Relawan-MDMC)** akan berjalan otomatis (atau klik **Run workflow** untuk menjalankan manual).
5. Tunggu ±3–5 menit hingga tanda centang hijau muncul.
6. Klik hasil build, lalu unduh **Artifacts → `sitrepGO-Relawan-MDMC-APK`**.
7. Ekstrak ZIP artifact tersebut untuk mendapatkan file **`sitrepGO-Relawan-MDMC.apk`**, lalu install di HP Android.

## Cara Memperbarui Aplikasi di Kemudian Hari
Cukup ganti file `www/index.html` dan `www/sw.js` di repository GitHub, lalu commit ke branch `main` — APK versi baru akan otomatis terbangun ulang.
