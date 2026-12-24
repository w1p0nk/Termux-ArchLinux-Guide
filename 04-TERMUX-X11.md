# 04 — Termux:X11 dan desktop XFCE

## Arsitektur yang digunakan

- Android 14 menjalankan Termux.
- Termux menjalankan PRoot-Distro dengan Arch Linux ARM64.
- Aplikasi Termux:X11 menjadi server tampilan grafis.
- XFCE 4.20 berjalan di dalam Arch.
- Display terakhir yang berhasil digunakan: `:1`.

Perintah Termux dan perintah Arch harus dijalankan di terminal yang tepat.

## 1. Pastikan komponen Termux tersedia

Jalankan di **Termux**:

```sh
pkg install x11-repo
pkg install termux-x11-nightly
```

Paket yang pernah diverifikasi:
- `x11-repo`
- `termux-x11-nightly 1.03.01+20261208-1_aarch64`

## 2. Jalankan server Termux:X11

Dari Termux:

```sh
termux-x11 :1 &
```

Tanda `&` menjalankan proses di latar belakang sehingga prompt kembali. Pada sesi sebelumnya proses berjalan dan menampilkan PID.

Buka aplikasi Android **Termux:X11** jika belum tampil.

## 3. Masuk ke Arch dengan shared temporary directory

Dari Termux:

```sh
proot-distro login --shared-tmp archlinux
```

Opsi `--shared-tmp` penting pada alur ini karena sesi X11 memakai socket di direktori sementara bersama.

## 4. Arahkan aplikasi Arch ke display X11

Di dalam shell Arch:

```sh
export DISPLAY=:1
```

Uji koneksi X11:

```sh
xdpyinfo
```

Pada sesi yang berhasil, `xdpyinfo` menampilkan informasi server X.Org 21.1.99. Jika perintah tidak ditemukan, berarti utilitas pemeriksaan belum terpasang; jangan menyimpulkan server X11 rusak hanya dari hal itu.

## 5. Jalankan XFCE

Di dalam Arch, perintah yang berhasil menampilkan desktop pada sesi sebelumnya:

```sh
export GLYCIN_DISABLE_SANDBOX=i-know-the-risks
dbus-launch --exit-with-session startxfce4
```

Setelah dijalankan, tampilan desktop XFCE muncul di aplikasi Termux:X11.

Variabel `GLYCIN_DISABLE_SANDBOX` dicatat karena memang digunakan pada sesi yang berhasil. Jangan menghapus atau menggantinya tanpa alasan dan pengujian.

## 6. Urutan ringkas setiap kali memulai desktop

**Termux:**
```sh
termux-x11 :1 &
proot-distro login --shared-tmp archlinux
```

**Di Arch:**
```sh
export DISPLAY=:1
export GLYCIN_DISABLE_SANDBOX=i-know-the-risks
dbus-launch --exit-with-session startxfce4
```

Jika server X11 sudah berjalan, jangan menjalankan server kedua pada display yang sama. Periksa proses terlebih dahulu.

## 7. Pemeriksaan proses dan socket

Perintah pemeriksaan yang pernah digunakan di Termux:

```sh
pgrep -af termux-x11
```

Pemeriksaan socket yang pernah dicoba:

```sh
ls -la "$TMPDIR/.X11-unix/"
```

Pernah terjadi kondisi proses Termux:X11 terdeteksi, tetapi direktori socket yang diperiksa belum tersedia. Pada kondisi itu proses dihentikan dan sesi dimulai ulang. Jangan menganggap PID lama selalu sama; PID berubah setiap kali proses dibuat.

## 8. Perbedaan display :0 dan :1

Pada percobaan awal pernah digunakan `:0`, tetapi konfigurasi sesi yang kemudian berhasil dan dipakai adalah `:1`. Gunakan `:1` secara konsisten pada alur utama di atas.

## 9. Menghentikan desktop

Untuk menghentikan XFCE, tutup sesi desktop melalui mekanisme keluar/log out XFCE atau hentikan proses sesi dari terminal yang menjalankannya. Setelah itu, server Termux:X11 dapat dihentikan dari Termux sesuai proses yang sedang berjalan.

**Catatan:** perintah stop final yang persis digunakan pengguna belum terekam dengan bukti terminal yang cukup. Karena itu, panduan ini tidak menetapkan perintah `kill` atau kombinasi tombol tertentu sebagai prosedur baku. Periksa proses aktif sebelum menghentikan apa pun.

## Status

- [x] Termux:X11 tersedia di Termux.
- [x] Server display `:1` pernah berjalan.
- [x] Arch masuk dengan `--shared-tmp`.
- [x] `DISPLAY=:1` dan `xdpyinfo` berhasil.
- [x] XFCE 4.20 berhasil tampil.
- [ ] Dokumentasikan prosedur stop final yang dipakai sehari-hari setelah diperiksa dari sesi aktif.
