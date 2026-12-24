# Termux + Arch Linux ARM64 + Termux:X11

Dokumentasi instalasi, konfigurasi, pemeliharaan, dan pembelajaran lingkungan Termux + Arch Linux ARM64 di Android.

## Buku induk
Mulai dari [BUKU_BELAJAR.md](BUKU_BELAJAR.md) untuk melihat status, urutan materi, dan titik terakhir belajar.

## Urutan dokumentasi
1. [Persiapan Termux](01-PERSIAPAN.md)
2. [Paket dasar Termux](02-PAKET-DASAR.md)
3. [Instalasi dan pemeliharaan Arch Linux ARM64](03-ARCH-LINUX.md)
4. [Termux:X11 dan XFCE](04-TERMUX-X11.md)
5. [Kustomisasi desktop](06-DESKTOP.md)
6. [Neovim untuk coding](07-NEOVIM.md)
7. [Git dan latihan konflik merge](08-GIT.md)
8. [Pemecahan masalah](05-TROUBLESHOOTING.md)

## Prinsip pencatatan
- Satu langkah per satu waktu; verifikasi hasil sebelum lanjut.
- Bedakan status **selesai**, **belum diverifikasi**, dan **rencana**.
- Catat perintah dan hasil yang benar-benar terlihat.
- Jangan simpan password, token, private key, atau keystore di repository.
- Setelah sesi belajar, perbarui buku induk dan dokumen materi terkait.

## Lingkungan yang sudah terkonfirmasi
- Android 14 dan Termux.
- Arch Linux ARM64 melalui PRoot-Distro.
- Arsitektur userspace: `aarch64`.
- Termux:X11 dengan display `:1`.
- XFCE 4.20.
- Neovim 0.13.0 pada Arch ARM64.
