# Pars Sistem Yöneticisi — Kullanım Kılavuzu

Windows 10 (1809+) / Windows 11 x64 için winget tabanlı sistem bakım ve yazılım yöneticisi paneli. Güncel sürüm: **1.1.0**.

## Hızlı başlangıç

1. [Son sürümü indirin](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. `Pars.Sistem.Yoneticisi.Setup.1.1.0.exe` dosyasını çalıştırın ve UAC onayını verin. Kurulum eski sürümü algılar; yükseltmede kaldırıp yeniden kurar, uygulama verilerinizi korur. Kurucu `winget.exe` eksikse Microsoft.WinGet.Client üzerinden resmi kaynaktan sessizce kurar; kurulum başarısız olsa bile uygulama yarım kalmaz.
3. Kurulum gerektirmeyen sürüm için `ParsSistemYoneticisi-Portable.exe` dosyasını kullanın. Portable sürümde winget eksikse **Ayarlar → Gerekli bileşenler** panelinden kurabilirsiniz.
4. İndirilen dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) veya aşağıdaki SHA-256 özetleriyle doğrulayabilirsiniz.

İmzasız dağıtım nedeniyle SmartScreen uyarısı çıkabilir; özet doğrulaması dosyanın bütünlüğünü gösterir.

## 1.1.0’da yenilikler

- **Kurucuya winget kurulumu eklendi:** NSIS, dosyalar kopyalandıktan sonra `winget.exe` varlığını denetler. Eksikse gömülü `install-winget.ps1` betiğini yönetici yetkisiyle ve konsol penceresi açmadan çalıştırır; Microsoft.WinGet.Client ile `Repair-WinGetPackageManager -AllUsers` uygular ve sonucu doğrular.
- **Sessiz güncellemeyle uyumlu:** `/S --updated` sırasında ek pencere veya onay kutusu çıkmaz; kurucunun UAC onayı yeterlidir.
- **Hata toleransı:** winget kurulamazsa uygulama kurulumu tamamlanır, NSIS günlüğüne uyarı yazılır ve **Gerekli bileşenler** panelinden yeniden denenebilir.
- **1.0.9 / 1.0.8’den gelenler:** Sürüm etiketleri tüm kanallarda aynıdır; indirme bağlantıları doğrudan GitHub Releases adreslerini kullanır; Uygulama Kütüphanesi kartları kategori başlıklarıyla gruplanır, kurulum hata bildirimi ve disk alanı kontrolü etkindir.
- **Güvenlik modeli korundu:** Yönetici izni, açık onay, zorunlu yedek, salt-okunur tarama varsayılanı ve korumalı kayıt/klasör kuralları değişmedi.

## Ne yapabilir?

| Alan | Açıklama |
| --- | --- |
| **Anasayfa** | CPU, RAM, boş depolama ve disk birim adları; sistem özeti. |
| **Kurulu Uygulamalar** | Yüklü yazılımları listeler, kaldırma ve detayları sunar. |
| **Güncellemeler** | winget yanında Chocolatey, npm ve Scoop kaynaklarından da salt-okunur tarama; ikonlar ve mevcut sürüm rozeti. |
| **Uygulama Kütüphanesi** | Kategorilere göre gruplanmış önerilen yazılımlar; seçip toplu yükleme. |
| **Disk Temizleme** | Güvenli önbellek klasörleri; koruma ve açık onay. |
| **Kayıt Defteri** | Salt okunur tarama, zorunlu `.reg` yedeğiyle sınırlı düzeltme. |
| **Yedekleme / Geri Yükleme** | `winget export` ile paket listesi yedeği, seçmeli geri yükleme. |
| **Dosya Tarayıcı / Disk Analizi** | Yinelenen, büyük ve boş dosyalar; salt okunur alan analizi. |
| **Başlangıç, Hizmetler, Ağ, Gizlilik** | Gelişmiş denetim; değişikliklerde onay ve yedek. |

## Güvenlik yaklaşımı

- Uygulama yönetici olarak çalışır; yıkıcı işlemlerde açık onay istenir.
- Kayıt defteri taraması varsayılan olarak salt okunurdur. `UserChoice`, COM/CLSID, hizmetler, SharedDLLs, yazı tipleri ve ODBC otomatik silinmez.
- Yedek alınamazsa değişiklik yapılmaz; yedekler `%LOCALAPPDATA%\ParsSistemYoneticisi\` altında tutulur.
- Disk temizlemede `WinSxS`, `C:\Windows\Installer`, `catroot2`, sistem birimi bilgileri ve doğrudan Geri Dönüşüm Kutusu hedeflenmez.
- İndirilen güncelleme dosyaları SHA-512 ile doğrulanır; özet uyuşmazsa kurulum başlamaz.
- Dış bağlantılar yalnızca onaylı HTTPS adreslerinde açılır.
- Kurumsal sessiz bileşen kurulum varsayılan olarak açılmadıkça paket yöneticileri için açık onay istenir.

## İndirme ve doğrulama

- **Kurulum:** `Pars.Sistem.Yoneticisi.Setup.1.1.0.exe` — 83.632.376 bayt; SHA-256: `df6dab2907f93c396b5f498df093bdef68977344270eb30872e8ede6af87877d`
- **Portable:** `ParsSistemYoneticisi-Portable.exe` — 83.418.309 bayt; SHA-256: `1fe9b7e44a68d3b5ab2e3620e7252b21b3df85f19a3ba9a3951db3f592004c3a`

## Güncelleme

Uygulama, güncelleme kaynağı olarak GitHub Pages üzerindeki `downloads/latest.json` dosyasını kullanır. Yeni sürüm bildirimi geldiğinde indirme ve kurulum yalnızca sizin onayınızla başlar. Ayarlar → **Uygulama güncelleyici** ile kontrolü istediğiniz zaman tetikleyebilirsiniz. İndirilen dosya SHA-512 ile doğrulanır; yalnızca daha yeni bir sürüm varsa güncelleme önerilir.

## Sık sorulan sorular

**İki pencere açılıyor mu?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; simgeye çift tıklamak veya “Pencereyi göster” kısayolu pencereyi geri getirir.

**Verilerim yükseltmede silinir mi?** Hayır. `deleteAppDataOnUninstall: false` ayarıyla kullanıcı ayarları ve yedekler korunur.

**winget kurulu değilse ne olur?** Kurulum exe’si winget’i algılar ve eksikse Microsoft’un resmi kaynağından sessizce kurar. Başarısız olursa uygulama yine kurulur; **Ayarlar → Gerekli bileşenler** alanından yeniden deneyebilirsiniz. Portable sürümde kurulumu siz başlatırsınız.

**Hangi paket yöneticileri desteklenir?** winget, Chocolatey, npm ve Scoop. Chocolatey, npm ve Scoop taramaları yalnızca ilgili araç kuruluysa seçilebilir. PowerShell 5.1 otomatik kurulamaz; Windows güncellemelerini kullanmanız gerekir.

## Bağlantılar

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [1.1.0 sürümü ve indirmeler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/tag/1.1.0)
- [Tüm sürümler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Tanıtım ve indirme sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyonetici.blogspot.com/)
- [Güvenlik ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## Destek ve lisans

Gönüllü destek için [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) bağlantısını kullanabilirsiniz. Tüm temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile dağıtılır. Telif hakkı: Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.
