# 03 — Instalasi Arch Linux

## Status
- [x] Arch Linux berhasil dipasang melalui PRoot-Distro.
- [ ] Berhasil masuk ke shell Arch Linux.
- [ ] Sinkronisasi dan pembaruan paket Arch Linux.

## Perintah instalasi yang berhasil
Pada perangkat Android ARM64 ini, image berikut berhasil diunduh dan dipasang:
```sh
proot-distro install --override-alias archlinux archlinux/archlinux:latest
```

Tangkapan layar mengonfirmasi:
- Image `archlinux/archlinux:latest` berhasil diambil.
- Kedua layer selesai diunduh dan diterapkan.
- PRoot-Distro menampilkan `Finished installation.`
- Perintah untuk masuk ke distro:
  ```sh
  proot-distro login archlinux
  ```

## Langkah berikutnya
Masuk ke Arch Linux dengan perintah di atas. Pastikan prompt berubah menjadi shell di dalam distro sebelum menjalankan perintah pembaruan paket.
