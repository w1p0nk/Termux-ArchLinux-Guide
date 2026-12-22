# 03 — Instalasi Arch Linux

## Status
- [x] Image `archlinux/archlinux:latest` berhasil diunduh dan diekstrak.
- [x] Instalasi image tersebut dihapus oleh pengguna.
- [x] `proot-distro list` mengonfirmasi: `No containers are installed.`
- [ ] Memasang Arch Linux ARM64 native.
- [ ] Berhasil masuk ke shell Arch Linux.
- [ ] Sinkronisasi dan pembaruan paket Arch Linux.

## Percobaan image x86-64
Perintah yang digunakan:
```sh
proot-distro install --override-alias archlinux archlinux/archlinux:latest
```
PRoot-Distro menampilkan `Finished installation.`, tetapi saat login muncul:
```text
Error: selected container requires emulator package 'qemu-user-x86-64' which is not installed.
```
Image tersebut memerlukan emulasi x86-64 pada perangkat Android ARM64. Pengguna memilih menghapus instalasi ini dan tidak memasang QEMU.

## Rencana pemasangan ARM64
Gunakan root filesystem resmi Arch Linux ARM Generic AArch64, bukan image Docker yang arsitekturnya belum terbukti cocok. Dokumentasi resmi menyediakan tarball `ArchLinuxARM-aarch64-latest.tar.gz` dan langkah ekstraksi sebagai root. Untuk lingkungan Termux/PRoot, proses penyiapan rootfs perlu disesuaikan dan diverifikasi sebelum dijalankan.

Referensi resmi: https://archlinuxarm.org/platforms/armv8/generic

## Langkah berikutnya
Siapkan rootfs Arch Linux ARM64 native untuk PRoot-Distro. Verifikasi format arsip dan perintah impor sebelum menjalankan instalasi.
