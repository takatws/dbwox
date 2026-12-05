<div align="center">
  <img src="images/icon.png" alt="DbWox logo" width="84" height="84">

# DbWox

**A modern desktop database client, SQL workspace, AI assistant, GIS viewer, and API code-generation platform.**

[![Release](https://img.shields.io/badge/release-v1.0.8-2ea44f?style=flat-square)](https://github.com/takatws/dbwox/releases/tag/v1.0.8)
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

## DBWox 1.0.8

**What's new**

- **Open Record:** add, edit and delete records; foreign-key lookup with F4, search, paging and composite keys; reference validation before Save; enum inputs, right-aligned numbers and required-field markers.
- **API Diagram:** visualize saved configuration with Zoom, Fit to View, theme-aware colors and Save as Image.
- **Appearance:** additional themes and preview, improved toggle/icon contrast in light and dark modes, and a new splash screen.
- **GitHub updater:** corrected launcher process detection, with backup and rollback. Read the important upgrade instructions below.
- SQLite/ATTACH, table structure editing, interactive ER diagrams and the AI panel remain available. The package includes 97 core libraries; optional dependencies remain on-demand.

**Downloads — December 5, 2026**

| Platform | Version | Package | Download size |
|---|---|---|---|
| Windows x64 | **1.0.8** | [Installer](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8.exe) | 126.8 MB (126,792,352 bytes) |
| macOS Intel / Apple Silicon | **1.0.8** | [Portable ZIP](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-macos-distribution.zip) | 76.1 MB (76,059,831 bytes) |
| Linux x64 / ARM64 | **1.0.8** | [Portable ZIP](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-linux-distribution.zip) | 76.1 MB (76,069,236 bytes) |

Sizes use decimal MB and exclude later dependency downloads.

[Release 1.0.8](https://github.com/takatws/dbwox/releases/tag/v1.0.8) · [All-platform SHA-256](https://github.com/takatws/dbwox/releases/download/v1.0.8/SHA256SUMS.txt) · [Update manifest](https://github.com/takatws/dbwox/releases/download/v1.0.8/update-manifest.json)

### On-demand dependencies

JDBC drivers download when needed for the selected engine. Docker, Microsoft Access, DBF and JSqlParser libraries download on first use of their features. Downloads are SHA-256 verified and cached locally. Internet access is needed for the initial download; cached libraries can be reused. Windows includes Java; portable macOS/Linux packages require JDK 26+ and have not yet been tested directly on those operating systems.

### Updating

- **Important for GitHub Windows 1.0.6 / 1.0.7:** an older updater bug may prevent Restart to Update from starting. **Back up your workspace outside the installation folder, close DBWox, uninstall the old version, and install 1.0.8.** Check your workspace/settings afterward and use Restore Workspace if needed. Back up database files separately; a workspace backup does not back up database contents.
- **Check for Updates:** release 1.0.8 deliberately offers the full installer to older versions, with an English notice. The restart package is a release asset but is not advertised to the old helper. The corrected updater in 1.0.8 is ready for future releases providing compatible update packages.
- **Microsoft Store:** use **Help > Updates in Microsoft Store**. Store releases are separate; the GitHub EXE does not update a Store MSIX installation.
- **macOS/Linux:** download the 1.0.8 ZIP and extract it into a new folder. Desktop Java 26+ is required. Do not overwrite a running application directory.
- **Other older versions:** use the 1.0.8 installer/package above; save your work and back up your workspace before replacing the application.

Verify checksums from the same release. The Windows installer uses a development self-signed certificate. Automatic checks are available under **Settings & Options > General > Automatic Updates**; notifications open the update dialog.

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
- SQLite (1.0.5)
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

1. Open the [official release](https://github.com/takatws/dbwox/releases/tag/v1.0.8) and download `DBWox-1.0.8.exe`.
2. If Edge displays the warning below, follow the steps to keep the file and verify its checksum before opening it.
3. Run the installer and follow the setup wizard. The installer uses a self-signed certificate, so Windows may also display a publisher warning.

#### Microsoft Edge: “isn't commonly downloaded”

This SmartScreen message means the file has not established sufficient download reputation; it does not by itself mean malware was detected. A newly rebuilt installer may trigger it, and DBWox currently uses a self-signed certificate. [Microsoft explanation](https://support.microsoft.com/en-us/edge/how-can-smartscreen-help-protect-me-in-microsoft-edge).

For a file downloaded from the official release above:

1. In Edge **Downloads**, open the file's **⋯** menu → **Keep** → **Show more** (if shown) → **Keep anyway**. Labels may vary by Edge version/language; these options may be unavailable on managed devices. Leave SmartScreen enabled.
2. Download [SHA256SUMS.txt](https://github.com/takatws/dbwox/releases/download/v1.0.8/SHA256SUMS.txt) from the same release and run this in PowerShell:

   ```powershell
   Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\DBWox-1.0.8.exe" -Algorithm SHA256
   ```

3. Compare the entire `Hash` value with the entry for `DBWox-1.0.8.exe` in `SHA256SUMS.txt` (letter case does not matter). Adjust the path if you saved elsewhere or Edge added `(1)` to the filename. If the values differ, do not run the file; download it again from the official release. A matching checksum confirms file integrity, not a guarantee that software is harmless.

### macOS

**[Download DBWox 1.0.8 for macOS (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-macos-distribution.zip)**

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

**[Download DBWox 1.0.8 for Linux (ZIP)](https://github.com/takatws/dbwox/releases/download/v1.0.8/DBWox-1.0.8-linux-distribution.zip)**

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
- Java 26 or newer for the 1.0.8 JAR; the Windows installer bundles its runtime.
- A JDBC driver for each database engine you want to connect to.
- Network access to remote databases and SSH servers when applicable.

## Security Notes

- API endpoints can require JWT Bearer authentication.
- Database metadata and query results require explicit approval before being sent to an AI provider.
- SQL is not executed automatically by the AI Assistant.
- Never publish API keys, database passwords, SSH credentials, or production connection files in a repository or issue.

## Release Notes

See the [1.0.8 release notes](https://github.com/takatws/dbwox/releases/tag/v1.0.8), including migration instructions and verification results.

## Contributing

Bug reports, feature suggestions, and pull requests are welcome. Please include the DbWox version, operating system, database engine, and a reproducible description when reporting an issue.

## License

See the [LICENSE](LICENSE) file for licensing terms.

## Support

For questions and bug reports, use the repository's [Issues](../../issues) page.

## Donations and Research Support

If DbWox helps your work, research, or learning, consider supporting continued development through the contribution options listed on the project repository.
