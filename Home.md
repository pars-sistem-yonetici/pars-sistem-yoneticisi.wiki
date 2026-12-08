<a id="turkce"></a>

# Pars Sistem Yöneticisi — Kullanım Kılavuzu

**Dil / Language:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

Windows, macOS ve Linux için sistem bakımı ve yazılım yönetimi paneli. Windows'ta winget tabanlı yazma
özellikleri sunar; macOS ve Linux'ta salt-okunur çekirdek çalışır. Güncel sürüm: **2.0.8**.

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [İndirme portalı](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)

## ⬇️ Kurulum

1. [Son release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
   sayfasından işletim sisteminize uygun dosyayı indirin.
2. **Windows:** `Pars.Sistem.Yoneticisi.Setup.<sürüm>.exe` dosyasını çalıştırıp UAC onayı verin.
   Eski sürüm algılanırsa uygulama verileri korunarak yükseltilir. winget eksikse kurucu resmi
   Microsoft kaynağından sessizce kurar; başarısız olursa uygulama yine kurulur.
   Kurulum gerektirmeyen sürüm için `ParsSistemYoneticisi-Portable.exe` kullanın.
3. **macOS:** arm64 veya x64 için `.dmg` / `.zip` indirin; DMG'yi Sürükle & Bırak ile kurun.
   Paketler imzasız olduğu için ilk açılışta Gatekeeper uyarısı çıkabilir:
   **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de aç**.
4. **Linux:** AppImage dosyasını çalıştırılabilir yapıp (`chmod +x`) açın veya
   `sudo apt install ./Pars.Sistem.Yoneticisi-<sürüm>-x64.deb` ile kurun.
5. İndirdiğiniz dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
   SHA-256 özetleriyle veya release içindeki `SHA256SUMS-*.txt` dosyalarıyla doğrulayın.

İmzasız dağıtım nedeniyle SmartScreen uyarısı görülebilir; özet doğrulaması dosya bütünlüğünü kontrol eder.

## 🚀 İlk kullanım

- Uygulama Windows'ta yönetici olarak açılır; her başlatmada UAC onayı istenir.
- Sol menü sekmeleri **Genel**, **Yazılım Yönetimi**, **Sistem Bakımı**, **Güvenlik**,
  **Kişiselleştirme** ve **Yapılandırma** gruplarında toplanır. Ayarlar sol alt köşedeki sabit düğmededir.
- **Ayarlar** bölümünden arayüz dilini (Türkçe, İngilizce ve Electron dil paketlerindeki 55 dil),
  temayı (Açık Mod veya Fluent Amber), hariç tutulan klasörleri ve güncelleme kaynağını değiştirebilirsiniz.
- Dosya, klasör veya kayıt defteri değiştiren işlemlerde onay penceresi çıkar; yedek alınamazsa işlem yapılmaz.

## 🧩 Özellikler

| Alan | Ne yapar? |
| --- | --- |
| **Anasayfa** | CPU, RAM, seçili sürücüde boş alan kartları ve sistem özeti. |
| **Güncellemeler** | Birden çok paket kaynağından salt-okunur tarama; seçilenleri kendi paket yöneticisiyle güncelleme, pin yönetimi, yok sayılan güncellemeler, paket ayrıntıları, kuyruk iptali ve yeniden deneme. |
| **Kurulu Uygulamalar** | Kayıt defterinden uygulama listesi; açık onaylı kaldırma, üretici kaldırıcısı yoksa winget yedeği, kalıntı taraması ve geri dönüşüm/kalıcı silme seçimi. |
| **Yazılım Yedeği** | `winget export` ile paket listesi yedeği; seçmeli `winget import` geri yükleme, 1–50 yedek saklama. |
| **Uygulama Kütüphanesi** | 9 kategoride 297 doğrulanmış uygulama kaydı; kategori/kaynak filtreleri ve toplu yükleme. |
| **Uygulama Ara** | winget kataloğunda arama, indirme ve kurulum. |
| **Başlangıç / Gelişmiş Başlangıç** | Windows ile açılan uygulamalar, zamanlı görevler, servisler, Winlogon/WMI kalıcılığı; yedekli aç/kapat. |
| **Disk Temizleme** | Güvenli önbellek kategorilerini tarar; yalnızca açık onayla temizler ve her işlemi JSONL kaydına yazar. |
| **Dosya Tarayıcı / Disk Analizi** | Yinelenen (SHA-256), büyük ve boş dosyalar; salt-okunur alan analizi. |
| **Sistem Onarımı** | `sfc`, DISM, geri yükleme noktası, salt-okunur tanılama, Windows Update/ağ onarımı; yedek zorunlu. |
| **Sürücüler** | Kurulu sürücüleri listeler; Windows Update Agent ile güncelleme, isteğe bağlı `dism` yedeği. |
| **Güvenlik Duvarı** | Gelen kuralları denetler; geniş kapsam ve imzasız ikilileri işaretler; silmeden önce JSON yedeği. |
| **Kötü Amaçlı Yazılım** | Sekiz yerel salt-okunur motor; Windows'ta seçili bulgular için karantina, geri yükleme veya kalıcı silme. Antivirüs yerine geçmez. |
| **Kayıt Defteri** | Dokuz kapsamda salt-okunur tarama; yalnızca kanıtlanmış bozuk girdiler zorunlu `.reg` yedeği ve onayla düzeltilir. |
| **Zamanlama** | Altı hazır plan (haftalık/günlük/aylık/özel temizlik, güncelleme denetimi, paket yedeği); "Şimdi çalıştır" ile test. |
| **Sistem Ayarları / Profiller / DNS** | Tersine çevrilebilir ayarlar, hazır optimizasyon profilleri ve gecikme ölçümlü DNS karşılaştırma; her değişiklikte yedek. |
| **Gizlilik / Sağ tık / Hata Ayıklama** | Gizlilik ayarları, Windows 10/11 sağ tık menüsü geçişi ve "kuruluşunuz tarafından yönetiliyor" düzeltme dosyaları. |
| **Ayarlar** | Dil, tema, başlangıç davranışı, hariç tutulanlar, gerekli bileşenler, güncelleme, yedek klasörleri, destek ve lisans bağlantıları. |
| **POSIX Denetimi** (macOS/Linux) | Başlangıç öğeleri, servisler, ağ bağlantıları, gizlilik ayarları, imza kontrolleri ve temizlik adayları salt-okunur raporlanır. |

## 🔐 Güvenlik yaklaşımı

- Yönetici onayı, açık kullanıcı onayı ve zorunlu yedek: yedek alınamazsa değişiklik yapılmaz.
- Kayıt defteri taraması salt okunurdur; `UserChoice`, COM/CLSID, servis, SharedDLLs, yazı tipi ve ODBC
  kayıtları otomatik değiştirilmez.
- Disk temizleme `WinSxS`, `C:\Windows\Installer`, `catroot2`, sistem birimi bilgileri ve Geri Dönüşüm
  Kutusu'nu doğrudan hedeflemez.
- Arka planda indirilen güncellemeler SHA-512 ile doğrulanır; özet uyuşmazsa kurulum başlamaz.
- Harici bağlantılar yalnızca onaylı HTTPS adreslerinde açılır.
- macOS ve Linux'ta yazma kanalları ve self-update kapalıdır.

## 🔄 Güncelleme

- **Windows:** Uygulama açılışta yeni sürümü denetler (ayarlanabilir). İndirme ve kurulum yalnızca
  onayınızla başlar; dosya SHA-512 ile doğrulanır ve NSIS kurucusu sessiz modda çalışır. Portable
  sürümde indirilen dosyayı elle kopyalamanız istenir.
- **macOS / Linux:** Self-update kapalıdır; yeni sürümü indirme portalından elle alın.

## ❓ Sık sorulan sorular

**İki pencere açılır mı?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; simgeye çift tıklamak veya tepsi menüsünden
**Pencereyi göster** seçmek pencereyi geri getirir. Tamamen çıkmak için tepsi menüsündeki **Çıkış** kullanılır.

**Yükseltmede verilerim silinir mi?** Hayır. Kullanıcı ayarları, yedekler ve karantina korunur
(`deleteAppDataOnUninstall: false`).

**winget kurulu değilse?** Kurulum dosyası winget'i algılar ve eksikse resmi kaynaktan kurar. Başarısız
olursa **Ayarlar → Gerekli bileşenler** bölümünden yeniden deneyebilirsiniz. Portable sürümde kurulumu siz başlatırsınız.

**Hangi paket yöneticileri desteklenir?** Windows'ta winget, Chocolatey, npm, Scoop; ayrıca platforma göre
Homebrew, MacPorts, apt, dnf, pacman, flatpak, snap, pip, uv, Bun, .NET Tool ve PowerShell Gallery.
macOS/Linux'ta sistem paket yöneticileri yalnızca salt-okunur arama/listeleme için kullanılır.

**Yönetici izni neden gerekli?** Sürücü kurulumu, geri yükleme noktası, güvenlik duvarı ve kayıt defteri
işlemleri yükseltilmiş oturum gerektirir. Uygulama her açılışta UAC onayı ister.

**macOS/Linux'ta yazma işlemi var mı?** Hayır. Kayıt defteri, UAC, servis ve paket kurulumu gibi yazma
sekmeleri gizlidir; taramalar salt okunurdur.

## 🩺 Sorun giderme

- **Uygulama açılmıyor:** UAC onayını reddetmediğinizden emin olun. SmartScreen/Gatekeeper uyarısını
  "Yine de aç" ile geçin.
- **macOS "uygulama hasarlı" diyorsa:** İmzasız paketlerde görülebilir. Terminalde
  `xattr -cr "/Applications/Pars Sistem Yöneticisi.app"` çalıştırıp yeniden açmayı deneyin.
- **winget bulunamıyor:** **Ayarlar → Gerekli bileşenler** üzerinden yeniden kurun; Windows Update'i güncelleyin.
- **Güncelleme indirilemiyor:** Ağ bağlantısını, hedef sürücüde boş alanı ve güncelleme kaynağını kontrol edin.
  Özet uyuşmazlığında dosya otomatik silinir.
- **Linux AppImage açılmıyor:** `chmod +x` uygulayın; sandbox hatalarında `--no-sandbox` deneyin.
- Günlükler ve yedekler `%LOCALAPPDATA%\ParsSistemYoneticisi\` (Windows) altındadır.

## 🔗 Bağlantılar

- [Depo ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Son sürüm](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [İndirme sayfası](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Tanıtım sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyonetici.blogspot.com/)

## ☕ Destek ve lisans

Gönüllü destek: [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici). Temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile
dağıtılır. Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.

---

<a id="english"></a>

# 🇬🇧 Pars System Manager — User Guide

**Language / Dil:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

A system-maintenance and software-management panel for Windows, macOS and Linux. Windows provides
winget-based write features; macOS and Linux run a read-only core. Current version: **2.0.8**.

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [Download portal](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)

## ⬇️ Installation

1. Download the package for your OS from the [latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. **Windows:** run `Pars.Sistem.Yoneticisi.Setup.<version>.exe` and approve UAC. Existing data is kept
   on upgrade. If winget is missing, the installer sets it up silently from Microsoft's official source.
   Use `ParsSistemYoneticisi-Portable.exe` for the no-install build.
3. **macOS:** download the arm64 or x64 `.dmg` / `.zip` and install with drag and drop. Packages are
   unsigned, so allow them under **System Settings → Privacy & Security → Open Anyway**.
4. **Linux:** `chmod +x` the AppImage and run it, or install the `.deb` with
   `sudo apt install ./Pars.Sistem.Yoneticisi-<version>-x64.deb`.
5. Verify the download with the SHA-256 checksums on the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
   or the release's `SHA256SUMS-*.txt` files.

## 🚀 First steps

- The app runs elevated on Windows and requests UAC approval at every launch.
- Tabs are grouped under **General**, **Software Management**, **System Maintenance**, **Security**,
  **Personalization** and **Configuration**; Settings is pinned at the bottom-left.
- In **Settings** you can change the interface language (Turkish, English and 55 Electron language-pack
  languages), the theme (Light Mode or Fluent Amber), exclusions and the update source.
- Every file, folder or registry change asks for confirmation, and nothing is changed if a backup fails.

## 🧩 Features

- **Software:** multi-source update scanning and updating, installed-app management with confirmed
  uninstall, package backup/restore, a 297-app library and app search.
- **Maintenance:** disk cleanup, duplicate/large/empty file scanning, disk analysis, system repair,
  drivers, startup and scheduled-task management, scheduled maintenance.
- **Security:** firewall audit, an eight-engine read-only malware scan (with quarantine, restore and
  permanent deletion for selected findings on Windows), registry audit and POSIX Audit on macOS/Linux.
- **Personalization:** reversible system settings, optimization profiles, DNS comparison, privacy
  settings and the Windows 10/11 context-menu switch.
- **Configuration:** language, theme, startup behavior, exclusions, required components, update
  settings, backup folders and license/support links.

## 🔐 Security

- Admin approval, explicit user consent and mandatory backups; no change is made when a backup fails.
- Registry scanning is read-only; `UserChoice`, COM/CLSID, service, SharedDLLs, font and ODBC entries are
  never changed automatically.
- Disk cleanup never targets `WinSxS`, `C:\Windows\Installer`, `catroot2`, System Volume Information or
  the Recycle Bin directly.
- Downloaded updates are verified with SHA-512; installation does not start on a mismatch.
- External links open only on allowlisted HTTPS addresses.
- Write channels and self-update are disabled on macOS and Linux.

## 🔄 Updates

- **Windows:** the app checks for updates at startup (configurable). Download and installation start only
  with your approval; the file is SHA-512 verified and the NSIS installer runs silently.
- **macOS / Linux:** self-update is disabled; get new versions from the download portal.

## ❓ FAQ

**Do two windows open?** No. Single-instance mode brings the existing window to the front.

**Where is the tray icon?** Minimizing sends the window to the tray; double-click the icon or choose
**Show window**. Use **Exit** in the tray menu to quit completely.

**Is my data removed on upgrade?** No. User settings, backups and quarantine are preserved.

**What if winget is missing?** The installer detects it and sets it up from the official source; retry
from **Settings → Required components** if that fails.

**Which package managers are supported?** winget, Chocolatey, npm and Scoop on Windows, plus Homebrew,
MacPorts, apt, dnf, pacman, flatpak, snap, pip, uv, Bun, .NET Tool and PowerShell Gallery depending on
platform. macOS/Linux system managers are read-only search/listing tools.

**Are there write actions on macOS/Linux?** No. Registry, UAC, service and package-install tabs are
hidden and scans are read-only.

## 🩺 Troubleshooting

- **App does not start:** make sure UAC was approved and bypass SmartScreen/Gatekeeper with "Open anyway".
- **macOS reports the app is damaged:** common with unsigned packages; run
  `xattr -cr "/Applications/Pars Sistem Yöneticisi.app"` in Terminal and reopen.
- **winget not found:** reinstall it from **Settings → Required components** and update Windows.
- **Update cannot be downloaded:** check the connection, free space on the target drive and the update
  source. A checksum mismatch deletes the file automatically.
- **Linux AppImage does not start:** apply `chmod +x`; try `--no-sandbox` if the sandbox fails.

## 🔗 Links

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [All releases](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Project website](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger announcement page](https://parssistemyonetici.blogspot.com/)

## ☕ Support and license

Voluntary support: [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici). Core features are free.

Distributed under the [MIT License](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE).
Copyright (c) 2026 Pars Sistem Yöneticisi. Third-party components keep their own licenses.
