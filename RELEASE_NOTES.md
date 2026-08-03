# GameHub Remote Engine — v1.0.8

**Yayın tarihi:** 1 Ağustos 2026
**Kanal:** Stable
**Sürüm türü:** Acil düzeltme (hotfix)

[![İndir](https://img.shields.io/badge/⬇_%C4%B0ndir-GameHubRemoteEngine--Setup.exe_(~71_MB)-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest/download/GameHubRemoteEngine-Setup.exe)

---

## Düzeltme: Otomatik güncelleme zaman aşımı

Önceki sürümlerde güncelleme sırasında şu hata çıkabiliyordu:

```
Güncelleme başarısız
The request was canceled due to the configured
HttpClient.Timeout of 20 seconds elapsing.
```

**Neden:** İndirme için ayarlı 20 saniyelik zaman aşımı, ~76 MB'lık paketin **tamamına** uygulanıyordu. Yavaş bağlantıda paket 20 saniyede inemeyince güncelleme yarıda kesiliyordu.

**v1.0.8 ile:** Genel zaman aşımı kaldırıldı. Her işlem kendi süresini kullanıyor:
- Sürüm bilgisi + imza kontrolü: 30 saniye
- İndirme: 15 dakika

Böylece yavaş bir bağlantı indirmeyi tamamlayabiliyor; gerçekten takılı bir bağlantı da sonsuza kadar beklemiyor.

---

## ⚠️ Önemli — tek seferlik elle kurulum

Bu düzeltme v1.0.8'de. Ancak **v1.0.7 ve öncesi** sürümlerdeki istemcilerde eski 20 saniyelik zaman aşımı hâlâ olduğu için otomatik güncelleme yine kesilebilir. Bu tek seferlik durumu aşmak için:

1. Yukarıdaki bağlantıdan `GameHubRemoteEngine-Setup.exe` dosyasını indirin.
2. Çalıştırıp kurun (ayarlarınız + kayıtlı sunucularınız korunur).

**v1.0.8'den sonraki tüm güncellemeler otomatik ve sorunsuz çalışır.**

---

## Kurulum

- **Yeni kurulum / elle güncelleme:** `GameHubRemoteEngine-Setup.exe` dosyasını çalıştırın.
- **Sistem gereksinimleri:** Windows 10 / 11 (x64)

---

**Servervia Bilişim Yazılım ve Telekomünikasyon Hizmetleri Ltd. Şti.**
[gamehubserver.com.tr](https://gamehubserver.com.tr)
