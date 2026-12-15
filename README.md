# Kitchen of God RNG

Game RNG masak-masak bertema kuliner absurd dan masakan dewa. Masak, kumpulkan 12 makanan dari yang paling umum sampai Ambrosia (1 in 100.000), rakit alat masak, dan lengkapi buku resep.

## Install di Android
1. Buka halaman [Releases](../../releases/latest).
2. Unduh `dapur-dewa.apk` di bagian Assets.
3. Buka file-nya, lalu izinkan install dari sumber tidak dikenal kalau diminta.

## Update game
Ubah `www/index.html` lalu push ke `main`. Build berjalan otomatis (sekitar 5 menit) dan APK baru muncul di Releases. Install di atas versi lama, progres tetap aman.

## Isi repo
- `www/index.html`: seluruh game (HTML, CSS, JS dalam satu file)
- `capacitor.config.json`, `package.json`: pengaturan aplikasi Android
- `.github/workflows/build-apk.yml`: build APK otomatis
