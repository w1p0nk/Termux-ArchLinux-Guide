# BUKU INDUK BELAJAR — TERMUX + ARCH LINUX

Dokumen ini adalah titik pusat untuk melanjutkan pembelajaran di chat baru atau setelah jeda.

## Lingkup
Hanya mencakup lingkungan Android + Termux + Arch Linux ARM64 + Termux:X11, termasuk desktop XFCE, Neovim, dan Git. Proyek lain tidak dicampur ke buku ini.

## Profil lingkungan yang sudah dikonfirmasi
- Perangkat: Android 14.
- Terminal dasar: Termux.
- Distro: Arch Linux ARM64 melalui PRoot-Distro.
- Shell Arch menampilkan prompt `root@localhost`.
- Arsitektur userspace: `aarch64`.
- Server grafis: Termux:X11, display `:1`.
- Desktop: XFCE 4.20.
- Tema: Kali Dark.
- Ikon: Flat-Remix-Blue-Dark.
- Terminal: Dracula palette, MesloLGS Nerd Font Mono 11.
- Editor: Neovim 0.13.0-1.

## Peta dokumentasi
1. `01-PERSIAPAN.md` — reset dan persiapan Termux.
2. `02-PAKET-DASAR.md` — paket dasar Termux.
3. `03-ARCH-LINUX.md` — instalasi dan pemeliharaan Arch ARM64.
4. `04-TERMUX-X11.md` — Termux:X11 dan XFCE.
5. `05-TROUBLESHOOTING.md` — error dan solusi yang pernah ditemui.
6. `06-DESKTOP.md` — tema, ikon, panel, dan terminal.
7. `07-NEOVIM.md` — Neovim, plugin, Python LSP, Black, Gitsigns, LazyGit.
8. `08-GIT.md` — latihan Git lokal dan merge conflict.

## Progres pembelajaran

### Termux
- [x] Reset data Termux dan inisialisasi awal.
- [x] Update/upgrade paket.
- [x] Memasang proot-distro, wget, curl, git, nano.

### Arch Linux ARM64
- [x] Instalasi rootfs resmi Generic AArch64.
- [x] Login dan verifikasi `uname -m = aarch64`.
- [x] Inisialisasi keyring dan populate archlinuxarm.
- [x] Penggunaan pacman dan pemeliharaan paket.

### Desktop Linux
- [x] Termux:X11 berjalan.
- [x] XFCE 4.20 berjalan pada display `:1`.
- [x] Kustomisasi tema, ikon, wallpaper, panel, terminal.
- [ ] Catat perintah start/stop dan backup konfigurasi aktual secara lengkap.

### Neovim dan coding
- [x] Neovim dan lazy.nvim.
- [x] Telescope, NvimTree, Dracula.
- [x] nvim-cmp autocomplete.
- [x] pylsp dan Pyflakes diagnostics.
- [x] Conform + Black (pernah timeout saat autformat).
- [x] Gitsigns.
- [x] LazyGit dan shortcut `Space gg`.

### Git
- [x] init, add, commit, diff, restore.
- [x] branch, fast-forward merge, revert.
- [x] merge conflict dan merge commit.
- [x] Status terakhir repositori latihan: working tree clean.
- [ ] Git remote, GitHub, push, pull, clone, pull request.

## Titik terakhir yang diketahui
Tanggal catatan: 24 Desember 2026.

Pengguna baru menyelesaikan latihan merge conflict di repositori lokal:
`~/latihan-git`

Branch aktif: `versi-b`

Merge commit:
`103b5ef Selesaikan merge conflict`

Isi akhir `app.py`:
```python
print("Versi A")
print("Fitur baru berhasil dibuat")
```

Perintah `git status` terakhir:
```text
On branch versi-b
nothing to commit, working tree clean
```

Latihan ini belum dibuktikan sudah di-push ke GitHub. Jangan menyebutnya sudah tersimpan di remote.

## Cara melanjutkan di chat baru
Salin pesan berikut:

> Kawan, lanjutkan pembelajaran Termux + Arch Linux dari Buku Induk di repositori GitHub w1p0nk/Termux-ArchLinux-Guide. Baca BUKU_BELAJAR.md dan dokumen terkait terlebih dahulu. Saya belajar dari HP Android, masih pemula, jadi berikan satu langkah/perintah setiap kali dan tunggu hasil saya sebelum lanjut. Pertahankan konfigurasi yang sudah berfungsi. Titik terakhir saya: Git merge conflict selesai di ~/latihan-git, commit 103b5ef, branch versi-b, working tree clean. Jangan campur proyek lain.

## Aturan pembaruan buku
Setiap sesi belajar:
1. Perbarui dokumen mata pelajaran yang berubah.
2. Perbarui checklist progres dan titik terakhir di file ini.
3. Catat hanya hal yang benar-benar sudah diuji; tandai sisanya belum diverifikasi.
4. Jangan pernah memasukkan password, token, private key, atau keystore.
5. Commit/push perubahan dokumentasi ke branch utama repository ini setelah memeriksa isi dan tujuan perubahan.

## Catatan batasan
Dokumentasi ini dirapikan dari riwayat percakapan dan konfigurasi yang pernah dilaporkan berhasil. Bagian yang belum memiliki perintah atau bukti lengkap ditandai belum didokumentasikan, bukan diisi dengan tebakan.
