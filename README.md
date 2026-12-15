[🇹🇷 TR](./README.tr.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

InsurGateway Tunnel connects the agency's computers to InsurUp. This repository holds no source code, only the signed release files: the service (Windows, Linux, macOS) and the GUI, the desktop app with a tray icon and a window (Windows, macOS, Linux). All files are in the [latest release](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest). Each badge below downloads the file of the latest release.

After the install, pair the Tunnel: enter the pairing code it shows in InsurUp. The GUI shows the code in its window. On a server, the `status` command below shows it.

## Windows

Needs Windows Server 2019 or Windows 10 1809 or later. The files are not code-signed yet, so Windows SmartScreen can show a warning.

### Service & GUI setup wizard (system-wide)

For a computer that people use. Installs the service and the GUI for all users. Needs an administrator. After the install the service starts unpaired: pair it in the GUI's window.

[![igw-tunnel-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe)

### GUI setup wizard (per user)

Installs the GUI alone, for one user. Needs no administrator and installs no service.

[![igw-tunnel-user-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-user-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe)

### Service setup wizard

For a server. Installs the service alone, with no GUI. Needs an administrator. The `status` command in [Service setup script](#service-setup-script) shows the pairing code.

[![igw-tunnel-server-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-server-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-server-win-x64-Setup.exe)

### Service setup script

For a server. Installs the service alone, the same as the service setup wizard. The script downloads the wizard and its `.sha256` from the same release, checks it and runs it. Run the commands in a PowerShell opened as administrator. The third command shows the pairing code.

[![install.ps1](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=install.ps1&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1)

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

Remove the service:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

### Service setup script, without the wizard

For a server where a setup wizard cannot run, or that has no internet access during the install. The script installs the service from the zip itself. Put `install.ps1`, the zip and its `.sha256` in the same folder:

[![igw-tunnel-win-x64.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip)
[![igw-tunnel-win-x64.zip.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64.zip.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip.sha256)

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Direct -Zip .\igw-tunnel-win-x64.zip
```

Remove the service:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall -Direct
```

## Linux

The service needs systemd 239 or later, `curl`, `tar` and `openssl`. It runs on RHEL 8 and later, Ubuntu 22.04 and later and Debian 13, on x64 and arm64. There is no build for Alpine (musl).

### Service setup script

For a server. Installs the service as a systemd service and selects the x64 or arm64 archive itself. Needs root. The second command shows the pairing code.

[![install.sh](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=install.sh&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh)

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

Remove the service (download the script first):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

### Service setup script, without internet access

Put `install.sh`, the archive for the server and the archive's `.sha256` and `.sig` in the same folder. The script checks the signature before it installs.

[![igw-tunnel-linux-x64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-linux-x64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz)
[![.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz.sha256)
[![.sig](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sig&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz.sig)

[![igw-tunnel-linux-arm64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-linux-arm64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz)
[![.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz.sha256)
[![.sig](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sig&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz.sig)

```sh
sudo bash ./install.sh --archive igw-tunnel-linux-x64.tar.gz
```

### GUI (AppImage)

For a computer that people use, x64 only.

[![InsurGateway.Tunnel-linux-x64.AppImage](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-linux-x64.AppImage&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage)

## macOS

`arm64` is for a Mac with Apple silicon (M1 or later), `x64` for a Mac with an Intel processor.

### GUI installer (.pkg)

[![InsurGateway.Tunnel-osx-arm64-Setup.pkg](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-arm64-Setup.pkg&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Setup.pkg)
[![InsurGateway.Tunnel-osx-x64-Setup.pkg](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-x64-Setup.pkg&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Setup.pkg)

### GUI, portable (.zip)

The GUI with no installer: unzip it and open the app.

[![InsurGateway.Tunnel-osx-arm64-Portable.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-arm64-Portable.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Portable.zip)
[![InsurGateway.Tunnel-osx-x64-Portable.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-x64-Portable.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Portable.zip)

### Service archive

The service has no installer on macOS. Each archive holds the program and a launchd file. The program is not signed yet: macOS can refuse to open it after a browser download until you remove the quarantine (`xattr -d com.apple.quarantine igw-tunnel`).

[![igw-tunnel-osx-arm64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-osx-arm64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-arm64.tar.gz)
[![igw-tunnel-osx-x64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-osx-x64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-x64.tar.gz)

## Other files in a release

You do not download these by hand. The updater and the integrity checks use them.

- `igw-tunnel-machine-win-x64.zip`: the update package of the system-wide Windows install (service and GUI).
- `igw-tunnel-desktop-win-x64.zip`: the update package of the per-user Windows GUI.
- `igw-tunnel-win-x64.zip`, `igw-tunnel-linux-*.tar.gz`: also the service's update packages.
- `InsurGateway.Tunnel-<version>-<platform>-full.nupkg`, `RELEASES-*`, `releases.*.json`, `assets.*.json`: the update files of the macOS and Linux GUI.
- `*.sha256`: the SHA-256 of the file with the same name.
- `*.sig`: the signature of the file with the same name, which the updater checks.

## Updates

Installed services update themselves from the latest release here (Windows and Linux). The GUI updates itself from it too: the per-user Windows install through its own updater, macOS and Linux through Velopack. The system-wide Windows install, the service and the GUI together, is updated as one.

An app installed before these releases (version 0.3.x, in `%LocalAppData%\InsurGateway.Tunnel`) does not update itself to them. Run the per-user `igw-tunnel-user-win-x64-Setup.exe` once, as the same user: it removes the old copy, and the app stays paired.

Up to v0.4.0 the desktop app was published in separate repositories, which are being removed. Its files are in this repository from v0.5.0.

## Integrity

Each package (`.zip`, `.tar.gz`, the machine-wide update `igw-tunnel-machine-win-x64.zip` and the per-user update `igw-tunnel-desktop-win-x64.zip` included) and each macOS and Linux app update package (`*-full.nupkg`) has a `.sig`, an ECDSA P-256 signature that the updater verifies before it applies the package. Every `igw-tunnel-*` file, the `Setup.exe` files included, has a `.sha256`; the macOS and Linux app files (`InsurGateway.Tunnel-*`) have none.

<details>
<summary>Check the SHA-256 by hand</summary>

Files in the same folder. The hash values must match.

### Windows

```powershell
(Get-FileHash .\igw-tunnel-win-x64-Setup.exe -Algorithm SHA256).Hash
Get-Content .\igw-tunnel-win-x64-Setup.exe.sha256
```

### Linux

```sh
sha256sum -c igw-tunnel-linux-x64.tar.gz.sha256
```

### macOS

```sh
shasum -a 256 -c igw-tunnel-osx-arm64.tar.gz.sha256
```

</details>

## Contact

https://www.insurup.com
