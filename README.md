[🇹🇷 TR](./README.tr.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

This repository holds no source code, only the signed InsurGateway Tunnel release files that InsurUp's release pipeline publishes: the service (Windows, Linux, macOS) and the desktop app (Windows, macOS, Linux).

## Install

### Windows

Needs Windows Server 2019 or Windows 10 1809 or later. Pick one:

- Service and desktop app (the tray and the service's window), machine-wide, needs an administrator: https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe
- Desktop app alone, for one user, no administrator and no service: https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe
- Service alone, with no tray or window, from a PowerShell opened as administrator. The third command shows the pairing code to enter in InsurUp.

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

After the machine-wide Setup, the service starts unpaired: pair it in the service's window right after the installation.

`install.ps1` downloads the server-only `igw-tunnel-server-win-x64-Setup.exe` and its `.sha256` from the same release.

Remove the service installed by `install.ps1`:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

### Linux

The service needs systemd 239 or newer. The second command shows the pairing code to enter in InsurUp.

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

Remove (download the script first):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

The desktop app: the AppImage https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage

### macOS

The desktop app: the `.pkg` installer or the portable `.zip` of the [latest release](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest), for `osx-arm64` and `osx-x64` (`InsurGateway.Tunnel-<rid>-Setup.pkg`, `InsurGateway.Tunnel-<rid>-Portable.zip`).

The service has no install script. The release holds only its archives `igw-tunnel-osx-arm64.tar.gz` and `igw-tunnel-osx-x64.tar.gz`.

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
