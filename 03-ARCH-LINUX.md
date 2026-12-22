# 03 — Instalasi Arch Linux

## Status
- [x] Image `archlinux/archlinux:latest` berhasil diunduh dan diekstrak.
- [x] Instalasi image tersebut dihapus oleh pengguna.
- [x] `proot-distro list` mengonfirmasi: `No containers are installed.`
- [ ] Memasang rootfs Arch Linux ARM64 resmi.
- [ ] Berhasil masuk ke shell Arch Linux.
- [ ] Inisialisasi keyring dan pembaruan paket.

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

## Rencana pemasangan ARM64 native
Arch Linux ARM menyediakan root filesystem Generic AArch64:
`http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz`

PRoot-Distro versi 5 mendukung instalasi langsung dari URL arsip rootfs dan opsi `--name`. Perintah yang akan diuji:
```sh
proot-distro install http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz --name archlinux
```
Dokumentasi PRoot-Distro: https://github.com/termux/proot-distro
Dokumentasi resmi Arch Linux ARM: https://archlinuxarm.org/platforms/armv8/generic

Catatan: arsip resmi Arch Linux ARM dibuat untuk perangkat AArch64 generik. Dalam PRoot, kernel tetap memakai kernel Android; rootfs menyediakan userspace ARM64.

## Langkah berikutnya
Jalankan instalasi URL di atas dan pastikan proses selesai. Setelah itu uji login sebelum melakukan konfigurasi paket.
