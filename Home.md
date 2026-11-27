<a id="turkce"></a>

# 🇹🇷 Pars Sistem Yöneticisi — Kullanım Kılavuzu

**Dil / Language:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

Windows 10 (1809+) / Windows 11 x64 için winget tabanlı sistem bakım ve yazılım yöneticisi paneli. Güncel sürüm: **1.4.0**.

## ⬇️ Hızlı başlangıç

1. [Son sürümü indirin](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. `Pars.Sistem.Yoneticisi.Setup.1.4.0.exe` dosyasını çalıştırın ve UAC onayını verin. Kurulum eski sürümü algılar; yükseltmede kaldırıp yeniden kurar, uygulama verilerinizi korur. Kurucu `winget.exe` eksikse Microsoft.WinGet.Client üzerinden resmi kaynaktan sessizce kurar; kurulum başarısız olsa bile uygulama yarım kalmaz.
3. Kurulum gerektirmeyen sürüm için `ParsSistemYoneticisi-Portable.exe` dosyasını kullanın. Portable sürümde winget eksikse **Ayarlar → Gerekli bileşenler** panelinden kurabilirsiniz.
4. İndirilen dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) veya aşağıdaki SHA-256 özetleriyle doğrulayabilirsiniz.

İmzasız dağıtım nedeniyle SmartScreen uyarısı çıkabilir; özet doğrulaması dosyanın bütünlüğünü gösterir.

## 🆕 1.4.0’da yenilikler

- **Sekiz salt-okunur güvenlik motoru:** signatures, heuristics, scripts, integrity, persistence, defender, hosts ve browser. Her motor ayrı izlenir ve iptal edilebilir; scanned alanı gerçek incelenen nesne sayısını gösterir.
- **Bulgu raporu:** Arama, motor/ciddiyet filtreleri, metin ve JSON dışa aktarma; bulgu başlıkları ve ayrıntıları İngilizcede çevrilir.
- **Tam İngilizce denetimi:** Ana süreç mesajları, doğrulama hataları, güncelleyici iletileri ve 480 anahtarlık uygulama kataloğu İngilizceye taşındı.
- **Renkli ikonlar:** Katalog kartlarında renkli favicon; kurulu uygulama ikonu DisplayIcon üzerinden 500 uygulamaya kadar çıkarılıyor.
- **Güncelleme sonrası yeniden başlatma:** NSIS kurulumu tamamlandığında uygulama kendiliğinden açılır; portable sürümde otomatik yeniden başlatma yoktur.
- **Güvenlik modeli korundu:** Yönetici izni, açık onay, zorunlu yedek, salt-okunur tarama, timeout’lar ve dışlanan yollar değişmedi.

**1.3.0’dan gelenler:**

- **Uygulama ikonları tamamlandı:** 249 uygulamanın 35 mevcut ikonu denetlendi; 127 uygulamaya yeni ikon eklendi, 7 bozuk favicon düzeltildi. Kütüphane kartlarında eksik veya hatalı logo kalmadı.
- **Doğrulanmış ikon kaynakları:** 155 uygulama Simple Icons vektör logosu (sabit sürüm `16.38.1`), 6 uygulama doğrulanmış doğrudan URL, 1 uygulama yerel SVG kullanıyor. Toplam 162 açık ikon ve 87 çalışan favicon yedeği var; tüm adresler HTTP 200 doğrulandı.
- **Kapsamlı tarama:** Geçersiz marka slug’ı 0, bozuk doğrudan ikon 0, bozuk favicon 0. PotPlayer’ın bağlantı sıfırlayan favicon adresi çalışan bir servisle değiştirildi.
- **Yeni ekran görüntüleri:** Anasayfa, Güncellemeler, Kurulu Uygulamalar, Uygulama Kütüphanesi ve Sağ tık menüsü görselleri 1.3.0 arayüzünden yeniden alındı.
- **1.2.0’dan gelenler:** Vektör arayüz ikonları, 249 uygulamalık katalog ve winget eksikse resmi kaynaktan otomatik kurulum sürüyor.

- **Kurucuya winget kurulumu eklendi:** NSIS, dosyalar kopyalandıktan sonra `winget.exe` varlığını denetler. Eksikse gömülü `install-winget.ps1` betiğini yönetici yetkisiyle ve konsol penceresi açmadan çalıştırır; Microsoft.WinGet.Client ile `Repair-WinGetPackageManager -AllUsers` uygular ve sonucu doğrular.
- **Sessiz güncellemeyle uyumlu:** `/S --updated` sırasında ek pencere veya onay kutusu çıkmaz; kurucunun UAC onayı yeterlidir.
- **Hata toleransı:** winget kurulamazsa uygulama kurulumu tamamlanır, NSIS günlüğüne uyarı yazılır ve **Gerekli bileşenler** panelinden yeniden denenebilir.
- **1.0.9 / 1.0.8’den gelenler:** Sürüm etiketleri tüm kanallarda aynıdır; indirme bağlantıları doğrudan GitHub Releases adreslerini kullanır; Uygulama Kütüphanesi kartları kategori başlıklarıyla gruplanır, kurulum hata bildirimi ve disk alanı kontrolü etkindir.
- **Güvenlik modeli korundu:** Yönetici izni, açık onay, zorunlu yedek, salt-okunur tarama varsayılanı ve korumalı kayıt/klasör kuralları değişmedi.

## 🧩 Ne yapabilir?

| Alan | Açıklama |
| --- | --- |
| **Anasayfa** | CPU, RAM, boş depolama ve disk birim adları; sistem özeti. |
| **Kurulu Uygulamalar** | Yüklü yazılımları listeler, kaldırma ve detayları sunar. |
| **Güncellemeler** | winget yanında Chocolatey, npm ve Scoop kaynaklarından da salt-okunur tarama; ikonlar ve mevcut sürüm rozeti. |
| **Kötü Amaçlı Yazılım** | Sekiz yerel, salt-okunur motor; arama/filtre ve metin/JSON raporu. Dosya silmez, işlem sonlandırmaz, kayıt yazmaz. |
| **Uygulama Kütüphanesi** | Kategorilere göre gruplanmış önerilen yazılımlar; seçip toplu yükleme. |
| **Disk Temizleme** | Güvenli önbellek klasörleri; koruma ve açık onay. |
| **Kayıt Defteri** | Salt okunur tarama, zorunlu `.reg` yedeğiyle sınırlı düzeltme. |
| **Yedekleme / Geri Yükleme** | `winget export` ile paket listesi yedeği, seçmeli geri yükleme. |
| **Dosya Tarayıcı / Disk Analizi** | Yinelenen, büyük ve boş dosyalar; salt okunur alan analizi. |
| **Başlangıç, Hizmetler, Ağ, Gizlilik** | Gelişmiş denetim; değişikliklerde onay ve yedek. |

## 🔐 Güvenlik yaklaşımı

- Uygulama yönetici olarak çalışır; yıkıcı işlemlerde açık onay istenir.
- Kayıt defteri taraması varsayılan olarak salt okunurdur. `UserChoice`, COM/CLSID, hizmetler, SharedDLLs, yazı tipleri ve ODBC otomatik silinmez.
- Yedek alınamazsa değişiklik yapılmaz; yedekler `%LOCALAPPDATA%\ParsSistemYoneticisi\` altında tutulur.
- Disk temizlemede `WinSxS`, `C:\Windows\Installer`, `catroot2`, sistem birimi bilgileri ve doğrudan Geri Dönüşüm Kutusu hedeflenmez.
- İndirilen güncelleme dosyaları SHA-512 ile doğrulanır; özet uyuşmazsa kurulum başlamaz.
- Dış bağlantılar yalnızca onaylı HTTPS adreslerinde açılır.
- Kurumsal sessiz bileşen kurulum varsayılan olarak açılmadıkça paket yöneticileri için açık onay istenir.

## ⬇️ İndirme ve doğrulama

- **Kurulum:** `Pars.Sistem.Yoneticisi.Setup.1.4.0.exe` — 85.463.607 bayt; SHA-256: `59981085f2d3ad08b1ab516004300a27108a668073470b43ad5c1fd3c9ab445a`
- **Portable:** `ParsSistemYoneticisi-Portable.exe` — 85.249.524 bayt; SHA-256: `b8a30016cccd35a68929493ea68a5354c75fb309804fb5d92929c1feeeef4cc7`

## 🔄 Güncelleme

Uygulama, güncelleme kaynağı olarak GitHub Pages üzerindeki `downloads/latest.json` dosyasını kullanır. 1.4.0 ile kurulum tamamlandığında uygulama otomatik yeniden açılır. Yeni sürüm bildirimi geldiğinde indirme ve kurulum yalnızca sizin onayınızla başlar. Ayarlar → **Uygulama güncelleyici** ile kontrolü istediğiniz zaman tetikleyebilirsiniz. İndirilen dosya SHA-512 ile doğrulanır; yalnızca daha yeni bir sürüm varsa güncelleme önerilir.

## ❓ Sık sorulan sorular

**İki pencere açılıyor mu?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; simgeye çift tıklamak veya “Pencereyi göster” kısayolu pencereyi geri getirir.

**Verilerim yükseltmede silinir mi?** Hayır. `deleteAppDataOnUninstall: false` ayarıyla kullanıcı ayarları ve yedekler korunur.

**winget kurulu değilse ne olur?** Kurulum exe’si winget’i algılar ve eksikse Microsoft’un resmi kaynağından sessizce kurar. Başarısız olursa uygulama yine kurulur; **Ayarlar → Gerekli bileşenler** alanından yeniden deneyebilirsiniz. Portable sürümde kurulumu siz başlatırsınız.

**Hangi paket yöneticileri desteklenir?** winget, Chocolatey, npm ve Scoop. Chocolatey, npm ve Scoop taramaları yalnızca ilgili araç kuruluysa seçilebilir. PowerShell 5.1 otomatik kurulamaz; Windows güncellemelerini kullanmanız gerekir.

## 🔗 Bağlantılar

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [1.4.0 sürümü ve indirmeler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/1.4.0)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Tanıtım ve indirme sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyonetici.blogspot.com/)
- [Güvenlik ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## ☕ Destek ve lisans

Gönüllü destek için [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) bağlantısını kullanabilirsiniz. Tüm temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile dağıtılır. Telif hakkı: Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.


---

<a id="english"></a>

# 🇬🇧 Pars Sistem Yöneticisi — User Guide (English)

**Language / Dil:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

A winget-based system maintenance and software management panel for Windows 10 (1809+) / Windows 11 x64. Current version: **1.4.0**.

## ⬇️ Quick start

1. [Download the latest release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. Run `Pars.Sistem.Yoneticisi.Setup.1.4.0.exe` and approve UAC. The installer detects older versions; during an upgrade it removes and reinstalls them while preserving your application data. If `winget.exe` is missing, it installs it silently from the official Microsoft.WinGet.Client source; even if that step fails, the application install still completes.
3. For a no-install build, use `ParsSistemYoneticisi-Portable.exe`. If winget is missing in the portable build, install it from **Settings → Required components**.
4. Verify the downloaded file with the checksums on the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) or below.

Because the distribution is unsigned, SmartScreen may warn you; checksum verification confirms file integrity.

## 🆕 What's new in 1.4.0

- **Eight read-only security engines:** signatures, heuristics, scripts, integrity, persistence, defender, hosts and browser. Each engine has its own progress/cancel control; scanned reports real inspected object counts.
- **Usable findings report:** Search, engine/severity filters, text and JSON export; finding titles and details are translated in English.
- **Full English coverage:** Main-process messages, validation errors, updater communication and the 480-key application catalog are localized. No visible Turkish JSX or missing/duplicate keys remain.
- **Colorful icons:** Color favicons in the catalog; installed-app icons via DisplayIcon for up to 500 apps.
- **Restart after update:** The NSIS installer relaunches the app automatically; portable builds do not restart automatically.
- **Security model unchanged:** Administrator permission, explicit approval, mandatory backups, read-only scanning, timeouts and exclusions are unchanged.

**Carried over from 1.3.0:**

- **App icons completed:** All 35 existing icons were audited across 249 applications; 127 new icons were added and 7 broken favicon links were fixed. No missing or incorrect logos remain in the library.
- **Verified icon sources:** 155 apps use Simple Icons vector logos (pinned `16.38.1`), 6 use verified direct URLs and 1 uses a local SVG. There are 162 open icons and 87 working favicon fallbacks; every URL returned HTTP 200.
- **Full verification:** 0 invalid brand slugs, 0 broken direct icons and 0 broken favicons. PotPlayer's resetting favicon URL was replaced with a working service.
- **New screenshots:** Home, Updates, Installed Applications, Application Library and context-menu images were retaken from the 1.3.0 interface.
- **Carried over from 1.2.0:** Vector UI icons, the 249-app catalog and automatic winget installation from the official Microsoft source when missing all remain.

- **winget setup added to the installer:** after copying files, NSIS checks for `winget.exe`. If it is missing, it runs the embedded `install-winget.ps1` with administrator rights and no console window, applies `Repair-WinGetPackageManager -AllUsers` through Microsoft.WinGet.Client, and verifies the result.
- **Silent-update compatible:** during `/S --updated`, no extra window or confirmation dialog appears; the installer's UAC prompt is sufficient.
- **Fault tolerance:** if winget cannot be installed, the application installation completes, a warning is written to the NSIS log, and the operation can be retried from **Required components**.
- **Upgrading from 1.0.9 / 1.0.8:** version labels are identical across all channels; download links point directly to GitHub Releases; Application Library cards are grouped by category headings; installation error reporting and free-space checks are active.
- **Security model unchanged:** administrator permission, explicit confirmation, mandatory backups, read-only scanning by default and protected registry/folder rules are unchanged.

## 🧩 What it can do

| Area | Description |
| --- | --- |
| **Home** | CPU, RAM, free storage and disk volume names; system summary. |
| **Installed Apps** | Lists installed software with uninstall and details. |
| **Updates** | Read-only scanning from winget plus Chocolatey, npm and Scoop; icons and current-version badge. |
| **Malware** | Eight local read-only engines with search/filter and text/JSON reports; no file deletion, process termination or registry writes. |
| **Application Library** | Recommended software grouped by category; select and install in bulk. |
| **Disk Cleanup** | Safe cache folders with protection and explicit approval. |
| **Registry** | Read-only scanning; limited fixes with a mandatory `.reg` backup. |
| **Backup / Restore** | Package-list backup with `winget export` and selective restore. |
| **File Scanner / Disk Analysis** | Duplicate, large and empty files; read-only space analysis. |
| **Startup, Services, Network, Privacy** | Advanced auditing; approval and backup for changes. |

## 🔐 Security approach

- The app runs as administrator; destructive operations require explicit approval.
- Registry scanning is read-only by default. `UserChoice`, COM/CLSID, services, SharedDLLs, fonts and ODBC entries are never deleted automatically.
- If a backup cannot be created, no change is made; backups are stored under `%LOCALAPPDATA%\ParsSistemYoneticisi\`.
- Disk cleanup never targets `WinSxS`, `C:\Windows\Installer`, `catroot2`, system volume information or the Recycle Bin directly.
- Downloaded update files are verified with SHA-512; installation does not start if the checksum does not match.
- External links open only on approved HTTPS addresses.
- Package managers require explicit approval unless enterprise silent component installation is enabled.

## ⬇️ Download and verification

- **Installer:** `Pars.Sistem.Yoneticisi.Setup.1.4.0.exe` — 85,463,607 bytes; SHA-256: `59981085f2d3ad08b1ab516004300a27108a668073470b43ad5c1fd3c9ab445a`
- **Portable:** `ParsSistemYoneticisi-Portable.exe` — 85,249,524 bytes; SHA-256: `b8a30016cccd35a68929493ea68a5354c75fb309804fb5d92929c1feeeef4cc7`

## 🔄 Updates

The app uses `downloads/latest.json` on GitHub Pages as its update source. With 1.4.0 the app relaunches automatically after the installer finishes. When a new release notification arrives, downloading and installation start only with your approval. You can trigger the check any time via Settings → **App updater**. The downloaded file is verified with SHA-512; an update is offered only when a newer version is available.

## ❓ Frequently asked questions

**Do two windows open?** No. Single-instance mode detects the second launch and brings the existing window to the front.

**Where is the tray icon?** When minimized, it goes to the system tray; double-clicking the icon or using the “Show window” shortcut restores the window.

**Is my data deleted during an upgrade?** No. With `deleteAppDataOnUninstall: false`, user settings and backups are preserved.

**What if winget is not installed?** The setup exe detects winget and installs it silently from Microsoft's official source if missing. If that fails, the app still installs; retry from **Settings → Required components**. In the portable build, you start the installation yourself.

**Which package managers are supported?** winget, Chocolatey, npm and Scoop. Chocolatey, npm and Scoop scans are selectable only when the corresponding tool is installed. PowerShell 5.1 cannot be installed automatically; use Windows updates.

## 🔗 Links

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [1.4.0 release and downloads](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/1.4.0)
- [All releases](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Website and download portal](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger announcement page](https://parssistemyonetici.blogspot.com/)
- [Security and source code](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## ☕ Support and license

You can use the [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) link for voluntary support. All core features are free.

The project is distributed under the [MIT License](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE). Copyright: Copyright (c) 2026 Pars Sistem Yöneticisi. Third-party components are subject to their own licenses.
