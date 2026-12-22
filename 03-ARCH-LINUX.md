# 03 — Instalasi Arch Linux

## Status
- [x] Image `archlinux/archlinux:latest` berhasil diunduh dan diekstrak.
- [x] Instalasi tersebut kemudian dihapus oleh pengguna.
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
Artinya image tersebut memerlukan emulasi x86-64 pada perangkat Android ARM64. Pengguna memilih menghapus instalasi ini dan tidak memasang QEMU.

## Langkah berikutnya
Pilih image Arch Linux yang mendukung ARM64 secara native. Verifikasi dukungan arsitektur dan sintaks PRoot-Distro sebelum menjalankan instalasi berikutnya.
