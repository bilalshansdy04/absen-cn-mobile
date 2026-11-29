# Changelog

Seluruh perubahan penting pada aplikasi mobile **Presensi Lapangan** (`absen-cn-mobile`) dicatat di sini.

## [v1.1.1] - 2026-11-29
### Perbaikan & Rilis
- Menyelaraskan versi aplikasi di `pubspec.yaml` (`1.1.0+2`).
- Mengatur workflow GitHub Actions agar otomatis meneruskan `--build-name` dan `--build-number` dari tag rilis sehingga Info Aplikasi Android menampilkan versi sesuai tag.
- Menambahkan `CHANGELOG.md`.

## [v1.1.0] - 2026-11-27
### Fitur Baru
- Menambahkan **Animated Floating Pill Bottom Navigation Bar** dengan transisi fade + slide untuk 3 tab: **Beranda**, **Riwayat**, dan **Profil**.
- Tab **Profil** menyediakan informasi akun & role, menu **Ubah Kata Sandi**, dan **Keluar dari Akun**.
- Menghapus tombol pengaturan server (ikon ⚙) dari layar Login.
- Menambahkan `--android-skip-build-dependency-validation` pada workflow build APK release.
- Memperbarui pengujian E2E Flutter (`test/e2e_flow_test.dart`) untuk navigasi 3 tab.

## [v1.0.2] - 2026-11-26
### Perbaikan
- Menghapus unused import `flutter_test` di `integration_test/app_test.dart` agar `flutter analyze --no-fatal-infos` lulus di CI.

## [v1.0.1] - 2026-11-26
### Perbaikan
- Menambahkan `--no-fatal-infos` pada `flutter analyze` di GitHub Actions untuk menangani info depresiasi Flutter SDK terbaru.

## [v1.0.0] - 2026-11-26
### Rilis Awal
- Inisialisasi proyek Flutter dengan izin kamera & lokasi, ikon launcher, dan splash screen.
- Autentikasi JWT (`flutter_secure_storage`) dan wajib ganti kata sandi saat login pertama.
- Beranda presensi dengan jam server WIB, kartu aksi tunggal (`Check-In` / `Check-Out` / `Selesai`), ringkasan kerja 30 hari, serta pratinjau foto `In` / `Out`.
- Kamera depan in-app dengan anti-Fake GPS (`isMocked`), *reverse geocoding* di perangkat, kompresi foto `< 1.5 MB`, dan pratinjau **Ambil Ulang / Upload**.
- Default `API_BASE_URL` ke `https://absen-cn-web-admin.vercel.app` dengan dukungan override `--dart-define`.
- Workflow GitHub Actions untuk build & release APK otomatis.
