# Caedis Suite installers

Installers for Caedis Suite, the productivity workspace by UNRhime (formerly CeaserTech).

This repository distributes the built Windows x64 installers for the four Caedis editions. It does not contain the application source code.

## Download Caedis 1.1.0 for Windows x64

Choose one edition. Each link opens the corresponding installer published in the GitHub release.

| Edition | Installer | Download size (approx.) |
| --- | --- | ---: |
| Core | [Caedis.Core_1.1.0_x64-setup.exe](https://github.com/Retr0-web-sudo/caedis-installers/releases/download/v1.1.0/Caedis.Core_1.1.0_x64-setup.exe) | 91.6 MB |
| Team | [Caedis.Team_1.1.0_x64-setup.exe](https://github.com/Retr0-web-sudo/caedis-installers/releases/download/v1.1.0/Caedis.Team_1.1.0_x64-setup.exe) | 20.5 MB |
| Student | [Caedis.Student_1.1.0_x64-setup.exe](https://github.com/Retr0-web-sudo/caedis-installers/releases/download/v1.1.0/Caedis.Student_1.1.0_x64-setup.exe) | 20.5 MB |
| Freelancer | [Caedis.Freelancer_1.1.0_x64-setup.exe](https://github.com/Retr0-web-sudo/caedis-installers/releases/download/v1.1.0/Caedis.Freelancer_1.1.0_x64-setup.exe) | 21.3 MB |

Read the [release notes](https://github.com/Retr0-web-sudo/caedis-installers/releases/tag/v1.1.0) before installing; the [release archive](https://github.com/Retr0-web-sudo/caedis-installers/releases) contains other versions.

The application downloads its approximately 3.5 GB offline AI model on first use. The [model release](https://github.com/Retr0-web-sudo/caedis-installers/releases/tag/model-gemma-4-e2b) contains the pieces required by the application, not standalone installers. There is no need to download them manually.

If upgrading from 1.0.0, back up your data first. Do not choose GitHub's auto-generated source code ZIP: it contains this distribution repository, not the app.

## Verify the download

Check the SHA-256 digest in PowerShell before running an executable. For example:

```powershell
Get-FileHash -Algorithm SHA256 ".\Caedis.Core_1.1.0_x64-setup.exe"
```

Compare the result with the appropriate digest below, as published in the release's GitHub asset metadata. If it differs, do not run the file; delete the incomplete or changed download and download it again from the official release.

| File | SHA-256 |
| --- | --- |
| Core | `570767b7e6b6e72a7105057dbac1683c3e50e0ecc3b985b98c3a9754aadbae11` |
| Team | `865307fdcc0e1e8a984168b073f8c79d7a9bc589991bd7747837788dd73b5b1e` |
| Student | `77e572acdf7ef54106f7b954fbece94f7e7dccc7c02791fc2ae5160d088bbbf1` |
| Freelancer | `96a4559a4249da11f9c5ae4fffb498a2b5eb3bd04ee418436ddefab1d92d44f4` |

These digests help establish that the downloaded bytes match the published assets. They are not a substitute for the operating system's signature and safety checks.

For an installation problem, [open an issue](https://github.com/Retr0-web-sudo/caedis-installers/issues/new) with the edition, version, Windows version and exact error if available. Do not include document content, passwords, access tokens or personal files.
