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

## 9. Menghentikan desktop dan layanan

Urutan berikut sudah diuji pada perangkat pengguna:

### 9.1 Logout XFCE

Pilih **Log Out** dari menu XFCE. Setelah kembali ke layar Termux:X11, periksa dari Termux:

```sh
pgrep -af 'startxfce4|xfce4-session'
```

Jika tidak ada output, proses sesi XFCE sudah berhenti.

### 9.2 Hentikan server Termux:X11

Periksa PID server:

```sh
pgrep -af termux-x11
```

Pastikan proses yang ditemukan memang server pada display `:1`. Periksa detail PID yang tampil (ganti `PID` dengan angka hasil pemeriksaan):

```sh
ps -p PID -o pid,ppid,stat,args
```

Jika sudah dipastikan benar, hentikan dengan sinyal TERM (ganti `PID` dengan angka yang sama):

```sh
kill -TERM PID
```

Verifikasi:

```sh
pgrep -af termux-x11
```

Pada pengujian, tidak ada output setelah server dihentikan.

### 9.3 Hentikan PulseAudio Termux

Jalankan:

```sh
pulseaudio --kill
```

Verifikasi proses tanpa menjalankan klien audio:

```sh
pgrep -af pulseaudio
```

Pada pengujian, tidak ada output. Setelah shutdown, gunakan pemeriksaan proses tersebut; jangan mengandalkan `pactl info` sebagai satu-satunya bukti bahwa daemon masih berjalan.

**Catatan penting:** jangan memakai PID contoh dari sesi lama. PID berubah setiap kali proses dibuat. Selalu periksa PID yang sedang aktif dan pastikan nama prosesnya sebelum menghentikannya. Prosedur ini menghentikan layanan, bukan menghapus data atau konfigurasi.


## 10. Skrip otomatis untuk memulai Arch + XFCE

Skrip berikut dibuat di Termux pada `~/start-arch.sh`. Alur ini sudah diuji dua kali: desktop berhasil terbuka, sesi dapat di-logout, lalu desktop berhasil dibuka kembali.

Buat file:
```sh
nano ~/start-arch.sh
```

Isi file:
```bash
#!/data/data/com.termux/files/usr/bin/bash

echo "=== START ARCH LINUX + XFCE ==="

# 1. Periksa PulseAudio
if ! pactl info >/dev/null 2>&1; then
    echo "[+] Menjalankan PulseAudio..."
    pulseaudio --start --exit-idle-time=-1
    sleep 2
else
    echo "[OK] PulseAudio sudah aktif."
fi

# 2. Periksa Termux:X11
if ! pgrep -f 'termux-x11.*:1' >/dev/null 2>&1; then
    echo "[+] Menjalankan Termux:X11..."
    termux-x11 :1 &
    sleep 2
else
    echo "[OK] Termux:X11 sudah aktif."
fi

# 3. Instruksi membuka aplikasi X11
echo
echo "Jika belum, buka aplikasi Termux:X11 di Android."
echo "Tekan Enter setelah layar X11 siap."
read -r

# 4. Masuk Arch dan jalankan XFCE
echo "[+] Memulai Arch Linux + XFCE..."

proot-distro login --shared-tmp \
    --env DISPLAY=:1 \
    --env PULSE_SERVER=127.0.0.1 \
    --env GLYCIN_DISABLE_SANDBOX=i-know-the-risks \
    archlinux -- bash -lc \
    'exec dbus-launch --exit-with-session startxfce4'
```

Beri izin eksekusi:
```sh
chmod +x ~/start-arch.sh
```

Jalankan:
```sh
~/start-arch.sh
```

Jika skrip meminta konfirmasi, buka aplikasi Termux:X11 di Android, kembali ke Termux, lalu tekan Enter.

### Pemeriksaan yang telah berhasil

- `pactl info` di Termux menampilkan server PulseAudio lokal dan sink `OpenSL_ES_sink`.
- `pgrep -af termux-x11` menampilkan server pada display `:1`.
- `proot-distro login --help` mengonfirmasi format `CONTAINER -- COMMAND`.
- `proot-distro login --shared-tmp --env ... archlinux -- printenv ...` menampilkan nilai `:1`, `127.0.0.1`, dan `i-know-the-risks`.
- `dbus-launch` dan `startxfce4` ditemukan di `/usr/sbin`.
- XFCE berhasil dibuka melalui skrip, di-logout, dan dibuka kembali melalui skrip.
- Dari terminal XFCE, `pactl info` berhasil terhubung ke PulseAudio di `127.0.0.1`.

**Batas verifikasi:** aplikasi Termux:X11 tetap perlu dibuka di Android bila belum tampil. Skrip ini memeriksa proses server, bukan memastikan aplikasi Android X11 sedang berada di depan layar.

### Cara menjalankan berikutnya

Dari Termux:
```sh
~/start-arch.sh
```

## Status

- [x] Termux:X11 tersedia di Termux.
- [x] Server display `:1` pernah berjalan.
- [x] Arch masuk dengan `--shared-tmp`.
- [x] `DISPLAY=:1` dan `xdpyinfo` berhasil.
- [x] XFCE 4.20 berhasil tampil.
- [x] Logout XFCE, hentikan server Termux:X11 dengan `kill -TERM` pada PID yang sudah diverifikasi, lalu hentikan PulseAudio dengan `pulseaudio --kill`; seluruh proses diperiksa ulang dengan `pgrep`.


## 11. Verifikasi pemutaran suara aktual

Setelah desktop dibuka melalui skrip `~/start-arch.sh`, perintah berikut dijalankan dari terminal XFCE:

```sh
speaker-test -t sine -f 440 -c 2 -l 1
```

Pengguna mengonfirmasi suara terdengar dari perangkat Android. Dengan demikian, pemutaran audio melalui jalur Arch → PulseAudio Termux → output Android telah teruji pada sesi ini.

- [x] Koneksi klien Arch ke PulseAudio.
- [x] Pemutaran suara aktual terdengar.


## 12. Skrip otomatis untuk menghentikan layanan

Skrip dibuat di Termux pada `~/stop-arch.sh`. Skrip ini dijalankan dari **Termux utama**, bukan dari terminal XFCE.

Buat file:
```sh
nano ~/stop-arch.sh
```

Isi yang diuji:
```bash
#!/data/data/com.termux/files/usr/bin/bash

echo "=== STOP ARCH LINUX + XFCE ==="

# Pastikan XFCE sudah logout
if pgrep -f 'startxfce4|xfce4-session' >/dev/null 2>&1; then
    echo "[!] XFCE masih berjalan."
    echo "Logout XFCE terlebih dahulu."
    exit 1
fi

# Hentikan Termux:X11
echo "[+] Menghentikan Termux:X11..."
pkill -TERM -f 'termux-x11.*:1' 2>/dev/null || true

# Hentikan PulseAudio
echo "[+] Menghentikan PulseAudio..."
pulseaudio --kill 2>/dev/null || true

echo "[OK] Shutdown selesai."
```

Beri izin eksekusi:
```sh
chmod +x ~/stop-arch.sh
```

### Urutan shutdown yang diuji

1. Dari menu XFCE pilih **Log Out**.
2. Tunggu sampai kembali ke Termux utama.
3. Periksa sesi desktop dan PRoot:
   ```sh
   pgrep -af 'proot|startxfce4|xfce4-session|dbus-launch'
   ```
   Pada pengujian, hasil kosong. Artinya sesi PRoot/Arch dan desktop sudah selesai setelah logout.
4. Jalankan:
   ```sh
   ~/stop-arch.sh
   ```
5. Verifikasi:
   ```sh
   pgrep -af 'termux-x11|pulseaudio|proot|startxfce4|xfce4-session'
   ```
   Pada pengujian, hasil kosong.

**Batas penting:** skrip ini tidak membunuh proses PRoot/Arch secara paksa. Proses sesi PRoot selesai setelah XFCE di-logout; pemeriksaan PRoot dilakukan sebelum skrip dijalankan. Skrip hanya menghentikan server Termux:X11 dan PulseAudio setelah memastikan proses XFCE tidak terdeteksi. Jangan menjalankan skrip saat XFCE masih aktif.

### Verifikasi siklus penuh

Setelah shutdown terverifikasi, jalankan lagi `~/start-arch.sh`, buka aplikasi Termux:X11 bila diminta, dan tekan Enter. Pada pengujian, desktop muncul kembali. Dari terminal XFCE:
```sh
pactl info
speaker-test -t sine -f 440 -c 2 -l 1
```
`pactl info` menampilkan `Server String: 127.0.0.1`, `Is Local: no`, server PulseAudio 17.0-dirty dan sink `OpenSL_ES_sink`. Pengguna mengonfirmasi tes speaker menghasilkan suara.

- [x] Skrip shutdown dibuat dan diberi izin eksekusi.
- [x] Logout XFCE dilakukan sebelum shutdown.
- [x] Proses Termux:X11 dan PulseAudio berhenti setelah skrip.
- [x] Startup ulang berhasil setelah shutdown.
- [x] Koneksi PulseAudio dan suara aktual berhasil setelah startup ulang.
