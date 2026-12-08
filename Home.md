<a id="turkce"></a>

# 🇹🇷 Pars Sistem Yöneticisi — Kullanım Kılavuzu

**Dil / Language:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

Windows, macOS ve Linux için sistem bakım ve yazılım yöneticisi paneli. Windows’ta winget tabanlı yazma özellikleri; macOS ve Linux’ta salt-okunur çekirdek. Güncel birleşik sürüm: **2.0.6** (GitHub Latest).

## 🆕 2.0.6 birleşik sürümü

- **15 yeni özellik:** Klavye kısayolları, işlem geri alma, bildirim geçmişi, kopyalama düğmeleri, yazı tipi ölçeği, otomatik tema, sistem sağlık puanı, HTML rapor dışa aktarma, ayarları dışa/içe aktarma, zamanlanmış otomatik tarama, süreç yöneticisi, güç planı seçimi, komut satırı arayüzü, yerel API sunucusu ve çökme raporlayıcı eklendi.
- **16 paket kaynağı:** WinGet, Scoop, Chocolatey, Homebrew, MacPorts, APT, DNF, Pacman, Flatpak, Snap, pip, uv, npm, Bun, .NET Tool ve PowerShell Gallery desteklenir. Yeni altı kaynak yalnızca arama ve güncelleme içindir; katalog listesine eklenmez.
- **Yerel API sunucusu:** Varsayılan olarak kapalıdır ve yalnızca `127.0.0.1` üzerinde dinler; Ayarlar’dan belirteçle açılır.
- **Komut satırı arayüzü:** `--cli` ile başsız listeleme, arama ve güncelleme denetimi yapılabilir.
- **Çökme raporları:** Beklenmeyen hatalar kullanıcı verisi altındaki `crash-reports` klasörüne JSON olarak yazılır.
- **Güvenlik akışı iyileştirmesi:** Geri yükleme noktası oluşturulamazsa işlem sessizce durmaz; kullanıcıya “yine de devam etmek istiyor musunuz?” onayı sorulur.
- **Üretici kaldırıcı tabanlı kalıntı temizleme:** Üretici kaldırıcısı tamamlandığında kalıntı taraması otomatik açılır; dosya veya kayıt silme yalnızca kullanıcı seçimi ve açık onayla yapılır.
- **Bekleyen yeniden başlatmalar:** 3010/1641 ve winget yeniden başlatma kodları başarı olarak işlenir; gereken yeniden başlatmalar gerçek sistem açılışına kadar takip edilir.
- **Güncelleme denetimi:** Sürüm veya paket bazında yok sayma ve geri ekleme, paket ayrıntıları, başarısız işlemleri yeniden deneme, toplu iptal ve tepsi güncelleme sayacı eklendi.
- **Disk Temizleme:** Tarama sonunda temizlenebilecek toplam alan gösterilir.
- **297 uygulamalık kütüphane:** Patch My PC’nin yayımladığı uygulama listesi esas alınarak 48 yeni kayıt eklendi; Uygulama Kütüphanesi 249’dan 297 kayda genişletildi. Yeni winget kimliklerinin tamamı paket kaynağında doğrulandı.
- **Üretici kaldırıcıları:** Kaldırma komutu artık renderer’dan alınmaz. Ana süreç `UninstallString` ve `QuietUninstallString` değerlerini kayıt defterinden yeniden okur; sessiz kaldırma açıksa sessiz komutu tercih eder, üretici kaldırıcısı yoksa winget yedek yolunu kullanır.
- **Tek release, üç platform:** Windows kurulum/portable .exe, macOS arm64/x64 .dmg + .zip ve Linux x64 AppImage + .deb dosyaları [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) altında toplanır. Önceki release’ler geçmiş olarak korunur.
- **Arayüz ve doğrulama:** Üst çubuktaki “önerilen eksik” sayacı kaldırıldı. TypeScript/Vite derlemesi, 297 kayıt için kurulum doğrulaması, kaldırma servis/IPC smoke testleri ve POSIX yazma reddi kontrolleri uygulanır.
- **Güvenlik modeli korundu:** Yönetici onayı, açık kullanıcı onayı, zorunlu yedek ve salt-okunur POSIX çekirdeği değişmedi; macOS/Linux’ta yazma kanalları ve self-update kapalıdır.

## ⬇️ Hızlı başlangıç

1. [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) sayfasından işletim sisteminize uygun dosyayı indirin.
2. **Windows:** Pars.Sistem.Yoneticisi.Setup.2.0.6.exe dosyasını çalıştırın ve UAC onayını verin. Kurulum eski sürümü algılar; yükseltmede kaldırıp yeniden kurar, uygulama verilerinizi korur. winget.exe eksikse Microsoft.WinGet.Client üzerinden resmi kaynaktan sessizce kurulur.
3. **macOS:** arm64 veya x64 için .dmg/.zip indirin; DMG’yi Sürükle & Bırak ile kurun. İmzasız paket nedeniyle Gatekeeper uyarısı normaldir; Ayarlar → Gizlilik ve Güvenlik yolundan onaylayın.
4. **Linux:** x64.AppImage dosyasını çalıştırılabilir yapıp açın veya .deb dosyasını sudo apt install ./Pars.Sistem.Yoneticisi-2.0.6-x64.deb ile kurun. apt/dnf/pacman/flatpak/snap yanında pip, uv, npm, Bun, .NET Tool ve PowerShell Gallery yalnızca salt-okunur arama/listeleme içindir; kurulum, güncelleme ve kaldırma yazma eylemleri yoktur.
5. Kurulum gerektirmeyen Windows sürümü için ParsSistemYoneticisi-Portable.exe dosyasını kullanın. Portable sürümde winget eksikse Ayarlar → Gerekli bileşenler panelinden kurabilirsiniz.
6. İndirilen dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) veya aşağıdaki SHA-256 özetleriyle doğrulayın.

İmzasız dağıtım nedeniyle SmartScreen uyarısı çıkabilir; özet doğrulaması dosyanın bütünlüğünü gösterir.

## 🆕 1.4.0’dan gelenler (geçmiş sürüm)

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
| **Kurulu Uygulamalar** | Yüklü yazılımları listeler; üreticinin kayıt defterindeki `UninstallString` / `QuietUninstallString` komutunu ana süreçte yeniden okuyarak açık onayla kaldırır, gerekirse winget yedek yolunu kullanır ve kalıntı taraması sunar. |
| **Güncellemeler** | winget yanında Chocolatey, npm ve Scoop kaynaklarından da salt-okunur tarama; ikonlar ve mevcut sürüm rozeti. |
| **Kötü Amaçlı Yazılım** | Sekiz yerel motor; arama/filtre ve metin/JSON raporu. Tarama salt okunurdur; Windows’ta seçili dosyalar açık onayla karantinaya alınabilir, geri yüklenebilir veya kalıcı silinebilir. İşlem sonlandırma ve kayıt yazma yoktur. |
| **Uygulama Kütüphanesi** | 9 kategoride **297 doğrulanmış** winget, Chocolatey, npm ve Scoop kaydı; arama, kaynak/kategori filtreleri, hazır kitler ve seçmeli toplu yükleme. |
| **Disk Temizleme** | Güvenli önbellek klasörleri; koruma ve açık onay. |
| **Kayıt Defteri** | Salt okunur tarama, zorunlu `.reg` yedeğiyle sınırlı düzeltme. |
| **Yedekleme / Geri Yükleme** | `winget export` ile paket listesi yedeği, seçmeli geri yükleme. |
| **Dosya Tarayıcı / Disk Analizi** | Yinelenen, büyük ve boş dosyalar; salt okunur alan analizi. |
| **Başlangıç, Hizmetler, Ağ, Gizlilik** | Gelişmiş denetim; değişikliklerde onay ve yedek. |

## 🔐 Güvenlik yaklaşımı

- Uygulama yönetici olarak çalışır; yıkıcı işlemlerde açık onay istenir.
- Kayıt defteri taraması varsayılan olarak salt okunurdur. `UserChoice`, COM/CLSID, hizmetler, SharedDLLs, yazı tipleri ve ODBC otomatik silinmez.
- Yedek alınamazsa değişiklik yapılmaz; yedekler `%LOCALAPPDATA%\ParsSistemYoneticisi\` altında tutulur.
- Windows’ta kötü amaçlı yazılım bulguları için karantina, geri yükleme ve kalıcı silme yalnızca seçili dosyalara ve açık onayla uygulanır; korumalı sistem yolları, sembolik bağlantılar ve hariç tutulan konumlar atlanır.
- Disk temizlemede `WinSxS`, `C:\Windows\Installer`, `catroot2`, sistem birimi bilgileri ve doğrudan Geri Dönüşüm Kutusu hedeflenmez.
- İndirilen güncelleme dosyaları SHA-512 ile doğrulanır; özet uyuşmazsa kurulum başlamaz.
- Dış bağlantılar yalnızca onaylı HTTPS adreslerinde açılır.
- Kurumsal sessiz bileşen kurulum varsayılan olarak açılmadıkça paket yöneticileri için açık onay istenir.

## ⬇️ İndirme ve doğrulama

Tüm dosyalar [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) sayfasındadır:

- **Windows:** `Pars.Sistem.Yoneticisi.Setup.2.0.6.exe` ve `ParsSistemYoneticisi-Portable.exe`
- **macOS:** arm64 ve x64 için `Pars.Sistem.Yoneticisi-2.0.6-<mimari>.dmg` / `.zip`
- **Linux:** `Pars.Sistem.Yoneticisi-2.0.6-x64.AppImage` ve `Pars.Sistem.Yoneticisi-2.0.6-x64.deb`

Güncel SHA-256 değerleri için [indirme sayfasını](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html), release gövdesindeki Windows tablosunu, [SHA256SUMS-macOS.txt](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/download/2.0.6/SHA256SUMS-macOS.txt) (macOS) ve [SHA256SUMS-Linux.txt](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/download/2.0.6/SHA256SUMS-Linux.txt) (Linux) dosyalarını kullanın.

**Platform güvenliği:** macOS ve Linux çekirdeği salt-okunurdur; registry/UAC/hizmet yazma sekmeleri gizlidir. defender motoru yalnızca Windows’ta bulunur. Linux’ta apt/dnf/pacman/flatpak/snap kurulum, güncelleme ve kaldırma için kullanılmaz; self-update macOS ve Linux’ta kapalıdır.

## 🔄 Güncelleme

- **Windows:** Uygulama, güncelleme kaynağı olarak GitHub Pages üzerindeki downloads/latest.json dosyasını kullanır. Yeni sürüm bildirimi geldiğinde indirme ve kurulum yalnızca sizin onayınızla başlar; indirilen dosya SHA-512 ile doğrulanır. Kurulum tamamlandığında uygulama otomatik yeniden açılır. Ayarlar → Uygulama güncelleyici ile kontrolü istediğiniz zaman tetikleyebilirsiniz.
- **macOS ve Linux:** Self-update kapalıdır. Yeni sürümü [indirme sayfasından](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) veya [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) sayfasından elle alın.
- **Not:** Tüm platform paketleri 2.0.6 kaynak derlemelerindendir; Windows güncelleyicisi indirilen dosyayı SHA-512 ile doğrular ve yalnızca onayınızla kurar.

## ❓ Sık sorulan sorular

**İki pencere açılıyor mu?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; simgeye çift tıklamak veya Pencereyi göster kısayolu pencereyi geri getirir.

**Verilerim yükseltmede silinir mi?** Hayır. deleteAppDataOnUninstall: false ayarıyla kullanıcı ayarları ve yedekler korunur.

**winget kurulu değilse ne olur?** Kurulum exe’si winget’i algılar ve eksikse Microsoft’un resmi kaynağından sessizce kurar. Başarısız olursa uygulama yine kurulur; Ayarlar → Gerekli bileşenler alanından yeniden deneyebilirsiniz. Portable sürümde kurulumu siz başlatırsınız.

**Hangi paket yöneticileri desteklenir?** Windows’ta winget, Chocolatey, npm ve Scoop; macOS/Linux’ta apt/dnf/pacman/flatpak/snap yalnızca salt-okunur arama ve listeleme için. Chocolatey, npm ve Scoop taramaları yalnızca ilgili araç kuruluysa seçilebilir. PowerShell 5.1 otomatik kurulamaz; Windows güncellemelerini kullanmanız gerekir.

**Windows’ta kötü amaçlı yazılım dosyalarını silebilir miyim?** Evet. Bulguları seçip açık onayla karantinaya alabilir, özgün konumuna geri yükleyebilir veya kalıcı silebilirsiniz; korumalı sistem yolları atlanır.

**macOS/Linux’ta yazma işlemi var mı?** Hayır. Registry, UAC, hizmet ve paket kurulumu gibi yazma sekmeleri gizlidir; tarama salt okunurdur.

**İç sürüm neden 2.0.6 görünüyor?** macOS paketleri 2.0.6, Windows paketleri 2.0.6, Linux paketleri 2.0.6 kaynak sürümünden derlenmiştir; 2.0.6 birleşik dağıtım etiketidir.

## 🔗 Bağlantılar

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [2.0.6 birleşik sürümü (Latest)](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6)
- [Windows 1.4.0 geçmiş sürümü](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/1.4.0)
- [macOS 1.5.0 deneysel sürümü](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/macos-experimental-1_5_0)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [İndirme sayfası](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Tanıtım sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyonetici.blogspot.com/)
- [Güvenlik ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## ☕ Destek ve lisans

Gönüllü destek için [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) bağlantısını kullanabilirsiniz. Tüm temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile dağıtılır. Telif hakkı: Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.


---

<a id="english"></a>

# 🇬🇧 Pars Sistem Yöneticisi — User Guide (English)

**Language / Dil:** [🇹🇷 Türkçe](#turkce) · [🇬🇧 English](#english)

A system maintenance and software management panel for Windows, macOS and Linux. On Windows it includes winget-based write features; macOS and Linux use a read-only core. Current unified release: **2.0.6** (GitHub Latest).

## 🆕 2.0.6 unified release

- **15 new features:** Keyboard shortcuts, action undo, notification history, copy buttons, font scale, automatic theme, system health score, HTML report export, settings export/import, scheduled auto-scan, process manager, power plan selection, command-line interface, local API server and a crash reporter.
- **16 package sources:** WinGet, Scoop, Chocolatey, Homebrew, MacPorts, APT, DNF, Pacman, Flatpak, Snap, pip, uv, npm, Bun, .NET Tool and PowerShell Gallery are supported. The six new sources are search/update only and are not added to the app catalog.
- **Local API server:** Disabled by default and bound to `127.0.0.1` only; enabled from Settings with a token.
- **Command-line interface:** `--cli` provides headless listing, search and update checks.
- **Crash reports:** Unexpected errors are written as JSON to the `crash-reports` folder under user data.
- **Safer restore points:** If a restore point cannot be created, the operation no longer stops silently; the user is asked whether to continue anyway.
- **Manufacturer uninstaller-based leftover cleanup:** Leftover scanning opens automatically after the manufacturer uninstaller finishes; files and registry entries are deleted only after user selection and explicit confirmation.
- **Pending restarts:** 3010/1641 and winget restart codes count as success; required restarts remain tracked until a real OS boot.
- **Update controls:** Version/package-based ignore and restore, package details, retry for failed operations, cancel-all and a tray update counter were added.
- **Disk Cleanup:** The total reclaimable space is shown after scanning.
- **297-app library:** 48 entries were added using Patch My PC’s published application list as a reference, growing the Application Library from 249 to 297 records. Every new winget ID was verified against the package source.
- **Manufacturer uninstallers:** Uninstall commands are no longer accepted from the renderer. The main process re-reads `UninstallString` and `QuietUninstallString` from the registry, prefers the quiet command in silent mode and uses winget only when no manufacturer uninstaller exists.
- **One release, three platforms:** Windows installer/portable .exe, macOS arm64/x64 .dmg + .zip and Linux x64 AppImage + .deb are collected in the [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6). Older releases remain in history.
- **UI and verification:** The “missing recommended” counter was removed. TypeScript/Vite builds, install validation for all 297 entries, uninstall service/IPC smoke tests and POSIX write-denial checks are applied.
- **Security model unchanged:** Administrator approval, explicit user consent, mandatory backups and the read-only POSIX core remain; write channels and self-update are disabled on macOS and Linux.

## ⬇️ Quick start

1. Download the file for your operating system from the [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) page.
2. **Windows:** run Pars.Sistem.Yoneticisi.Setup.2.0.6.exe and approve UAC. The installer detects older versions, preserves your data and silently installs winget.exe from the official Microsoft.WinGet.Client source when it is missing.
3. **macOS:** download .dmg or .zip for arm64 or x64; install the DMG with drag and drop. The Gatekeeper warning is expected for an unsigned package; approve it in Settings → Privacy & Security.
4. **Linux:** make x64.AppImage executable and run it, or install the .deb with sudo apt install ./Pars.Sistem.Yoneticisi-2.0.6-x64.deb. apt/dnf/pacman/flatpak/snap plus pip, uv, npm, Bun, .NET Tool and PowerShell Gallery are read-only search/listing tools; install, update and remove write actions are unavailable.
5. For a no-install Windows build, use ParsSistemYoneticisi-Portable.exe. If winget is missing there, install it from Settings → Required components.
6. Verify the download with the checksums on the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) or below.

Because the distribution is unsigned, SmartScreen may warn you; checksum verification confirms file integrity.

## 🆕 Highlights from 1.4.0 (previous release)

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
| **Installed Apps** | Lists installed software; re-reads the manufacturer’s `UninstallString` / `QuietUninstallString` in the main process for confirmed removal, falls back to winget when needed and offers residue scanning. |
| **Updates** | Read-only scanning from winget plus Chocolatey, npm and Scoop; icons and current-version badge. |
| **Malware** | Eight local engines with search/filter and text/JSON reports. Scanning is read-only; on Windows selected files can be quarantined, restored or permanently deleted with explicit confirmation. No process termination or registry writes. |
| **Application Library** | **297 verified** winget, Chocolatey, npm and Scoop entries in 9 categories; search, source/category filters, ready-made kits and selective bulk installation. |
| **Disk Cleanup** | Safe cache folders with protection and explicit approval. |
| **Registry** | Read-only scanning; limited fixes with a mandatory `.reg` backup. |
| **Backup / Restore** | Package-list backup with `winget export` and selective restore. |
| **File Scanner / Disk Analysis** | Duplicate, large and empty files; read-only space analysis. |
| **Startup, Services, Network, Privacy** | Advanced auditing; approval and backup for changes. |

## 🔐 Security approach

- The app runs as administrator; destructive operations require explicit approval.
- Registry scanning is read-only by default. `UserChoice`, COM/CLSID, services, SharedDLLs, fonts and ODBC entries are never deleted automatically.
- If a backup cannot be created, no change is made; backups are stored under `%LOCALAPPDATA%\ParsSistemYoneticisi\`.
- On Windows, quarantine, restore and permanent deletion of malware findings apply only to selected files with explicit confirmation; protected system paths, symbolic links and excluded locations are skipped.
- Disk cleanup never targets `WinSxS`, `C:\Windows\Installer`, `catroot2`, system volume information or the Recycle Bin directly.
- Downloaded update files are verified with SHA-512; installation does not start if the checksum does not match.
- External links open only on approved HTTPS addresses.
- Package managers require explicit approval unless enterprise silent component installation is enabled.

## ⬇️ Download and verification

All files are on the [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) page:

- **Windows:** `Pars.Sistem.Yoneticisi.Setup.2.0.6.exe` and `ParsSistemYoneticisi-Portable.exe`
- **macOS:** `Pars.Sistem.Yoneticisi-2.0.6-<arch>.dmg` / `.zip` for arm64 and x64
- **Linux:** `Pars.Sistem.Yoneticisi-2.0.6-x64.AppImage` and `Pars.Sistem.Yoneticisi-2.0.6-x64.deb`

For current SHA-256 values, use the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html), the Windows table in the release notes, [SHA256SUMS-macOS.txt](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/download/2.0.6/SHA256SUMS-macOS.txt) (macOS) and [SHA256SUMS-Linux.txt](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/download/2.0.6/SHA256SUMS-Linux.txt) (Linux).

**Platform security:** the macOS and Linux cores are read-only; registry/UAC/service write tabs are hidden. The defender engine is available on Windows only. On Linux, apt/dnf/pacman/flatpak/snap are not used for install, update or remove, and self-update is disabled on macOS and Linux.

## 🔄 Updates

- **Windows:** the app uses downloads/latest.json on GitHub Pages as its update source. Download and installation start only with your approval and the downloaded file is verified with SHA-512. The app relaunches automatically when the installer finishes. Trigger the check any time via Settings → App updater.
- **macOS and Linux:** self-update is disabled. Get new versions manually from the [download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) or the [2.0.6 release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6) page.
- **Note:** All platform packages are built from 2.0.6 sources; the Windows updater verifies downloads with SHA-512 and installs only with your approval.

## ❓ Frequently asked questions

**Do two windows open?** No. Single-instance mode detects the second launch and brings the existing window to the front.

**Where is the tray icon?** When minimized, it goes to the system tray; double-clicking the icon or using the Show window shortcut restores the window.

**Is my data deleted during an upgrade?** No. With deleteAppDataOnUninstall: false, user settings and backups are preserved.

**What if winget is not installed?** The setup exe detects winget and installs it silently from Microsoft’s official source if missing. If that fails, the app still installs; retry from Settings → Required components. In the portable build, you start the installation yourself.

**Which package managers are supported?** On Windows, winget, Chocolatey, npm and Scoop. On macOS/Linux, apt/dnf/pacman/flatpak/snap are read-only search and listing tools only. Chocolatey, npm and Scoop scans are selectable only when the corresponding tool is installed. PowerShell 5.1 cannot be installed automatically; use Windows updates.

**Can I delete malware files on Windows?** Yes. You can select findings and, with explicit confirmation, quarantine, restore to their original location, or permanently delete them; protected system paths are skipped.

**Are there write actions on macOS/Linux?** No. Registry, UAC, service and package-install tabs are hidden; scanning is read-only.

**Why does the internal version show 2.0.6?** macOS files come from 2.0.6, Windows and Linux from 2.0.6 sources; 2.0.6 is the unified distribution label.

## 🔗 Links

- [Repository](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [2.0.6 unified release (Latest)](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/2.0.6)
- [Windows 1.4.0 previous release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/1.4.0)
- [macOS 1.5.0 experimental release](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/macos-experimental-1_5_0)
- [All releases](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Download page](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html)
- [Project website](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger announcement page](https://parssistemyonetici.blogspot.com/)
- [Security and source code](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## ☕ Support and license

You can use the [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) link for voluntary support. All core features are free.

The project is distributed under the [MIT License](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE). Copyright: Copyright (c) 2026 Pars Sistem Yöneticisi. Third-party components are subject to their own licenses.
