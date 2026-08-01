# GameHub Remote Engine — v1.0.7

**Yayın tarihi:** 1 Ağustos 2026
**Kanal:** Stable
**Sürüm türü:** Özellik + güvenlik

[![İndir](https://img.shields.io/badge/⬇_%C4%B0ndir-GameHubRemoteEngine--Setup.exe_(~71_MB)-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest/download/GameHubRemoteEngine-Setup.exe)

---

## Bu sürümde neler var

### Panel güç işlemleri
WHMCS panelinden içe aktarılan sunuculara sağ tık → **Güç** menüsü:
- **Başlat / Durdur / Yeniden başlat** — tek tıkla, panele girmeden.
- **Yeniden kur** — işletim sistemi seçim ekranıyla. Kart tabanlı OS listesi, mevcut sistem işaretli, kalıcı silme onayı zorunlu.

RDP donduğunda müşterinin panele girip uğraşmasına gerek yok. Uygulama artık bir sunucu yönetim konsolu.

### Duvar / kiosk modu
`Ctrl+Alt+K` ile tam ekran, çubuksuz Genel Bakış — tüm makineler baştan sola dizili, otomatik döngüyle sırayla vurgulanır. NOC / izleme ekranına asmak için ideal. Çıkış `Esc`.

### Kutucuk sürükle-bırak
Genel Bakış'ta makine kutucukları sürüklenerek yeniden sıralanır; sıra kalıcı korunur.

### Yenileme hatırlatması
Yenileme tarihi yaklaşan sunucular kenar çubuğunda rozet ("3 gün sonra yenileme") ve açılışta özet bildirim gösterir. Bağlantı Ayarları'ndan açılır, gün eşiği ayarlanır.

### Uygulama kilidi
Açılışta (ve isteğe bağlı tepsiden geri açılışta) **Windows Hello veya PIN** ister. PIN yalnızca tek yönlü hash olarak DPAPI ile şifreli saklanır. Ortak bilgisayarlarda kayıtlı sunucu şifrelerini korur. Ayarlar → Genel altından açılır; varsayılan kapalı.

### Güvenlik
Yıkıcı yeniden-kurma için sıkı kota + panel yeniden-kurma limitinin uygulanması, oturum yaşam döngüsünde kararlılık iyileştirmeleri. Güncellemeler bu sürümde de imzalı olarak doğrulanır.

---

## Önceki sürümler

- [v1.0.6](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.6) — Güvenlik sıkılaştırma + toplu ekleme
- [v1.0.5](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.5) — Sonsuz "güncelleme var" diyaloğu hotfix
- [v1.0.4](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.4) — Otomatik güncelleme race-condition hotfix
- [v1.0.0](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.0) — İlk genel sürüm

---

## Kurulum

**Mevcut kullanıcılar:** Uygulama bir sonraki açılışta otomatik güncelleme bildirimi gösterir; güncelleme tek tıkla, imzalı olarak doğrulanarak tamamlanır.

**Yeni kurulum:** Yukarıdaki indirme bağlantısından `GameHubRemoteEngine-Setup.exe` dosyasını çalıştırın.

**Sistem gereksinimleri:** Windows 10 / 11 (x64)

---

**Servervia Bilişim Yazılım ve Telekomünikasyon Hizmetleri Ltd. Şti.**
[gamehubserver.com.tr](https://gamehubserver.com.tr)
