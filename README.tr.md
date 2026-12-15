[🇬🇧 EN](./README.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

InsurGateway Tunnel, acentenin bilgisayarlarını InsurUp'a bağlar. Bu repoda kaynak kod yoktur, yalnızca imzalı yayın dosyaları bulunur: servis (Windows, Linux, macOS) ve arayüz, yani tepsi simgesi ve penceresi olan masaüstü uygulaması (Windows, macOS, Linux). Bütün dosyalar [son sürümde](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest). Aşağıdaki her rozet, dosyayı son sürümden indirir.

Kurulumdan sonra Tunnel'ı eşleştirin: gösterdiği eşleştirme kodunu InsurUp'a girin. Arayüz kodu penceresinde gösterir. Sunucuda kodu aşağıdaki `status` komutu gösterir.

## Windows

Windows Server 2019 ya da Windows 10 1809 ve sonrası gerekir. Dosyalar henüz kod imzalı değil, bu yüzden Windows SmartScreen uyarı gösterebilir.

### Servis ve arayüz kurulum sihirbazı (sistem geneli)

Kullanıcıların çalıştığı bir bilgisayar için. Servisi ve arayüzü bütün kullanıcılar için kurar. Yönetici gerekir. Kurulumdan sonra servis eşleşmemiş olarak başlar: arayüzün penceresinden eşleştirin.

[![igw-tunnel-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe)

### Arayüz kurulum sihirbazı (kullanıcı başına)

Yalnızca arayüzü, tek kullanıcı için kurar. Yönetici gerekmez ve servis kurmaz.

[![igw-tunnel-user-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-user-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe)

### Servis kurulum sihirbazı

Sunucu için. Yalnızca servisi kurar, arayüz yoktur. Yönetici gerekir. Eşleştirme kodunu [Servis kurulum betiği](#servis-kurulum-betiği) bölümündeki `status` komutu gösterir.

[![igw-tunnel-server-win-x64-Setup.exe](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-server-win-x64-Setup.exe&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-server-win-x64-Setup.exe)

### Servis kurulum betiği

Sunucu için. Servis kurulum sihirbazı gibi yalnızca servisi kurar. Betik sihirbazı ve `.sha256` dosyasını aynı sürümden indirir, denetler ve çalıştırır. Komutları yönetici olarak açılmış bir PowerShell'de çalıştırın. Üçüncü komut eşleştirme kodunu gösterir.

[![install.ps1](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=install.ps1&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1)

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

Servisi kaldırmak için:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

### Servis kurulum betiği, sihirbaz olmadan

Kurulum sihirbazının çalışamadığı ya da kurulum sırasında internet erişimi olmayan bir sunucu için. Betik servisi zip'ten kendisi kurar. `install.ps1`'i, zip'i ve `.sha256` dosyasını aynı klasöre koyun:

[![igw-tunnel-win-x64.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip)
[![igw-tunnel-win-x64.zip.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-win-x64.zip.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip.sha256)

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Direct -Zip .\igw-tunnel-win-x64.zip
```

Servisi kaldırmak için:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall -Direct
```

## Linux

Servis için systemd 239 ve sonrası, `curl`, `tar` ve `openssl` gerekir. RHEL 8 ve sonrası, Ubuntu 22.04 ve sonrası ve Debian 13'te, x64 ve arm64 üzerinde çalışır. Alpine (musl) için derleme yoktur.

### Servis kurulum betiği

Sunucu için. Servisi systemd servisi olarak kurar ve x64 ya da arm64 arşivini kendisi seçer. root gerekir. İkinci komut eşleştirme kodunu gösterir.

[![install.sh](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=install.sh&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh)

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

Servisi kaldırmak için (önce betiği indirin):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

### Servis kurulum betiği, internet erişimi olmadan

`install.sh`'yi, sunucuya uygun arşivi ve arşivin `.sha256` ve `.sig` dosyalarını aynı klasöre koyun. Betik kurmadan önce imzayı denetler.

[![igw-tunnel-linux-x64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-linux-x64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz)
[![.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz.sha256)
[![.sig](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sig&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz.sig)

[![igw-tunnel-linux-arm64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-linux-arm64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz)
[![.sha256](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sha256&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz.sha256)
[![.sig](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=.sig&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz.sig)

```sh
sudo bash ./install.sh --archive igw-tunnel-linux-x64.tar.gz
```

### Arayüz (AppImage)

Kullanıcıların çalıştığı bir bilgisayar için, yalnızca x64.

[![InsurGateway.Tunnel-linux-x64.AppImage](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-linux-x64.AppImage&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage)

## macOS

`arm64` Apple işlemcili (M1 ve sonrası) Mac için, `x64` Intel işlemcili Mac içindir.

### Arayüz kurulum dosyası (.pkg)

[![InsurGateway.Tunnel-osx-arm64-Setup.pkg](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-arm64-Setup.pkg&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Setup.pkg)
[![InsurGateway.Tunnel-osx-x64-Setup.pkg](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-x64-Setup.pkg&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Setup.pkg)

### Arayüz, taşınabilir (.zip)

Kurulum programı olmadan arayüz: zip'i açın ve uygulamayı açın.

[![InsurGateway.Tunnel-osx-arm64-Portable.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-arm64-Portable.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Portable.zip)
[![InsurGateway.Tunnel-osx-x64-Portable.zip](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=InsurGateway.Tunnel-osx-x64-Portable.zip&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Portable.zip)

### Servis arşivi

Servisin macOS'ta kurulum programı yoktur. Her arşivde program ve bir launchd dosyası vardır. Program henüz imzalı değil: tarayıcıyla indirildikten sonra macOS, karantina kaldırılana kadar (`xattr -d com.apple.quarantine igw-tunnel`) açmayı reddedebilir.

[![igw-tunnel-osx-arm64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-osx-arm64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-arm64.tar.gz)
[![igw-tunnel-osx-x64.tar.gz](https://img.shields.io/github/v/release/InsurUp/insurgateway-tunnel-service-release?label=igw-tunnel-osx-x64.tar.gz&color=blue)](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-x64.tar.gz)

## Sürümdeki diğer dosyalar

Bunları elle indirmezsiniz. Güncelleyici ve bütünlük denetimi kullanır.

- `igw-tunnel-machine-win-x64.zip`: Windows'ta sistem geneli kurulumun (servis ve arayüz) güncelleme paketi.
- `igw-tunnel-desktop-win-x64.zip`: Windows'ta kullanıcı başına kurulan arayüzün güncelleme paketi.
- `igw-tunnel-win-x64.zip`, `igw-tunnel-linux-*.tar.gz`: aynı zamanda servisin güncelleme paketleri.
- `InsurGateway.Tunnel-<sürüm>-<platform>-full.nupkg`, `RELEASES-*`, `releases.*.json`, `assets.*.json`: macOS ve Linux arayüzünün güncelleme dosyaları.
- `*.sha256`: aynı adlı dosyanın SHA-256 değeri.
- `*.sig`: aynı adlı dosyanın imzası, güncelleyici bunu denetler.

## Güncellemeler

Kurulu servisler kendilerini buradaki son sürümden günceller (Windows ve Linux). Arayüz de kendini buradan günceller: Windows'ta kullanıcı başına kurulum kendi güncelleyicisiyle, macOS ve Linux'ta Velopack ile. Windows'ta sistem geneli kurulum, servis ve arayüz birlikte, tek parça güncellenir.

Bu sürümlerden önce kurulmuş bir uygulama (0.3.x sürümü, `%LocalAppData%\InsurGateway.Tunnel` içinde) kendini bunlara güncellemez. Kullanıcı başına `igw-tunnel-user-win-x64-Setup.exe`'yi aynı kullanıcıyla bir kez çalıştırın: eski kopyayı kaldırır ve uygulama eşleşmiş kalır.

v0.4.0'a kadar masaüstü uygulaması ayrı repolarda yayımlanıyordu, bu repolar kaldırılacak. Dosyaları v0.5.0'dan itibaren bu repodadır.

## Bütünlük

Her paketin (`.zip`, `.tar.gz`; makine geneli güncelleme `igw-tunnel-machine-win-x64.zip` ve kullanıcı başına güncelleme `igw-tunnel-desktop-win-x64.zip` dahil) ve macOS ile Linux uygulama güncelleme paketlerinin (`*-full.nupkg`) bir `.sig` dosyası vardır: güncelleyicinin paketi uygulamadan önce doğruladığı ECDSA P-256 imzası. Her `igw-tunnel-*` dosyasının, `Setup.exe` dosyaları dahil, bir `.sha256` dosyası vardır; macOS ve Linux uygulama dosyalarında (`InsurGateway.Tunnel-*`) yoktur.

<details>
<summary>SHA-256'yı elle denetle</summary>

Dosyalar aynı klasörde. Hash değerleri eşleşmelidir.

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

## İletişim

https://www.insurup.com
