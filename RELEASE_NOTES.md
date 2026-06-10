# GameHub Remote Engine — v1.0.6

**Yayın tarihi:** 10 Haziran 2026
**Kanal:** Stable
**Sürüm türü:** Güvenlik sıkılaştırma + yeni özellik

[![İndir](https://img.shields.io/badge/⬇_%C4%B0ndir-GameHubRemoteEngine--Setup.exe_(~71_MB)-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest/download/GameHubRemoteEngine-Setup.exe)

---

## Bu sürümde neler var

### Toplu sunucu ekleme

Sunucu ekleme penceresinin yanına yeni bir **"Toplu ekleme"** butonu geldi. Bir metin dosyasından tek seferde onlarca sunucu ekleyebilirsiniz. Desteklenen biçimler:

```
host
host|kullanıcı
host|kullanıcı|şifre
ad|host|kullanıcı|şifre
```

Ayraç olarak `|`, sekme, `;` veya `,` kullanılabilir. İçe aktarmadan önce bir önizleme listesi, hangi satırların geçerli olduğunu ve varsa hatalı satırları gösterir.

### İmzalı otomatik güncelleme

Bu sürümle birlikte, indirilen her güncelleme paketi **çalıştırılmadan önce kriptografik olarak doğrulanır** (RSA-3072 dijital imza). İmzası bulunmayan veya doğrulanamayan bir paket asla çalıştırılmaz. Bu, güncelleme kanalını kurcalamaya karşı koruyan kalıcı bir güvenlik katmanıdır.

### Kararlılık ve güvenlik sertleştirmesi

- Oturum yaşam döngüsü (bağlanma / bağlantı kesme / yeniden bağlanma / kapatma) thread güvenliği baştan sona elden geçirildi — bağlantı kesme ve yeniden bağlanma artık daha kararlı.
- Bellekteki kimlik bilgilerinin ömrü daraltıldı; oturum kapanışında ve panel çıkışında temizleniyor.
- Panel API tarafında ek hız sınırlama, zorunlu cihaz bağlama ve katı token doğrulaması.
- Geçersiz `host:port` girişlerinin sessizce bağlantıyı engellemesi giderildi.
- "Özellikler" penceresindeki durum etiketi koyu temada da uyumlu görünüyor.

---

## Önceki sürümler

- [v1.0.5](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.5) — Sonsuz "güncelleme var" diyaloğu hotfix
- [v1.0.4](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.4) — Otomatik güncelleme race-condition hotfix
- [v1.0.3](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.3) — Inno installer'sız sessiz güncelleme akışı
- [v1.0.1](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.1) — Otomatik başlatma
- [v1.0.0](https://github.com/yigitira92/GameHubRemoteEngine/releases/tag/v1.0.0) — İlk genel sürüm

---

## Kurulum

**Mevcut kullanıcılar:** Uygulamanın bir sonraki açılışında otomatik güncelleme bildirimi görünür; güncelleme tek tıkla tamamlanır. Bu sürümden itibaren güncellemeler imzalı olarak doğrulanır.

**Yeni kurulum:** Yukarıdaki indirme bağlantısından `GameHubRemoteEngine-Setup.exe` dosyasını çalıştırın.

**Sistem gereksinimleri:**
- Windows 10 / 11 (x64)
- .NET 8 desktop runtime (paket içindeki setup tarafından otomatik temin edilebilir)

---

**Servervia Bilişim Yazılım ve Telekomünikasyon Hizmetleri Ltd. Şti.**
[gamehubserver.com.tr](https://gamehubserver.com.tr)
