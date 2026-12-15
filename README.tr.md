<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/insurup-logo-dark.svg"><img src=".github/assets/insurup-logo.svg" alt="InsurUp" width="360"></picture></p>

# InsurGateway Tunnel `Stable`

Bu repoda kaynak kod yoktur, yalnızca InsurUp'ın yayın hattının yayımladığı imzalı InsurGateway Tunnel yayın dosyaları bulunur: servis (Windows, Linux, macOS) ve masaüstü uygulaması (Windows, macOS, Linux).

## Kurulum

### Windows

Windows Server 2019 ya da Windows 10 1809 ve üstü gerekir. Birini seçin:

- Servis ve masaüstü uygulaması (tepsi ve servisin penceresi), makine geneli, yönetici gerekir: https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-win-x64-Setup.exe
- Yalnızca masaüstü uygulaması, tek kullanıcı için, yönetici ve servis gerekmez: https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/igw-tunnel-user-win-x64-Setup.exe
- Yalnızca servis, tepsi ve pencere olmadan, yönetici olarak açılmış bir PowerShell'de. Üçüncü komut, InsurUp'a girilecek eşleştirme kodunu gösterir.

```powershell
Invoke-WebRequest https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
& "C:\Program Files\InsurGateway Tunnel\current\igw-tunnel.exe" status
```

Makine geneli Setup'tan sonra servis eşleştirilmemiş başlar: kurulumdan hemen sonra servisin penceresinden eşleştirin.

`install.ps1`, yalnızca servisi kuran `igw-tunnel-server-win-x64-Setup.exe` dosyasını ve `.sha256`'sını aynı sürümden indirir.

`install.ps1` ile kurulan servisi kaldırmak için:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```

### Linux

Servis için systemd 239 ya da üstü gerekir. İkinci komut, InsurUp'a girilecek eşleştirme kodunu gösterir.

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh | sudo bash
sudo /opt/insurgateway-tunnel/current/igw-tunnel status
```

Kaldırmak için (önce betiği indirin):

```sh
curl -fsSL https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/install.sh -o install.sh
sudo bash ./install.sh --uninstall
```

Masaüstü uygulaması: AppImage https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest/download/InsurGateway.Tunnel-linux-x64.AppImage

### macOS

Masaüstü uygulaması: [son sürümün](https://github.com/InsurUp/insurgateway-tunnel-service-release/releases/latest) `.pkg` yükleyicisi ya da taşınabilir `.zip` dosyası, `osx-arm64` ve `osx-x64` için (`InsurGateway.Tunnel-<rid>-Setup.pkg`, `InsurGateway.Tunnel-<rid>-Portable.zip`).

Servisin kurulum betiği yoktur. Sürümde yalnızca `igw-tunnel-osx-arm64.tar.gz` ve `igw-tunnel-osx-x64.tar.gz` arşivleri bulunur.

## Güncellemeler

Kurulu servisler kendilerini buradaki son sürümden günceller (Windows ve Linux). Masaüstü uygulaması da kendini buradan günceller: Windows kullanıcı başına kurulum kendi güncelleyicisiyle, macOS ve Linux Velopack ile. Windows makine geneli kurulum, servis ve uygulama birlikte, tek parça olarak güncellenir.

Bu sürümlerden önce kurulmuş bir uygulama (0.3.x sürümü, `%LocalAppData%\InsurGateway.Tunnel` içinde) kendini bunlara güncellemez. Kullanıcı başına `igw-tunnel-user-win-x64-Setup.exe` dosyasını aynı kullanıcıyla bir kez çalıştırın: eski kopyayı kaldırır ve uygulama eşleştirilmiş kalır.

Masaüstü uygulaması v0.4.0'a kadar ayrı repolarda yayımlandı; o repolar kaldırılıyor. v0.5.0'dan itibaren dosyaları bu repodadır.

## Bütünlük

Her paketin (`.zip`, `.tar.gz`; makine geneli güncelleme `igw-tunnel-machine-win-x64.zip` ve kullanıcı başına güncelleme `igw-tunnel-desktop-win-x64.zip` dahil) ve macOS ile Linux uygulama güncelleme paketlerinin (`*-full.nupkg`) bir `.sig` dosyası vardır: güncelleyicinin paketi uygulamadan önce doğruladığı ECDSA P-256 imzası. Her `igw-tunnel-*` dosyasının, `Setup.exe` dosyaları dahil, bir `.sha256` dosyası vardır; macOS ve Linux uygulama dosyalarında (`InsurGateway.Tunnel-*`) yoktur.

<details>
<summary>SHA-256'yı elle denetle</summary>

Dosyalar aynı klasörde. Özet değerleri aynı olmalıdır.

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
