<div align="center">
  <img src="images/icon.png" alt="Logo DbWox" width="84" height="84">

# DbWox

**Aplikasi desktop database modern, SQL workspace, AI Assistant, GIS Viewer, dan platform pembuat kode API.**

[![Rilis](https://img.shields.io/badge/rilis-v1.0.3-2ea44f?style=flat-square)](https://github.com/takatws/dbwox/releases/tag/v1.0.3)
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

## DBWox 1.0.3

**Yang baru**

- **Ikon setup Windows:** installer kini menampilkan ikon DBWox di Windows Explorer, menggantikan ikon aplikasi generik. Ukuran unduhan Windows: **122,6 MB (122.552.480 byte)**. Paket macOS dan Linux tidak berubah; manifest dan checksum SHA-256 telah diperbarui.
- **Desain tabel:** New/Modify Table berbasis form dan SQL Preview untuk engine yang didukung, dengan batasan sesuai masing-masing engine.
- **Database Explorer:** penyempurnaan mode verbose, pemuatan metadata, Browse Data, dan Describe.
- **API Services:** perbaikan konfigurasi JWT, Scan & Detect, preview resource, dan filter relasi child.
- **Postman:** kirim collection langsung, buat/pilih workspace, refresh daftar workspace, serta coba ulang pembuatan workspace tanpa kehilangan isian.
- **Lingkungan lokal:** Local Database Configuration dan Docker Configuration.
- **Progres & update:** progres di statusbar MainUI, perbaikan pembatalan export, serta unduhan update dengan validasi manifest kompatibilitas dan SHA-256.
- **Paket distribusi:** 97 library inti disertakan; duplikasi fat JAR dihapus. Dependencies opsional diunduh sesuai kebutuhan; JAR lama dan pengujian tidak ikut terpaket.

**Paket diperbarui — 29 November 2026**

| Platform | Paket | Ukuran unduhan |
|---|---|---|
| Windows x64 | [Installer](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3.exe) | 122,6 MB (122.552.480 byte) |
| macOS Intel / Apple Silicon | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-macos-distribution.zip) | 72,2 MB (72.204.112 byte) |
| Linux x64 / ARM64 | [ZIP portabel](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-linux-distribution.zip) | 72,2 MB (72.213.508 byte) |

Ukuran menggunakan MB desimal (1 MB = 1.000.000 byte), belum termasuk dependencies yang diunduh kemudian.

### Dependencies sesuai kebutuhan (on-demand)

Driver JDBC otomatis diunduh saat diperlukan untuk database engine yang dipilih. Library Docker, Microsoft Access, DBF, dan JSqlParser juga diunduh ketika fitur terkait pertama kali digunakan. Unduhan diverifikasi dengan checksum dan disimpan dalam cache lokal untuk digunakan kembali. Koneksi internet diperlukan saat unduhan pertama setiap dependency; library yang sudah diunduh dapat digunakan kembali tanpa mengunduh ulang. Paket menyertakan library inti yang diperlukan untuk menjalankan DBWox.

### Sudah memakai build 1.0.3 lama?

**Unduh ulang paket terbaru secara manual melalui tautan di atas.** Nomor versi paket tetap **1.0.3**, sehingga Check for Updates tidak akan mengenali build 1.0.3 lama sebagai versi yang tertinggal. Simpan pekerjaan, cadangkan konfigurasi/workspace, dan tutup DBWox sebelum memasang. Ekstrak ZIP ke folder baru agar library lama tidak tertinggal. Gunakan file SHA-256 di bawah untuk memverifikasi unduhan terbaru.

Build terbaru menyediakan **Settings & Options > General > Automatic Updates**: aktif/nonaktifkan pengecekan background dan pilih interval 1, 3, 6, 12, atau 24 jam (default aktif setiap 6 jam). Notifikasi membuka dialog update jika tersedia versi lebih baru; pemasangan tetap dilakukan secara manual.

[Detail rilis](https://github.com/takatws/dbwox/releases/tag/v1.0.3) · [Checksum SHA-256](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) · [Manifest update](https://github.com/takatws/dbwox/releases/download/v1.0.3/update-manifest.json)

Windows menyertakan Java dan memakai installer self-signed. macOS/Linux berupa paket portabel yang membutuhkan **JDK 26+**; belum diuji berjalan langsung pada kedua sistem operasi tersebut. Simpan pekerjaan dan tutup DBWox sebelum upgrade; ekstrak ZIP ke folder baru.

### Pembaruan dari versi 1.0.2 dan sebelumnya

**Pengguna DBWox 1.0.2 perlu memperbarui secara manual ke 1.0.3.** Fitur **Help > Check for Updates... baru tersedia mulai versi 1.0.3**, sehingga belum dapat digunakan dari versi 1.0.2 atau sebelumnya.

Unduh paket 1.0.3 untuk sistem operasi Anda melalui tautan di atas, simpan pekerjaan, cadangkan konfigurasi/workspace, lalu tutup DBWox sebelum memasang versi baru. Untuk Windows, jika installer meminta penghapusan versi lama, uninstall aplikasi lama terlebih dahulu lalu jalankan installer 1.0.3. Untuk paket ZIP, ekstrak ke folder baru.

Mohon maaf atas ketidaknyamanan proses pembaruan manual ini. Mulai versi 1.0.3, Check for Updates membantu memeriksa dan mengunduh rilis berikutnya; pemasangan tetap dilakukan secara manual.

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

1. Buka [rilis resmi](https://github.com/takatws/dbwox/releases/tag/v1.0.3) dan unduh `DBWox-1.0.3.exe`.
2. Jika Edge menampilkan peringatan berikut, ikuti langkah menyimpan file dan memverifikasi checksum sebelum membukanya.
3. Jalankan installer dan ikuti wizard instalasi. Installer memakai sertifikat self-signed sehingga Windows juga dapat menampilkan peringatan penerbit.

#### Microsoft Edge: “isn't commonly downloaded”

Pesan SmartScreen ini berarti file belum memiliki reputasi unduhan yang cukup; pesan tersebut sendiri bukan berarti malware telah terdeteksi. Installer yang baru dibangun ulang dapat memunculkannya, dan DBWox saat ini memakai sertifikat self-signed. [Penjelasan Microsoft](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

Untuk file yang diunduh dari rilis resmi di atas:

1. Di **Downloads / Unduhan** Edge, buka menu **⋯** pada file → **Keep / Simpan** → **Show more / Tampilkan lebih banyak** (jika muncul) → **Keep anyway / Tetap simpan**. Nama opsi dapat berbeda menurut versi/bahasa Edge dan mungkin tidak tersedia pada perangkat yang dikelola organisasi. Biarkan SmartScreen tetap aktif.
2. Unduh [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) dari rilis yang sama, lalu jalankan di PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.3.exe" -Algorithm SHA256
   ```

3. Cocokkan seluruh nilai `Hash` dengan baris `DBWox-1.0.3.exe` dalam `SHA256SUMS.txt` (huruf besar/kecil tidak berpengaruh). Sesuaikan path jika lokasi unduhan berbeda atau Edge menambahkan `(1)` pada nama file. Jika nilainya berbeda, jangan jalankan file; unduh ulang dari rilis resmi. Checksum yang cocok memastikan integritas file, bukan jaminan bahwa perangkat lunak bebas bahaya.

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
- Java 26 atau versi lebih baru untuk JAR 1.0.3; installer Windows menyertakan runtime.
- JDBC driver untuk setiap database yang ingin digunakan.
- Akses jaringan ke database dan server SSH jika diperlukan.

## Catatan Keamanan

- Endpoint API dapat dilindungi menggunakan JWT Bearer authentication.
- Metadata database dan hasil query memerlukan persetujuan sebelum dikirim ke provider AI.
- SQL tidak dijalankan otomatis oleh AI Assistant.
- Jangan memasukkan API key, password database, credential SSH, atau file koneksi production ke repository atau issue.

## Catatan Rilis

Lihat [RELEASE-NOTES-1.0.3.md](RELEASE-NOTES-1.0.3.md) untuk catatan rilis 1.0.3 dalam dua bahasa. Untuk rilis sebelumnya, lihat [readme-1.0.1.md](readme-1.0.1.md).

## Kontribusi

Laporan bug, saran fitur, dan pull request sangat diterima. Sertakan versi DbWox, sistem operasi, database engine, dan langkah reproduksi saat membuat laporan.

## Lisensi

Lihat file [LICENSE](LICENSE) untuk ketentuan lisensi.

## Dukungan

Untuk pertanyaan dan laporan bug, gunakan halaman [Issues](../../issues) repository.

## Donasi dan Dukungan Riset

Jika DbWox membantu pekerjaan, riset, atau pembelajaran Anda, dukung pengembangan berkelanjutan melalui opsi kontribusi yang tersedia di repository.
