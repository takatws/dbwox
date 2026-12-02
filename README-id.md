<div align="center">
  <img src="images/icon.png" alt="Logo DbWox" width="84" height="84">

# DbWox

**Aplikasi desktop database modern, SQL workspace, AI Assistant, GIS Viewer, dan platform pembuat kode API.**

[![Rilis](https://img.shields.io/badge/rilis-v1.0.5-2ea44f?style=flat-square)](https://github.com/takatws/dbwox/releases/tag/v1.0.5)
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

## DBWox 1.0.5

**Yang baru**

- **SQLite:** koneksi file, explorer tabel/view dan fungsi, Describe Table/View, serta perubahan tabel melalui rekonstruksi transaksional dan rollback. Database ATTACH tersedia dalam sesi koneksi yang sama; refresh explorer setelah ATTACH/DETACH.
- **Desain tabel:** tipe, precision/scale, dan identity mengikuti engine; aksi Add dengan validasi, Save Draft, dan Cancel.
- **ER Diagram:** kartu dapat digeser/diresize, zoom dan scrolling, konektor ke baris kolom terkait, highlight dan tooltip relasi, serta warna mengikuti tema.
- **Panel AI:** bubble terang/gelap lebih terbaca, syntax highlighting, Copy seluruh respons, Insert SQL tanpa menimpa query, retry Gemini 503, dan indikator progres.
- **Antarmuka:** brand splash di kiri bawah dan dialog Exit ringkas dengan ShimmerProgressBar, Retry, serta Exit without stopping.
- **Paket:** 97 library inti disertakan; driver JDBC dan library opsional tetap on-demand.

**Unduhan — 3 Desember 2026**

| Platform | Versi | Paket | Ukuran unduhan |
|---|---|---|---|
| Windows x64 | **1.0.5** | [Installer](https://github.com/takatws/dbwox/releases/download/v1.0.5/DBWox-1.0.5.exe) | 126,5 MB (126.529.696 byte) |
| macOS Intel / Apple Silicon | 1.0.3 | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-macos-distribution.zip) | 72,2 MB (72.204.112 byte) |
| Linux x64 / ARM64 | 1.0.3 | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-linux-distribution.zip) | 72,2 MB (72.213.508 byte) |

Versi 1.0.5 saat ini tersedia untuk Windows. Paket macOS/Linux masih 1.0.3 dan belum mencakup perubahan 1.0.5. Ukuran memakai MB desimal, belum termasuk unduhan dependencies berikutnya.

[Rilis Windows 1.0.5](https://github.com/takatws/dbwox/releases/tag/v1.0.5) · [SHA-256 Windows](https://github.com/takatws/dbwox/releases/download/v1.0.5/SHA256SUMS.txt) · [Manifest Windows](https://github.com/takatws/dbwox/releases/download/v1.0.5/update-manifest.json) · [Checksum macOS/Linux 1.0.3](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt)

### Dependencies sesuai kebutuhan (on-demand)

Driver JDBC diunduh saat diperlukan untuk engine yang dipilih. Library Docker, Microsoft Access, DBF, dan JSqlParser diunduh saat fitur pertama digunakan. Unduhan diverifikasi SHA-256 dan disimpan dalam cache lokal. Internet diperlukan untuk unduhan pertama; library dalam cache dapat dipakai kembali. Windows menyertakan Java; paket macOS/Linux membutuhkan JDK 26+ dan belum diuji langsung pada kedua sistem operasi tersebut.

### Pembaruan

- **Installer Windows GitHub 1.0.3:** gunakan **Help > Check for Updates** untuk mendeteksi dan mengunduh 1.0.5. Tidak perlu memasang 1.0.4; nomor tersebut telah digunakan untuk paket Microsoft Store.
- **Microsoft Store:** **Help > Updates in Microsoft Store** membuka Store. Pembaruan mengikuti rilis Store; EXE GitHub tidak memperbarui instalasi MSIX Store.
- **Versi 1.0.2 dan sebelumnya:** perbarui manual memakai paket sesuai platform di atas. Check for Updates baru tersedia mulai 1.0.3. Mohon maaf atas ketidaknyamanannya. Jika installer Windows meminta penghapusan versi lama, uninstall terlebih dahulu lalu pasang 1.0.5.
- **macOS/Linux 1.0.3:** paket 1.0.5 belum tersedia. Jika mengganti build 1.0.3 lama, unduh ZIP 1.0.3 secara manual karena nomor versinya tetap sama.

Simpan pekerjaan, cadangkan konfigurasi/workspace, dan tutup DBWox sebelum memasang. Ekstrak ZIP ke folder baru. Gunakan checksum dari rilis yang sama. Installer Windows menggunakan sertifikat development self-signed.

Build GitHub menyediakan **Settings & Options > General > Automatic Updates** dengan interval 1, 3, 6, 12, atau 24 jam (default 6 jam). Notifikasi membuka dialog update; pemasangan tetap manual.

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

1. Buka [rilis resmi](https://github.com/takatws/dbwox/releases/tag/v1.0.5) dan unduh `DBWox-1.0.5.exe`.
2. Jika Edge menampilkan peringatan berikut, ikuti langkah menyimpan file dan memverifikasi checksum sebelum membukanya.
3. Jalankan installer dan ikuti wizard instalasi. Installer memakai sertifikat self-signed sehingga Windows juga dapat menampilkan peringatan penerbit.

#### Microsoft Edge: “isn't commonly downloaded”

Pesan SmartScreen ini berarti file belum memiliki reputasi unduhan yang cukup; pesan tersebut sendiri bukan berarti malware telah terdeteksi. Installer yang baru dibangun ulang dapat memunculkannya, dan DBWox saat ini memakai sertifikat self-signed. [Penjelasan Microsoft](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

Untuk file yang diunduh dari rilis resmi di atas:

1. Di **Downloads / Unduhan** Edge, buka menu **⋯** pada file → **Keep / Simpan** → **Show more / Tampilkan lebih banyak** (jika muncul) → **Keep anyway / Tetap simpan**. Nama opsi dapat berbeda menurut versi/bahasa Edge dan mungkin tidak tersedia pada perangkat yang dikelola organisasi. Biarkan SmartScreen tetap aktif.
2. Unduh [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.5/SHA256SUMS.txt) dari rilis yang sama, lalu jalankan di PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.5.exe" -Algorithm SHA256
   ```

3. Cocokkan seluruh nilai `Hash` dengan baris `DBWox-1.0.5.exe` dalam `SHA256SUMS.txt` (huruf besar/kecil tidak berpengaruh). Sesuaikan path jika lokasi unduhan berbeda atau Edge menambahkan `(1)` pada nama file. Jika nilainya berbeda, jangan jalankan file; unduh ulang dari rilis resmi. Checksum yang cocok memastikan integritas file, bukan jaminan bahwa perangkat lunak bebas bahaya.

### macOS

**[Unduh DBWox 1.0.3 untuk macOS (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-macos-distribution.zip)**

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

**[Unduh DBWox 1.0.3 untuk Linux (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-linux-distribution.zip)**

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
- Java 26 atau versi lebih baru untuk JAR 1.0.3/1.0.5; installer Windows menyertakan runtime.
- JDBC driver untuk setiap database yang ingin digunakan.
- Akses jaringan ke database dan server SSH jika diperlukan.

## Catatan Keamanan

- Endpoint API dapat dilindungi menggunakan JWT Bearer authentication.
- Metadata database dan hasil query memerlukan persetujuan sebelum dikirim ke provider AI.
- SQL tidak dijalankan otomatis oleh AI Assistant.
- Jangan memasukkan API key, password database, credential SSH, atau file koneksi production ke repository atau issue.

## Catatan Rilis

Lihat [RELEASE-NOTES-1.0.5.md](RELEASE-NOTES-1.0.5.md) untuk catatan rilis dua bahasa. Rilis sebelumnya: [1.0.3](RELEASE-NOTES-1.0.3.md).

## Kontribusi

Laporan bug, saran fitur, dan pull request sangat diterima. Sertakan versi DbWox, sistem operasi, database engine, dan langkah reproduksi saat membuat laporan.

## Lisensi

Lihat file [LICENSE](LICENSE) untuk ketentuan lisensi.

## Dukungan

Untuk pertanyaan dan laporan bug, gunakan halaman [Issues](../../issues) repository.

## Donasi dan Dukungan Riset

Jika DbWox membantu pekerjaan, riset, atau pembelajaran Anda, dukung pengembangan berkelanjutan melalui opsi kontribusi yang tersedia di repository.
