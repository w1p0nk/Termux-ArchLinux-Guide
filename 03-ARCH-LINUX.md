# 03 — Instalasi dan pemeliharaan Arch Linux ARM64

## Status terverifikasi
- [x] Root filesystem resmi Arch Linux ARM Generic AArch64 dipasang melalui PRoot-Distro.
- [x] Login berhasil dengan `proot-distro login archlinux`.
- [x] `uname -m` menghasilkan `aarch64`.
- [x] Keyring diinisialisasi dengan `pacman-key --init`.
- [x] Kunci Arch Linux ARM dimuat dengan `pacman-key --populate archlinuxarm`.
- [x] Paket sistem diperbarui; pengguna kemudian memasang paket-paket desktop dan pengembangan yang diperlukan.
- [x] Arch Linux berjalan sebagai userspace ARM64 di atas kernel Android melalui PRoot.

## Percobaan image yang tidak cocok
Image `archlinux/archlinux:latest` yang dicoba sebelumnya membutuhkan emulasi x86-64. Login menampilkan pesan bahwa `qemu-user-x86-64` tidak terpasang. Image tersebut dihapus; pendekatan ini tidak dilanjutkan.

## Instalasi Arch Linux ARM64
Root filesystem resmi yang digunakan:
`http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz`

Perintah:
```sh
proot-distro install http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz --name archlinux
```

Hasil yang tercatat saat instalasi:
- Arsip sekitar 790.9 MiB berhasil diunduh dan diekstrak.
- PRoot-Distro menampilkan `Finished installation.`.

## Login dan verifikasi
```sh
proot-distro login archlinux
uname -m
```

Hasil:
```text
aarch64
```

Catatan: PRoot tidak mengganti kernel Android. Arch Linux menyediakan userspace ARM64.

## Keyring
Perintah yang berhasil dijalankan:
```sh
pacman-key --init
pacman-key --populate archlinuxarm
```

Keduanya selesai tanpa kegagalan yang menghentikan proses.

## Pemeliharaan paket
Perintah pembaruan:
```sh
pacman -Syu
```

Gunakan perintah tersebut secara berkala. Jika pacman meminta konfirmasi, baca perubahan sebelum menyetujui. Jangan mematikan proses pembaruan di tengah jalan.

## Paket dan aplikasi yang sudah dipasang dalam sesi konfigurasi
Berdasarkan sesi terminal dan konfigurasi yang berhasil:
- Neovim 0.13.0 (paket Arch ARM64).
- Python dan Python LSP Server (`python-lsp-server`).
- Pyflakes (`python-pyflakes`).
- Black (`python-black`).
- Git dan LazyGit.
- Paket pendukung desktop XFCE dan Termux:X11.

Versi yang pernah diverifikasi:
- Neovim: 0.13.0-1.
- python-lsp-server: 1.15.0.
- Black: 26.12.0.
- LazyGit: v0.68.0.

## Cara masuk dan keluar
Dari Termux:
```sh
proot-distro login archlinux
```
Keluar dari shell Arch:
```sh
exit
```

## Catatan keselamatan
- Jangan menjalankan perintah penghapusan rootfs kecuali memang ingin menghapus seluruh lingkungan Arch.
- Jangan menyalin perintah dari sumber tidak dikenal tanpa memeriksa isinya.
- Simpan daftar paket dan konfigurasi penting secara terpisah dari data rahasia.
