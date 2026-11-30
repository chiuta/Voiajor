# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Voyager 1 ve 2 yörüngeleriniñ interaktiv simulâtsiyası — 1977 senesindeki ücümünden bir milyard yıldan soñraga, sayyarelerden Samanyolına qadar.

Versiya: 1.3.1 · Soñki yañartuv: 2026-11-15

## Ne yapa

- Vaqıt 1977 senesindeki ücümlerden +10¹⁰⁰ yılğa qadar aqa — yıldızlar sönip, madde dağılğan vaqıtnıñ soñuna qadar, amma Voyager (farz boyunca) devam ete. Programma bugünki tarihte real vaqıtta açıla, 📅 tuğmesi ise keçmişteki yaki kelecekteki er bir ana atlata.
- Rehberli bir seyahat (ücümden vaqıtnıñ soñuna 20 durak), Voyager 1 içün ilk yaruq kününe (NASA: 2026 senesi 18 noyabr, 10:16 UTC) qadar radio sinyal animatsiyalı canlı keri sayım ve cari mesafe içün ölçü teñeştirmeleri.
- 1 AU'dan on binlerce yaruq yılğa qadar yaqınlaştıruv; yaruq saatı, yaruq küni (≈173 AU) ve yaruq yılı içün esas halqalarnen.
- Aqiqiy yaqın keçiş tarihleri arasında balistik yaylar (Lambert meselesi), soñra Küneş cazibesi ve yerli galaktik dinamika (epitsiklik / Hill denklemleri) ile uzatma.
- Geliosfera, Oort bulutı ve öz areketli 19 yaqın yıldız, ayrıca eñ yaqın keçişler cedveli.
- 8 tilde interfeys (EN, RO, FR, IT, ES, PT, DE, HU): Parametrlerde saylañız yaki saifeni `?lang=xx` ile açıñız. Saylav hatırlana; ög-tanışuv brauzer tiline uya.
- Oflayn işleyici bir HTML fayl; yerleşim telefonlarğa, planşetlerge ve masaüstüne uyğunlaşa.

## Qullanuv

`index.html` faylını er bir zamanaviy brauzerde açıñız — qurmasız, tarmaqsız. Onlayn: https://voiajor.chiuta.ro/

## Doğrulıq ve sıñırlar

- 2026 senesi 5 noyabr mevqileri (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) ilk yaruq küni (NASA bildirgeni kibi 2026 senesi 18 noyabr, 10:16 UTC) içün açıq missiya rakamlarına köre kalibrlengen; Voyager 1 yolu oña köre inceden tüzetilgen. Olar model kirdileridir, bağımsız tasdıq degil.
- Yaqın keçişler noqta kibi qaralır (yamalı konikler); yörünge tüzetmeleri yaki diger cisimlerniñ cazibesi yoq.
- Yıldız kataloğı yaqınlaştırılğan. Eñ yaqın keçiş mesafeleri sürat yönüniñ aqiqiy qıymetine hassas: Voyager 2–Sirius modelde ≈6,4 yaruq yılı bere, edebiyatta ise ≈4,3 yaruq yılı; programma ekisini de köstere.
- Galaktik model Küneş yörüngesi etrafında bir çızıqlaştırmadır: on milyonlarca yıl içün yahşı, bir qaç yüz milyon yıldan soñra ise işaretlev mahiyetinde.
- Bir qaç milyard yıldan soñra yollar örnek mahiyetindedir: zondlar yoq etilmez dep farz etile, Galaktika ≈10¹⁹ yılda buğlana, kosmik kenişlev ise olarnı bir qaç milyon yaruq yılı ötede toqtata.
- Ötkermeniñ soñ tarihleri taminlerdir, resmiy proğnozlar degil.

## Sınavlar

`node tests/model.test.js` modelni teşkere (sayyareler, yaqın keçişler, 2026 mevqileri, geliopauza mesafeleri, süratler, soñlu qıymetler, yıldızlarğa yaqınlaşuv). Tercimeler `i18n/*.json` içinde (`python3 tools/build-i18n.py` olarnı ğöme, `python3 tools/check-i18n.py` tasdıqlay, `node tests/i18n-e2e.js index.html` bütün tillerni ve ekran ölçülerini teşkere).

## Lisenziya ve minnetdarlıqlar

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Missiya malümatı: NASA/JPL.

Destek: https://buymeacoffee.com/echo.of.the.strings
