<div align="center">

<img src="assets/logo.png" alt="GameHub Remote Engine" width="140" />

# GameHub Remote Engine

### Oyuncular için Windows Uzak Masaüstü İstemcisi

Çoklu Windows VDS / dedicated sunucularınızı tek bir modern arayüzden güvenle yönetin.
Tüm sunucularınızı aynı pencerede tutun, tek tıkla bağlanın ve oturumları yan yana izleyin.

[![Sürüm](https://img.shields.io/github/v/release/yigitira92/GameHubRemoteEngine?label=s%C3%BCr%C3%BCm&color=2563eb&style=for-the-badge)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078d4?style=for-the-badge)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest)
[![Lisans](https://img.shields.io/badge/lisans-Tescilli-555?style=for-the-badge)](#lisans)

[![İndir](https://img.shields.io/badge/⬇_%C4%B0ndir-GameHubRemoteEngine--Setup.exe_(~71_MB)-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yigitira92/GameHubRemoteEngine/releases/latest/download/GameHubRemoteEngine-Setup.exe)

[Sürüm notları](RELEASE_NOTES.md) · [Değişiklik geçmişi](CHANGELOG.md) · [Destek](#destek)

</div>

---

## Genel Bakış

**GameHub Remote Engine**, oyuncuların ve oyun sunucusu işletmecilerinin onlarca Windows VDS / Dedicated sunucuya hızlı, güvenli ve düzenli bir biçimde erişebilmesi için tasarlanmıştır. Microsoft'un resmi RDP ActiveX bileşenini (`mstscax`) modern bir WPF arayüzünün altına yerleştirir; üzerine makine haritası, kategoriler, **canlı çoklu sunucu paneli** ve sıkı güvenlik kontrolleri ekler.

[gamehubserver.com.tr](https://gamehubserver.com.tr) müşterileri için **GameHubServer panel entegrasyonu** ile sunucu envanterinizi tek tıkla içe aktarabilir, şifreleri panel üzerinden çekebilirsiniz. Bağımsız bir RDP istemcisi olarak da kullanılabilir — istediğiniz Windows sunucusuna manuel ekleyip bağlanabilirsiniz.

---

## Öne Çıkan Yetenekler

- **Makine haritası** — Her sunucu bir hücre: mavi bağlı, sarı bağlanıyor, kırmızı koptu, boş kapalı. Onlarca makinenin durumunu tek bakışta görün, duruma tıklayıp listeyi süzün.
- **Canlı çoklu sunucu paneli** — Bağlı oturumların gerçek zamanlı görüntülerini Genel bakışta 2, 3 veya 4 sütun hâlinde aynı anda izleyin.
- **Duvar görünümü** — `Ctrl + Alt + K` ile bütün makineler tam ekranda; izleme ekranları için uygundur.
- **Yönet kartı** — Güç işlemleri, adresler, kullanıcı adı, şifre, ödeme tarihi ve yeniden kurulum tek yerde.
- **Otomatik yeniden bağlanma** — Bağlantı koptuğunda veya sunucu yeniden başladığında, makine yanıt verdiği anda oturum geri gelir.
- **Bilgisayar açılınca başlatma** — Windows ile birlikte açılır ve son bağlı olduğunuz sunuculara sormadan bağlanır.
- **Yedek ve taşıma** — Sunucularınızı parolanızla şifrelenmiş tek dosyaya kaydedin, başka bilgisayarda geri yükleyin.
- **GameHubServer panel girişi** — Hesabınızla giriş yapın, sunucularınızı şifreleriyle birlikte içe aktarın.
- **Uygulama kilidi** — Açılışta PIN veya Windows Hello.
- **Açık ve koyu tema, Türkçe ve İngilizce arayüz.**
- **Otomatik güncelleme** — Yeni sürümler imzası doğrulandıktan sonra, onayınızla yerinde kurulur.

---

## Tüm Özellikler

### Bağlantı

- Çift tıkla bağlantı; kategorideki bütün sunuculara tek seferde bağlanma
- Erişilemeyen makineler için hızlı geri bildirim ve kopma nedeninin gösterilmesi
- Pencere boyutuna uyan veya sabit çözünürlük
- Tam ekran modu, birden fazla monitör desteği
- Pano, disk, yazıcı, mikrofon, akıllı kart ve ses paylaşımı (ayarlanabilir; disk paylaşımı varsayılan olarak kapalı)
- Ayarlanabilir klavye kısayolları
- Oturum başına anlık indirme ve yükleme hızı
- Bağlantıyı Windows Uzak Masaüstü ile açma

### Genel Bakış ve Duvar

- Bağlı oturumların eş zamanlı canlı görüntüleri; sütun sayısı 2, 3 veya 4
- Karoları sürükleyerek sıralama
- Kapalı makinelere tek tuşla bağlanma

### Sunucu Listesi

- Ürün adına göre otomatik kategoriler; kendi kategorilerinizi oluşturma ve sıralama
- Favoriler, sunucu notları, ad ve adrese göre anlık arama
- Tek tek (`Ctrl + N`) veya liste hâlinde toplu ekleme
- Yaklaşan yenileme tarihleri için hatırlatma
- Tepsi menüsünde son bağlanılan sunucular; bağlantı koptuğunda renk değiştiren tepsi simgesi

### GameHubServer Entegrasyonu (Opsiyonel)

[gamehubserver.com.tr](https://gamehubserver.com.tr) hesabınız varsa sunucularınızı tek tek eklemeniz gerekmez. Sağ üstteki hesap simgesinden giriş yapın, tarayıcıda onaylayın ve listenizi içe aktarın.

- **İçe aktarma** — Eklenecek makineleri seçin; şifreleri panelden güvenle alınır.
- **Güç işlemleri** — Başlat, durdur, yeniden başlat.
- **Yeniden kurulum** — İşletim sistemini seçip makineyi yeniden kurun; veri silinmeden önce onayınız istenir.
- **Hizmet bilgileri** — Adresler, durum, kayıt ve sonraki ödeme tarihi.
- **Tüm cihazlardan çıkış** — Diğer bilgisayarlarda açık kalan oturumları kapatın.

Hesabınız yoksa uygulama bağımsız bir RDP istemcisi olarak kullanılabilir.

---

## Güvenlik

Sunucu şifreleriniz ve oturum bilgileriniz, kişisel verinizdir. Onları korumak için kullandığımız temel ilkeler:

- **Şifreler diske yalnızca şifrelenmiş olarak yazılır.** Windows'un yerleşik şifreleme sistemi (DPAPI) kullanılır; şifre dosyaları başka bir kullanıcıya veya makineye kopyalansa bile çözülemez. Sadece sizin Windows hesabınız açabilir.
- **Şifrelerinize sadece bağlantı sırasında erişilir.** Programın geri kalanında şifreler bellekte tutulmaz; bağlantı kurulduktan sonra serbest bırakılır.
- **Pano (clipboard) otomatik temizlenir.** Bir şifreyi kopyaladıktan 30 saniye sonra, başka bir şey kopyalamadıysanız pano kendi kendine temizlenir — parola yöneticilerinin davranışıyla aynı.
- **Bağlantı geçmişi tutulmaz.** Günlük dosyası yazılmaz; oturum süreleri, bant genişliği ve hatalar diske kaydedilmez. Yalnızca tepsi menüsü için son kullandığınız beş sunucu, bir de açılışta geri bağlanılacak sunucular hatırlanır.
- **gamehubserver.com.tr ile iletişim güvenlidir.** Tüm panel iletişimi şifreli kanal üzerinden geçer; uygulamaya yetki verirken her seferinde tarayıcıda bir onay ekranı görürsünüz — habersiz erişim mümkün değildir.
- **Hesabınızı tüm cihazlardan tek tıkla kapatabilirsiniz.** Şüpheli durumda hesap menüsünden "Tüm cihazlardan çıkış yap" diyerek farklı bilgisayarlardaki açık oturumlarınızı sonlandırabilirsiniz.

---

## Sistem Gereksinimleri

| | |
|---|---|
| **İşletim sistemi** | Windows 10 sürüm 1809 (build 17763) veya üzeri · Windows 11 |
| **Mimari** | x64 |
| **Bellek** | 512 MB minimum, 2 GB önerilir |
| **Ekran çözünürlüğü** | 1280 × 800 minimum, 1920 × 1080 önerilir |
| **Ağ** | Hedef RDP sunucularına TCP 3389 erişimi |
| **Opsiyonel** | gamehubserver.com.tr hesabı (panel senkronu için) |

---

## Kurulum

1. Yukarıdaki **İndir** butonundan `GameHubRemoteEngine-Setup.exe` dosyasını indirin.
2. Dosyayı çalıştırın. UAC onayı verin.
3. Kurulum sihirbazı **ilk yüklemede** tema (Açık / Koyu) ve dil (Türkçe / English) tercihinizi sorar — bu seçimler daha sonra **Ayarlar** ekranından (`Ctrl + ,`) değiştirilebilir.
4. Yükleme tamamlandığında uygulamayı açın.
5. Sunucu eklemek için iki yol vardır:
   - **Elle:** `Ctrl + N`
   - **Panelden:** Sağ üstteki hesap simgesinden giriş yapın, tarayıcıda onaylayın ve makinelerinizi seçin

Sonraki sürümler program içinden, onayınızla kurulur.

---

## Sürüm Stratejisi

- **Stable kanal**: GitHub Releases üzerinden yayınlanır; her sürüm için kurulum dosyası, sürüm notları ve değişiklik geçmişi bulunur.
- **Auto-update**: Açılışta yeni sürüm kontrolü yapılır, kullanıcı onayı ile uygulanır.
- **Yedek geriye uyumluluk**: Eski sürümlerin oluşturduğu kullanıcı verisi (sunucu listesi, DPAPI kasası) yeni sürümlerde sorunsuz okunur.

---

## Destek

Hata bildirimi veya özellik talebi için [GitHub Issues](https://github.com/yigitira92/GameHubRemoteEngine/issues/new) üzerinden bize ulaşabilirsiniz.

---

## Lisans

GameHub Remote Engine, **tescilli yazılımdır**.
© Servervia Bilişim Yazılım ve Telekomünikasyon Hizmetleri Ltd. Şti. — Tüm hakları saklıdır.

Pakete dahil mstscax ActiveX bileşeni Microsoft'a aittir; standart Windows lisans şartları altında yeniden dağıtım izinlidir.

Bu repo yalnızca dağıtım kanalı olarak hizmet verir (kurulum dosyaları + sürüm notları). Ürünün kaynak kodu dağıtılmaz.

---

<div align="center">

**Servervia Bilişim** tarafından geliştirilmektedir
[gamehubserver.com.tr](https://gamehubserver.com.tr)

</div>
