# Mikrofon Android ke Audacity di Arch PRoot

Tanggal pengujian: 30 Desember 2026

Dokumen ini mencatat alur perekaman mikrofon Android dari terminal Arch Linux ARM64 yang berjalan melalui Termux PRoot-Distro, kemudian membuka hasilnya di Audacity. Pengujian ini menggunakan GLIBC Experiment 4 yang sudah ada; source, build, dan staging Experiment 4 tidak diubah.

## 1. Lingkungan dan batas cakupan

- Android 14, perangkat ARM64.
- Termux dan Termux:API sudah terpasang.
- Arch Linux ARM64 berjalan melalui PRoot-Distro.
- FFmpeg tersedia di Arch.
- Audacity dibuka menggunakan launcher `audacity-fix`.
- Audio output Arch ke Android menggunakan PulseAudio TCP pada `127.0.0.1:4713`.

**Batas penting:** ini adalah alur rekam ke file melalui Termux:API, konversi, lalu playback file di Audacity. Ini bukan input mikrofon live langsung ke tombol Record Audacity. Pengujian dilakukan di Arch PRoot, bukan Arch standalone tanpa Termux/PRoot.

## 2. Hasil pengujian yang terverifikasi

### 2.1 Termux:API dipanggil langsung dari Arch

Perintah berikut berhasil dijalankan dari prompt Arch:

```sh
PATH="/data/data/com.termux/files/usr/bin:$PATH" \
termux-microphone-record \
  -f /data/data/com.termux/files/home/mic-test-arch.wav -l 5
```

Hasil:
- Termux:API dapat dipanggil langsung dari Arch PRoot.
- Rekaman selesai dengan durasi 5,248 detik.
- FFprobe mendeteksi AAC, 8.000 Hz, mono.
- File rekaman tersimpan di direktori home Termux dan dapat dibaca dari Arch.

Ekstensi file `.wav` pada hasil Termux:API tersebut tidak menunjukkan codec WAV/PCM. Kontainer yang terdeteksi FFprobe adalah MP4/M4A dengan audio AAC.

### 2.2 Konversi dan playback Audacity

Konversi berhasil:

```sh
ffmpeg -y \
  -i /data/data/com.termux/files/home/mic-test-arch.wav \
  -acodec pcm_s16le -ar 44100 -ac 1 \
  /tmp/mic-test-arch-converted.wav
```

FFprobe pada hasil konversi menunjukkan:
- Codec: `pcm_s16le`
- Sample rate: 44.100 Hz
- Channel: mono
- Durasi: 5,248 detik

File kemudian dibuka dengan:

```sh
PULSE_SERVER=tcp:127.0.0.1:4713 \
  audacity-fix /tmp/mic-test-arch-converted.wav
```

**Hasil:** pengguna mengonfirmasi suara rekaman terdengar di Audacity.

### 2.3 Perintah otomatis

Skrip berikut dibuat di `/usr/local/bin/record-audio` dan pemeriksaan sintaks `bash -n` menghasilkan `SYNTAX OK`.

```bash
#!/bin/bash

set -e

DURATION="${1:-5}"
TERMUX_API="/data/data/com.termux/files/usr/bin/termux-microphone-record"
OUTPUT_DIR="/data/data/com.termux/files/home"
RAW="$OUTPUT_DIR/mic-recording.wav"
WAV="/tmp/mic-recording.wav"

if ! [[ "$DURATION" =~ ^[0-9]+$ ]] || (( DURATION < 1 || DURATION > 3600 )); then
    echo "Durasi harus 1-3600 detik."
    exit 1
fi

if [[ ! -x "$TERMUX_API" ]]; then
    echo "Termux:API tidak ditemukan."
    exit 1
fi

echo "Merekam selama $DURATION detik..."
"$TERMUX_API" -f "$RAW" -l "$DURATION"

echo "Menunggu rekaman selesai..."
sleep "$((DURATION + 3))"

if [[ ! -s "$RAW" ]]; then
    echo "File rekaman tidak ditemukan."
    exit 1
fi

echo "Mengonversi ke WAV PCM..."
ffmpeg -y -i "$RAW" -acodec pcm_s16le -ar 44100 -ac 1 "$WAV"

echo "Membuka Audacity..."
PULSE_SERVER=tcp:127.0.0.1:4713 audacity-fix "$WAV"
```

Skrip diberi izin eksekusi dengan:

```sh
chmod +x /usr/local/bin/record-audio
```

Pemanggilan yang diuji:

```sh
record-audio 10
```

**Hasil:** perekaman otomatis 10 detik, konversi ke WAV PCM, pembukaan Audacity, dan playback suara berhasil dikonfirmasi pengguna.

Skrip menggunakan nama file tetap:
- File sumber: `/data/data/com.termux/files/home/mic-recording.wav`
- File PCM: `/tmp/mic-recording.wav`

Rekaman berikutnya akan menimpa file sebelumnya.

## 3. Cara menggunakan

Dari terminal Arch:

```sh
record-audio 10
```

Ucapkan sesuatu selama perekaman. Setelah proses konversi selesai, Audacity akan dibuka dengan file hasil rekaman.

## 4. Status dan batas klaim

| Pemeriksaan | Status |
|---|---|
| Termux:API dipanggil dari Arch PRoot | PASS |
| Rekaman mikrofon 5 detik | PASS |
| AAC dikonversi menjadi PCM 44,1 kHz mono | PASS |
| Playback WAV di Audacity terdengar | PASS |
| Skrip otomatis lolos pemeriksaan sintaks | PASS |
| Pemanggilan otomatis `record-audio 10` | PASS |
| Input mikrofon live langsung di Audacity | BELUM DIUJI |
| Durasi otomatis selain 10 detik | BELUM DIVERIFIKASI |

Jangan menyimpulkan bahwa tombol Record Audacity menerima mikrofon Android secara langsung. Jalur yang terbukti adalah Termux:API → file AAC → FFmpeg → file WAV PCM → Audacity.

---

**Status dokumen:** hanya mencatat langkah yang telah diuji dan hasil yang dikonfirmasi pada 30 Desember 2026.
