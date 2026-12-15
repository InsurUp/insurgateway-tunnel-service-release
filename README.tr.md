[🇬🇧 EN](./README.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

InsurGateway Tunnel, acentenin bilgisayarlarını InsurUp'a bağlar. Bu repoda kaynak kod yoktur, yalnızca imzalı yayın dosyaları bulunur: servis (Windows, Linux, macOS) ve masaüstü uygulaması (Windows, macOS, Linux). Bütün dosyalar [son sürümde](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest).

## Hangi dosyayı indirmeliyim?

| Nereye kuruyorsunuz | Ne kurulur | İndir |
| --- | --- | --- |
| Kullanıcıların çalıştığı bir Windows bilgisayar | Servis ve masaüstü uygulaması (tepsi simgesi ve pencere), bütün kullanıcılar için. Yönetici gerekir. | [`igw-tunnel-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe) |
| Yönetici olmadan bir Windows bilgisayar | Yalnızca masaüstü uygulaması, tek kullanıcı için. Servis yok. | [`igw-tunnel-user-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe) |
| Bir Windows sunucu | Yalnızca servis, tepsi simgesi ve pencere olmadan. Yönetici gerekir. | [`install.ps1`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1) (önerilen) ya da [`igw-tunnel-server-win-x64-Setup.exe`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-server-win-x64-Setup.exe) |
| Bir Linux sunucu (x64 ya da arm64) | Servis, systemd servisi olarak. root gerekir. | [`install.sh`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh) |
| Kullanıcıların çalıştığı bir Linux bilgisayar (x64) | Masaüstü uygulaması. | [`InsurGateway.Tunnel-linux-x64.AppImage`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage) |
| Apple işlemcili bir Mac (M1 ve sonrası) | Masaüstü uygulaması. | [`.pkg` kurulum dosyası](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Setup.pkg) ya da [taşınabilir `.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-arm64-Portable.zip) |
| Intel işlemcili bir Mac | Masaüstü uygulaması. | [`.pkg` kurulum dosyası](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Setup.pkg) ya da [taşınabilir `.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-osx-x64-Portable.zip) |

Kurulumdan sonra Tunnel'ı eşleştirin: gösterdiği eşleştirme kodunu InsurUp'a girin. Masaüstü uygulaması kodu penceresinde gösterir. Sunucuda kodu aşağıdaki komutlar gösterir.

## Kurulum

### Windows

Windows Server 2019 ya da Windows 10 1809 ve sonrası gerekir.

**Setup ile.** Tablodaki Setup dosyasını çalıştırın. Makine geneli Setup'tan sonra servis eşleşmemiş olarak başlar: kurulumun hemen ardından servisin penceresinden eşleştirin.

**Sunucu, `install.ps1` ile.** Yönetici olarak açılmış bir PowerShell'de. Betik `igw-tunnel-server-win-x64-Setup.exe`'yi ve `.sha256` dosyasını aynı sürümden indirir, denetler ve çalıştırır. Üçüncü komut eşleştirme kodunu gösterir.

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

**Sunucu, Setup olmadan.** Sunucuda bir Setup programı çalışamıyorsa ya da sunucunun kurulum sırasında internet erişimi yoksa bunu kullanın. [`igw-tunnel-win-x64.zip`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip) ve [`.sha256`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64.zip.sha256) dosyasını `install.ps1` ile aynı klasöre koyun:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Direct -Zip .\igw-tunnel-win-x64.zip
```

`install.ps1`'in kurduğu servisi **kaldırmak** için (`-Direct` ile kurduysanız `-Direct` ekleyin):

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

Dosyalar henüz kod imzalı değil, bu yüzden Windows SmartScreen uyarı gösterebilir.

### Linux

Servis için systemd 239 ve sonrası, `curl`, `tar` ve `openssl` gerekir. RHEL 8 ve sonrası, Ubuntu 22.04 ve sonrası ve Debian 13'te çalışır. Alpine (musl) için derleme yoktur. Betik x64 ya da arm64 arşivini kendisi seçer. İkinci komut eşleştirme kodunu gösterir.

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

**Kurulum sırasında internet erişimi yoksa.** `install.sh`'yi, sunucuya uygun arşivi ([x64](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-x64.tar.gz) ya da [arm64](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-linux-arm64.tar.gz)) ve arşivin `.sha256` ve `.sig` dosyalarını indirip aynı klasöre koyun:

```sh
sudo bash ./install.sh --archive igw-tunnel-linux-x64.tar.gz
```

**Kaldırmak** için (önce betiği indirin):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

### macOS

Masaüstü uygulaması: tablodaki `.pkg` dosyasını açın ya da taşınabilir `.zip`'i açın.

Servisin macOS'ta kurulum programı yoktur. Sürümde yalnızca arşivleri bulunur: [`igw-tunnel-osx-arm64.tar.gz`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-arm64.tar.gz) ve [`igw-tunnel-osx-x64.tar.gz`](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-osx-x64.tar.gz). Her arşivde program ve bir launchd dosyası vardır. Program henüz imzalı değil: tarayıcıyla indirildikten sonra macOS, karantina kaldırılana kadar (`xattr -d com.apple.quarantine igw-tunnel`) açmayı reddedebilir.

## Bir sürümdeki bütün dosyalar

Yalnızca yukarıdaki tablodaki dosyaları indirirsiniz. Diğer dosyalar güncelleyici ve bütünlük denetimi içindir.

| Dosya | Nedir |
| --- | --- |
| `igw-tunnel-win-x64-Setup.exe` | Windows: servis ve masaüstü uygulaması, bütün kullanıcılar için |
| `igw-tunnel-user-win-x64-Setup.exe` | Windows: yalnızca masaüstü uygulaması, tek kullanıcı için |
| `igw-tunnel-server-win-x64-Setup.exe` | Windows: yalnızca servis. `install.ps1` bunu indirir. |
| `install.ps1` | Windows: servisi kurar ya da kaldırır |
| `igw-tunnel-win-x64.zip` | Windows: servisin dosyaları, `install.ps1 -Direct` için. Servisin güncelleme paketi de budur. |
| `igw-tunnel-machine-win-x64.zip` | Windows: makine geneli kurulumun (servis ve masaüstü uygulaması) güncelleme paketi |
| `igw-tunnel-desktop-win-x64.zip` | Windows: kullanıcı başına kurulan masaüstü uygulamasının güncelleme paketi |
| `install.sh` | Linux: servisi kurar ya da kaldırır |
| `igw-tunnel-linux-x64.tar.gz`, `igw-tunnel-linux-arm64.tar.gz` | Linux: servisin dosyaları, `install.sh --archive` için. Servisin güncelleme paketleri de bunlardır. |
| `InsurGateway.Tunnel-linux-x64.AppImage` | Linux: masaüstü uygulaması |
| `igw-tunnel-osx-arm64.tar.gz`, `igw-tunnel-osx-x64.tar.gz` | macOS: servisin dosyaları |
| `InsurGateway.Tunnel-osx-<arm64\|x64>-Setup.pkg` | macOS: masaüstü uygulamasının kurulum dosyası |
| `InsurGateway.Tunnel-osx-<arm64\|x64>-Portable.zip` | macOS: kurulum programı olmadan masaüstü uygulaması |
| `InsurGateway.Tunnel-<sürüm>-<platform>-full.nupkg`, `RELEASES-*`, `releases.*.json`, `assets.*.json` | macOS ve Linux: masaüstü uygulamasının güncelleme dosyaları |
| `*.sha256` | Aynı adlı dosyanın SHA-256 değeri |
| `*.sig` | Aynı adlı dosyanın imzası, güncelleyici bunu denetler |

## Güncellemeler

Kurulu servisler kendilerini buradaki son sürümden günceller (Windows ve Linux). Masaüstü uygulaması da kendini buradan günceller: Windows'ta kullanıcı başına kurulum kendi güncelleyicisiyle, macOS ve Linux'ta Velopack ile. Windows'ta makine geneli kurulum, servis ve uygulama birlikte, tek parça güncellenir.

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
