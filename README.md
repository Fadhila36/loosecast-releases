<h1 align="center">LooseCast Releases</h1>

<p align="center">
  Repositori distribusi publik resmi untuk installer desktop <strong>LooseCast</strong> dan manifest pembaruan otomatis bertanda tangan (<code>latest.json</code>).
</p>

<p align="center">
  <a href="https://github.com/Fadhila36/loosecast-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Fadhila36/loosecast-releases?label=Latest%20Release" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%7C%20Linux%20x64-4B5563" alt="Platform">
  <img src="https://img.shields.io/badge/Auto--Update-Tauri%20v2%20Signed-24C8DB" alt="Tauri v2 Signed">
</p>

---

## Apa itu LooseCast?

**LooseCast** adalah aplikasi desktop (*self-hosted* di jaringan lokal/LAN) untuk kreator konten dan *streamer* yang menggabungkan **Stream Deck nirkabel berbasis PWA** dan **overlay OBS interaktif** tanpa bergantung pada layanan cloud untuk kontrol siaran harian.

## Fungsi & Fitur Utama

- **Mobile Deck (PWA)**: Ubah smartphone atau tablet di jaringan Wi-Fi yang sama menjadi Stream Deck nirkabel melalui pairing QR/kode dengan sinkronisasi WebSocket realtime.
- **Overlay Studio & OBS Control**: Terhubung ke OBS WebSocket v5 untuk mengatur *scene*, *streaming*, *recording*, *replay buffer*, serta menampilkan Browser Source overlay dengan live preview dan editor visual.
- **Guest Canvas**: Isolasi kamera jendela pop-out Discord secara lokal untuk kolaborasi siaran, mendukung preset 16:9 dan 9:16, indikator pembicara, avatar/GIF lokal, serta pengosongan tampilan otomatis saat sumber tidak aktif.
- **Mic Monitor**: Kontrol *mute* mikrofon sistem atau input OBS secara dua arah melalui *global shortcut* desktop dan Mobile Deck, lengkap dengan timer *mute* dan *hold-to-cough*.
- **Clipper & Media Tools**: Potong, ekspor, dan kelola media lokal dengan FFmpeg/FFprobe yang sudah terbundel di dalam aplikasi.
- **Counters & Macros**: Counter skor/statistik realtime dan automasi macro multi-langkah untuk mempercepat alur siaran.
- **Backup, Lisensi & Diagnostics**: Ekspor/impor arsip `.lcbackup`, dukungan lisensi Free/Pro dengan verifikasi offline Ed25519, serta pelaporan error *opt-in*.
- **Auto-Update Aman**: Pembaruan otomatis di dalam aplikasi yang diverifikasi secara kriptografi sebelum dipasang.

## Situs LooseCast

Lihat [panduan penggunaan](https://loosecast.web.id/help) atau [pilih installer](https://loosecast.web.id/download) untuk Windows dan Linux.

## Unduh Installer

Kunjungi halaman **[Latest Release](https://github.com/Fadhila36/loosecast-releases/releases/latest)** untuk mengunduh:

- **Windows 10/11 x64**: `LooseCast_<version>_x64-setup.exe`
- **Linux x64 (AppImage, mendukung auto-update)**: `LooseCast_<version>_amd64.AppImage`
- **Linux Debian/Ubuntu amd64**: `LooseCast_<version>_amd64.deb`

## Keamanan & Verifikasi

- **Verifikasi Checksum**: Setiap rilis menyertakan `SHA256SUMS.txt` untuk memastikan keutuhan file installer.
- **Tanda Tangan Kriptografi**: Manifest `latest.json` dan file `.sig` diverifikasi menggunakan kunci publik Ed25519/minisign bawaan aplikasi.
- **Privasi & Source Code**: Kontrol siaran, audio, dan media berjalan secara lokal di perangkat Anda. Kode sumber utama dikelola pada repositori privat.