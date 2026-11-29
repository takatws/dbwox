<div align="center">
  <img src="images/icon.png" alt="DbWox logo" width="84" height="84">

# DbWox

**A modern desktop database client, SQL workspace, AI assistant, GIS viewer, and API code-generation platform.**

[![Release](https://img.shields.io/badge/release-v1.0.3-2ea44f?style=flat-square)](https://github.com/takatws/dbwox/releases/tag/v1.0.3)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D4?style=flat-square)](#system-requirements)
[![Java](https://img.shields.io/badge/runtime-Java%2026%2B-E76F00?style=flat-square&logo=openjdk)](https://adoptium.net/)
[![Database](https://img.shields.io/badge/database-JDBC%20%2B%20DuckDB-336791?style=flat-square)](#database-support)

[English](README.md) · [Bahasa Indonesia](README-id.md)

DbWox helps developers and database teams explore connections, write and run SQL, inspect database objects, work with geospatial data, use AI-assisted SQL, and generate production-ready API projects from database metadata.

</div>

## Application Preview

DbWox provides a comfortable dark and light desktop interface for database work.

<table>
  <tr>
    <td align="center"><strong>Light Mode</strong></td>
    <td align="center"><strong>Dark Mode</strong></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/dbwox-main-light.png" alt="DbWox light mode" width="100%"></td>
    <td width="50%"><img src="images/dbwox-main-dark.png" alt="DbWox dark mode" width="100%"></td>
  </tr>
</table>

## DBWox 1.0.3

**What's new**

- **Windows setup icon:** the installer now displays the DBWox icon in Windows Explorer instead of the generic application icon. Windows download: **122.6 MB (122,552,480 bytes)**. The macOS and Linux packages are unchanged; the manifest and SHA-256 checksums have been refreshed.
- **Table designer:** form-based New/Modify Table and SQL Preview across supported engines, with engine-specific limitations.
- **Database Explorer:** improved verbose mode, metadata loading, Browse Data, and Describe.
- **API Services:** improved JWT configuration, Scan & Detect, resource previews, and child relationship filtering.
- **Postman:** send collections directly, create/select workspaces, refresh workspace lists, and retry failed workspace creation without losing input.
- **Local environments:** Local Database Configuration and Docker Configuration.
- **Progress & updates:** MainUI statusbar progress, improved export cancellation, and update downloads validated against a compatibility manifest and SHA-256.
- **Packaging:** 97 core libraries bundled; fat-JAR duplication removed. Optional dependencies download on demand; stale and test JARs are excluded.

**Refreshed downloads — November 29, 2026**

| Platform | Package | Download size |
|---|---|---|
| Windows x64 | [Installer](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3.exe) | 122.6 MB (122,552,480 bytes) |
| macOS Intel / Apple Silicon | [Portable ZIP](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-macos-distribution.zip) | 72.2 MB (72,204,112 bytes) |
| Linux x64 / ARM64 | [Portable ZIP](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-linux-distribution.zip) | 72.2 MB (72,213,508 bytes) |

Sizes use decimal MB (1 MB = 1,000,000 bytes) and exclude dependencies downloaded later.

### On-demand dependencies

JDBC drivers download automatically when needed for the selected database engine. Docker, Microsoft Access, DBF and JSqlParser libraries also download when the corresponding feature is first used. Downloads are checksum-verified and cached locally for reuse. Internet access is required for the initial download of each dependency; previously downloaded libraries can be reused without downloading them again. The installer includes the core libraries required to start DBWox.

### Already using an earlier 1.0.3 build?

**Download the refreshed package manually using the links above.** These packages retain version **1.0.3**, so Check for Updates will not identify an earlier 1.0.3 build as outdated. Save your work, back up your configuration/workspaces, and close DBWox before installing. Extract ZIP packages into a new folder to avoid retaining old libraries. Use the SHA-256 file below to verify the refreshed download.

The refreshed build includes **Settings & Options > General > Automatic Updates**: enable/disable background checks and select a 1, 3, 6, 12 or 24-hour interval (enabled every 6 hours by default). A notification opens the update dialog when a newer version is available; installation remains manual.

[Release details](https://github.com/takatws/dbwox/releases/tag/v1.0.3) · [SHA-256 checksums](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) · [Update manifest](https://github.com/takatws/dbwox/releases/download/v1.0.3/update-manifest.json)

Windows includes Java and uses a self-signed installer. macOS/Linux are portable packages requiring **JDK 26+**; execution on those operating systems has not yet been tested. Save your work and close DBWox before upgrading; extract ZIP packages into a new folder.

### Updating from version 1.0.2 and earlier

**DBWox 1.0.2 users need to update manually to 1.0.3.** **Help > Check for Updates... is available starting with version 1.0.3**, so it cannot be used from version 1.0.2 or earlier.

Download the 1.0.3 package for your operating system using the links above, save your work, back up your configuration/workspaces, and close DBWox before installing. On Windows, if the installer asks you to remove the previous version, uninstall the old application first and then run the 1.0.3 installer. Extract ZIP packages into a new folder.

We apologize for the inconvenience of this manual update. Starting with version 1.0.3, Check for Updates helps you check for and download subsequent releases; installation remains manual.

## Highlights

- SQL Query Editor with syntax highlighting, auto-completion, query history, recent files, and multi-result navigation.
- JDBC database connections with lazy loading, Open/Closed connection state, Connect/Disconnect actions, and SSH tunneling.
- AI Assistant with Gemini/OpenAI profiles, permission-aware database tools, SQL highlighting, and Copy/Insert/Run actions.
- GIS Viewer and My Geoparquets explorer.
- Embedded JWT API Services with Auth endpoints, Sub-APIs, CRUD resources, Search endpoints, Custom SQL endpoints, and Header-Detail transactions.
- Swagger/OpenAPI link support and Postman collection export.
- Code generation for Spring Boot, Quarkus, Express, Go, Laravel, Python, ASP.NET Core, and Rust.

## Database Support

DbWox uses JDBC-based connectivity and supports database engines available through configured JDBC drivers, including:

- PostgreSQL
- Microsoft SQL Server
- MySQL-compatible databases
- DuckDB
- Other JDBC-compatible database systems

## API Code Generator

Generated projects include authentication, database access, CRUD routes, custom endpoints, and optional Swagger/OpenAPI documentation.

| Platform | Frameworks / Options |
|---|---|
| Java | Spring Boot with JPA or JdbcTemplate; Quarkus with Panache; Maven or Gradle |
| JavaScript / TypeScript | Express, ESM, npm/pnpm/yarn/bun, Prisma or Drizzle |
| Go | Gin, Fiber, Echo |
| PHP | Laravel, Sanctum, tymon JWT |
| Python | Flask, FastAPI, SQLAlchemy, SQLModel |
| C# | ASP.NET Core, Entity Framework Core, Dapper |
| Rust | Axum, Actix-Web, SQLx PostgreSQL |

## AI Assistant

The AI Assistant is designed as a database companion for the active Query Editor session. It can generate PostgreSQL SQL, explain or optimize selected queries, inspect approved metadata, and execute approved read-only operations. Credentials and database secrets are not sent to the configured AI provider.

## Installation

### Windows

1. Open the [official release](https://github.com/takatws/dbwox/releases/tag/v1.0.3) and download `DBWox-1.0.3.exe`.
2. If Edge displays the warning below, follow the steps to keep the file and verify its checksum before opening it.
3. Run the installer and follow the setup wizard. The installer uses a self-signed certificate, so Windows may also display a publisher warning.

#### Microsoft Edge: “isn't commonly downloaded”

This SmartScreen message means the file has not established sufficient download reputation; it does not by itself mean malware was detected. A newly rebuilt installer may trigger it, and DBWox currently uses a self-signed certificate. [Microsoft explanation](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

For a file downloaded from the official release above:

1. In Edge **Downloads**, open the file's **⋯** menu → **Keep** → **Show more** (if shown) → **Keep anyway**. Labels may vary by Edge version/language; these options may be unavailable on managed devices. Leave SmartScreen enabled.
2. Download [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.3/SHA256SUMS.txt) from the same release and run this in PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.3.exe" -Algorithm SHA256
   ```

3. Compare the entire `Hash` value with the entry for `DBWox-1.0.3.exe` in `SHA256SUMS.txt` (letter case does not matter). Adjust the path if you saved elsewhere or Edge added `(1)` to the filename. If the values differ, do not run the file; download it again from the official release. A matching checksum confirms file integrity, not a guarantee that software is harmless.

### macOS

**[Download DBWox 1.0.3 for macOS (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-macos-distribution.zip)**

1. Install **Java JDK 26 or newer** for your Mac: **ARM64/aarch64** for Apple Silicon, or **x64/x86_64** for Intel. Java is not bundled in this ZIP.
2. Extract the entire ZIP and keep the JAR, `lib` folder, and scripts together.
3. Double-click **DBWox.command** in Finder, or run these commands in Terminal:

```bash
cd "/path/to/DBWox-macos"
bash dbwox.sh
```

To check Java without starting DBWox, run `bash dbwox.sh --check`. If executable permissions were lost during extraction, run `chmod +x DBWox.command dbwox.sh build-macos.sh`.

This portable package is **unsigned and not notarized**, and has **not yet been tested directly on macOS**. If macOS blocks the launcher, approve this trusted download through Privacy & Security; do not disable Gatekeeper globally. Settings and workspaces are stored in `~/Library/Application Support/DBWox`.

Optional: run `bash build-macos.sh` **on a Mac with a full JDK** to create an unsigned DMG with a bundled Java runtime in `../DBWox-macos-installer`. The DMG architecture follows the JDK used to build it (Apple Silicon or Intel).

### Linux

**[Download DBWox 1.0.3 for Linux (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.3/DBWox-1.0.3-linux-distribution.zip)**

1. Install **Java 26 or newer (desktop JDK, not headless-only)** matching your processor: **x86_64** or **ARM64/aarch64**. Java is not bundled in this ZIP.
2. Extract the entire ZIP, keeping the JAR, `lib` folder, and launcher together.
3. Open a Terminal in the extracted folder and run:

```bash
cd "/path/to/DBWox-linux"
bash dbwox.sh
```

To launch it as an executable, run `chmod +x dbwox.sh`, then `./dbwox.sh`. To check Java without starting DBWox, run `bash dbwox.sh --check`. The launcher checks `JAVA_HOME` first, then `java` on `PATH`.

Use a **64-bit, glibc-based Linux desktop** with the graphical libraries required by your JDK (X11/XWayland, fontconfig, and fonts). Alpine/musl is not covered. Run from your desktop session, not as root. Settings and workspaces are stored in `$XDG_DATA_HOME/dbwox`, or `~/.local/share/dbwox` when that variable is unset.

This is a portable ZIP, **not a DEB/RPM installer**. Packaging and launcher syntax have been checked, but **direct execution on a Linux desktop has not yet been tested**. See the included `README-Linux.txt` for details.

## System Requirements

- Windows 10 or Windows 11, 64-bit, for the official Windows installer.
- Linux distribution with a supported Java 26+ runtime.
- macOS with a supported Java 26+ runtime.
- Java 26 or newer for the 1.0.3 JAR; the Windows installer bundles its runtime.
- A JDBC driver for each database engine you want to connect to.
- Network access to remote databases and SSH servers when applicable.

## Security Notes

- API endpoints can require JWT Bearer authentication.
- Database metadata and query results require explicit approval before being sent to an AI provider.
- SQL is not executed automatically by the AI Assistant.
- Never publish API keys, database passwords, SSH credentials, or production connection files in a repository or issue.

## Release Notes

See [RELEASE-NOTES-1.0.3.md](RELEASE-NOTES-1.0.3.md) for the bilingual 1.0.3 release notes. For the previous release, see [readme-1.0.1.md](readme-1.0.1.md).

## Contributing

Bug reports, feature suggestions, and pull requests are welcome. Please include the DbWox version, operating system, database engine, and a reproducible description when reporting an issue.

## License

See the [LICENSE](LICENSE) file for licensing terms.

## Support

For questions and bug reports, use the repository's [Issues](../../issues) page.

## Donations and Research Support

If DbWox helps your work, research, or learning, consider supporting continued development through the contribution options listed on the project repository.
