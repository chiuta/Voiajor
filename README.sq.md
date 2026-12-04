# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Simulim ndërveprues i trajektoreve të Voyager 1 dhe 2 — nga nisja në vitin 1977 deri një miliard vjet nga tani, nga planetët deri te Rruga e Qumështit.

Versioni: 1.3.1 · Përditësimi i fundit: 2026-11-15

## Çfarë bën

- Koha shkon nga nisjet e vitit 1977 deri në +10¹⁰⁰ vjet — fundi i kohës, kur yjet nuk ekzistojnë më dhe lënda shpërbëhet, por Voyager qëndron (sipas supozimit). Aplikacioni hapet në datën e sotme në kohë reale, dhe butoni 📅 kalon te çdo çast i së shkuarës ose i së ardhmes.
- Një tur i udhëhequr (20 ndalesa nga nisja deri te fundi i kohës), një numërim mbrapsht i drejtpërdrejtë deri te dita e parë dritë e Voyager 1 (NASA: 18 nëntor 2026, 10:16 UTC) me animacion të sinjalit radio, dhe analogji shkalle për distancën aktuale.
- Zmadhim nga 1 AU deri në dhjetëra mijëra vjet dritë, me unaza referimi për orën dritë, ditën dritë (≈173 AU) dhe vitin dritë.
- Harqe balistike (problemi i Lambertit) mes datave reale të kalimeve, pastaj ekstrapolim me gravitetin e Diellit dhe dinamikën lokale galaktike (ekuacionet epiciklike / të Hillit).
- Heliosfera, reja e Oortit dhe 19 yje aty pranë me lëvizje vetjake, plus një tabelë e afrimeve më të afërta.
- Ndërfaqe në 8 gjuhë (EN, RO, FR, IT, ES, PT, DE, HU): zgjidhni te Opsionet ose hapni faqen me `?lang=xx`. Zgjedhja mbahet mend; gjuha e paracaktuar ndjek gjuhën e shfletuesit.
- Një skedar HTML jashtë linje; faqosja përshtatet me telefonat, tabletët dhe kompjuterët.

## Përdorimi

Hapni `index.html` në çdo shfletues modern — pa instalim, pa rrjet. Në linjë: https://voiajor.chiuta.ro/

## Saktësia dhe kufijtë

- Pozicionet e 5 nëntorit 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) janë kalibruar sipas shifrave publike të misionit, për ditën e parë dritë (18 nëntor 2026, 10:16 UTC, siç e njoftoi NASA; rruga e Voyager 1 është rregulluar imët sipas saj). Janë të dhëna hyrëse të modelit, jo vlerësim i pavarur.
- Kalimet trajtohen si pika (konike të ngjitura); pa korrigjime trajektoreje dhe pa gravitetin e trupave të tjerë.
- Katalogu i yjeve është i përafërt. Distancat e afrimit më të afërt janë të ndjeshme ndaj drejtimit të saktë të shpejtësisë: Voyager 2–Sirius jep ≈6,4 vjet dritë në model kundrejt ≈4,3 vjet dritë në literaturë; aplikacioni i tregon të dyja.
- Modeli galaktik është një linearizim rreth orbitës së Diellit: i mirë për dhjetëra miliona vjet, tregues përtej disa qindra milionëve.
- Përtej disa miliardë vjetësh shtigjet janë ilustruese: sondat supozohen të pazhdukshme, Galaktika avullon në ≈10¹⁹ vjet, dhe zgjerimi kozmik i ndalon disa milionë vjet dritë më larg.
- Datat e fundit të transmetimit janë vlerësime, jo parashikime zyrtare.

## Teste

`node tests/model.test.js` kontrollon modelin (planetët, kalimet, pozicionet e 2026, distancat e heliopauzës, shpejtësitë, vlerat e fundme, afrimet me yjet). Përkthimet ndodhen te `i18n/*.json` (`python3 tools/build-i18n.py` i ngulit, `python3 tools/check-i18n.py` i vërteton, `node tests/i18n-e2e.js index.html` kontrollon të gjitha gjuhët dhe madhësitë e ekranit).

## Licenca dhe mirënjohje

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Të dhënat e misionit: NASA/JPL.

Mbështetje: https://buymeacoffee.com/echo.of.the.strings
