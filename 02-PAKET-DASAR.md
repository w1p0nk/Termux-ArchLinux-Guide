# 02 — Paket dasar Termux

Semua perintah pada dokumen ini dijalankan di **Termux Android**, bukan di prompt Arch `root@localhost`.

## 1. Perbarui repositori dan paket

```sh
pkg update && pkg upgrade -y
```

Tunggu sampai proses selesai dan prompt Termux kembali. Pada sesi awal pernah muncul peringatan `makewhatis`; proses tetap berakhir dan prompt kembali.

## 2. Pasang alat dasar

```sh
pkg install proot-distro wget curl git nano -y
```

Fungsi:
- `proot-distro`: memasang dan menjalankan distribusi Linux dalam PRoot.
- `wget` dan `curl`: mengambil data dari internet.
- `git`: version control.
- `nano`: editor teks terminal.

## 3. Pasang komponen X11

Untuk menjalankan desktop Arch di Android, repository X11 dan paket Termux:X11 pernah dipasang:

```sh
pkg install x11-repo
pkg install termux-x11-nightly
```

Paket yang pernah diverifikasi:
- `x11-repo`
- `termux-x11-nightly 1.03.01+20261208-1_aarch64`

Aplikasi Android Termux:X11 juga digunakan untuk menampilkan desktop. Paket Termux dan aplikasi Android pendamping adalah dua komponen berbeda.

## 4. Periksa paket dan distro

```sh
proot-distro list
```

Perintah tersebut pernah menunjukkan distro `archlinux` terpasang.

Untuk memeriksa alat:
```sh
command -v proot-distro
command -v git
command -v curl
command -v wget
```

Jika sebuah perintah tidak mengeluarkan path, periksa apakah paketnya sudah terpasang.

## 5. Bedakan Termux dan Arch

| Lingkungan | Pengelola paket | Contoh |
|---|---|---|
| Termux | `pkg` | `pkg install git` |
| Arch Linux | `pacman` | `pacman -S neovim` |

Jangan jalankan perintah `pacman` di prompt Termux biasa. Masuk ke Arch terlebih dahulu:
```sh
proot-distro login archlinux
```

## 6. Paket Termux yang tercatat

Dari riwayat:
- proot-distro 5.12.0.
- proot.
- x11-repo.
- termux-x11-nightly.
- git.
- wget.
- curl.
- nano.
- Python 3.14.
- sejumlah library pendukung X11.

Daftar di atas adalah paket yang terlihat dalam sesi, bukan hasil ekspor lengkap `pkg list-installed`.

## Catatan

- Jangan menjalankan `rm -rf` pada folder data Termux atau rootfs jika tidak bermaksud menghapus lingkungan.
- Sebelum reset data aplikasi Termux, pahami bahwa home, paket, konfigurasi, dan distro PRoot yang tersimpan di data aplikasi dapat ikut terhapus.
- Simpan catatan konfigurasi dan file penting di lokasi terpisah.
