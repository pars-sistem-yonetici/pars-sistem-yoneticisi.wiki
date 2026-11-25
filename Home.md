# Pars Sistem Yöneticisi — Kullanım Kılavuzu

Windows 10 (1809+) / Windows 11 x64 için winget tabanlı sistem bakım ve yazılım yöneticisi paneli. Güncel sürüm: **1.0.4**.

## Hızlı başlangıç

1. [Son sürümü indirin](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases/latest).
2. `Pars.Sistem.Yoneticisi.Setup.1.0.4.exe` dosyasını çalıştırın ve UAC onayını verin. Kurulum eski sürümü algılar; yükseltmede kaldırıp yeniden kurar, uygulama verilerinizi korur.
3. Kurulum gerektirmeyen sürüm için `ParsSistemYoneticisi-Portable.exe` dosyasını kullanın.
4. İndirilen dosyayı [indirme sayfasındaki](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/download.html) SHA-256 özetiyle doğrulayabilirsiniz.

İmzasız dağıtım nedeniyle SmartScreen uyarısı çıkabilir; özet doğrulaması dosyanın bütünlüğünü gösterir.

## Ne yapabilir?

| Alan | Açıklama |
| --- | --- |
| **Anasayfa** | CPU, RAM, boş depolama ve disk birim adları; sistem özeti. |
| **Kurulu Uygulamalar** | Yüklü yazılımları listeler, kaldırma ve detayları sunar. |
| **Güncellemeler** | winget tabanlı güncellemeler; ikonlar ve mevcut sürüm rozeti. |
| **Uygulama Kütüphanesi** | Kategorilere göre önerilen yazılımlar; seçip toplu yükleme. |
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

## Güncelleme

Uygulama, güncelleme kaynağı olarak GitHub Pages üzerindeki `downloads/latest.json` dosyasını kullanır. Yeni sürüm bildirimi geldiğinde indirme ve kurulum yalnızca sizin onayınızla başlar. Ayarlar ile güncelleme kontrolünü istediğiniz zaman tetikleyebilirsiniz.

## Sık sorulan sorular

**İki pencere açılıyor mu?** Hayır. Tek örnek modu ikinci başlatmayı algılar ve mevcut pencereyi öne getirir.

**Tepsi simgesi nerede?** Küçültüldüğünde sistem tepsisine iner; simgeye çift tıklamak veya “Pencereyi göster” kısayolu pencereyi geri getirir.

**Verilerim yükseltmede silinir mi?** Hayır. `deleteAppDataOnUninstall: false` ayarıyla kullanıcı ayarları ve yedekler korunur.

**Hangi paket yöneticileri desteklenir?** winget, Chocolatey, npm ve Scoop. PowerShell otomatik kurulamaz; durumu Ayarlar’dan görüntüleyebilirsiniz.

## Bağlantılar

- [Depo](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi)
- [Sürümler ve indirmeler](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/releases)
- [Tanıtım ve indirme sitesi](https://pars-sistem-yonetici.github.io/pars-sistem-yoneticisi/)
- [Blogger duyuru sayfası](https://parssistemyoneticisi.blogspot.com/)
- [Güvenlik ve kaynak kodu](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/tree/main/src)

## Destek ve lisans

Gönüllü destek için [Buy me a coffee](https://buymeacoffee.com/parssistemyonetici) bağlantısını kullanabilirsiniz. Tüm temel özellikler ücretsizdir.

Proje [MIT Lisansı](https://github.com/pars-sistem-yonetici/pars-sistem-yoneticisi/blob/main/LICENSE) ile dağıtılır. Telif hakkı: Copyright (c) 2026 Pars Sistem Yöneticisi. Üçüncü taraf bileşenler kendi lisanslarına tabidir.
