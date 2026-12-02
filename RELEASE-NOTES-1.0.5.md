# DBWox 1.0.5

## Bahasa Indonesia

DBWox 1.0.5 menambahkan dukungan SQLite dan meningkatkan editor struktur tabel, ER Diagram, serta panel AI.

### Perubahan utama
- SQLite: koneksi database file, explorer tabel/view dan fungsi, Describe Table/View, serta New Table dan Modify Table. Perubahan struktur yang memerlukan rekonstruksi menggunakan transaksi dan rollback jika gagal; operasi mengikuti batasan SQLite.
- SQLite ATTACH: tabel dan view database terlampir tersedia melalui sesi koneksi yang sama untuk explorer, Describe, dan Modify Table. Setelah ATTACH/DETACH, refresh explorer. Attachment berlaku untuk sesi koneksi dan perlu dibuat kembali setelah koneksi dibuka ulang.
- Editor kolom: pilihan tipe, precision/scale, serta Auto Increment / Identity mengikuti kemampuan engine. Tombol tambah menyimpan draft valid lalu membuka isian baru; Save Draft dan Cancel kembali ke daftar kolom.
- ER Diagram: seleksi, pemindahan dan resize kartu, kontrol zoom, scrolling, konektor ke baris kolom terkait, penanda JOIN/foreign key, tooltip, serta highlight relasi. Tampilan mengikuti tema aktif.
- Panel AI: perbaikan keterbacaan bubble pada tema terang/gelap, syntax highlighting blok kode, Copy seluruh respons, serta Insert SQL pada baris baru tanpa menimpa query lama. Retry bertahap untuk respons Gemini 503 dan indikator proses ShimmerProgressBar.
- Splash screen menampilkan DBWOX dan Version 1.0.5 di kiri bawah.
- Dialog Exit lebih ringkas tanpa title bar dan area log; status proses ditampilkan di atas ShimmerProgressBar. Retry dan Exit without stopping tetap tersedia jika shutdown gagal.

### Instalasi dan update
- Versi aplikasi/installer GitHub adalah 1.0.5. Nomor 1.0.4 dilewati karena telah digunakan sebagai versi paket Microsoft Store.
- Pengguna installer GitHub 1.0.3 dapat memeriksa pembaruan ke 1.0.5 setelah rilis publik dan update-manifest.json tersedia. Tidak perlu memasang 1.0.4 terlebih dahulu.
- Versi Microsoft Store diperbarui melalui Microsoft Store. Pengguna 1.0.2 dan sebelumnya perlu memperbarui secara manual.
- Driver JDBC dan library fitur opsional tetap diunduh sesuai kebutuhan, diverifikasi SHA-256, lalu disimpan dalam cache. Internet diperlukan pada penggunaan pertama fitur terkait.
- Simpan pekerjaan dan tutup DBWox sebelum memasang update. Cocokkan checksum installer dengan SHA256SUMS.txt dari rilis yang sama.
- Installer Windows menyertakan Java runtime. Signing development self-signed bukan sertifikat publisher publik dan tidak menjamin peringatan SmartScreen hilang.

## English

DBWox 1.0.5 adds SQLite support and improves table design, ER diagrams, and the AI panel.

### Highlights
- SQLite: file database connections, table/view and function explorer, Describe Table/View, New Table, and Modify Table. Changes requiring table reconstruction use transactions and roll back on failure; supported operations follow SQLite limitations.
- SQLite ATTACH: attached database tables and views are available through the same connection session for the explorer, Describe, and Modify Table. Refresh the explorer after ATTACH/DETACH. Attachments are session-scoped and must be recreated after reconnecting.
- Column editor: engine-aware type, precision/scale, and Auto Increment / Identity options. Add saves a validated draft and opens a blank form; Save Draft and Cancel return to the column list.
- ER diagrams: card selection, movement and resizing, zoom controls, scrolling, connectors anchored to related column rows, JOIN/foreign-key indicators, relationship tooltips and highlighting, with theme-aware rendering.
- AI panel: improved light/dark bubble readability, syntax-highlighted code blocks, full-response Copy, and SQL insertion on a new line without overwriting existing queries. Bounded backoff retries for Gemini 503 responses and ShimmerProgressBar status feedback.
- Splash branding and Version 1.0.5 are positioned at the bottom left.
- Compact Exit dialog without a title bar or log area; current status appears above a ShimmerProgressBar. Retry and Exit without stopping remain available when shutdown fails.

### Installation and updates
- The application and GitHub installer version is 1.0.5. Version 1.0.4 was skipped because it was used for a Microsoft Store package.
- GitHub installer users on 1.0.3 can check for 1.0.5 once the public release and update-manifest.json are available. Installing 1.0.4 first is not required.
- Microsoft Store installations update through Microsoft Store. Users of 1.0.2 and earlier must update manually.
- JDBC drivers and optional feature libraries remain on-demand, SHA-256 verified, and locally cached. Internet access is required on first use of the relevant feature.
- Save your work and close DBWox before upgrading. Verify the installer against SHA256SUMS.txt from the same release.
- The Windows installer bundles a Java runtime. Development self-signing is not a publicly trusted publisher certificate and does not guarantee removal of SmartScreen warnings.


### Packages in this release / Paket rilis ini
Windows x64 tersedia pada rilis ini. Paket macOS dan Linux 1.0.5 belum disertakan; paket 1.0.3 tetap tersedia di rilis sebelumnya.
Windows x64 is available in this release. macOS and Linux 1.0.5 packages are not included yet; version 1.0.3 remains available in the previous release.
