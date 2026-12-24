# 08 — Belajar Git dari dasar sampai merge conflict

## Lingkungan latihan

Repositori lokal:
```sh
mkdir -p ~/latihan-git
cd ~/latihan-git
git init
```

Folder ini adalah repositori latihan di Arch Linux. Ia berbeda dari repositori dokumentasi GitHub `w1p0nk/Termux-ArchLinux-Guide`.

## 1. Membuat file pertama

Buat file `app.py` berisi:

```python
print("Halo Dunia")
```

Periksa status:
```sh
git status
```

Masukkan file ke staging:
```sh
git add app.py
```

Buat commit:
```sh
git commit -m "Commit pertama"
```

Commit pertama yang tercatat: `5cd59ab`.

## 2. Perubahan dan commit berikutnya

File pernah ditambah baris:

```python
print("Belajar Neovim dan Git")
```

Lalu perubahan di-commit:
`88337ac Belajar Gitsigns`.

Perintah dasar:
```sh
git diff
git add app.py
git commit -m "Pesan commit"
```

## 3. Membatalkan perubahan

Materi yang sudah dipraktikkan:
- `git diff` untuk melihat perubahan yang belum di-stage.
- `git restore` untuk membatalkan perubahan pada working tree.
- `git revert` untuk membuat commit baru yang membalik perubahan commit terdahulu.

Commit revert yang tercatat:
`96d5cf7 Revert Belajar Gitsigns`.

Ingat perbedaan: restore mengubah file lokal; revert mencatat pembatalan sebagai commit baru.

## 4. Membuat branch fitur

Branch dibuat dan dipindahkan dengan:
```sh
git branch fitur-baru
git switch fitur-baru
```

Di branch tersebut ditambahkan:
```python
print("Fitur baru berhasil dibuat")
```

Commit:
`ba0c86b Tambah fitur baru`.

Branch kemudian digabung ke master menggunakan fast-forward merge.

## 5. Latihan dua versi yang bertabrakan

Branch `versi-a` dibuat dari `master`. Baris pertama diubah menjadi:

```python
print("Versi A")
```

Commit:
`ec25582 Ubah ke versi A`.

Kembali ke master dan buat branch `versi-b`. Baris yang sama diubah menjadi:

```python
print("Versi B")
```

Commit:
`696d85b Ubah ke versi B`.

Karena kedua branch mengubah baris yang sama, menggabungkan `versi-a` ke `versi-b` menghasilkan merge conflict:

```sh
git switch versi-b
git merge versi-a
```

## 6. Mengenali penanda conflict

Git menampilkan konflik di file sebagai:

```text
<<<<<<< HEAD
print("Versi B")
=======
print("Versi A")
>>>>>>> versi-a
```

Arti penanda:
- `<<<<<<< HEAD`: bagian dari branch yang sedang aktif.
- `=======`: pemisah dua versi.
- `>>>>>>> versi-a`: bagian dari branch yang sedang digabung.

Penanda tersebut harus diselesaikan secara manual. Pilih isi yang benar, lalu hapus semua baris penanda conflict.

## 7. Penyelesaian yang dipilih pada latihan

Pengguna memilih Versi A dan mempertahankan fitur yang sudah ada. Isi akhir:

```python
print("Versi A")
print("Fitur baru berhasil dibuat")
```

Kemudian:
```sh
git add app.py
git commit -m "Selesaikan merge conflict"
git status
```

Git meminta identitas pengguna saat commit merge. Untuk repositori latihan lokal, identitas lokal disetel:

```sh
git config user.name "Latihan"
git config user.email "latihan@example.com"
```

Merge commit yang berhasil:
`103b5ef Selesaikan merge conflict`.

## 8. Membaca riwayat

Perintah:
```sh
git log --oneline --graph --all
```

Riwayat terakhir yang dilaporkan:

```text
*   103b5ef (HEAD -> versi-b) Selesaikan merge conflict
|\
| * ec25582 (versi-a) Ubah ke versi A
* | 696d85b Ubah ke versi B
|/
* ba0c86b (master, fitur-baru) Tambah fitur baru
* 96d5cf7 Revert Belajar Gitsigns
* 88337ac Belajar Gitsigns
* 5cd59ab Commit pertama
```

Status terakhir:
```text
On branch versi-b
nothing to commit, working tree clean
```

## 9. LazyGit

LazyGit sudah dipasang dan dapat dibuka dari Neovim dengan `Space gg`. Pengguna sudah mencoba panel status, commit, riwayat, dan diff.

Versi yang pernah diperiksa:
```sh
lazygit --version
```
Hasil: `v0.68.0`.

## 10. Gitsigns di Neovim

Gitsigns menampilkan perubahan di gutter. Pengguna sudah mencoba:
- preview hunk dengan `:lua require("gitsigns").preview_hunk()`.
- stage hunk dengan `:lua require("gitsigns").stage_hunk()`.
- berpindah ke hunk berikutnya.

Posisikan kursor pada baris perubahan sebelum preview atau stage.

## 11. Materi berikutnya — belum dikerjakan

- `git remote add origin`.
- `git clone`.
- `git push` dan `git pull`.
- autentikasi GitHub dari Termux/Arch.
- pull request dan workflow kolaborasi.

Jangan menganggap repositori latihan lokal sudah dikirim ke GitHub. Belum ada bukti push untuk `~/latihan-git`.

## Status

- [x] init, add, commit.
- [x] diff, restore, revert.
- [x] branch dan switch.
- [x] fast-forward merge.
- [x] merge conflict.
- [x] merge commit dan log graph.
- [x] LazyGit.
- [x] Gitsigns.
- [ ] remote, clone, push, pull, pull request.
