# 05 — Troubleshooting Termux + Arch Linux + XFCE + Neovim

Dokumen ini hanya mencatat masalah yang pernah muncul dan solusi yang memang dicoba. Jangan jalankan perintah penghapusan sebelum memahami dampaknya.

## 1. Salah memilih image Arch x86-64

**Gejala:** login image Arch x86-64 gagal dan menampilkan kebutuhan `qemu-user-x86-64`.

**Penyebab:** perangkat menggunakan ARM64; image yang dicoba bukan userspace ARM64 native.

**Solusi:** hentikan percobaan image x86-64 dan gunakan rootfs resmi Arch Linux ARM Generic AArch64 melalui PRoot-Distro.

## 2. Rootfs tidak ditemukan pada path tebakan

Pernah diperiksa:
```sh
ls -la "$PREFIX/var/lib/proot-distro/installed-rootfs/archlinux"
```

Path tersebut tidak ditemukan pada sesi itu. Jangan menganggap path internal PRoot-Distro selalu sama. Gunakan perintah resmi:
```sh
proot-distro list
proot-distro login archlinux
```

## 3. Termux:X11 tidak menemukan socket

Pemeriksaan yang pernah dilakukan:
```sh
pgrep -af termux-x11
ls -la "$TMPDIR/.X11-unix/"
```

Pernah terlihat proses Termux:X11, tetapi direktori socket yang diperiksa belum ada. Proses dengan PID yang tercatat saat itu dihentikan. PID tersebut hanya berlaku untuk sesi lama; jangan menyalin PID lama untuk sesi baru.

Alur yang kemudian berhasil menggunakan display `:1`:
```sh
termux-x11 :1 &
```
Lalu masuk Arch dengan shared tmp dan set `DISPLAY=:1`.

## 4. XFCE tidak langsung tampil

Alur yang berhasil pada sesi sebelumnya:

**Termux**
```sh
termux-x11 :1 &
proot-distro login --shared-tmp archlinux
```

**Arch**
```sh
export DISPLAY=:1
xdpyinfo
export GLYCIN_DISABLE_SANDBOX=i-know-the-risks
dbus-launch --exit-with-session startxfce4
```

Jangan melewatkan pemeriksaan `DISPLAY` jika aplikasi grafis tidak dapat terhubung.

## 5. Peringatan makewhatis saat update Termux

Peringatan `makewhatis` muncul ketika paket Termux diperbarui. Proses tetap berakhir dan prompt kembali; `mandoc` belum terpasang saat itu. Catat pesan lengkap sebelum menganggap update gagal.

## 6. Neovim plugin sync

Sinkronisasi plugin pernah menampilkan proses clone/fetch untuk plugin seperti Mason, Dracula, NvimTree, dan dependency lain. Tunggu proses selesai, kemudian validasi konfigurasi:

```sh
nvim --headless "+Lazy! sync" +qa
nvim --headless "+qa"
```

Jangan menutup proses ketika plugin masih diunduh.

## 7. LSP Python

Server yang digunakan:
```sh
command -v pylsp
```
Path yang pernah ditemukan: `/usr/sbin/pylsp`.

Pyflakes berhasil menampilkan diagnostik untuk variabel yang belum didefinisikan. Pesan progress LSP pernah muncul tetapi diagnostik tetap berfungsi.

Pada konfigurasi ini `:LspInfo` dan `:LspStart` tidak dikenali (E492). Jangan menjadikan kedua perintah itu sebagai pemeriksaan wajib.

## 8. Black formatter timeout

Black pernah timeout saat autformat pada proses menyimpan file. Untuk menyimpan tanpa autocommand:
```vim
:noautocmd w
```

Ini hanya jalan keluar sementara. Periksa formatter dan jangan menonaktifkan semua konfigurasi Neovim tanpa diagnosis.

## 9. Git merge conflict

Saat merge branch yang mengubah baris sama, Git menandai file dengan:
```text
<<<<<<< HEAD
...
=======
...
>>>>>>> nama-branch
```

Pilih isi yang benar, hapus semua marker, simpan, lalu:
```sh
git add nama-file
git commit
git status
```

## 10. Template laporan masalah

Saat menemukan masalah baru, catat:
- Tanggal dan waktu:
- Prompt/shell yang terlihat:
- Perintah lengkap:
- Pesan error lengkap:
- Langkah yang sudah dicoba:
- Hasil:
- Solusi yang berhasil:
- Apakah sudah diverifikasi setelah restart:

Jangan memasukkan password, token, atau data rahasia ke catatan.
