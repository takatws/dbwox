## Bahasa Indonesia

DBWox 1.0.3 menghadirkan peningkatan pengelolaan struktur tabel, API Services, integrasi Postman, dan pengalaman penggunaan.

### Paket diperbarui — 29 November 2026

- **Ikon setup Windows:** installer kini menampilkan ikon DBWox di Windows Explorer, menggantikan ikon aplikasi generik. Ukuran unduhan Windows: **122,6 MB (122.552.480 byte)**. Paket macOS dan Linux tidak berubah; manifest dan checksum SHA-256 telah diperbarui.
- Paket lebih kecil: Windows sekitar 122,6 MB; macOS/Linux sekitar 72,2 MB per paket. Duplikasi fat JAR dihapus; hanya 97 library inti ikut terpaket.
- Driver JDBC diunduh sesuai database engine saat diperlukan. Library Docker, Access, DBF, dan JSqlParser juga diunduh saat fitur terkait digunakan, diverifikasi checksum, lalu disimpan dalam cache lokal.
- Pengecekan update otomatis berjalan di background dan menampilkan notifikasi kanan bawah yang membuka dialog update saat diklik.
- **Settings & Options > General > Automatic Updates** menyediakan SlideToggleSwitch dan interval 1, 3, 6, 12, atau 24 jam (default aktif setiap 6 jam). Save & Apply langsung berlaku dan tersimpan setelah restart; Cancel tidak mengubah pengaturan.
- Manifest gabungan mencakup Windows x64 serta paket portable macOS/Linux x64 dan ARM64. Internet diperlukan untuk unduhan dependency pertama; Java 26+ diperlukan untuk paket macOS/Linux.
- Karena paket diperbarui dengan nomor versi yang sama, pengguna yang sudah memakai build 1.0.3 lama perlu mengunduh ulang secara manual; pemeriksaan versi tidak akan menganggapnya versi lebih baru.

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

### Microsoft Edge: “isn't commonly downloaded”

Pesan SmartScreen ini berarti file belum memiliki reputasi unduhan yang cukup; pesan tersebut sendiri bukan berarti malware telah terdeteksi. Installer yang baru dibangun ulang dapat memunculkannya, dan DBWox saat ini memakai sertifikat self-signed. [Penjelasan Microsoft](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

Untuk file yang diunduh dari [rilis resmi DBWox](https://github.com/takatws/dbwox/releases/tag/v1.0.3):

1. Di **Downloads / Unduhan** Edge, buka menu **⋯** pada file → **Keep / Simpan** → **Show more / Tampilkan lebih banyak** (jika muncul) → **Keep anyway / Tetap simpan**. Nama opsi dapat berbeda menurut versi/bahasa Edge dan mungkin tidak tersedia pada perangkat yang dikelola organisasi. Biarkan SmartScreen tetap aktif.
2. Unduh [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) dari rilis yang sama, lalu jalankan di PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.3.exe" -Algorithm SHA256
   ```

3. Cocokkan seluruh nilai `Hash` dengan baris `DBWox-1.0.3.exe` dalam `SHA256SUMS.txt` (huruf besar/kecil tidak berpengaruh). Sesuaikan path jika lokasi unduhan berbeda atau Edge menambahkan `(1)` pada nama file. Jika nilainya berbeda, jangan jalankan file; unduh ulang dari rilis resmi. Checksum yang cocok memastikan integritas file, bukan jaminan bahwa perangkat lunak bebas bahaya.

### Pembaruan dari versi 1.0.2 dan sebelumnya

**Pengguna DBWox 1.0.2 dan sebelumnya perlu memperbarui secara manual ke 1.0.3.** Fitur **Help > Check for Updates... baru tersedia mulai versi 1.0.3**.

Unduh paket 1.0.3 sesuai sistem operasi Anda, simpan pekerjaan, cadangkan konfigurasi/workspace, lalu tutup DBWox sebelum memasang versi baru. Untuk Windows, jika installer meminta penghapusan versi lama, uninstall aplikasi lama terlebih dahulu lalu jalankan installer 1.0.3. Untuk paket ZIP, ekstrak ke folder baru.

Mohon maaf atas ketidaknyamanan proses pembaruan manual ini. Mulai versi 1.0.3, Check for Updates membantu memeriksa dan mengunduh rilis berikutnya; pemasangan tetap dilakukan secara manual.

### Catatan validasi
Build dan pemeriksaan checksum/dependencies berhasil. Paket macOS/Linux belum diuji langsung pada sistem operasi tersebut. Dukungan Modify Table tidak mencakup semua fitur ALTER TABLE; Access dan format DBF tertentu memiliki pembatasan. Updater saat ini mengunduh paket lengkap untuk dipasang pengguna, bukan memasang update otomatis.

---

## English

DBWox 1.0.3 improves table structure management, API Services, Postman integration, and usability.

### Refreshed packages — November 29, 2026

- **Windows setup icon:** the installer now displays the DBWox icon in Windows Explorer instead of the generic application icon. Windows download: **122.6 MB (122,552,480 bytes)**. The macOS and Linux packages are unchanged; the manifest and SHA-256 checksums have been refreshed.
- Smaller packages: approximately 122.6 MB for Windows and 72.2 MB each for macOS/Linux. Fat-JAR duplication removed; only 97 core libraries are bundled.
- JDBC drivers download when needed for the selected database engine. Docker, Access, DBF and JSqlParser libraries also download on first feature use, with checksum verification and local caching.
- Background update checks show a bottom-right notification; clicking it opens the update dialog.
- **Settings & Options > General > Automatic Updates** provides a SlideToggleSwitch and 1, 3, 6, 12 or 24-hour intervals (enabled every 6 hours by default). Save & Apply takes effect immediately and persists across restarts; Cancel preserves existing preferences.
- The combined manifest covers Windows x64 and portable macOS/Linux x64 and ARM64. Internet is required for initial dependency downloads; macOS/Linux packages require Java 26+.
- These refreshed packages keep version 1.0.3. Users of an earlier 1.0.3 build must download them manually; version checks will not treat the same version as a newer release.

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

### Microsoft Edge: “isn't commonly downloaded”

This SmartScreen message means the file has not established sufficient download reputation; it does not by itself mean malware was detected. A newly rebuilt installer may trigger it, and DBWox currently uses a self-signed certificate. [Microsoft explanation](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

For a file downloaded from the [official DBWox release](https://github.com/takatws/dbwox/releases/tag/v1.0.3):

1. In Edge **Downloads**, open the file's **⋯** menu → **Keep** → **Show more** (if shown) → **Keep anyway**. Labels may vary by Edge version/language; these options may be unavailable on managed devices. Leave SmartScreen enabled.
2. Download [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) from the same release and run this in PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.3.exe" -Algorithm SHA256
   ```

3. Compare the entire `Hash` value with the entry for `DBWox-1.0.3.exe` in `SHA256SUMS.txt` (letter case does not matter). Adjust the path if you saved elsewhere or Edge added `(1)` to the filename. If the values differ, do not run the file; download it again from the official release. A matching checksum confirms file integrity, not a guarantee that software is harmless.

### Updating from version 1.0.2 and earlier

**DBWox 1.0.2 and earlier users need to update manually to 1.0.3.** **Help > Check for Updates... is available starting with version 1.0.3**.

Download the 1.0.3 package for your operating system, save your work, back up your configuration/workspaces, and close DBWox before installing. On Windows, if the installer asks you to remove the previous version, uninstall the old application first and then run the 1.0.3 installer. Extract ZIP packages into a new folder.

We apologize for the inconvenience of this manual update. Starting with version 1.0.3, Check for Updates helps you check for and download subsequent releases; installation remains manual.

### Validation notes
Build and dependency/checksum checks passed. macOS/Linux execution has not been tested on those operating systems. Modify Table does not implement every ALTER TABLE feature; Access and some DBF formats have restrictions. The updater downloads complete packages for manual installation; it does not install updates automatically.