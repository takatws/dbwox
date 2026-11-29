## Bahasa Indonesia

DBWox 1.0.3 menghadirkan peningkatan pengelolaan struktur tabel, API Services, integrasi Postman, dan pengalaman penggunaan.

### Perubahan utama
- New Table / Modify Table berbasis form dengan SQL Preview untuk PostgreSQL, SQL Server, MySQL/MariaDB, Oracle, H2, DuckDB, DB2, ClickHouse, Microsoft Access, dan DBF. Operasi yang tersedia mengikuti batasan engine dan driver.
- Perbaikan Database Explorer, tampilan verbose, pemuatan koneksi bertahap, metadata, Browse Data, dan Describe.
- Pengelolaan columns, keys, foreign keys, indexes, dan grants melalui tabel/form; sinkronisasi pilihan dengan treeview.
- Peningkatan API Services: konfigurasi JWT, Scan & Detect, pola Date Creation per service, Resource Properties, dan filter child relationships.
- Integrasi Postman: konfigurasi API Key, daftar workspace, pembuatan workspace, dan pengiriman collection langsung. Error lebih jelas, Refresh workspace, dan isian pembuatan workspace dipertahankan saat gagal.
- Local Database Configuration dan Docker Configuration untuk pengelolaan lingkungan lokal.
- Progres berbagai operasi ditampilkan di statusbar MainUI dengan ShimmerProgressBar; pembatalan export diperbaiki.
- Check for Updates memeriksa release terbaru, manifest kompatibilitas, dan checksum sebelum menyimpan unduhan paket lengkap.
- Paket rilis menggunakan dependencies runtime yang sesuai inventory; JAR lama dan dependencies pengujian tidak ikut disalin ke folder lib.

### Download dan menjalankan
- **Windows:** jalankan `DBWox-1.0.3.exe`. Java runtime sudah disertakan. Installer memakai sertifikat self-signed; bukan sertifikat publik dengan reputasi SmartScreen.
- **macOS:** ekstrak `DBWox-1.0.3-macos-distribution.zip`, pasang JDK 26+ sesuai arsitektur, lalu jalankan `DBWox.command` atau `bash dbwox.sh`.
- **Linux:** ekstrak `DBWox-1.0.3-linux-distribution.zip`, pasang JDK 26+ dengan dukungan desktop, lalu jalankan `bash dbwox.sh`.
- Simpan pekerjaan dan tutup DBWox sebelum upgrade. Ekstrak ZIP ke folder baru agar tidak mencampur library versi lama.
- Verifikasi file dengan `SHA256SUMS.txt`. `update-manifest.json` memuat versi aplikasi, dependencies, platform, ukuran, dan SHA-256 paket.

### Pembaruan dari versi 1.0.2 dan sebelumnya

**Pengguna DBWox 1.0.2 dan sebelumnya perlu memperbarui secara manual ke 1.0.3.** Fitur **Help > Check for Updates... baru tersedia mulai versi 1.0.3**.

Unduh paket 1.0.3 sesuai sistem operasi Anda, simpan pekerjaan, cadangkan konfigurasi/workspace, lalu tutup DBWox sebelum memasang versi baru. Untuk Windows, jika installer meminta penghapusan versi lama, uninstall aplikasi lama terlebih dahulu lalu jalankan installer 1.0.3. Untuk paket ZIP, ekstrak ke folder baru.

Mohon maaf atas ketidaknyamanan proses pembaruan manual ini. Mulai versi 1.0.3, Check for Updates membantu memeriksa dan mengunduh rilis berikutnya; pemasangan tetap dilakukan secara manual.

### Catatan validasi
Build dan pemeriksaan checksum/dependencies berhasil. Paket macOS/Linux belum diuji langsung pada sistem operasi tersebut. Dukungan Modify Table tidak mencakup semua fitur ALTER TABLE; Access dan format DBF tertentu memiliki pembatasan. Updater saat ini mengunduh paket lengkap untuk dipasang pengguna, bukan memasang update otomatis.

---

## English

DBWox 1.0.3 improves table structure management, API Services, Postman integration, and usability.

### Highlights
- Form-based New Table / Modify Table with SQL Preview for PostgreSQL, SQL Server, MySQL/MariaDB, Oracle, H2, DuckDB, DB2, ClickHouse, Microsoft Access, and DBF. Available operations depend on engine and driver capabilities.
- Database Explorer improvements covering verbose mode, incremental connection loading, metadata, Browse Data, and Describe.
- Table/form editing for columns, keys, foreign keys, indexes, and grants, with synchronized tree selection.
- API Services improvements: JWT configuration, Scan & Detect, per-service Date Creation patterns, Resource Properties, and child relationship filtering.
- Postman integration with API Key settings, workspace loading and creation, direct collection upload, clearer errors, workspace refresh, and preserved form input after creation failures.
- Local Database Configuration and Docker Configuration for local environment management.
- MainUI statusbar progress with ShimmerProgressBar and improved export cancellation.
- Check for Updates validates release compatibility metadata and checksums before saving a full-package download.
- Release packages include runtime dependencies from the dependency inventory; stale and test JARs are excluded from the lib folder.

### Download and launch
- **Windows:** run `DBWox-1.0.3.exe`. Java runtime is bundled. The installer uses a self-signed certificate, not a publicly trusted signing certificate with SmartScreen reputation.
- **macOS:** extract `DBWox-1.0.3-macos-distribution.zip`, install JDK 26+ for your architecture, then run `DBWox.command` or `bash dbwox.sh`.
- **Linux:** extract `DBWox-1.0.3-linux-distribution.zip`, install a desktop-capable JDK 26+, then run `bash dbwox.sh`.
- Save your work and close DBWox before upgrading. Extract portable packages into a new folder to avoid mixing library versions.
- Verify downloads using `SHA256SUMS.txt`. `update-manifest.json` records application/dependency versions, platforms, package sizes, and SHA-256 hashes.

### Updating from version 1.0.2 and earlier

**DBWox 1.0.2 and earlier users need to update manually to 1.0.3.** **Help > Check for Updates... is available starting with version 1.0.3**.

Download the 1.0.3 package for your operating system, save your work, back up your configuration/workspaces, and close DBWox before installing. On Windows, if the installer asks you to remove the previous version, uninstall the old application first and then run the 1.0.3 installer. Extract ZIP packages into a new folder.

We apologize for the inconvenience of this manual update. Starting with version 1.0.3, Check for Updates helps you check for and download subsequent releases; installation remains manual.

### Validation notes
Build and dependency/checksum checks passed. macOS/Linux execution has not been tested on those operating systems. Modify Table does not implement every ALTER TABLE feature; Access and some DBF formats have restrictions. The updater downloads complete packages for manual installation; it does not install updates automatically.