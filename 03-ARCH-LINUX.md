# 03 — Instalasi Arch Linux

## Status
- [x] Percobaan image `archlinux/archlinux:latest` selesai diunduh/diekstrak, tetapi tidak dapat login karena memerlukan emulator x86-64.
- [x] Image x86-64 dihapus; `proot-distro list` mengonfirmasi tidak ada container tersisa.
- [x] Root filesystem resmi Arch Linux ARM Generic AArch64 berhasil dipasang melalui URL.
- [x] Berhasil masuk ke shell Arch Linux dengan `proot-distro login archlinux`.
- [x] Arsitektur terverifikasi: perintah `uname -m` menghasilkan `aarch64`.
- [ ] Inisialisasi keyring dan pembaruan paket.
- [ ] Instalasi Termux:X11 dan desktop XFCE.

## Percobaan image x86-64
Perintah:
```sh
proot-distro install --override-alias archlinux archlinux/archlinux:latest
```
Instalasi selesai, tetapi login menampilkan:
```text
Error: selected container requires emulator package 'qemu-user-x86-64' which is not installed.
```
Image tersebut memerlukan emulasi x86-64 pada perangkat Android ARM64. Pengguna memilih menghapus image ini dan tidak memasang QEMU.

## Instalasi Arch Linux ARM64 resmi
Root filesystem resmi Arch Linux ARM Generic AArch64:
`http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz`

Perintah:
```sh
proot-distro install http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz --name archlinux
```

Hasil pada perangkat:
- Arsip berhasil diunduh: **790.9 MiB**.
- Root filesystem berhasil diekstrak.
- Konfigurasi `/etc/resolv.conf` dan `/etc/hosts` diperbarui.
- UID dan GID khusus Android didaftarkan.
- PRoot-Distro menampilkan **`Finished installation.`**.

## Login dan verifikasi arsitektur
Perintah:
```sh
proot-distro login archlinux
uname -m
```

Hasil aktual:
```text
[root@localhost ~]# uname -m
aarch64
```
Artinya shell Arch Linux ARM64 berhasil dijalankan dan userspace terdeteksi sebagai AArch64.

Catatan: dalam PRoot, kernel tetap menggunakan kernel Android. Rootfs Arch Linux ARM menyediakan userspace ARM64.

## Langkah berikutnya
Inisialisasi keyring Arch Linux ARM, lalu perbarui paket. Lakukan bertahap dan periksa hasil setiap perintah.

## Referensi
- PRoot-Distro: https://github.com/termux/proot-distro
- Arch Linux ARM Generic AArch64: https://archlinuxarm.org/platforms/armv8/generic

## Inisialisasi Arch Linux ARM64

- [x] Berhasil login ke container `archlinux`.
- [x] Verifikasi arsitektur dengan `uname -m`; hasil `aarch64`.
- [x] Menjalankan `pacman-key --init`; pembuatan master key dan pembaruan trust database selesai.
- [x] Mendaftarkan kunci resmi dengan `pacman-key --populate archlinuxarm`; kunci diimpor, ditandatangani lokal, dan trust database diperbarui.
- [ ] Memperbarui sistem dengan `pacman -Syu`.
