# 06 — Kustomisasi desktop XFCE

Dokumen ini mencatat tampilan desktop Arch Linux yang dijalankan melalui Termux:X11.

## Tampilan yang sudah diterapkan

| Bagian | Pengaturan |
|---|---|
| Desktop | XFCE 4.20 |
| Tema GTK/window | Kali Dark |
| Ikon | Flat-Remix-Blue-Dark |
| Wallpaper | Wallpaper bergaya Kali |
| Panel | Dikustomisasi menyerupai panel Kali |
| Terminal | Palet warna Dracula |
| Font terminal | MesloLGS Nerd Font Mono |
| Ukuran font | 11 |
| Locale | UTF-8 berfungsi |

## 1. Tema Kali Dark

Tema Kali Dark sudah diterapkan melalui pengaturan tampilan XFCE.

Untuk memeriksa atau mengganti tema melalui antarmuka:
1. Buka **Settings Manager** XFCE.
2. Buka **Appearance**.
3. Pada tab **Style**, pilih tema Kali Dark jika tersedia.
4. Periksa tampilan jendela dan kontrol aplikasi.

Nama tema di daftar harus cocok dengan tema yang benar-benar terpasang. Jangan memilih tema lain hanya karena namanya mirip.

## 2. Ikon Flat-Remix-Blue-Dark

Ikon Flat-Remix-Blue-Dark sudah dipakai sebagai tema ikon.

Pemeriksaan/pengaturan melalui GUI:
1. Buka **Settings Manager**.
2. Pilih **Appearance**.
3. Buka tab **Icons**.
4. Pilih Flat-Remix-Blue-Dark.

## 3. Wallpaper

Wallpaper bergaya Kali sudah diterapkan. File wallpaper dan lokasi penyimpanannya belum dicatat secara pasti. Jangan menghapus file gambar sumber sebelum mengetahui lokasi dan memastikan wallpaper pengganti sudah berfungsi.

## 4. Panel XFCE

Panel sudah dikustomisasi agar tampil menyerupai panel Kali. Pengaturan panel XFCE tersimpan sebagai konfigurasi pengguna. Susunan item, ukuran, posisi, dan nama launcher belum direkam secara lengkap dalam riwayat, sehingga tidak dibuat-buat di sini.

Untuk membuka pengaturan panel:
- Klik kanan panel.
- Pilih **Panel > Panel Preferences**.
- Periksa tab Display, Items, dan Appearance.

Sebelum mengubah panel yang sudah berfungsi, catat atau salin konfigurasi yang ada.

## 5. Terminal Dracula

Terminal menggunakan palet warna Dracula. Ini adalah palet warna terminal, bukan berarti shell atau seluruh desktop menggunakan tema Dracula.

## 6. Font terminal

Font yang dipakai:
- MesloLGS Nerd Font Mono
- Ukuran 11

Font Nerd Font membantu menampilkan simbol dan ikon terminal. Jika simbol tidak tampil benar, periksa font terminal yang sedang dipilih sebelum mengubah konfigurasi shell.

## 7. UTF-8

UTF-8 sudah berfungsi pada lingkungan ini. Fastfetch pernah menampilkan locale `en_US.UTF-8`. Tidak perlu mengubah locale yang sudah bekerja hanya untuk mengikuti tutorial lain.

## 8. Data konfigurasi yang perlu dicatat saat audit perangkat

Bagian berikut sengaja ditandai belum lengkap karena path dan isi aktual belum terlihat dalam riwayat yang tersedia:
- Lokasi file wallpaper.
- Nama folder tema GTK yang aktif.
- Nama folder tema ikon yang aktif.
- Daftar item panel dan urutannya.
- File konfigurasi terminal Dracula.
- Lokasi file font MesloLGS Nerd Font Mono.
- Cara ekspor dan pemulihan konfigurasi XFCE.

## Status

- [x] Kali Dark.
- [x] Flat-Remix-Blue-Dark.
- [x] Wallpaper Kali-style.
- [x] Panel XFCE bergaya Kali.
- [x] Dracula terminal palette.
- [x] MesloLGS Nerd Font Mono ukuran 11.
- [x] UTF-8.
- [ ] Inventaris path dan backup konfigurasi aktual.
