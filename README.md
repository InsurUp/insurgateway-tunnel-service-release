[🇹🇷 TR](./README.tr.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

InsurGateway Tunnel connects the agency's computers to InsurUp. This repository holds no source code, only the signed release files: the service (Windows, Linux, macOS) and the desktop app (Windows, macOS, Linux). All files are in the [latest release](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest).

## Which file do I need?

| Where you install | What you get | Download |
| --- | --- | --- |
| A Windows computer that people use | The service and the desktop app (tray icon and window), for all users. Needs an administrator. | [`igw-tunnel-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe) |
| A Windows computer, without an administrator | The desktop app alone, for one user. No service. | [`igw-tunnel-user-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe) |
| A Windows server | The service alone, with no tray icon or window. Needs an administrator. | [`install.ps1`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1) (recommended) or [`igw-tunnel-server-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-server-win-x64-Setup.exe) |
| A Linux server (x64 or arm64) | The service, as a systemd service. Needs root. | [`install.sh`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh) |
| A Linux computer that people use (x64) | The desktop app. | [`InsurGateway.Tunnel-linux-x64.AppImage`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage) |
| A Mac with Apple silicon (M1 or later) | The desktop app. | [`.pkg` installer](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Setup.pkg) or [portable `.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Portable.zip) |
| A Mac with an Intel processor | The desktop app. | [`.pkg` installer](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Setup.pkg) or [portable `.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Portable.zip) |

After the install, pair the Tunnel: enter the pairing code it shows in InsurUp. The desktop app shows the code in its window. On a server, the commands below show it.

## Install

### Windows

Needs Windows Server 2019 or Windows 10 1809 or later.

**With Setup.** Run the Setup file from the table. After the machine-wide Setup, the service starts unpaired: pair it in the service's window right after the install.

**Server, with `install.ps1`.** In a PowerShell opened as administrator. The script downloads `igw-tunnel-server-win-x64-Setup.exe` and its `.sha256` from the same release, checks it and runs it. The third command shows the pairing code.

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

**Server, without Setup.** Use this when a Setup program cannot run on the server, or the server has no internet access during the install. Put [`igw-tunnel-win-x64.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip) and its [`.sha256`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip.sha256) in the same folder as `install.ps1`:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Direct -Zip .\igw-tunnel-win-x64.zip
```

**Remove** the service that `install.ps1` installed (add `-Direct` if you installed it with `-Direct`):

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

The files are not code-signed yet, so Windows SmartScreen can show a warning.

### Linux

The service needs systemd 239 or later, `curl`, `tar` and `openssl`. It runs on RHEL 8 and later, Ubuntu 22.04 and later and Debian 13. There is no build for Alpine (musl). The script selects the x64 or arm64 archive itself. The second command shows the pairing code.

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

**Without internet access during the install.** Download `install.sh`, the archive for the server ([x64](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz) or [arm64](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz)) and the archive's `.sha256` and `.sig`, and put them in the same folder:

```sh
sudo bash ./install.sh --archive igw-tunnel-linux-x64.tar.gz
```

**Remove** (download the script first):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

### macOS

The desktop app: open the `.pkg` file from the table, or unzip the portable `.zip`.

The service has no installer on macOS. The release holds only its archives, [`igw-tunnel-osx-arm64.tar.gz`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-arm64.tar.gz) and [`igw-tunnel-osx-x64.tar.gz`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-x64.tar.gz). Each archive holds the program and a launchd file. The program is not signed yet: macOS can refuse to open it after a browser download until you remove the quarantine (`xattr -d com.apple.quarantine igw-tunnel`).

## All files in a release

You download only the files in the table above. The other files are for the updater and for the integrity checks.

| File | What it is |
| --- | --- |
| `igw-tunnel-win-x64-Setup.exe` | Windows: the service and the desktop app, for all users |
| `igw-tunnel-user-win-x64-Setup.exe` | Windows: the desktop app alone, for one user |
| `igw-tunnel-server-win-x64-Setup.exe` | Windows: the service alone. `install.ps1` downloads it. |
| `install.ps1` | Windows: installs or removes the service |
| `igw-tunnel-win-x64.zip` | Windows: the service's files, for `install.ps1 -Direct`. Also the service's update package. |
| `igw-tunnel-machine-win-x64.zip` | Windows: the update package of the machine-wide install (service and desktop app) |
| `igw-tunnel-desktop-win-x64.zip` | Windows: the update package of the per-user desktop app |
| `install.sh` | Linux: installs or removes the service |
| `igw-tunnel-linux-x64.tar.gz`, `igw-tunnel-linux-arm64.tar.gz` | Linux: the service's files, for `install.sh --archive`. Also the service's update packages. |
| `InsurGateway.Tunnel-linux-x64.AppImage` | Linux: the desktop app |
| `igw-tunnel-osx-arm64.tar.gz`, `igw-tunnel-osx-x64.tar.gz` | macOS: the service's files |
| `InsurGateway.Tunnel-osx-<arm64\|x64>-Setup.pkg` | macOS: the desktop app installer |
| `InsurGateway.Tunnel-osx-<arm64\|x64>-Portable.zip` | macOS: the desktop app, with no installer |
| `InsurGateway.Tunnel-<version>-<platform>-full.nupkg`, `RELEASES-*`, `releases.*.json`, `assets.*.json` | macOS and Linux: the desktop app's update files |
| `*.sha256` | The SHA-256 of the file with the same name |
| `*.sig` | The signature of the file with the same name, which the updater checks |

## Updates

Installed services update themselves from the latest release here (Windows and Linux). The desktop app updates itself from it too: the per-user Windows install through its own updater, macOS and Linux through Velopack. The machine-wide Windows install, the service and the app together, is updated as one.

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
