# Star Engineers · Üretim Hattı Akıllı Optik Denetimi

Bu test seti, üretim parçası yüzeylerinin `kusursuz` ve `kusurlu` olarak sınıflandırılması için hazırlanmıştır.

## Kaynak ve atıf

[Kolektor Surface-Defect Dataset 2 (KolektorSDD2)](https://www.vicos.si/resources/kolektorsdd2/) ViCoS Lab tarafından yayımlanmıştır. Üretim parçalarının görüntülerini ve kusur etiketlerini Kolektor Group d.o.o. sağlamıştır. Görüntüler kontrollü bir endüstriyel ortamda çekilmiştir.

Jakob Božič, Domen Tabernik ve Danijel Skočaj (2021). *Mixed supervision for surface-defect detection: From weakly to fully supervised learning*. Computers in Industry.

## Seçim ve etiketler

Orijinal arşivin `test/` bölümünden 24 kusurlu ve 24 kusursuz olmak üzere 48 PNG seçildi. Kaynaktaki maskede sıfır dışı piksel varsa görüntü `kusurlu`, aksi durumda `kusursuz` olarak etiketlendi. PNG dosyaları özgün adları ve içerikleriyle korunmuştur. Kaynak maskeler pakete dahil edilmemiştir. Sınıflar `siniflar.txt` içinde ve görüntüler ilgili `goruntuler/` alt klasörlerindedir.

Bu dengeli alt küme üretim hattındaki doğal kusur sıklığını temsil etmez. Model geliştirilirken eğitim ve eşik ayarı için test bölümünden örnek kullanılmamalıdır.

## Veri lisansı

Görüntüler [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) kapsamında paylaşılmaktadır. Lisans atıf ve ticari olmayan kullanım koşullarını içerir. Uyarlamalar paylaşıldığında aynı lisans uygulanmalıdır. Ticari kullanım için [veri seti sağlayıcısının belirttiği izin yolunu](https://www.vicos.si/resources/kolektorsdd2/) izleyin. Fork’un yazılım lisansı veri setinin lisansını değiştirmez.
