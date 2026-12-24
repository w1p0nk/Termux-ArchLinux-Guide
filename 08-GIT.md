# 08 — Git dan latihan merge conflict

## Lingkungan
Repositori latihan lokal:
```text
~/latihan-git
```
Repositori latihan ini terpisah dari repositori dokumentasi GitHub `w1p0nk/Termux-ArchLinux-Guide`.

## Materi yang sudah dipraktikkan
- [x] `git init`
- [x] `git add` dan `git commit`
- [x] `git diff` dan `git restore`
- [x] Membuat dan berpindah branch.
- [x] Fast-forward merge.
- [x] Revert commit.
- [x] Membaca riwayat dengan `git log --oneline --graph --all`.
- [x] Menyelesaikan merge conflict.
- [x] Menggunakan LazyGit untuk melihat status, commit, dan diff.
- [x] Menggunakan Gitsigns untuk preview dan stage hunk.

## Hasil latihan merge conflict terakhir
Branch yang terlibat:
- `versi-a`: commit `ec25582` — Ubah ke versi A.
- `versi-b`: commit `696d85b` — Ubah ke versi B.
- Merge commit: `103b5ef` — Selesaikan merge conflict.

Isi akhir `app.py`:
```python
print("Versi A")
print("Fitur baru berhasil dibuat")
```

Riwayat yang dilaporkan pengguna:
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

## Belum dipelajari
- Git remote dan menghubungkan repositori lokal ke GitHub.
- `git push`, `git pull`, dan `git clone`.
- Alur branch dan pull request di GitHub.

Catatan: commit latihan di atas berada di repositori lokal `~/latihan-git`; jangan menganggapnya sudah di-push ke GitHub.
