# GLIBC 2.44 Android Experiment 4 — Build dan Validasi Runtime

Tanggal pencatatan: 30 Desember 2026

Dokumen ini mencatat hasil Experiment 4 GLIBC 2.44 yang dibangun di Arch Linux ARM64 melalui PRoot-Distro, kemudian diuji pada dua konteks yang dibedakan dengan tegas:

- **Arch PRoot:** konfigurasi rootfs Arch tersedia, termasuk `/etc/resolv.conf`, library Arch, dan utilitas Arch.
- **Termux native (tanpa PRoot):** loader GLIBC dijalankan langsung dari Termux, dengan rootfs Arch hanya dipakai sebagai sumber library tambahan bila diperlukan.

Hasil pada salah satu konteks tidak otomatis membuktikan hasil pada konteks lainnya. Pengujian ini juga bukan bukti bahwa aplikasi Android final sudah menjalankan Arch tanpa Termux/PRoot.

## 1. Lingkungan dan artefak

- Perangkat pengujian: Android 14 / SDK 34, ARM64 (`aarch64`), MediaTek MT6877V, RAM 8 GB.
- Host runtime: Termux tanpa root.
- Build environment: Arch Linux ARM64 melalui PRoot-Distro.
- Kernel Android yang tercatat: `4.19.191-g52c8d4a17c63`.
- GLIBC target: 2.44.
- Build toolchain Arch yang digunakan: GCC/G++ 16.1.1 dan Make 4.4.1.

Lokasi proyek di Termux:

```text
$HOME/ALR-GLIBC/
├── source/glibc-2.44-android-exp4
├── build/glibc-2.44-android-exp4-arch
├── staging/glibc-2.44-android-exp4-arch
└── tests/arch-native-exp4/
```

Build dan staging Experiment 4 yang dipakai dalam pengujian:

- Build: `$HOME/ALR-GLIBC/build/glibc-2.44-android-exp4-arch`
- Staging: `$HOME/ALR-GLIBC/staging/glibc-2.44-android-exp4-arch`
- Loader: `$STAGE/lib/ld-linux-aarch64.so.1`

**Penting:** direktori percobaan lama `build/glibc-2.44-android-exp4` dan `staging/glibc-2.44-android-exp4` merupakan sisa konfigurasi native yang gagal. Artefak yang dipakai untuk hasil di dokumen ini adalah direktori dengan akhiran `-arch`.

## 2. Perubahan sumber Experiment 4

Experiment 4 dibuat sebagai salinan Experiment 3. Experiment 3 tetap dipertahankan sebagai baseline pembanding; source/build/staging Experiment 4 juga tidak diubah selama batch pengujian yang dicatat di sini.

Perubahan yang diwarisi dari eksperimen sebelumnya dan digunakan oleh Experiment 4:

1. Menonaktifkan asumsi pendaftaran robust-list pada AArch64 karena `set_robust_list` memicu SIGSYS pada konteks aplikasi Android yang diuji.
2. Menonaktifkan wrapper `clone3` agar pembuatan thread/proses menggunakan jalur `clone` lama pada konfigurasi ini.
3. Menonaktifkan asumsi syscall `accept` agar wrapper accept menggunakan `accept4` dengan flags 0.

Tambahan khusus Experiment 4:

4. Pada `sysdeps/unix/sysv/linux/faccessat.c`, ketika `__ASSUME_FACCESSAT2` tidak aktif, wrapper tidak mencoba syscall `faccessat2` terlebih dahulu. Ia langsung memakai jalur fallback yang tersedia untuk flags yang didukung. Ini diperlukan karena syscall yang diblokir seccomp dapat menghasilkan SIGSYS, bukan selalu mengembalikan ENOSYS.

Build dikonfigurasi dari direktori build Experiment 4 di Arch PRoot dengan:

```sh
"$SRC/configure" \
  --prefix=/usr \
  --enable-kernel=4.19.0 \
  --with-headers=/usr/include \
  CC=gcc CXX=g++
```

Kemudian `make -j4` dan `make install DESTDIR="$STAGE" -j4` berhasil. Ukuran staging yang teramati sekitar 109 MB.

## 3. Cara menjalankan loader pada Termux native

Contoh variabel runtime yang dipakai:

```sh
BASE="$HOME/ALR-GLIBC"
ROOTFS="$PREFIX/var/lib/proot-distro/containers/archlinux/rootfs"
STAGE="$BASE/staging/glibc-2.44-android-exp4-arch"
LOADER="$STAGE/lib/ld-linux-aarch64.so.1"
LIBPATH="$STAGE/lib:$STAGE/lib64:$STAGE/usr/lib:$STAGE/usr/lib64:$ROOTFS/usr/lib"

env -u LD_PRELOAD \
  GLIBC_TUNABLES=glibc.pthread.rseq=0 \
  "$LOADER" --library-path "$LIBPATH" PROGRAM [ARGUMEN...]
```

Ketentuan penting:

- Jalankan dari prompt Termux native (`~ $`), bukan Arch PRoot, untuk mengulangi pengujian native.
- `LD_PRELOAD` Termux harus di-unset agar preload Termux tidak mencampuri runtime GLIBC.
- `GLIBC_TUNABLES=glibc.pthread.rseq=0` digunakan pada pengujian native karena syscall rseq diblokir pada konteks yang diuji.
- Rootfs Arch dipakai sebagai sumber library tambahan; itu tidak berarti proses native berada di dalam rootfs Arch.
- Jangan mengubah Bionic, file sistem Android, atau konfigurasi seccomp.

## 4. Hasil pengujian native Termux

### 4.1 Runtime dasar dan syscall

Experiment 4 lulus pada program pengujian terpilih:

- getconf melalui loader GLIBC 2.44.
- Pthread: pembuatan thread, counter 40.000, mutex normal, robust mutex dan pemulihan owner-death pada skenario uji.
- Process: fork/waitpid, signal, dlopen/dlsym, posix_spawn dan exec program anak melalui loader.
- Filesystem/I/O: file read/write, metadata, chmod/stat, direktori, pipe, Unix socketpair, mmap/munmap, poll, eventfd, epoll.
- Runtime: getcwd/chdir, environment, uname, sysconf, mkstemp, fcntl, dup/dup2, flock, file lock, clock, nanosleep, getrandom, fork/pipe/wait.
- Network: TCP/UDP, accept4, pertukaran data, dan DNS localhost.
- faccessat: 8/8 pemeriksaan PASS, termasuk F_OK/R_OK, ENOENT, AT_EACCESS, symlink, AT_SYMLINK_NOFOLLOW, dan invalid flags.
- Pacman query database: `pacman -Q` membaca 651 paket setelah memakai konfigurasi audit sementara yang sesuai untuk lingkungan native.

Audit syscall pada kumpulan regresi yang tercatat menunjukkan tidak ada actual SIGSYS dan tidak ada error syscall terpilih (EPERM/ENOSYS/EACCES/EOPNOTSUPP/ENOTSUP) pada skenario dasar tersebut. Hasil ini terbatas pada syscall dan skenario yang diaudit.

### 4.2 Filesystem dan memori lanjutan

- Filesystem dasar: 30/30 PASS pada skenario yang diuji.
- Memory mapping: 21 pemeriksaan PASS.
- File-backed MAP_SHARED/msync, anonymous shared mapping antarproses, MAP_PRIVATE, dan mprotect berhasil.
- Hard-link `linkat` mengembalikan EACCES pada F2FS perangkat. Penyebab spesifik belum dipastikan; hard-link tidak dinyatakan PASS.
- POSIX shared memory dan named semaphore tidak dapat diuji karena `/dev/shm` dan `/dev/mqueue` tidak tersedia pada konteks tersebut. Jangan membuat mount atau mengubah direktori sistem Android untuk memaksakan tes ini.

### 4.3 Dynamic linker, ELF, dan C++

Hasil program uji terpilih:

| Kelompok | Hasil |
|---|---:|
| Dynamic linker dasar | 12/12 PASS |
| C++ runtime | 13/13 PASS |
| C++ ABI lintas shared library | 11/11 PASS |
| Dynamic linker lanjutan | 14/14 PASS |
| ELF relocation | 10/10 PASS |

Cakupan yang diuji termasuk dlopen/dlsym/dlclose, TLS, constructor/destructor, RTLD_LOCAL/RTLD_GLOBAL, nested dependency, dlmopen namespace, symbol versioning, GNU IFUNC, C++ exception, RTTI, std::thread, mutex, condition_variable, filesystem, string/vector lintas DSO, dan relocation AArch64 terpilih.

Hasil tersebut hanya mencakup program dan simbol yang diuji; bukan sertifikasi seluruh ABI C/C++ atau semua library Arch.

### 4.4 NSS dan identitas pengguna

Prototype NSS V2 yang digunakan pada sebagian pengujian adalah **LD_PRELOAD interposition**, bukan modul backend NSS resmi `libnss_*.so.2`.

Hasil terverifikasi:

- getent passwd/group melalui shim membaca database Arch rootfs.
- getpwuid/getpwnam/getgrgid/getgrnam dan API reentrant yang diuji berhasil.
- Uji API reentrant: 8 thread × 250 iterasi × 4 API = 8.000 lookup, nol error.
- Uji integrasi identitas: 14/14 PASS, termasuk UID/GID, enumerasi passwd/group, dan pembacaan supplementary groups Android.
- `getaddrinfo("localhost")`, `gethostbyname("localhost")`, `getnameinfo` numerik, dan gethostname berhasil.
- `getent hosts localhost` menghasilkan 127.0.0.1.

Batas yang ditemukan:

- API klasik non-reentrant pada shim belum disertifikasi thread-safe; stress test 8 thread menghasilkan error.
- `initgroups()` tidak berhasil pada konteks native karena syscall `setgroups` memicu SIGSYS. Jangan mencoba melewati seccomp. Pertahankan supplementary groups yang diberikan Android.
- Modul eksternal `libnss_systemd.so.2` berhasil di-dlopen dan simbol backend ditemukan. Lookup passwd/group melalui modul tidak menghasilkan data karena modul mencoba mengakses `/run/systemd/userdb/`, yang tidak tersedia pada lingkungan uji. Ini belum membuktikan backend systemd dapat bekerja tanpa layanan UserDB.
- `libnss_files.so.2` dan `libnss_dns.so.2` pada glibc modern dapat berupa stub DSO; implementasi files/DNS berada di libc. Jangan menyimpulkan stub tersebut rusak hanya dari ukuran atau jumlah simbolnya.

### 4.5 Batas syscall Android

Pengujian probe sebelumnya menunjukkan syscall `set_robust_list`, `get_robust_list`, dan `rseq` memicu SIGSYS pada konteks aplikasi yang diuji. Eksperimen juga menunjukkan `clone3`, `accept`, `faccessat2`, dan Landlock tidak aman diasumsikan tersedia pada konteks Android ini.

XZ 5.8.5 berhenti dengan SIGSYS ketika mencoba `landlock_create_ruleset`, baik dengan Experiment 3 maupun Experiment 4. Ini bukan regresi khusus Experiment 4 berdasarkan pengujian pembanding tersebut. Jangan melemahkan seccomp untuk menjalankan fitur ini.

Akses ke beberapa file `/proc/sys` ditolak dengan EACCES. Itu merupakan batas akses lingkungan yang terlihat, bukan otomatis bug GLIBC.

## 5. Hasil NSS DNS di Arch PRoot

Bagian ini adalah hasil **Arch PRoot**, bukan Termux native.

Rootfs Arch menyediakan:

```text
nameserver 8.8.8.8
nameserver 8.8.4.4
```

Hasil pengujian melalui loader Experiment 4:

| Pengujian | Hasil |
|---|---|
| `getent -s files hosts localhost` | PASS |
| `getent -s dns hosts example.com` | PASS |
| `getent -s dns ahostsv4 example.com` | PASS |
| `getent hosts example.com` (gabungan nsswitch) | PASS |
| 8 thread × 25 loop DNS example.com | 200/200 PASS |
| 8 thread × 25 loop localhost | 200/200 PASS |
| getnameinfo pada hasil lookup | 200/200 PASS |
| Total error stress test | 0 |

Konfigurasi hosts Arch juga berhasil untuk localhost. DNS IPv4 dan IPv6 untuk example.com menghasilkan alamat.

### 5.1 Kegagalan DNS native dan interpretasinya

Saat pengujian NSS DNS dari Termux native, proses tidak menemukan `/etc/resolv.conf`:

```text
openat(..., "/etc/resolv.conf", O_RDONLY|O_CLOEXEC) = -1 ENOENT
connect(..., 127.0.0.1:53, ...) = 0
sendto(... DNS query ...) = 29
```

Termux menyimpan resolver di `$PREFIX/etc/resolv.conf`, bukan pada `/etc/resolv.conf` yang dicari oleh proses native tersebut. File Termux berisi 8.8.8.8 dan 8.8.4.4. Koneksi HTTPS Termux juga berhasil pada audit terpisah.

**Kesimpulan yang benar:** NSS DNS lulus pada Arch PRoot dengan resolver Arch yang tersedia. DNS NSS native tanpa PRoot belum lulus; kegagalan yang diamati konsisten dengan konfigurasi resolver yang tidak ditemukan dan fallback ke loopback. Jangan menyatakan DNS native telah berfungsi hanya berdasarkan hasil PRoot.

## 6. Uji aplikasi nyata melalui loader Experiment 4

Pengujian ini dijalankan di **Arch PRoot** melalui loader Experiment 4, dengan library path yang mencakup staging dan library Arch.

| Aplikasi | Skenario | Hasil |
|---|---|---|
| curl | HEAD https://example.com | PASS, HTTP/2 200 |
| git | ls-remote https://github.com/git/git.git HEAD | PASS |
| ssh-keyscan | keyscan github.com | PASS, host keys diterima |
| Python 3.14.10 | socket.getaddrinfo example.com | PASS |
| Python 3.14.10 | urllib HTTPS HEAD example.com | PASS, HTTP 200 |
| pacman | query pacman, glibc, bash | PASS |
| pacman | query database seluruh paket | PASS, 651 paket |

TLS berhasil memakai CA bundle Arch yang tersedia. Ini membuktikan skenario aplikasi yang tercantum, bukan seluruh fitur curl/Git/SSH/Python/pacman.

### 6.1 Audit syscall aplikasi nyata

Kelima aplikasi di atas diulang di bawah strace melalui PRoot:

- Semua aplikasi exit 0.
- Output HTTPS/Git/SSH/Python/Pacman sesuai hasil sebelumnya.
- Tidak ditemukan actual SIGSYS pada trace yang dihasilkan.
- PRoot mengeluarkan peringatan `ptrace request 'PTRACE_???' not supported yet`.
- Satu baris `clone3` memperlihatkan nilai hasil anomali `-329545104` pada trace PRoot. Karena ptrace PRoot menyatakan tidak mendukung request terkait, angka ini **tidak boleh ditafsirkan sebagai hasil syscall kernel yang valid**.
- Akses ke `/proc/sys/net/ipv6/conf/all/disable_ipv6` dan `/proc/sys/vm/overcommit_memory` menghasilkan EACCES.

Dengan demikian, audit ini membuktikan aplikasi tetap selesai pada skenario yang dijalankan dan tidak memperlihatkan actual SIGSYS, tetapi bukan trace syscall kernel yang lengkap/sempurna. Untuk audit syscall native, ulangi dari Termux tanpa PRoot dengan alat tracing yang memang bekerja pada konteks tersebut.

### 6.2 GUI desktop melalui loader Experiment 4

Pengujian GUI dilakukan dari sesi **Arch Linux ARM64 melalui PRoot**, dengan aplikasi Linux dijalankan memakai loader GLIBC Experiment 4 dan terhubung ke Termux:X11 pada display `:1.0`. Hasil ini tidak membuktikan runtime Arch mandiri tanpa Termux/PRoot.

| Komponen / aplikasi | Pemeriksaan | Hasil |
|---|---|---|
| X11 | Koneksi display `:1.0` | PASS |
| GTK3 / Mousepad | Jendela Mousepad tampil dan menerima input teks | PASS |
| Qt5 | Aplikasi uji Qt5 berhasil dibangun dan jendelanya tampil | PASS |
| Qt6 | Aplikasi uji Qt6 berhasil dibangun dan jendelanya tampil | PASS |
| Fontconfig | `fc-match sans` berhasil; font tersedia | PASS |
| Pango | Rendering teks terlihat pada jendela dan `pango-view --no-display` menghasilkan PNG valid | PASS untuk rendering |
| XFCE Session | Proses `xfce4-session` tetap aktif | PASS |
| XFCE Window Manager | Proses `xfwm4` tetap aktif | PASS |
| XFCE Panel | Proses `xfce4-panel` tetap aktif | PASS |
| XFCE Terminal | Jendela tampil, perintah `echo` dan `ls /usr` berjalan, tab baru dapat dibuka dengan Ctrl+Shift+T dan ditutup | PASS |

Audit komponen akhir menghasilkan **9/9 PASS, 0 FAIL**: X11, Fontconfig, GTK3 library, plugin XCB Qt5/Qt6, serta empat proses XFCE (session, window manager, panel, terminal).

Soak test desktop selama 30 menit memeriksa X11 dan empat proses XFCE setiap 30 detik:
- Sampel: **60/60 PASS**, 0 FAIL.
- Sampel gagal: tidak ada.
- RAM tersedia minimum yang tercatat: **1.578.096 KiB** (sekitar 1,50 GiB).

Catatan interpretasi:
- Soak test ini memantau keberlangsungan koneksi X11 dan proses desktop; bukan stress test semua aplikasi Linux atau jaminan stabilitas jangka panjang.
- Pada satu uji Pango interaktif, log mencatat koneksi X11 terputus ketika jendela ditutup. Rendering visual tetap terlihat dan uji `--no-display` berikutnya menghasilkan PNG valid. Karena itu, rendering Pango dinyatakan berhasil, tetapi perilaku penutupan jendela pada percobaan pertama tidak dinyatakan sepenuhnya bersih.
- Audit integritas read-only mengonfirmasi source, build, dan staging tersedia; loader dapat dijalankan, ELF loader berarsitektur AArch64, dan versinya 2.44. Library `libc.so.6`, `libpthread.so.0`, dan `libm.so.6` ditemukan di `staging/.../lib64/`. Tiga FAIL awal hanya disebabkan audit memeriksa `lib/` alih-alih `lib64/`; pemeriksaan koreksi menghasilkan **3/3 PASS**.
- Tidak ada perubahan source, build, atau staging selama pengujian GUI dan audit ini.

## 7. Status ringkas

| Area | Status |
|---|---|
| Build dan staging GLIBC 2.44 Experiment 4 di Arch PRoot | PASS |
| Runtime native: program uji dasar terpilih | PASS |
| Pthread/process/filesystem/network terpilih | PASS |
| Dynamic linker, ELF, C++ terpilih | PASS |
| NSS files dan DNS di Arch PRoot | PASS |
| NSS DNS native tanpa PRoot | BELUM LULUS — resolver tidak ditemukan |
| Curl/Git/SSH/Python/Pacman melalui loader di Arch PRoot | PASS |
| NSS systemd UserDB | BELUM TERUJI LENGKAP |
| initgroups/setgroups native | BLOCKED oleh SIGSYS pada konteks uji |
| XZ Landlock | BLOCKED oleh SIGSYS pada konteks uji |
| Hard-link pada F2FS | BLOCKED/EACCES |
| POSIX shm/named semaphore | SKIP — mount point layanan tidak tersedia |
| Audit syscall strace di bawah PRoot | TERBATAS oleh kemampuan ptrace PRoot |
| Aplikasi Arch standalone tanpa Termux/PRoot | BELUM DIBUKTIKAN |
| Systemd sebagai PID 1 / layanan systemd | BELUM DIBUKTIKAN |
| Desktop GUI GTK3/Qt5/Qt6/XFCE melalui loader Experiment 4 di Arch PRoot | PASS pada aplikasi dan pemeriksaan yang tercantum di §6.2 |

## 8. Kesimpulan dan aturan kelanjutan

Experiment 4 merupakan **baseline kandidat yang kuat untuk pengujian runtime GLIBC 2.44** pada skenario ARM64 yang sudah dicatat. Build/staging berhasil, banyak API runtime terpilih lulus pada Termux native, NSS files/DNS lulus di Arch PRoot, dan beberapa aplikasi Arch nyata berhasil dijalankan melalui loader Experiment 4 di Arch PRoot.

Namun, hasil tersebut tidak membuktikan kompatibilitas penuh Arch Linux, seluruh syscall Linux, systemd sebagai PID 1, seluruh NSS, atau runtime Android mandiri tanpa Termux/PRoot. GUI GTK3/Qt5/Qt6/XFCE telah diuji pada cakupan terbatas yang dijelaskan di §6.2; hasil itu bukan bukti seluruh aplikasi GUI kompatibel.

Aturan untuk eksperimen selanjutnya:

1. Jangan mengubah atau menimpa Experiment 3 maupun Experiment 4 yang sudah lulus.
2. Buat source/build/staging baru untuk setiap eksperimen lanjutan.
3. Bangun GLIBC di Arch PRoot; beri label jelas pada pengujian Arch PRoot dan Termux native.
4. Jangan melemahkan seccomp, mengubah file sistem Android, atau mencoba bypass syscall yang diblokir.
5. Jangan mengubah hasil BLOCKED, SKIP, EACCES, atau belum diuji menjadi PASS.
6. Sebelum patch baru, periksa source dan trace yang relevan; jangan menganggap setiap EACCES atau kegagalan aplikasi sebagai bug GLIBC.
7. GUI GTK3/Qt5/Qt6/XFCE sudah diuji pada cakupan §6.2; pengujian aplikasi lain dan stabilitas jangka panjang tetap merupakan pekerjaan terpisah.

---

**Status dokumen:** mencatat hasil yang sudah dilaporkan dan diverifikasi dalam sesi sampai 30 Desember 2026. Hasil yang belum diuji ditandai secara eksplisit.
