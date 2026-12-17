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

## Unduh Installer

Kunjungi halaman **[Latest Release](https://github.com/Fadhila36/loosecast-releases/releases/latest)** untuk mengunduh:

- **Windows 10/11 x64**: `LooseCast_<version>_x64-setup.exe`
- **Linux x64 (AppImage, mendukung auto-update)**: `LooseCast_<version>_amd64.AppImage`
- **Linux Debian/Ubuntu amd64**: `LooseCast_<version>_amd64.deb`

## Keamanan & Verifikasi

- **Verifikasi Checksum**: Setiap rilis menyertakan `SHA256SUMS.txt` untuk memverifikasi integritas file sebelum instalasi manual.
- **Auto-Update Bertanda Tangan**: Pembaruan dalam aplikasi diverifikasi secara kriptografi menggunakan tanda tangan Ed25519/minisign (`.sig`) melalui `latest.json`.
- **Source Code**: Kode sumber utama LooseCast dikelola pada repositori privat.