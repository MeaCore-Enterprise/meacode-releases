# MeaCode CLI Releases

Official public binary releases for **MeaCode CLI** by **MeaCore Enterprise**.

- **Official Website:** [https://meacode.pages.dev/](https://meacode.pages.dev/)
- **Installation Guide (Windows, Linux & macOS):** [https://meacode.pages.dev/instalar/](https://meacode.pages.dev/instalar/)
- **Documentation & CLI Reference:** [https://meacode.pages.dev/docs/](https://meacode.pages.dev/docs/)
- **18 Native Capabilities:** [https://meacode.pages.dev/capacidades/](https://meacode.pages.dev/capacidades/)
- **Technical Comparison:** [https://meacode.pages.dev/comparativa/](https://meacode.pages.dev/comparativa/)
- **Releases & Checksums:** [https://github.com/MeaCore-Enterprise/meacode-releases/releases](https://github.com/MeaCore-Enterprise/meacode-releases/releases)

## Quick Install

### Linux & macOS

```bash
curl -fsSL https://meacode.pages.dev/install | bash
```

Optional architecture override (`x64` or `arm64`):

```bash
curl -fsSL https://meacode.pages.dev/install | bash -s -- --arch arm64
```

### Windows (PowerShell)

```powershell
irm https://meacode.pages.dev/install.ps1 | iex
```

## Direct Binary Downloads (Latest)

| Platform | Architecture | Archive |
| --- | --- | --- |
| Windows | x64 | [`meacode-windows-x64.zip`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/meacode-windows-x64.zip) |
| Linux | x64 (glibc) | [`meacode-linux-x64.tar.gz`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/meacode-linux-x64.tar.gz) |
| Linux | arm64 | [`meacode-linux-arm64.tar.gz`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/meacode-linux-arm64.tar.gz) |
| macOS | Apple Silicon (arm64) | [`meacode-darwin-arm64.zip`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/meacode-darwin-arm64.zip) |
| macOS | Intel (x64) | [`meacode-darwin-x64.zip`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/meacode-darwin-x64.zip) |
| Checksums | SHA-256 | [`SHA256SUMS`](https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/SHA256SUMS) |

## Verify Checksums (SHA-256)

```bash
curl -fsSLO https://github.com/MeaCore-Enterprise/meacode-releases/releases/latest/download/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

On Windows PowerShell:

```powershell
Get-FileHash .\meacode-windows-x64.zip -Algorithm SHA256
```

## Usage

```bash
meacode
meacode --version
```
