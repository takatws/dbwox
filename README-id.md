<div align="center">
  <img src="images/icon.png" alt="Logo DbWox" width="84" height="84">

# DbWox

**Aplikasi desktop database modern, SQL workspace, AI Assistant, GIS Viewer, dan platform pembuat kode API.**

[![Rilis](https://img.shields.io/badge/rilis-v1.0.8-2ea44f?style=flat-square)](https://github.com/takatws/dbwox/releases/tag/v1.0.8)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D4?style=flat-square)](#persyaratan-sistem)
[![Java](https://img.shields.io/badge/runtime-Java%2026%2B-E76F00?style=flat-square&logo=openjdk)](https://adoptium.net/)
[![Database](https://img.shields.io/badge/database-JDBC%20%2B%20DuckDB-336791?style=flat-square)](#dukungan-database)

[English](README.md) · [Bahasa Indonesia](README-id.md)

DbWox membantu developer dan tim database untuk mengeksplorasi koneksi, menulis dan menjalankan SQL, memeriksa objek database, mengolah data geospasial, menggunakan SQL berbantuan AI, serta membuat project API dari metadata database.

</div>

## Pratinjau Aplikasi

DbWox menyediakan antarmuka desktop yang nyaman digunakan dalam mode gelap maupun terang.

<table>
  <tr>
    <td align="center"><strong>Mode Terang</strong></td>
    <td align="center"><strong>Mode Gelap</strong></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/dbwox-main-light.png" alt="DbWox mode terang" width="100%"></td>
    <td width="50%"><img src="images/dbwox-main-dark.png" alt="DbWox mode gelap" width="100%"></td>
  </tr>
</table>

## DBWox 1.0.8

**Yang baru**

- **Open Record:** tambah, edit, dan hapus record; lookup foreign key dengan F4, pencarian, paging, dan kunci gabungan; validasi referensi sebelum Save; combobox untuk enum, angka rata kanan, dan penanda kolom wajib.
- **API Diagram:** diagram konfigurasi tersimpan dengan Zoom, Fit to View, warna mengikuti tema, dan Save as Image.
- **Appearance:** tambahan tema dan preview, perbaikan kontras toggle serta ikon pada mode terang/gelap, dan splash screen baru.
- **Updater GitHub:** perbaikan deteksi proses launcher, backup dan rollback. Lihat instruksi pembaruan penting di bawah.
- Dukungan SQLite/ATTACH, editor struktur tabel, ER Diagram interaktif, dan panel AI tetap tersedia. Sebanyak 97 library inti disertakan; dependencies opsional tetap on-demand.

**Unduhan — 5 Desember 2026**

| Platform | Versi | Paket | Ukuran unduhan |
|---|---|---|---|
| Windows x64 | **1.0.8** | [Installer](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8.exe) | 126,8 MB (126.792.352 byte) |
| macOS Intel / Apple Silicon | **1.0.8** | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-macos-distribution.zip) | 76,1 MB (76.059.831 byte) |
| Linux x64 / ARM64 | **1.0.8** | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-linux-distribution.zip) | 76,1 MB (76.069.236 byte) |

Ukuran memakai MB desimal dan belum termasuk unduhan dependencies berikutnya.

[Rilis 1.0.8](https://github.com/takatws/dbwox/releases/tag/v1.0.8) · [SHA-256 semua platform](https://github.com/takatws/dbwox/releases/download/v1.0.8/SHA256SUMS.txt) · [Update manifest](https://github.com/takatws/dbwox/releases/download/v1.0.8/update-manifest.json)

### Dependencies sesuai kebutuhan (on-demand)

Driver JDBC diunduh saat diperlukan untuk engine yang dipilih. Library Docker, Microsoft Access, DBF, dan JSqlParser diunduh saat fitur pertama digunakan. Unduhan diverifikasi SHA-256 dan disimpan dalam cache lokal. Internet diperlukan untuk unduhan pertama; library dalam cache dapat dipakai kembali. Windows menyertakan Java; paket macOS/Linux membutuhkan JDK 26+ dan belum diuji langsung pada kedua sistem operasi tersebut.

### Pembaruan

- **Penting untuk Windows GitHub 1.0.6 / 1.0.7:** bug updater lama dapat menyebabkan Restart to Update gagal. **Backup workspace terlebih dahulu ke luar folder instalasi, tutup DBWox, uninstall versi lama, lalu install 1.0.8.** Periksa workspace/pengaturan dan gunakan Restore Workspace jika diperlukan. Cadangkan database secara terpisah; backup workspace bukan backup isi database.
- **Check for Updates:** rilis 1.0.8 sengaja menawarkan installer penuh kepada versi lama, dengan pemberitahuan bahasa Inggris. Paket restart tersedia sebagai aset rilis tetapi tidak ditawarkan kepada helper lama. Updater yang diperbaiki dalam 1.0.8 disiapkan untuk rilis berikutnya yang menyediakan paket kompatibel.
- **Microsoft Store:** gunakan **Help > Updates in Microsoft Store**. Rilis Store terpisah; EXE GitHub tidak memperbarui instalasi MSIX Store.
- **macOS/Linux:** unduh ZIP 1.0.8 dan ekstrak ke folder baru. Java desktop 26+ diperlukan. Jangan menimpa direktori aplikasi yang sedang berjalan.
- **Versi lama lainnya:** gunakan installer/paket 1.0.8 di atas; simpan pekerjaan dan backup workspace sebelum mengganti aplikasi.

Verifikasi checksum dari rilis yang sama. Installer Windows memakai sertifikat development self-signed. Pemeriksaan otomatis tersedia melalui **Settings & Options > General > Automatic Updates**; notifikasi membuka dialog update.

## Fitur Utama

- Query Editor dengan syntax highlighting, auto-complete, riwayat query, recent files, dan navigasi multi-result.
- Koneksi database JDBC dengan lazy loading, status koneksi Open/Closed, Connect/Disconnect, dan SSH Tunnel.
- AI Assistant dengan profil Gemini/OpenAI, persetujuan akses database, SQL highlighting, serta aksi Copy/Insert/Run.
- GIS Viewer dan explorer My Geoparquets.
- Embedded API Service berbasis JWT dengan Auth Endpoint, Sub-API, resource CRUD, Search Endpoint, Custom SQL Endpoint, dan transaksi Header-Detail.
- Dukungan Swagger/OpenAPI dan export collection Postman.
- Code generator untuk Spring Boot, Quarkus, Express, Go, Laravel, Python, ASP.NET Core, dan Rust.

## Dukungan Database

DbWox menggunakan konektivitas JDBC dan mendukung database yang tersedia melalui JDBC driver, termasuk:

- PostgreSQL
- Microsoft SQL Server
- Database yang kompatibel dengan MySQL
- DuckDB
- SQLite (1.0.5)
- Sistem database lain yang kompatibel dengan JDBC

## API Code Generator

Project hasil generate dapat mencakup autentikasi, akses database, route CRUD, custom endpoint, serta dokumentasi Swagger/OpenAPI.

| Platform | Framework / Opsi |
|---|---|
| Java | Spring Boot dengan JPA atau JdbcTemplate; Quarkus dengan Panache; Maven atau Gradle |
| JavaScript / TypeScript | Express, ESM, npm/pnpm/yarn/bun, Prisma atau Drizzle |
| Golang | Gin, Fiber, Echo |
| PHP | Laravel, Sanctum, tymon JWT |
| Python | Flask, FastAPI, SQLAlchemy, SQLModel |
| C# | ASP.NET Core, Entity Framework Core, Dapper |
| Rust | Axum, Actix-Web, SQLx PostgreSQL |

## AI Assistant

AI Assistant dirancang sebagai teman database untuk sesi Query Editor aktif. AI dapat membuat SQL PostgreSQL, menjelaskan atau mengoptimalkan query terpilih, membaca metadata yang telah disetujui, serta menjalankan operasi read-only yang telah disetujui. Credential dan rahasia database tidak dikirim ke provider AI.

## Instalasi

### Windows

1. Buka [rilis resmi](https://github.com/takatws/dbwox/releases/tag/v1.0.8) dan unduh `DBWox-1.0.8.exe`.
2. Jika Edge menampilkan peringatan berikut, ikuti langkah menyimpan file dan memverifikasi checksum sebelum membukanya.
3. Jalankan installer dan ikuti wizard instalasi. Installer memakai sertifikat self-signed sehingga Windows juga dapat menampilkan peringatan penerbit.

#### Microsoft Edge: “isn't commonly downloaded”

Pesan SmartScreen ini berarti file belum memiliki reputasi unduhan yang cukup; pesan tersebut sendiri bukan berarti malware telah terdeteksi. Installer yang baru dibangun ulang dapat memunculkannya, dan DBWox saat ini memakai sertifikat self-signed. [Penjelasan Microsoft](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

Untuk file yang diunduh dari rilis resmi di atas:

1. Di **Downloads / Unduhan** Edge, buka menu **⋯** pada file → **Keep / Simpan** → **Show more / Tampilkan lebih banyak** (jika muncul) → **Keep anyway / Tetap simpan**. Nama opsi dapat berbeda menurut versi/bahasa Edge dan mungkin tidak tersedia pada perangkat yang dikelola organisasi. Biarkan SmartScreen tetap aktif.
2. Unduh [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.8/SHA256SUMS.txt) dari rilis yang sama, lalu jalankan di PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.8.exe" -Algorithm SHA256
   ```

3. Cocokkan seluruh nilai `Hash` dengan baris `DBWox-1.0.8.exe` dalam `SHA256SUMS.txt` (huruf besar/kecil tidak berpengaruh). Sesuaikan path jika lokasi unduhan berbeda atau Edge menambahkan `(1)` pada nama file. Jika nilainya berbeda, jangan jalankan file; unduh ulang dari rilis resmi. Checksum yang cocok memastikan integritas file, bukan jaminan bahwa perangkat lunak bebas bahaya.

### macOS

**[Unduh DBWox 1.0.8 untuk macOS (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-macos-distribution.zip)**

1. Instal **Java JDK 26 atau lebih baru** sesuai Mac Anda: **ARM64/aarch64** untuk Apple Silicon, atau **x64/x86_64** untuk Intel. Java belum disertakan dalam ZIP ini.
2. Ekstrak seluruh ZIP dan simpan JAR, folder `lib`, serta skrip dalam satu folder.
3. Klik dua kali **DBWox.command** di Finder, atau jalankan melalui Terminal:

```bash
cd "/path/to/DBWox-macos"
bash dbwox.sh
```

Untuk memeriksa Java tanpa membuka DBWox, jalankan `bash dbwox.sh --check`. Jika izin executable hilang saat ekstraksi, jalankan `chmod +x DBWox.command dbwox.sh build-macos.sh`.

Paket portable ini **belum ditandatangani/notarized Apple** dan **belum diuji langsung di macOS**. Jika macOS memblokir launcher, izinkan unduhan tepercaya ini melalui Privacy & Security; jangan menonaktifkan Gatekeeper secara global. Settings dan workspace disimpan di `~/Library/Application Support/DBWox`.

Opsional: jalankan `bash build-macos.sh` **di Mac dengan JDK lengkap** untuk membuat DMG tanpa tanda tangan yang menyertakan Java runtime di `../DBWox-macos-installer`. Arsitektur DMG mengikuti JDK yang digunakan saat build (Apple Silicon atau Intel).

### Linux

**[Unduh DBWox 1.0.8 untuk Linux (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-linux-distribution.zip)**

1. Instal **Java 26 atau lebih baru (JDK desktop, bukan headless-only)** sesuai prosesor: **x86_64** atau **ARM64/aarch64**. Java belum disertakan dalam ZIP ini.
2. Ekstrak seluruh ZIP dan simpan JAR, folder `lib`, serta launcher dalam satu folder.
3. Buka Terminal di folder hasil ekstraksi, lalu jalankan:

```bash
cd "/path/to/DBWox-linux"
bash dbwox.sh
```

Untuk menjalankannya sebagai executable, gunakan `chmod +x dbwox.sh`, lalu `./dbwox.sh`. Untuk memeriksa Java tanpa membuka DBWox, jalankan `bash dbwox.sh --check`. Launcher memeriksa `JAVA_HOME` terlebih dahulu, lalu `java` pada `PATH`.

Gunakan **desktop Linux 64-bit berbasis glibc** dengan library grafis yang dibutuhkan JDK (X11/XWayland, fontconfig, dan font). Alpine/musl belum tercakup. Jalankan dari sesi desktop, bukan sebagai root. Settings dan workspace disimpan di `$XDG_DATA_HOME/dbwox`, atau `~/.local/share/dbwox` jika variabel tersebut tidak diatur.

Paket ini berupa ZIP portable, **bukan installer DEB/RPM**. Packaging dan sintaks launcher sudah diperiksa, tetapi **belum diuji langsung di desktop Linux**. Petunjuk lengkap tersedia dalam `README-Linux.txt` di dalam ZIP.

## Persyaratan Sistem

- Windows 10 atau Windows 11 64-bit untuk installer resmi Windows.
- Distribusi Linux dengan Java 26+.
- macOS dengan Java 26+.
- Java 26 atau versi lebih baru untuk JAR 1.0.8; installer Windows menyertakan runtime.
- JDBC driver untuk setiap database yang ingin digunakan.
- Akses jaringan ke database dan server SSH jika diperlukan.

## Catatan Keamanan

- Endpoint API dapat dilindungi menggunakan JWT Bearer authentication.
- Metadata database dan hasil query memerlukan persetujuan sebelum dikirim ke provider AI.
- SQL tidak dijalankan otomatis oleh AI Assistant.
- Jangan memasukkan API key, password database, credential SSH, atau file koneksi production ke repository atau issue.

## Catatan Rilis

Lihat [catatan rilis 1.0.8](https://github.com/takatws/dbwox/releases/tag/v1.0.8), termasuk petunjuk migrasi dan hasil verifikasi.

## Kontribusi

Laporan bug, saran fitur, dan pull request sangat diterima. Sertakan versi DbWox, sistem operasi, database engine, dan langkah reproduksi saat membuat laporan.

## Lisensi

Lihat file [LICENSE](LICENSE) untuk ketentuan lisensi.

## Dukungan

Untuk pertanyaan dan laporan bug, gunakan halaman [Issues](../../issues) repository.

## Donasi dan Dukungan Riset

Jika DbWox membantu pekerjaan, riset, atau pembelajaran Anda, dukung pengembangan berkelanjutan melalui opsi kontribusi yang tersedia di repository.
