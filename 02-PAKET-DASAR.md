# 02 — Paket dasar Termux

## Status
- [x] Termux diperbarui dengan `pkg update && pkg upgrade -y`.
- [x] Paket dasar `proot-distro`, `wget`, `curl`, `git`, dan `nano` dipasang.
- [x] PRoot-Distro digunakan untuk memasang dan menjalankan Arch Linux ARM64.

## Perintah instalasi yang tercatat
Jalankan di **Termux**, bukan di shell Arch:
```sh
pkg update && pkg upgrade -y
pkg install proot-distro wget curl git nano -y
```

## Verifikasi
```sh
proot-distro list
```
Daftar tersebut dipakai untuk memeriksa distribusi yang tersedia/terpasang.

## Catatan
- Perintah `pkg` adalah pengelola paket Termux.
- Perintah `pacman` digunakan di dalam Arch Linux.
- Jangan mencampur perintah Termux dan Arch; perhatikan prompt shell sebelum menjalankan perintah.
