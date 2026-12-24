# 04 — Termux:X11 dan desktop XFCE

## Status terkonfirmasi
- [x] Termux:X11 digunakan sebagai server tampilan grafis.
- [x] Desktop XFCE 4.20 berhasil dijalankan di Arch Linux ARM64.
- [x] Sesi tampilan menggunakan display `:1`.
- [x] Pengguna berhasil melihat desktop XFCE dari perangkat Android.

## Konsep
Termux menjalankan PRoot-Distro untuk Arch Linux. Termux:X11 menyediakan tampilan X server, sedangkan XFCE adalah lingkungan desktop yang berjalan di userspace Arch.

## Informasi lingkungan
- Display: `:1`
- Desktop: XFCE 4.20
- Arsitektur userspace: AArch64

## Catatan operasional
Perintah untuk memulai atau menghentikan sesi dapat bergantung pada skrip dan konfigurasi lokal yang sudah dibuat. Pertahankan konfigurasi yang saat ini berfungsi; jangan menggantinya dengan tutorial lain tanpa memeriksa file konfigurasi aktif.

## Belum didokumentasikan lengkap
- Perintah final yang dipakai untuk start/stop sesi.
- Nama paket X11/XFCE yang terpasang secara lengkap.
- Pengaturan resolusi dan variabel lingkungan tambahan.

Bagian tersebut perlu dicatat dari konfigurasi aktual, bukan ditebak.
