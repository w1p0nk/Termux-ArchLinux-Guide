# 05 — Pemecahan masalah

## Prinsip
1. Catat pesan error lengkap.
2. Periksa apakah perintah dijalankan di Termux atau di Arch.
3. Periksa status proses dan file konfigurasi sebelum mengubah apa pun.
4. Ubah satu hal pada satu waktu.
5. Setelah berhasil, catat solusi dan verifikasi.

## Kasus yang pernah ditemui

### Image Arch x86-64 tidak dapat dijalankan
Pesan yang muncul menyebut kebutuhan emulator `qemu-user-x86-64`. Perangkat menggunakan ARM64, sehingga image x86-64 tidak dilanjutkan. Solusi yang dipilih adalah rootfs resmi Arch Linux ARM Generic AArch64.

### Peringatan makewhatis saat pembaruan Termux
Peringatan tersebut terlihat selama proses pembaruan paket. Proses instalasi tetap kembali ke prompt; paket `mandoc` tidak terpasang saat itu.

### Neovim dan LSP
- `pylsp` tersedia di `/usr/sbin/pylsp`.
- Pyflakes berhasil mendeteksi nama variabel yang belum didefinisikan.
- Pesan progress LSP pernah muncul, tetapi diagnostik tetap bekerja.
- Perintah `:LspInfo` dan `:LspStart` tidak tersedia pada konfigurasi yang digunakan; jangan mengandalkan perintah tersebut.

### Black formatter timeout
Black pernah timeout saat autformat ketika menyimpan file di Neovim. Untuk menyimpan file tanpa menjalankan autocommand formatter, pengguna berhasil memakai:
```vim
:noautocmd w
```
Ini adalah jalan keluar saat diperlukan, bukan pengganti memperbaiki timeout formatter.

## Template catatan error
- Tanggal:
- Shell (Termux/Arch):
- Perintah:
- Pesan error:
- Pemeriksaan:
- Perbaikan:
- Hasil verifikasi:
