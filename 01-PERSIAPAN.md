# 01 — Persiapan dan reset Termux

## Status
- [x] Data Termux dihapus oleh pengguna.
- [x] Termux dibuka kembali dan inisialisasi awal berhasil.
- [x] Paket Termux diperbarui dengan `pkg update && pkg upgrade -y`.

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

## Catatan
Termux:X11 adalah aplikasi terpisah. Menghapus data Termux tidak otomatis berarti data aplikasi Termux:X11 ikut terhapus.
