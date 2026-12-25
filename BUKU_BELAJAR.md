# BUKU INDUK BELAJAR — TERMUX + ARCH LINUX

Dokumen utama untuk melanjutkan pembelajaran dari chat lama atau chat baru. Buku ini khusus untuk lingkungan Android + Termux + Arch Linux ARM64 + Termux:X11 + XFCE + Neovim + Git.

## 1. Lingkungan yang sudah terkonfirmasi

- Android 14.
- Termux F-Droid.
- PRoot-Distro 5.12.0.
- Arch Linux ARM64 Generic AArch64 melalui PRoot-Distro.
- Arsitektur userspace: `aarch64`.
- Prompt Arch: `root@localhost`.
- Termux:X11 nightly, display terakhir yang berhasil: `:1`.
- XFCE 4.20.
- Tema Kali Dark.
- Ikon Flat-Remix-Blue-Dark.
- Wallpaper bergaya Kali.
- Panel XFCE dikustomisasi bergaya Kali.
- Terminal Dracula palette.
- MesloLGS Nerd Font Mono ukuran 11.
- Locale UTF-8 berfungsi; Fastfetch pernah menampilkan `en_US.UTF-8`.
- Neovim 0.13.0-1.

## 2. Peta dokumen

1. `01-PERSIAPAN.md` — reset dan persiapan Termux.
2. `02-PAKET-DASAR.md` — paket dasar dan komponen X11 Termux.
3. `03-ARCH-LINUX.md` — instalasi Arch ARM64, keyring, pacman.
4. `04-TERMUX-X11.md` — menjalankan X11 dan XFCE.
5. `05-TROUBLESHOOTING.md` — error yang pernah muncul dan solusi.
6. `06-DESKTOP.md` — tema, ikon, wallpaper, panel, terminal.
7. `07-NEOVIM.md` — editor, plugin, Python LSP, Black, Git.
8. `08-GIT.md` — latihan Git sampai merge conflict.

## 3. Termux

Paket dasar yang berhasil dipasang:
```sh
pkg update && pkg upgrade -y
pkg install proot-distro wget curl git nano -y
```

Komponen X11:
```sh
pkg install x11-repo
pkg install termux-x11-nightly
```

Versi yang pernah terlihat: proot-distro 5.12.0 dan termux-x11-nightly 1.03.01+20261208-1_aarch64.

## 4. Arch Linux ARM64

Rootfs yang digunakan:
`http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz`

Perintah instalasi yang tercatat:
```sh
proot-distro install http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz --name archlinux
```

Login:
```sh
proot-distro login archlinux
```

Login untuk sesi X11:
```sh
proot-distro login --shared-tmp archlinux
```

Pemeriksaan:
```sh
uname -m
```
Hasil: `aarch64`.

Keyring:
```sh
pacman-key --init
pacman-key --populate archlinuxarm
```

Pemeliharaan:
```sh
pacman -Syu
```

## 5. Termux:X11 dan XFCE

**Di Termux:**
```sh
termux-x11 :1 &
proot-distro login --shared-tmp archlinux
```

**Di Arch:**
```sh
export DISPLAY=:1
xdpyinfo
export GLYCIN_DISABLE_SANDBOX=i-know-the-risks
dbus-launch --exit-with-session startxfce4
```

Rangkaian di atas pernah berhasil menampilkan XFCE 4.20. Display `:0` pernah dicoba pada tahap awal, tetapi alur terakhir yang berhasil menggunakan `:1`.

Prosedur startup otomatis `~/start-arch.sh` dan shutdown `~/stop-arch.sh` sudah diuji dalam satu siklus penuh. Shutdown dilakukan setelah logout XFCE; pemeriksaan `pgrep` menunjukkan proses PRoot/Arch dan XFCE sudah berhenti, lalu skrip menghentikan Termux:X11 dan PulseAudio. Pemeriksaan akhir menunjukkan proses Termux:X11, PulseAudio, PRoot, dan XFCE tidak terdeteksi. Setelah itu startup ulang berhasil, `pactl info` dari Arch menunjukkan server `127.0.0.1`, `Is Local: no`, PulseAudio 17.0-dirty dan sink `OpenSL_ES_sink`; tes `speaker-test -t sine -f 440 -c 2 -l 1` kembali menghasilkan suara. Rincian skrip, urutan, dan batasannya ada di `04-TERMUX-X11.md`. Prosedur backup XFCE masih perlu diuji/didokumentasikan.

## 6. Desktop

Sudah diterapkan:
- Kali Dark.
- Flat-Remix-Blue-Dark.
- Wallpaper Kali-style.
- Panel XFCE menyerupai Kali.
- Dracula terminal palette.
- MesloLGS Nerd Font Mono 11.
- UTF-8.

Lokasi file wallpaper, tema, font, dan ekspor panel belum diinventarisasi. Jangan menebak path atau menimpa konfigurasi yang sedang bekerja.

## 7. Neovim dan coding

Versi: Neovim 0.13.0-1.

File utama:
`~/.config/nvim/init.lua`

Plugin manager: lazy.nvim, direktori plugin:
`~/.local/share/nvim/lazy/`

Plugin yang terpasang:
- Telescope + plenary.
- NvimTree + nvim-web-devicons.
- Dracula.
- nvim-cmp + cmp-buffer + cmp-nvim-lsp + cmp-path.
- nvim-lspconfig.
- Mason + mason-lspconfig.
- Conform.
- Gitsigns.
- LazyGit integration.

Python:
- python-lsp-server 1.15.0, executable `/usr/sbin/pylsp`.
- python-pyflakes.
- python-black 26.12.0.
- LazyGit v0.68.0.

Shortcut (leader = spasi):
- Space w: simpan.
- Space q: keluar.
- Space ff: cari file.
- Space fg: cari teks.
- Space fb: buffer.
- Space fh: bantuan.
- Space e: NvimTree.
- Space f: format.
- Space gg: LazyGit.

Pyflakes berhasil menampilkan diagnostik untuk variabel yang belum didefinisikan. Black pernah timeout ketika autformat; `:noautocmd w` berhasil menyimpan tanpa autocommand formatter. Gitsigns preview dan stage hunk berhasil diuji.

Konfigurasi lengkap yang aktif masih perlu diekspor langsung dari `init.lua`; jangan menyusun ulang file tersebut dari ingatan.

## 8. Git — titik terakhir latihan

Repositori lokal:
`~/latihan-git`

Materi selesai:
- init, add, commit.
- diff, restore, revert.
- branch dan switch.
- fast-forward merge.
- merge conflict.
- LazyGit dan Gitsigns.

Merge conflict terakhir:
- Branch `versi-a`: `ec25582`.
- Branch `versi-b`: `696d85b`.
- Merge commit: `103b5ef Selesaikan merge conflict`.

Isi akhir `app.py`:
```python
print("Versi A")
print("Fitur baru berhasil dibuat")
```

Status terakhir yang dilaporkan:
```text
On branch versi-b
nothing to commit, working tree clean
```

Commit latihan lokal tersebut belum dikonfirmasi di-push ke GitHub. Materi Git remote, clone, push, pull, dan pull request belum selesai.

## 9. Daftar pekerjaan dokumentasi yang masih terbuka

- [ ] Ekspor isi aktual `~/.config/nvim/init.lua` agar tutorial Neovim dapat direproduksi persis.
- [ ] Inventaris paket Arch lengkap.
- [ ] Inventaris file tema, wallpaper, font, dan konfigurasi panel XFCE.
- [x] Verifikasi logout XFCE lalu jalankan ulang desktop melalui `~/start-arch.sh`.
- [x] Uji pemutaran suara aktual setelah startup script; suara terdengar di perangkat Android.
- [x] Buat dan uji `~/stop-arch.sh` dari Termux setelah logout XFCE; verifikasi proses berhenti dan startup ulang berhasil.
- [ ] Catat metode backup dan pemulihan konfigurasi desktop.
- [ ] Pelajari Git remote, clone, push, pull, dan pull request.

## 10. Cara melanjutkan di chat baru

Salin pesan ini:

> Kawan, lanjutkan pembelajaran Termux + Arch Linux dari Buku Induk di repositori GitHub w1p0nk/Termux-ArchLinux-Guide. Baca BUKU_BELAJAR.md dan dokumen terkait terlebih dahulu. Saya belajar dari HP Android, masih pemula, jadi berikan satu langkah/perintah setiap kali dan tunggu hasil saya sebelum lanjut. Pertahankan konfigurasi yang sudah berfungsi. Titik terakhir latihan Git: merge conflict selesai di ~/latihan-git, commit 103b5ef, branch versi-b, working tree clean. Jangan campur proyek lain.

## 11. Aturan pembaruan

1. Telusuri percakapan lama yang relevan sebelum menyatakan informasi tidak tersedia.
2. Perbarui dokumen materi dan buku induk setiap kali ada perubahan.
3. Pisahkan perintah Termux, Arch, dan Neovim.
4. Catat hasil terminal yang benar-benar terlihat.
5. Tandai detail yang belum diverifikasi.
6. Jangan masukkan password, token, private key, atau keystore.
7. Periksa ulang file GitHub setelah update.
