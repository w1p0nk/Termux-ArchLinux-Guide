# 01 — Persiapan dan reset Termux

## Status
- [x] Data Termux dihapus oleh pengguna.
- [ ] Termux dibuka kembali dan inisialisasi awal berhasil.
- [ ] Paket dasar diperbarui.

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

Jangan lanjut ke instalasi paket sebelum verifikasi ini berhasil.

## Catatan
Termux:X11 adalah aplikasi terpisah. Menghapus data Termux tidak otomatis berarti data aplikasi Termux:X11 ikut terhapus.
