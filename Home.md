<a id="turkce"></a>

# Pars Sistem Yöneticisi — Kullanım Kılavuzu

**Dil / Language:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

Windows 10/11 için sistem bakımı ve yazılım yönetimi paneli. Uygulama yalnızca Windows için derlenir; yazma işlemleri açık onay, geri yükleme noktası ve zorunlu yedekle yapılır. Güncel sürüm: **3.2.0**. Arayüzde `Ctrl+K` komut paleti, Açık/Koyu/Sistem teması ve beş aksan rengi bulunur.

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Son sürüm](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [İndirme portalı](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)

## ⬇️ Kurulum

1. [Son release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest) sayfasından `Pars.Sistem.Yoneticisi.Setup.<sürüm>.exe` dosyasını indirin.
2. Kurulumu çalıştırıp UAC onayı verin. Eski sürüm algılanırsa uygulama verileri korunarak yükseltilir. winget eksikse kurucu resmi Microsoft kaynağından sessizce kurar; başarısız olursa uygulama yine kurulur.
3. Kurulum gerektirmeyen sürüm için `ParsSistemYoneticisi-Portable.exe` kullanın. Portable sürümde eksik bileşenleri **Ayarlar → Gerekli bileşenler** bölümünden kurabilirsiniz.
4. İndirdiğiniz dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) SHA-256 özetleriyle veya release içindeki `SHA256SUMS-Windows.txt` dosyasıyla doğrulayın.

Paketler imzasızdır; SmartScreen uyarısı görülebilir. Özet doğrulaması dosya bütünlüğünü kontrol eder.

## 🚀 İlk kullanım

- Uygulama yönetici olarak açılır; her başlatmada UAC onayı istenir.
- Sol menü sekmeleri **Genel**, **Yazılım Yönetimi**, **Sistem Bakımı**, **Optimizasyon & Ağ**, **Güvenlik** ve **Yapılandırma** gruplarında toplanır. Ayarlar sol alt köşededir.
- **Ayarlar** bölümünden dili (Türkçe, İngilizce ve Electron dil paketlerindeki 55 dil), temayı (Açık / Koyu / Sistem), aksan rengini (Amber, Mavi, Yeşil, Mor, Gül), hariç tutulan klasörleri ve güncelleme kaynağını değiştirebilirsiniz.
- `Ctrl+K` komut paletiyle sekmeler arasında arama yapıp klavyeyle gezinebilirsiniz.
- Dosya, klasör veya kayıt defteri değiştiren işlemlerde onay penceresi çıkar; yedek alınamazsa işlem yapılmaz.

## 🧩 Özellikler

| Alan | Ne yapar? |
| --- | --- |
| **Anasayfa** | CPU, RAM, seçili sürücüde boş alan kartları ve sistem özeti. |
| **Güncellemeler** | winget, Chocolatey, npm, Scoop ve pip kaynaklarından salt-okunur tarama; seçilenleri güncelleme, pin yönetimi, yok sayılanlar, paket ayrıntıları, kuyruk iptali ve yeniden deneme. |
| **Kurulu Uygulamalar** | Kayıt defterinden uygulama listesi; açık onaylı kaldırma, üretici kaldırıcısı yoksa winget yedeği, kalıntı taraması, geri dönüşüm veya kalıcı silme seçimi. |
| **Yazılım Yedeği** | `winget export` ile yedek, seçmeli `winget import` geri yükleme, 1–50 yedek saklama. |
| **Uygulama Kütüphanesi** | Kategorilere ayrılmış doğrulanmış uygulama kataloğu; kaynak/kategori filtreleri, hazır kitler ve toplu yükleme. Alt panelde seçilenler ve Yükle düğmesi. |
| **Uygulama Ara** | Çoklu kaynakta arama, indirme ve kurulum. |
| **Başlangıç / Gelişmiş Başlangıç** | Windows ile açılan uygulamalar, zamanlı görevler, servisler, Winlogon/WMI kalıcılığı; yedekli aç/kapat. |
| **Disk Temizleme** | Güvenli önbellek kategorilerini tarar; yalnızca açık onayla temizler, her işlemi JSONL kaydına yazar. |
| **Dosya Tarayıcı / Disk Analizi** | Yinelenen (SHA-256), büyük ve boş dosyalar; salt-okunur alan analizi. |
| **Sistem Onarımı** | `sfc`, DISM, geri yükleme noktası, salt-okunur tanılama, Windows Update/ağ onarımı; yedek zorunlu. |
| **Sürücüler** | Kurulu sürücüler; Windows Update Agent ile güncelleme, isteğe bağlı `dism` yedeği. |
| **Güvenlik Duvarı** | Gelen kuralları denetler; geniş kapsamı ve imzasız ikilileri işaretler; silmeden önce JSON yedeği. |
| **Kötü Amaçlı Yazılım** | Sekiz yerel motor; seçili bulgular için açık onayla karantina, geri yükleme veya kalıcı silme. Antivirüs yerine geçmez. |
| **Kayıt Defteri** | Dokuz kapsamda salt-okunur tarama; yalnızca kanıtlanmış bozuk girdiler zorunlu `.reg` yedeği ve onayla düzeltilir. |
| **Zamanlama** | Hazır temizlik/güncelleme/yedek planları; "Şimdi çalıştır" ile test. |
| **Sistem Ayarları / Profiller / DNS** | Tersine çevrilebilir ayarlar, hazır optimizasyon profilleri ve gecikme ölçümlü DNS karşılaştırma; her değişiklikte yedek. |
| **Gizlilik / Sağ tık / Hata Ayıklama** | Gizlilik ayarları, Windows 10/11 sağ tık menüsü geçişi ve "kuruluşunuz tarafından yönetiliyor" düzeltme dosyaları. |
| **İşlem Yöneticisi / Güç Planı** | Gerçek CPU ve bellek kullanımıyla işlem listesi; güç planlarını listeleme ve aktifleştirme. |
| **Ayarlar** | Dil, tema, başlangıç davranışı, hariç tutulanlar, gerekli bileşenler, güncelleme, yedek klasörleri, destek ve lisans bağlantıları. |

## 🔐 Güvenlik yaklaşımı

- Yönetici onayı, açık kullanıcı onayı ve zorunlu yedek: yedek alınamazsa değişiklik yapılmaz.
- Kayıt defteri taraması salt okunurdur; `UserChoice`, COM/CLSID, servis, SharedDLLs, yazı tipi ve ODBC kayıtları otomatik değiştirilmez.
- Disk temizleme `WinSxS`, `C:\Windows\Installer`, `catroot2`, sistem birimi bilgileri ve Geri Dönüşüm Kutusu'nu doğrudan hedeflemez.
- İndirilen güncellemeler SHA-512 ile doğrulanır; özet uyuşmazsa kurulum başlamaz.
- Harici bağlantılar yalnızca onaylı HTTPS adreslerinde açılır.
- Tüm IPC argümanları ana süreçte şemalarla doğrulanır.

## 🔄 Güncelleme

Uygulama açılışta yeni sürümü denetler (ayarlanabilir). İndirme ve kurulum yalnızca onayınızla başlar; dosya SHA-512 ile doğrulanır ve NSIS kurucusu sessiz modda çalışır. Portable sürümde indirilen dosyayı elle kopyalamanız istenir.

## ❓ Sık sorulan sorular

**İki pencere açılır mı?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; çift tıklamak pencereyi geri getirir. Tamamen çıkmak için tepsi menüsündeki **Çıkış** kullanılır.

**Yükseltmede verilerim silinir mi?** Hayır. Ayarlar, yedekler ve karantina korunur (`deleteAppDataOnUninstall: false`).

**winget kurulu değilse?** Kurulum dosyası winget'i algılar ve eksikse resmi kaynaktan kurar. Başarısız olursa **Ayarlar → Gerekli bileşenler** bölümünden yeniden deneyebilirsiniz.

**Hangi paket kaynakları desteklenir?** winget, Chocolatey, npm, Scoop, pip, uv, Bun, .NET Tool ve PowerShell Gallery.

**Yönetici izni neden gerekli?** Sürücü kurulumu, geri yükleme noktası, güvenlik duvarı ve kayıt defteri işlemleri yükseltilmiş oturum gerektirir.

## 🩺 Sorun giderme

- **Uygulama açılmıyor:** UAC onayını reddetmediğinizden emin olun; SmartScreen uyarısını "Yine de çalıştır" ile geçin.
- **winget bulunamıyor:** **Ayarlar → Gerekli bileşenler** üzerinden yeniden kurun; Windows Update'i güncelleyin.
- **Güncelleme indirilemiyor:** Ağ bağlantısını, hedef sürücüde boş alanı ve güncelleme kaynağını kontrol edin. Özet uyuşmazlığında dosya otomatik silinir.
- **Kayıt defteri taraması hata veriyorsa:** Uygulamayı güncelleyin; hata sürerse yedek klasörünün (`%LOCALAPPDATA%\ParsSistemYoneticisi\registry_backups`) yazılabilir olduğunu kontrol edin.
- Ayarlar ve yedekler `%APPDATA%\pars-sistem-yoneticisi-ts` ve `%LOCALAPPDATA%\ParsSistemYoneticisi` altındadır.

## 🔗 Bağlantılar

- [Depo ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Son sürüm](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [İndirme sayfası](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Tanıtım sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyoneticisi.blogspot.com/)

## ☕ Destek ve lisans

Gönüllü destek: [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici). Temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile dağıtılır. Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.

---

<a id="english"></a>

# 🇬🇧 Pars System Manager — User Guide

**Language / Dil:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

A system-maintenance and software-management panel for Windows 10/11. The application is built for Windows only; write actions require explicit consent, a restore point and mandatory backups. Current version: **3.2.0**. The interface offers a `Ctrl+K` command palette, Light/Dark/System theme modes and five accent colors.

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [Download portal](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)

## ⬇️ Installation

1. Download `Pars.Sistem.Yoneticisi.Setup.<version>.exe` from the [latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. Run the installer and approve UAC. Existing data is kept on upgrade. If winget is missing, the installer sets it up silently from Microsoft's official source; the app still installs if that fails.
3. Use `ParsSistemYoneticisi-Portable.exe` for the no-install build. Install missing components from **Settings → Required components**.
4. Verify the download with the SHA-256 checksums on the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) or the release's `SHA256SUMS-Windows.txt`.

Packages are unsigned, so SmartScreen may warn you; checksum verification confirms file integrity.

## 🚀 First steps

- The app runs elevated and requests UAC approval at every launch.
- Tabs are grouped under **General**, **Software Management**, **System Maintenance**, **Optimization & Network**, **Security** and **Configuration**; Settings is pinned at the bottom-left.
- In **Settings** you can change the language (Turkish, English and 55 Electron language-pack languages), the theme (Light / Dark / System), the accent color (Amber, Blue, Green, Purple, Rose), exclusions and the update source.
- Press `Ctrl+K` to search and navigate tabs from the command palette.
- Every file, folder or registry change asks for confirmation, and nothing is changed if a backup fails.

## 🧩 Features

- **Software:** multi-source update scanning (winget, Chocolatey, npm, Scoop, pip), installed-app management with confirmed uninstall, package backup/restore, a verified app library with kits and app search.
- **Maintenance:** disk cleanup, duplicate/large/empty file scanning, disk analysis, system repair, drivers, startup and scheduled-task management.
- **Security:** firewall audit, an eight-engine malware scan (with quarantine, restore and permanent deletion for selected findings), registry audit.
- **Personalization:** reversible system settings, optimization profiles, DNS comparison, privacy settings and the Windows 10/11 context-menu switch.
- **Tools:** process manager, power-plan manager, scheduled maintenance, local API server and a CLI.

## 🔐 Security

- Admin approval, explicit user consent and mandatory backups; no change is made when a backup fails.
- Registry scanning is read-only; `UserChoice`, COM/CLSID, service, SharedDLLs, font and ODBC entries are never changed automatically.
- Disk cleanup never targets `WinSxS`, `C:\Windows\Installer`, `catroot2`, System Volume Information or the Recycle Bin directly.
- Downloaded updates are verified with SHA-512; installation does not start on a mismatch.
- External links open only on allowlisted HTTPS addresses.
- Every IPC argument is schema-validated in the main process.

## 🔄 Updates

The app checks for updates at startup (configurable). Download and installation start only with your approval; the file is SHA-512 verified and the NSIS installer runs silently. In the portable build you are asked to copy the file manually.

## ❓ FAQ

**Do two windows open?** No. Single-instance mode brings the existing window to the front.

**Where is the tray icon?** Minimizing sends the window to the tray; double-click to restore it. Use **Exit** in the tray menu to quit completely.

**Is my data removed on upgrade?** No. Settings, backups and quarantine are preserved.

**What if winget is missing?** The installer sets it up from the official source; retry from **Settings → Required components** if that fails.

**Which package sources are supported?** winget, Chocolatey, npm, Scoop, pip, uv, Bun, .NET Tool and PowerShell Gallery.

## 🩺 Troubleshooting

- **App does not start:** make sure UAC was approved and bypass SmartScreen with "Run anyway".
- **winget not found:** reinstall it from **Settings → Required components** and update Windows.
- **Update cannot be downloaded:** check the connection, free space on the target drive and the update source. A checksum mismatch deletes the file automatically.
- Settings and backups live under `%APPDATA%\pars-sistem-yoneticisi-ts` and `%LOCALAPPDATA%\ParsSistemYoneticisi`.

## 🔗 Links

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest)
- [All releases](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Project website](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger announcement page](https://parssistemyoneticisi.blogspot.com/)

## ☕ Support and license

Voluntary support: [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici). Core features are free.

Distributed under the [MIT License](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE). Copyright (c) 2026 Pars Sistem Yöneticisi. Third-party components keep their own licenses.
