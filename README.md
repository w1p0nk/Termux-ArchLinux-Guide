# Panduan Termux + Arch Linux ARM64 + Termux:X11

Dokumentasi pembelajaran dan konfigurasi lingkungan Linux di Android. Ruang lingkup repositori ini hanya Termux, Arch Linux ARM64, Termux:X11, XFCE, Neovim, Git, dan eksperimen userspace Linux terisolasi di Termux.

## Mulai dari sini

Buka **[BUKU_BELAJAR.md](BUKU_BELAJAR.md)**. Dokumen tersebut berisi peta materi, status yang sudah diuji, titik terakhir belajar, dan pesan untuk melanjutkan di chat baru.

## Urutan panduan

1. [Persiapan dan reset Termux](01-PERSIAPAN.md)
2. [Paket dasar Termux](02-PAKET-DASAR.md)
3. [Instalasi dan pemeliharaan Arch Linux ARM64](03-ARCH-LINUX.md)
4. [Termux:X11 dan XFCE](04-TERMUX-X11.md)
5. [Kustomisasi desktop XFCE](06-DESKTOP.md)
6. [Neovim untuk coding](07-NEOVIM.md)
7. [Git dari dasar sampai merge conflict](08-GIT.md)
8. [Troubleshooting](05-TROUBLESHOOTING.md)
9. [Pengujian GLIBC 2.44 di Termux ARM64](09-GLIBC-2.44-TESTING.md)
10. [GLIBC 2.44 Android Experiment 4 — Build dan Validasi Runtime](10-GLIBC-2.44-ANDROID-EXP4.md)
11. [Mikrofon Android ke Audacity di Arch PRoot](11-AUDIO-ANDROID-MICROPHONE-ARCH-AUDACITY.md)

## Lingkungan yang sudah terkonfirmasi

- Android 14 + Termux.
- Arch Linux ARM64 melalui PRoot-Distro.
- Userspace `aarch64`.
- Termux:X11 display `:1`.
- XFCE 4.20.
- Kali Dark, Flat-Remix-Blue-Dark, wallpaper bergaya Kali.
- Terminal Dracula dan MesloLGS Nerd Font Mono ukuran 11.
- Neovim 0.13.0-1, Python LSP, Pyflakes, Black, Gitsigns, LazyGit.
- GLIBC 2.44 berhasil menjalankan kumpulan program uji terisolasi di Termux; cakupan dan batas kesimpulan dijelaskan di dokumen pengujian.
- GLIBC 2.44 Android Experiment 4 berhasil dibangun di Arch PRoot dan lulus sejumlah pengujian native Termux serta aplikasi Arch melalui loader; konteks dan batas tiap pengujian dipisahkan dalam dokumen Experiment 4.
- Pengujian GUI terbatas melalui loader Experiment 4 di Arch PRoot juga lulus untuk GTK3/Mousepad, Qt5, Qt6, Fontconfig, Pango rendering, dan XFCE; soak test desktop 30 menit menghasilkan 60/60 sampel PASS. Rincian dan caveat ada di dokumen Experiment 4.
- Mikrofon Android berhasil direkam dari terminal Arch melalui Termux:API, dikonversi dengan FFmpeg, lalu dibuka dan diputar terdengar di Audacity. Alur otomatis `record-audio 10` juga berhasil; belum membuktikan input mikrofon live langsung ke Audacity.

## Standar isi dokumentasi

- Perintah diberi label jelas: **Termux**, **Arch**, atau **Neovim**.
- Tutorial berisi urutan langkah, tujuan, dan cara verifikasi.
- Hanya hasil yang pernah diuji yang ditandai selesai.
- Detail yang belum ditemukan ditandai belum diverifikasi, bukan diisi dengan tebakan.
- Jangan memasukkan password, token, private key, atau keystore ke repository.
- Setelah sesi belajar, perbarui materi dan buku induk.
