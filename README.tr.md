# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Voyager 1 ve 2'nin yörüngelerinin etkileşimli simülasyonu — 1977'deki fırlatılışlarından bir milyar yıl sonrasına, gezegenlerden Samanyolu'na kadar.

Sürüm: 1.3.1 · Son güncelleme: 2026-11-15

## Ne yapar

- Zaman, 1977 fırlatılışlarından +10¹⁰⁰ yıla kadar işler — yıldızların söndüğü ve maddenin dağıldığı zamanın sonu; ama Voyager (varsayım gereği) dayanır. Uygulama gerçek zamanlı olarak bugünün tarihinde açılır ve 📅 düğmesi geçmişteki ya da gelecekteki herhangi bir ana atlar.
- Rehberli bir tur (fırlatılıştan zamanın sonuna 20 durak), Voyager 1'in ilk ışık günü için (NASA: 18 Kasım 2026, 10:16 UTC) bir radyo sinyali animasyonlu canlı geri sayım ve geçerli uzaklık için ölçek benzetmeleri.
- 1 AU'dan on binlerce ışık yılına yakınlaştırma; ışık saati, ışık günü (≈173 AU) ve ışık yılı için referans halkalarıyla.
- Gerçek yakın geçiş tarihleri arasında balistik yaylar (Lambert problemi), ardından Güneş kütleçekimi ve yerel galaktik dinamikle (epicyclic / Hill denklemleri) dışdeğerleme.
- Heliosfer, Oort bulutu ve özhareketli 19 yakın yıldız ile en yakın geçişlerin bir tablosu.
- 8 dilde arayüz (EN, RO, FR, IT, ES, PT, DE, HU): Seçenekler'den seçin ya da sayfayı `?lang=xx` ile açın. Seçim hatırlanır; varsayılan tarayıcı dilini izler.
- Çevrimdışı çalışan tek bir HTML dosyası; düzen telefonlara, tabletlere ve masaüstüne uyum sağlar.

## Kullanım

`index.html` dosyasını herhangi bir modern tarayıcıda açın — kurulum yok, ağ yok. Çevrimiçi: https://voiajor.chiuta.ro/

## Doğruluk ve sınırlar

- 5 Kasım 2026 konumları (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU), ilk ışık günü (NASA'nın duyurduğu gibi 18 Kasım 2026, 10:16 UTC) için kamuya açık görev verilerine göre kalibre edilmiştir; Voyager 1'in yolu buna göre ince ayarlanmıştır. Bunlar model girdileridir, bağımsız bir doğrulama değildir.
- Yakın geçişler nokta olarak ele alınır (yamalı koniler); yörünge düzeltmeleri ya da diğer cisimlerin kütleçekimi yoktur.
- Yıldız kataloğu yaklaşıktır. En yakın geçiş uzaklıkları hız yönünün tam değerine duyarlıdır: Voyager 2–Sirius, modelde ≈6,4 ışık yılı verirken literatürde ≈4,3 ışık yılıdır; uygulama her ikisini de gösterir.
- Galaktik model, Güneş'in yörüngesi çevresinde bir doğrusallaştırmadır: on milyonlarca yıl için iyidir, birkaç yüz milyon yıldan sonrası için yalnızca gösterge niteliğindedir.
- Birkaç milyar yıldan sonrasında yollar örnek niteliğindedir: sondaların yok edilemez olduğu varsayılır, Galaksi ≈10¹⁹ yılda buharlaşır ve kozmik genişleme onları birkaç milyon ışık yılı ötede durdurur.
- İletimin sona erme tarihleri tahminlerdir, resmî öngörüler değildir.

## Testler

`node tests/model.test.js` modeli denetler (gezegenler, yakın geçişler, 2026 konumları, heliopoz uzaklıkları, hızlar, sonlu değerler, yıldızlara yaklaşmalar). Çeviriler `i18n/*.json` içinde bulunur (`python3 tools/build-i18n.py` bunları gömer, `python3 tools/check-i18n.py` doğrular, `node tests/i18n-e2e.js index.html` tüm dilleri ve ekran boyutlarını denetler).

## Lisans ve katkılar

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Görev verileri: NASA/JPL.

Destek: https://buymeacoffee.com/echo.of.the.strings
