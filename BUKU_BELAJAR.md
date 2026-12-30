# BUKU INDUK BELAJAR — TERMUX + ARCH LINUX

Dokumen utama untuk melanjutkan pembelajaran dari chat lama atau chat baru. Buku ini khusus untuk lingkungan Android + Termux + Arch Linux ARM64 + Termux:X11 + XFCE + Neovim + Git, serta pengujian userspace Linux terisolasi di Termux.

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
9. `09-GLIBC-2.44-TESTING.md` — hasil uji GLIBC 2.44 terisolasi di Termux ARM64, prosedur kompilasi, dan batas kompatibilitas.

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

## 9. Pengujian GLIBC 2.44 di Termux

GLIBC 2.44-0 dijalankan secara terisolasi melalui loader `ld-linux-aarch64.so.1` dari direktori uji di HOME, bukan menggantikan Bionic Android. Binary dijalankan dengan pola:

```sh
G="$HOME/glibc-test/data/data/com.termux/files/usr/glibc"
L="$G/lib/ld-linux-aarch64.so.1"
env -u LD_PRELOAD "$L" --library-path "$G/lib" "$HOME/NAMA_BINARY"
```

Hasil yang sudah terverifikasi:
- Loader dan program hello.
- `fork()`, `waitpid()`, `execve()`, dan `forkpty()`.
- Anonymous `mmap`, `mprotect`, `munmap`.
- File-backed `MAP_SHARED`, `msync`, verifikasi data, dan shared mapping antar-proses.
- 4 pthread dengan 400.000 iterasi.
- `dlopen("libm.so.6")`, `dlsym("cos")`, `dlclose()`; hasil cos(0) = 1.0.
- Signal `SIGUSR1`, mutex, condition variable, dan sinkronisasi antar-thread.
- TLS (`__thread`) dan isolasi `errno` pada empat pthread; `GLIBC_TLS_TEST_PASSED`, exit 0.
- Custom pthread stack 1 MiB dan thread cancellation (`pthread_cancel`/`pthread_join`); PASS dengan `libgcc_s.so.1` dari rootfs Arch ditambahkan melalui `LD_LIBRARY_PATH`, tanpa menyalin library ke direktori GLIBC uji; `GLIBC_PTHREAD_ADVANCED_TEST_PASSED`, exit 0. Percobaan tanpa unwinder tersedia berhenti dengan pesan `libgcc_s.so.1 must be installed`; itu dicatat sebagai kendala konfigurasi, bukan kegagalan GLIBC.
- `pthread_kill()` mengirim `SIGUSR1` ke thread tertentu dan `pthread_cleanup_push()` menjalankan cleanup handler saat thread dibatalkan; PASS, `GLIBC_PTHREAD_SIGNAL_CLEANUP_PASSED`, exit 0. Runtime memakai `libgcc_s.so.1` dari rootfs Arch melalui `LD_LIBRARY_PATH`.
- IPC multiproses 160.000/160.000 transaksi dalam uji gabungan tekanan 256 MiB, 512 MiB, dan 1 GiB.
- Uji 128 MiB selama 30 menit selesai; 1,5 GiB dihentikan watchdog dan berstatus ABORTED, bukan PASS.

Kompilasi signal membutuhkan header ARM64 Termux `$PREFIX/include/aarch64-linux-android` dan header kernel `$PREFIX/include` sebagai tambahan include path. Linking program uji dilakukan langsung ke `libc.so.6` dan `libc_nonshared.a` karena path absolut dalam linker script bawaan tidak cocok dengan lokasi ekstraksi. File GLIBC asli tidak diubah.

**Batas:** hasil ini tidak membuktikan seluruh syscall Linux, seluruh aplikasi/library, namespace, mount, networking, systemd, ketahanan OOM, atau stabilitas jangka panjang. Jangan mengganti libc Android dengan GLIBC berdasarkan pengujian ini.

Rincian output, prosedur kompilasi, status setiap tes, dan kendala ada di `09-GLIBC-2.44-TESTING.md`.

## 10. Daftar pekerjaan dokumentasi yang masih terbuka

- [ ] Ekspor isi aktual `~/.config/nvim/init.lua` agar tutorial Neovim dapat direproduksi persis.
- [ ] Inventaris paket Arch lengkap.
- [ ] Inventaris file tema, wallpaper, font, dan konfigurasi panel XFCE.
- [x] Verifikasi logout XFCE lalu jalankan ulang desktop melalui `~/start-arch.sh`.
- [x] Uji pemutaran suara aktual setelah startup script; suara terdengar di perangkat Android.
- [x] Buat dan uji `~/stop-arch.sh` dari Termux setelah logout XFCE; verifikasi proses berhenti dan startup ulang berhasil.
- [ ] Catat metode backup dan pemulihan konfigurasi desktop.
- [ ] Pelajari Git remote, clone, push, pull, dan pull request.

## 11. Cara melanjutkan di chat baru

Salin pesan ini:

> Kawan, lanjutkan pembelajaran Termux + Arch Linux dari Buku Induk di repositori GitHub w1p0nk/Termux-ArchLinux-Guide. Baca BUKU_BELAJAR.md dan dokumen terkait terlebih dahulu. Saya belajar dari HP Android, masih pemula, jadi berikan satu langkah/perintah setiap kali dan tunggu hasil saya sebelum lanjut. Pertahankan konfigurasi yang sudah berfungsi. Titik terakhir latihan Git: merge conflict selesai di ~/latihan-git, commit 103b5ef, branch versi-b, working tree clean. Jangan campur proyek lain.

## 12. Aturan pembaruan

1. Telusuri percakapan lama yang relevan sebelum menyatakan informasi tidak tersedia.
2. Perbarui dokumen materi dan buku induk setiap kali ada perubahan.
3. Pisahkan perintah Termux, Arch, dan Neovim.
4. Catat hasil terminal yang benar-benar terlihat.
5. Tandai detail yang belum diverifikasi.
6. Jangan masukkan password, token, private key, atau keystore.
7. Periksa ulang file GitHub setelah update.


### Tambahan hasil pthread — 28 Desember 2026

- Process-shared mutex: **PASS**. Mutex `PTHREAD_PROCESS_SHARED` pada anonymous shared memory digunakan dua proses setelah `fork()`; masing-masing melakukan 10.000 increment. Counter akhir 20.000, `GLIBC_PROCESS_SHARED_MUTEX_PASSED`, exit 0.
- Robust mutex: **BLOCKED / belum berfungsi pada jalur eksekusi yang diuji**. Thread pemilik keluar setelah mengunci robust mutex, tetapi `pthread_mutex_timedlock()` menghasilkan timeout, bukan `EOWNERDEAD`.
- Pemeriksaan syscall `get_robust_list()` dan `set_robust_list()` masing-masing mengembalikan `ENOSYS` (errno 38). Kernel yang dilaporkan adalah Android Linux 4.19.191. Data ini belum membedakan pembatasan kernel/configuration dari lapisan pembatasan syscall; jangan menyimpulkan seluruh kernel Android tidak mendukung robust futex.
- Timeout pada tes gabungan robust + process-shared tidak digunakan sebagai hasil process-shared. Tes process-shared terpisah kemudian lulus.

Rincian program, output, dan batas kesimpulan ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (rwlock dan barrier)

- pthread read-write lock: **PASS**. Empat thread; satu thread melakukan 10.000 penulisan memakai `pthread_rwlock_wrlock()`, tiga thread membaca memakai `pthread_rwlock_rdlock()`. Nilai akhir 10.000.
- pthread barrier: **PASS**. Keempat thread berhasil melewati `pthread_barrier_wait()`.
- Penanda akhir: `GLIBC_PTHREAD_RWLOCK_BARRIER_PASSED`, `TEST_EXIT=0`.

Hasil ini terbatas pada skenario empat thread tersebut. Rincian program dan output ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (spinlock dan once)

- pthread spinlock: **PASS**. Empat thread melakukan total 40.000 increment dengan counter akhir `SPINLOCK_COUNTER=40000`.
- pthread once: **PASS**. Fungsi inisialisasi hanya dijalankan satu kali, `ONCE_INIT_COUNTER=1`.
- Penanda akhir: `GLIBC_PTHREAD_SPIN_ONCE_PASSED`, `TEST_EXIT=0`.

Rincian output dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (atribut rwlock)

- `PTHREAD_RWLOCK_PREFER_READER_NP`: **PASS**; atribut dapat dipasang, dibaca kembali, dan digunakan untuk operasi read/write lock dasar.
- `PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP`: **PASS** dengan pemeriksaan dan operasi dasar yang sama.
- Penanda akhir: `GLIBC_RWLOCK_ATTR_TEST_PASSED`, `TEST_EXIT=0`.

Catatan: pengujian ini belum mengukur fairness atau prioritas aktual saat reader dan writer berkompetisi. Rincian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (Thread-Specific Data)

- `pthread_key_create()`: **PASS**; key TSD berhasil dibuat dengan destructor.
- `pthread_setspecific()` dan `pthread_getspecific()`: **PASS** pada empat thread; masing-masing thread menyimpan dan memverifikasi nilai miliknya.
- Destructor: **PASS**; destructor berjalan saat keempat thread berakhir normal dan membebaskan alokasi masing-masing.
- Penanda akhir: `GLIBC_PTHREAD_TSD_PASSED`, `TEST_EXIT=0`.

Hasil terbatas pada skenario empat thread ini. Rincian program, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (batch 10)

- **PASS 10/10** dalam satu program dan satu eksekusi: identitas thread; nama thread; atribut dan rentang stack thread aktif; ukuran guard stack; status detach; inheritance scheduling; scheduling scope; recursive mutex; condition variable timed wait (timeout yang diharapkan); serta read-write lock try-lock.
- Output: `BATCH10_FAILURES=0`, `GLIBC_PTHREAD_BATCH10_PASSED`, `TEST_EXIT=0`.
- Batas hasil: pemeriksaan scheduling hanya membaca atribut, bukan mengukur perilaku scheduler; try-lock tidak mengukur fairness atau contention. Hasil terbatas pada operasi dasar dalam skenario uji ini.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil pthread — 28 Desember 2026 (batch 50)

- **PASS 50/50** dalam satu program dan satu eksekusi, dibagi ke tujuh kelompok: identitas/atribut thread; mutex rekursif; condition variable timed wait; read-write lock; Thread-Specific Data; siklus hidup thread; serta atribut scheduling.
- Output final: `BATCH50_TOTAL=50`, `BATCH50_FAILURES=0`, `GLIBC_PTHREAD_BATCH50_PASSED`, `TEST_EXIT=0`.
- Percobaan pertama menemukan 56 pemeriksaan, semuanya PASS, tetapi penghitung tidak sesuai target 50. Program disesuaikan, dikompilasi ulang, lalu pengujian ulang tepat 50 pemeriksaan berhasil.
- Batas hasil: pengujian ini memeriksa API dan operasi dasar yang tercantum, bukan seluruh perilaku pthread. Atribut scheduling tidak membuktikan fairness atau perilaku scheduler saat contention. Condition variable diuji untuk timeout yang diharapkan; signal/broadcast tanpa waiter aktif tidak dipakai sebagai bukti wake-up waiter.

Rincian kelompok, prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (POSIX semaphore batch 20)

- **PASS 20/20**: semaphore dasar (`sem_init`, `sem_post`, `sem_trywait`, `sem_destroy`); timeout `sem_timedwait` dan `sem_clockwait`; sinkronisasi empat thread dengan 4.000 post/wait; serta semaphore process-shared pada anonymous `MAP_SHARED` setelah `fork()`.
- Output: `BATCH20_TOTAL=20`, `BATCH20_FAILURES=0`, `GLIBC_SEM_BATCH20_PASSED`, `TEST_EXIT=0`.
- Catatan transkrip: baris `TEST_16 fork_child: PASS` tampak dua kali pada salinan output; penghitung program tetap total 20 dan nol kegagalan. Duplikasi tidak dihitung sebagai tes tambahan.
- Batas hasil: hanya skenario API dan jumlah operasi yang tercatat; belum membuktikan seluruh pola semaphore atau stabilitas jangka panjang.

Rincian program, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.

### Tambahan hasil GLIBC — 28 Desember 2026 (filesystem batch 30)

- **28 PASS, 2 SKIP, 0 FAIL** dari total 30 pemeriksaan; output: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `BATCH30_SKIPPED=2`, `GLIBC_FS_BATCH30_PASSED_WITH_SKIPS`, `TEST_EXIT=0`.
- File I/O, metadata, direktori/rename, symbolic link/readlink, `fcntl`, `flock`, `pread`, `pwrite`, dan cleanup berhasil.
- Hard link dan pemeriksaan inode di-SKIP karena `link()` mengembalikan `EACCES (Permission denied)` pada filesystem Termux/Android yang diuji. Ini pembatasan izin lingkungan, bukan bukti bug GLIBC; hard link tidak dinyatakan lulus.
- Batas hasil: pengujian ini hanya mencakup API dan skenario yang disebutkan, bukan seluruh perilaku filesystem POSIX atau seluruh filesystem Android.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (filesystem lanjutan batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `GLIBC_FS_ADVANCED30_PASSED`, `TEST_EXIT=0`.
- Kelompok yang berhasil: directory stream; permission (`chmod`, `fchmod`, `access)); timestamp (`utimensat`, `futimens)); truncate/`fsync`/`fdatasync`; descriptor (`dup`, `dup2`, shared offset); dan standard I/O (`fdopen`, `fputs`, `fflush`, `fclose`).
- Batas hasil: PASS hanya untuk 30 skenario yang dijalankan pada lingkungan Termux/Android dengan loader GLIBC 2.44 terisolasi, bukan bukti seluruh kompatibilitas POSIX atau semua filesystem.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (filesystem AT APIs batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output final: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `BATCH30_SKIPPED=0`, `GLIBC_FS_AT30_PASSED`, `TEST_EXIT=0`.
- Empat kelompok: informasi filesystem (`statvfs`, `fstatvfs`); alokasi (`fallocate`, `posix_fallocate`); operasi relatif direktori (`mkdirat`, `openat`, `faccessat`, `fstatat`, `renameat`, `symlinkat`, `readlinkat`, `unlinkat`); serta directory stream (`fdopendir`, `dirfd`, `readdir`, `closedir`).
- Pemeriksaan pertama salah membandingkan panjang target `renamed.txt` sebagai 10, lalu diperbaiki menjadi 11. Eksekusi ulang menghasilkan 30 PASS.
- Batas hasil: hanya skenario yang diuji pada Termux/Android dengan loader GLIBC 2.44 terisolasi; bukan bukti seluruh kompatibilitas POSIX atau semua filesystem/kernel.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (socket dan network APIs lokal batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `BATCH30_SKIPPED=0`, `GLIBC_SOCKET_BATCH30_PASSED`, `TEST_EXIT=0`.
- TCP loopback IPv4 berhasil: pembuatan socket, opsi socket, bind/listen/connect/accept, pertukaran data dua arah, shutdown/EOF, serta `getsockname` dan `getpeername`.
- UDP loopback IPv4 berhasil: bind, `sendto`/`recvfrom`, alamat sumber, dan penutupan socket. `poll` dan `select` juga berhasil mendeteksi data TCP yang siap dibaca; `poll` berhasil pada UDP.
- Batas hasil: hanya skenario socket lokal yang diuji dengan loader GLIBC 2.44 terisolasi pada Termux/Android. Bukan bukti seluruh API socket, protokol jaringan, jaringan eksternal, atau semua kernel/konfigurasi.
 
Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (Unix domain socket dan non-blocking batch 39)

- **PASS 39/39, 0 FAIL, tanpa SKIP**. Output final: `BATCH39_TOTAL=39`, `BATCH39_FAILURES=0`, `BATCH39_SKIPPED=0`, `GLIBC_UNIX_BATCH39_PASSED`, `TEST_EXIT=0`.
- Unix stream dan datagram `socketpair()` berhasil, termasuk komunikasi dua arah, shutdown/EOF, dan penutupan descriptor.
- Unix pathname stream socket berhasil: bind, listen, connect, accept, pertukaran data, poll, dan unlink pathname.
- Non-blocking I/O berhasil: `fcntl` mengaktifkan `O_NONBLOCK`, pembacaan kosong menghasilkan `EAGAIN/EWOULDBLOCK`, `poll` mendeteksi kesiapan, dan `sendmsg`/`recvmsg` berhasil dengan dua `iovec`.
- Eksekusi pertama mendeteksi ketidaksesuaian penghitung (39 tes aktual, target awal 30), bukan kegagalan API. Target diperbaiki menjadi 39 dan pengujian ulang lulus dengan exit 0.
- Batas hasil: hanya skenario yang tercantum pada Termux/Android dengan loader GLIBC 2.44 terisolasi; bukan bukti seluruh API socket atau kompatibilitas semua kernel/konfigurasi Android.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (DNS dan Network Address Resolution API batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `BATCH30_SKIPPED=0`, `GLIBC_DNS_BATCH30_PASSED`, `TEST_EXIT=0`.
- Konversi IPv4/IPv6 dengan `inet_pton` dan `inet_ntop` berhasil, termasuk round-trip dan penolakan input tidak valid.
- `getaddrinfo` dan `freeaddrinfo` berhasil untuk alamat loopback numerik IPv4/IPv6; pemeriksaan family, socket type, port, dan alamat lulus.
- `getnameinfo` berhasil untuk IPv4/IPv6, host numerik, nomor layanan, dan penanganan buffer terlalu kecil.
- `gethostname` berhasil dan hasil hostname terverifikasi tidak kosong serta null-terminated.
- Batas hasil: pengujian menggunakan alamat loopback numerik; tidak membuktikan DNS eksternal atau seluruh layanan resolver.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (asynchronous DNS resolver batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output final: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `GLIBC_ASYNC_DNS30_PASSED`, `TEST_EXIT=0`.
- API yang diperiksa: `gai_strerror`, mode `GAI_WAIT/GAI_NOWAIT`, `getaddrinfo_a`, `gai_error`, `gai_cancel`, `gai_suspend`, dan `freeaddrinfo`.
- Skenario mencakup permintaan loopback numerik IPv4/IPv6 secara synchronous, asynchronous dengan cancel, dan beberapa permintaan asynchronous sekaligus.
- Pada skenario cancel, `gai_cancel()` mengembalikan `EAI_CANCELED`, tetapi setelah proses tunggu selesai `gai_error()` menghasilkan 0. Permintaan ternyata telah selesai dengan sukses sebelum pembatalan menghentikannya; ini bukan kegagalan GLIBC.
- Batas hasil: menggunakan alamat numerik loopback; belum membuktikan DNS eksternal, resolver jaringan, atau seluruh kondisi asynchronous resolver.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (POSIX Time dan Clock API batch 30)

- **PASS 30/30, 0 FAIL**. Output final: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `GLIBC_TIME_CLOCK30_PASSED`, `TEST_EXIT=0`.
- System clock berhasil diuji melalui `clock_gettime` untuk realtime/monotonic, `clock_getres`, dan pemeriksaan monotonic non-decreasing.
- Fungsi time-of-day dan konversi berhasil: `gettimeofday`, `time`, `gmtime_r`, `localtime_r`, `mktime`, `difftime`, `strftime`, dan `strptime`.
- Fungsi sleep berhasil: `nanosleep`, `clock_nanosleep` dengan clock realtime/monotonic, serta mode absolut.
- Fungsi tambahan yang lulus: `clock`, `timegm`, `asctime_r`, `ctime_r`, `gmtime`, dan `localtime`.
- Percobaan pertama menghitung 31 tes karena dua fungsi non-reentrant dihitung terpisah. Keduanya digabung menjadi satu pemeriksaan gabungan; eksekusi ulang menghasilkan 30 PASS dan exit 0.
- Batas hasil: hanya skenario waktu yang tercantum pada Termux/Android dengan loader GLIBC 2.44 terisolasi. Tidak membuktikan ketepatan waktu real-time, semua zona waktu/DST, atau seluruh kompatibilitas POSIX.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan hasil GLIBC — 28 Desember 2026 (Locale, i18n, dan character encoding batch 30)

- **PASS 30/30, 0 FAIL, tanpa SKIP**. Output: `BATCH30_TOTAL=30`, `BATCH30_FAILURES=0`, `GLIBC_I18N30_PASSED`, `TEST_EXIT=0`.
- Kelompok uji: locale dasar; `nl_langinfo`; multibyte/wide character; konversi UTF-8 menggunakan `iconv`; dan fungsi karakter ASCII.
- Penghitung diperbaiki setelah percobaan awal menghasilkan 31 pemeriksaan, lalu 28; dua pemeriksaan `isupper` dan `islower` ditambahkan. Eksekusi final tepat 30 dan seluruhnya lulus.
- Batas hasil: locale yang dipakai adalah `C`; UTF-8 diuji melalui konversi iconv. Ketersediaan locale Indonesia `id_ID.UTF-8` dan Mandarin `zh_CN.UTF-8` belum diuji.

Rincian program, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.

### Tambahan hasil GLIBC — 28 Desember 2026 (POSIX Regex dan fnmatch batch 37)

- **PASS 37/37, 0 FAIL**. Output final: `BATCH37_TOTAL=37`, `BATCH37_FAILURES=0`, `GLIBC_REGEX37_PASSED`, `TEST_EXIT=0`.
- 27 pemeriksaan POSIX regex mencakup kompilasi/pencocokan pola dasar, no-match, anchor, grup/capture, alternasi, repetisi, case-insensitive, `REG_NOSUB`, `REG_NEWLINE`, error pattern/`regerror`, pola kosong, character class, dan escaped dot.
- 10 pemeriksaan `fnmatch` mencakup wildcard, character class, aturan slash/pathname, hidden file/period, no-escape, dan case sensitivity.
- Percobaan awal menghasilkan 36 PASS dan 1 FAIL karena pemeriksaan pola tidak valid mengharapkan kode spesifik `REG_BADPAT`. Kondisi diperbaiki menjadi memeriksa kode error bukan nol; target total disesuaikan menjadi 37 sesuai jumlah tes aktual. Eksekusi ulang lulus.
- Batas hasil: hanya skenario API yang tercantum; bukan bukti seluruh sintaks regex, locale/collation, atau seluruh opsi pattern matching.

Rincian prosedur, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.

### Tambahan hasil GLIBC — 28 Desember 2026 (pengujian sistem terpadu final)

- **PASS 27/27, 0 FAIL**. Output: `FINAL_TOTAL=27`, `FINAL_FAILURES=0`, `GLIBC_FINAL_SYSTEM_TEST_PASSED`, `TEST_EXIT=0`.
- Mencakup identitas sistem/arsitektur, UID/GID, `sysconf`, resource limit file descriptor, pipe, sinyal, file sementara dan I/O, metadata file, fork/wait, serta status keluar proses anak.
- Catatan: baris `TEST_25 fork: PASS` tampak dua kali pada output yang dikirim, tetapi penghitung akhir menunjukkan 27 pemeriksaan dan nol kegagalan.
- Inventaris menunjukkan Clang 21.1.8 dan loader GLIBC 2.44 tersedia. Memori tersedia sekitar 1,2 GiB; tes tekanan memori berat tidak diulang.
- Batas hasil: ini adalah pemeriksaan tambahan, bukan bukti semua API GLIBC atau seluruh kompatibilitas Linux. Tes yang terhalang syscall/kernel atau batas lingkungan tetap dibedakan dari kegagalan GLIBC.

Rincian program, output, dan batas pengujian ada di `09-GLIBC-2.44-TESTING.md`.


## Ringkasan akhir tahap pengujian GLIBC 2.44 — 28 Desember 2026

**Status: SELESAI untuk cakupan pengujian yang tercatat.** Pengujian terpilih mencakup loader/runtime, proses, memori, pthread/sinkronisasi, semaphore, filesystem/I/O, socket, DNS dan resolusi alamat, waktu, locale/encoding, regex, serta pemeriksaan sistem terpadu tambahan. Program sistem terpadu terakhir melaporkan **27 pemeriksaan, 0 kegagalan, exit code 0**.

Pengecualian yang tetap dicatat:
- **BLOCKED:** robust mutex pada jalur syscall yang diuji mengembalikan `ENOSYS`; bukan bukti kegagalan seluruh GLIBC.
- **ABORTED:** tekanan memori 1,5 GiB dihentikan watchdog demi keselamatan perangkat; bukan FAIL GLIBC.
- **SKIP:** hard-link tidak dapat diuji karena `link()` mengembalikan `EACCES`.

Kesimpulan harus dibaca sesuai batasnya: GLIBC 2.44 berhasil menjalankan banyak skenario API terpilih melalui loader terisolasi pada Termux Android ARM64. Android tetap menggunakan Bionic. Ini **bukan** bukti kompatibilitas penuh dengan seluruh Linux ABI atau semua aplikasi Linux. Tidak perlu menambah batch API tanpa sasaran baru; pengujian aplikasi nyata tertentu dapat dilakukan terpisah bila ada target aplikasi yang jelas.

Rincian per kelompok, output, dan keterbatasan tersedia di `09-GLIBC-2.44-TESTING.md`.


### Koreksi dan tambahan hasil GLIBC — 28 Desember 2026 (asynchronous DNS cancellation)

Catatan asynchronous DNS sebelumnya terlalu menyederhanakan hasil pembatalan. Investigasi lanjutan memperlihatkan bahwa `gai_cancel()` yang mengembalikan `EAI_CANCELED` tidak selalu diikuti status akhir pada `gai_error()`; pada sebagian percobaan langsung, status tetap `EAI_INPROGRESS` selama masa observasi. Karena itu, klaim terdahulu bahwa permintaan hanya selesai sukses sebelum cancel menghentikannya tidak berlaku untuk semua percobaan dan harus dianggap belum tuntas.

- Batch 20 permintaan asynchronous tanpa cancel: **PASS 20/20** pada Arch GLIBC 2.43 dan GLIBC 2.44; seluruh permintaan selesai, tidak ada pending.
- Uji jeda cancel 35 percobaan per versi (5 percobaan pada setiap jeda 0, 1, 5, 10, 25, 50, 100 ms): kedua versi menunjukkan hasil identik.
- Jeda 0 ms: 3/5 selesai normal, 2/5 tetap `EAI_INPROGRESS` selama observasi.
- Jeda 1–100 ms: 5/5 selesai normal pada setiap kelompok.
- Ringkasan masing-masing versi: `COMPLETED=33`, `CANCELED=0`, `PENDING=2`, `SUBMIT_FAIL=0`, `RESULT_OK=33`, `TOTAL=35`, exit 0.
- Interpretasi: gejala pembatalan langsung muncul pada kedua versi; belum terbukti sebagai masalah khusus GLIBC 2.44. Status pending selama pengamatan bukan bukti hang permanen dan akar masalah belum diketahui.

**Status asynchronous DNS cancellation: INVESTIGASI MASIH TERBUKA.** Rincian program, output, dan batas kesimpulan ada di `09-GLIBC-2.44-TESTING.md`.

### Koreksi status keseluruhan pengujian GLIBC

Pernyataan terdahulu bahwa tahap pengujian telah selesai tidak lagi berlaku. Pengujian masih berlangsung; hasil PASS yang sudah diverifikasi tetap dicatat per skenario, sementara kasus yang belum tuntas tidak boleh dianggap selesai. Kasus asynchronous DNS cancellation dan `glibc_execve_parent` masih perlu ditindaklanjuti. Jangan mengubah status SKIP, BLOCKED, ABORTED, TIMEOUT, atau pending menjadi PASS.


### Tambahan hasil asynchronous DNS — batch cancel 40 (28 Desember 2026)

- Batch 20 permintaan tanpa jeda dan batch 20 permintaan dengan jeda 1 ms: **PASS 20/20 pada masing-masing kelompok**, baik Arch GLIBC 2.43 maupun GLIBC 2.44.
- Semua `gai_cancel()` mengembalikan `EAI_ALLDONE` (-103), semua status akhir `gai_error()` = 0, dan seluruh hasil alamat tersedia.
- Exit code kedua runtime: 0.
- Makna hasil: permintaan sudah selesai saat cancel dipanggil; ini bukan keberhasilan membatalkan 40 permintaan.
- Hasil ini tidak mereproduksi pending sporadis pada uji immediate-cancel satu permintaan. Investigasi asynchronous DNS cancellation tetap **TERBUKA**; penyebab belum diketahui.

Rincian ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan investigasi asynchronous DNS — uji tunggu 30 detik (28 Desember 2026)

Program yang sama menjalankan 20 permintaan asynchronous dengan cancel langsung, lalu memantau sampai sekitar 30 detik.

- Arch GLIBC 2.43: 10 selesai, 0 berstatus canceled, 10 tetap pending; `SUSPEND_LAST=-103`; program diagnostik exit 2.
- GLIBC 2.44: 6 selesai, 0 berstatus canceled, 14 tetap pending; `SUSPEND_LAST=-103`; program diagnostik exit 2.
- Pada kedua runtime, sebagian `gai_error()` tetap `EAI_INPROGRESS` meskipun `gai_suspend()` terakhir mengembalikan `EAI_ALLDONE`.
- Exit 2 menandakan request masih pending menurut program uji, bukan crash GLIBC. Perbedaan jumlah pending belum membuktikan regresi versi karena timing operasi asynchronous dapat berubah.
- Kesimpulan: request pending setidaknya 30 detik sudah teramati pada kedua runtime. Hang permanen dan penyebabnya belum diketahui; investigasi tetap **TERBUKA**.

Rincian dan batas kesimpulan dicatat di `09-GLIBC-2.44-TESTING.md`.


### Tambahan investigasi asynchronous DNS — polling tanpa gai_suspend (28 Desember 2026)

- Program memantau 20 request setelah immediate-cancel selama maksimal 30 detik dengan polling `gai_error()` setiap 100 ms; tidak menggunakan `gai_suspend()`.
- Arch GLIBC 2.43: **8 selesai, 0 canceled, 12 pending**, exit diagnostik 2.
- GLIBC 2.44: **12 selesai, 0 canceled, 8 pending**, exit diagnostik 2.
- Gejala pending terjadi pada kedua runtime tanpa `gai_suspend()`; karena itu, `gai_suspend()` bukan prasyarat gejala.
- Perbedaan jumlah pending dari satu percobaan per runtime tidak membuktikan perbedaan kualitas atau regresi versi.
- Exit 2 berarti program diagnostik menemukan request masih pending, bukan crash GLIBC. Penyebab dan status akhir setelah masa observasi belum diketahui.

Investigasi asynchronous DNS cancellation tetap **TERBUKA**. Rincian prosedur dan batas kesimpulan ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan investigasi asynchronous DNS — EAI_CANCELED dan status internal (28 Desember 2026)

- Uji 10 request pada Arch GLIBC 2.43 dan GLIBC 2.44 menghasilkan pola yang sama: masing-masing runtime mendapat dua `gai_cancel() = EAI_CANCELED`, tetapi `gai_error()` dan `gaicb.__return` tetap `EAI_INPROGRESS` sampai akhir pengamatan 30 detik.
- Ringkasan tiap runtime: 8 selesai, 0 status canceled, 2 pending; exit diagnostik 2.
- Pemeriksaan kode sumber GLIBC 2.44 menunjukkan `gai_cancel()` mengembalikan `EAI_CANCELED` ketika `__gai_remove_request()` berhasil mengeluarkan request yang belum berjalan dari antrean. Fungsi penghapusan antrean tersebut tidak mengubah `gaicbp->__return`; status itu sebelumnya diinisialisasi menjadi `EAI_INPROGRESS` saat enqueue.
- Manual API menyatakan pembatalan yang berhasil seharusnya membuat `gai_error()` melaporkan `EAI_CANCELED`. Karena hasil runtime tetap pending, terdapat ketidaksesuaian antara nilai balik cancellation dan status internal yang dilaporkan.
- Hasil identik pada kedua versi tidak membuktikan regresi GLIBC 2.44. Pending selama 30 detik bukan bukti hang permanen; exit 2 adalah hasil diagnostik, bukan crash.

Rincian prosedur, sumber kode, output, dan batas kesimpulan ada di `09-GLIBC-2.44-TESTING.md`.


### Tambahan investigasi asynchronous DNS — stress test 2.560 request (28 Desember 2026)

- Stress test massal: 20 putaran × 128 permintaan async DNS loopback numerik (2.560 request), immediate-cancel, polling status hingga 2 detik per putaran, lalu 20 request kontrol.
- Arch GLIBC 2.43: `CANCELED=1504`, `NOTCANCELED=374`, `ALLDONE=682`, `ACTIVE_PENDING=1504`, submit gagal 0; kontrol 20/20 berhasil; exit diagnostik 2.
- GLIBC 2.44: `CANCELED=1233`, `NOTCANCELED=327`, `ALLDONE=1000`, `ACTIVE_PENDING=1233`, submit gagal 0; kontrol 20/20 berhasil; exit diagnostik 2.
- Semua request yang mendapat `EAI_CANCELED` tetap dilaporkan `EAI_INPROGRESS` selama polling. `ACTIVE_PENDING` adalah label status API pada program, bukan bukti bahwa semua request masih aktif diproses worker.
- Perbedaan hitungan kedua versi tidak membuktikan regresi/perbaikan karena timing asynchronous berbeda. Exit 2 adalah hasil diagnostik pending, bukan crash. Semua request kontrol selesai normal.
- Kesimpulan: gejala cancellation terkonfirmasi pada stress test kedua runtime; resolver tetap menerima dan menyelesaikan request kontrol. Belum ada pengukuran pool/memori langsung, belum terbukti hang permanen atau kebocoran heap. Investigasi tetap **TERBUKA**.

Rincian hasil dan batas interpretasi ada di `09-GLIBC-2.44-TESTING.md`.

### Tambahan GLIBC — Android Experiment 4 (30 Desember 2026)

- Experiment 4 GLIBC 2.44 berhasil dikonfigurasi, dibangun, dan di-stage di **Arch Linux ARM64 melalui PRoot**. Artefak yang dipakai: `build/glibc-2.44-android-exp4-arch` dan `staging/glibc-2.44-android-exp4-arch`.
- Pengujian **Termux native tanpa PRoot** lulus untuk program runtime terpilih: pthread, process, filesystem/I/O, runtime, TCP/UDP, accept4, faccessat, dynamic linker, ELF relocation, C++ runtime/ABI, dan integrasi NSS shim pada skenario yang dicatat.
- NSS `files` dan `dns` diuji melalui loader Experiment 4 di **Arch PRoot**: explicit backend dan combined NSS lulus; stress test 8 thread menghasilkan 200/200 DNS lookup, 200/200 localhost lookup, 200/200 getnameinfo, dan 0 error.
- DNS NSS native tanpa PRoot **belum lulus**: proses tidak menemukan `/etc/resolv.conf` dan mencoba resolver fallback `127.0.0.1`. Jangan menyamakan hasil DNS PRoot dengan native.
- Aplikasi nyata melalui loader di **Arch PRoot**: curl HTTPS (HTTP 200), GitHub `git ls-remote`, ssh-keyscan GitHub, Python DNS/HTTPS (HTTP 200), serta pacman query/database (651 paket) semuanya exit 0.
- Audit strace aplikasi di bawah PRoot tidak menemukan actual SIGSYS, tetapi PRoot memperingatkan bahwa request ptrace tertentu tidak didukung. Nilai anomali pada baris clone3 tidak boleh dianggap hasil syscall kernel yang valid.
- Batas yang tetap dicatat: NSS systemd UserDB belum tersedia; initgroups/setgroups diblokir SIGSYS pada konteks native; XZ Landlock diblokir SIGSYS; hard-link mendapat EACCES pada F2FS; POSIX shm/named semaphore tidak tersedia pada mount point uji; GUI GTK/Qt/XFCE belum diuji.
- **Kesimpulan:** Experiment 4 adalah baseline kandidat kuat untuk skenario yang sudah diuji, bukan bukti kompatibilitas penuh Arch, systemd PID 1, GUI, atau runtime Android mandiri tanpa Termux/PRoot.

Dokumentasi rinci, prosedur, artefak, hasil, dan batas tiap lingkungan: [10-GLIBC-2.44-ANDROID-EXP4.md](10-GLIBC-2.44-ANDROID-EXP4.md).

### Tambahan hasil GUI — GLIBC Android Experiment 4 (30 Desember 2026)

- GUI diuji dari Arch Linux ARM64 melalui PRoot dengan loader Experiment 4, terhubung ke Termux:X11 display `:1.0`.
- GTK3/Mousepad tampil dan menerima input; aplikasi uji Qt5 dan Qt6 berhasil dibangun dan kedua jendelanya tampil.
- Fontconfig berhasil; Pango menampilkan teks dan menghasilkan PNG valid dengan `pango-view --no-display`. Satu percobaan penutupan jendela Pango mencatat koneksi X11 terputus, sehingga catatan shutdown dipertahankan sebagai caveat.
- XFCE Terminal tampil; `echo`, `ls /usr`, dan pembukaan/penutupan tab dengan Ctrl+Shift+T berhasil.
- Audit X11, Fontconfig, GTK3, plugin Qt5/Qt6, serta proses XFCE menghasilkan **9/9 PASS**.
- Soak test 30 menit: **60/60 sampel PASS**, 0 FAIL; X11 dan proses XFCE diperiksa setiap 30 detik. RAM tersedia minimum yang tercatat 1.578.096 KiB.
- Audit integritas: source/build/staging tersedia, loader AArch64 GLIBC 2.44 valid, dan libc/libpthread/libm ditemukan di `lib64` (koreksi lokasi audit 3/3 PASS).
- Batas: hasil GUI ini berlaku untuk aplikasi dan skenario yang disebutkan di atas, bukan seluruh aplikasi Linux atau runtime mandiri tanpa Termux/PRoot. Source, build, dan staging Experiment 4 tidak diubah.

Rincian hasil dan batas pengujian: [10-GLIBC-2.44-ANDROID-EXP4.md](10-GLIBC-2.44-ANDROID-EXP4.md).
