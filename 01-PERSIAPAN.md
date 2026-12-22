# 01 — Persiapan dan reset Termux

## Status
- [x] Data Termux dihapus oleh pengguna.
- [x] Termux dibuka kembali dan inisialisasi awal berhasil.
- [x] Paket Termux diperbarui dengan `pkg update && pkg upgrade -y`.
- [x] Paket alat dasar dipasang: `proot-distro`, `wget`, `curl`, `git`, dan `nano`.

## Langkah reset
Pengguna menghapus data aplikasi Termux melalui pengaturan Android. Ini menghapus paket, file home, konfigurasi, dan distribusi Linux yang tersimpan di data aplikasi.

## Verifikasi awal
1. Buka Termux.
2. Tunggu proses inisialisasi selesai.
3. Pastikan prompt shell muncul.
4. Jalankan:
   ```sh
   echo "TERMUX_READY"
   ```
5. Pastikan output `TERMUX_READY` muncul.

## Pembaruan paket
Jalankan:
```sh
pkg update && pkg upgrade -y
```
Pembaruan selesai ketika proses pengaturan paket berakhir dan prompt shell kembali muncul. Peringatan `makewhatis` yang tampak pada tangkapan layar tidak menghentikan pembaruan; paket `mandoc` tidak terpasang.

## Paket alat dasar
Paket berikut berhasil dipasang:
```sh
pkg install proot-distro wget curl git nano -y
```
Tangkapan layar menunjukkan proses konfigurasi paket berakhir dan prompt shell kembali muncul.

## Catatan
Termux:X11 adalah aplikasi terpisah. Menghapus data Termux tidak otomatis berarti data aplikasi Termux:X11 ikut terhapus.
