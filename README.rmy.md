# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Interaktivno simulacia le trajektorienge le Voyager 1 thaj Voyager 2 — taro startipe andi 1977 dži kaj jekh miliardo berš andaj akana, taro planete dži ko Kheresko Drom (Milky Way).

Versia: 1.3.1 · Palutni ammaripen: 2026-11-15

## So kerel

- O vriamos džal taro startipe andi 1977 dži ko +10¹⁰⁰ berš — o agorutno le vriamosko, kana nane maj ni jekh starno thaj i materia perel avri, ama o Voyager avel maj dur (pala assumpcia). I aplikacia putrel pe adžes ando chaćipnasko vriamos, thaj o buton 📅 jal ko sako vriamos katar o palpale vaj o angle.
- Jekh ghidimo turo (20 atuntimata taro startipe dži ko agorutno le vriamosko), jekh djivdo numaripen pale o angluno svetlobo-dives le Voyager 1 (NASA: 18 novembro 2026, 10:16 UTC) save animacia le radiosignalosqi thaj analogie pala i skala pala i akanutni dureder.
- Zoom taro 1 AU dži ko desuj hazaria svetlobe berša, save referenco kolesa pala i svetlobi ora, o svetlobo dives (≈173 AU) thaj o svetlobo berš.
- Balistikane kamberimata (problema le Lambertosqi) maškar o čačuno datumi le prechodengere, pale extrapolacia save gravitacia le Khamesqi thaj i lokali galaktikani dinamika (epiciklikane / Hill ekvacie).
- Heliosfera, o Oort norosko thaj 19 nailegindar steli save piriphirdo ruchipe, thaj jekh tabla le nailegindar pašaripnengiri.
- Interfejsi ande 8 čhiba (EN, RO, FR, IT, ES, PT, DE, HU): ladžar la ande Opcie vaj putar i pagina save `?lang=xx`. O ladžaripen ačhol ande godi; o anglunes džal pala i čhib le brauzereskiri.
- Jekh offline HTML file; o dizajni ladžarel pe pe telefonja, tabletja thaj kompjutera.

## Xasnaripen

Putar `index.html` ando sako moderno brauzeri — bi instalacia, bi mreža. Online: https://voiajor.chiuta.ro/

## Čačipen thaj limite

- O than 5 novembro 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) si kalibrime pala o publiko misijakere cifre, pala o angluno svetlobo-dives (18 novembro 2026, 10:16 UTC, sar vakerda e NASA; o drom le Voyager 1 si pherdo lestar). Von si inputurja le modelosqe, na nezavisno validacia.
- O prechodi si dikhle sar punktura (patched conics); bi korekcie le dromeskere thaj bi gravitacia avere trupengiri.
- O katalogo le stelengiro si pašvardo. O distancie le nailegindar pašaripnengiri si senzitivno ko čačuno direkcia le sigipnaskiri: Voyager 2–Sirius del ≈6,4 sv. b. ando model kontra ≈4,3 sv. b. ande literatura; i aplikacia sikavel e duj.
- O galaktikano model si jekh linearizacia pašo orbita le Khamesqi: šukar pala deš milioni berša, indikativno maj dur sar nekobor šela milioni.
- Maj dur sar nekobor miliarde berša o droma si ilustrativne: e sonde si assumime sar na phagljuvne, i Galaksia xasarel pe pe ≈10¹⁹ berš, thaj i kosmikani zbarjipe astarel len nekobor milioni sv. b. dur.
- O datumi le agorutne transmisiakere si estimacie, na oficiale prognoze.

## Testurja

`node tests/model.test.js` dikhel o model (planete, prechodi, pozicie 2026, distancie ko heliopauza, sigipnaskere, finitone valori, pašaripe le stelenca). O prevodi si ande `i18n/*.json` (`python3 tools/build-i18n.py` ladžarel len andre, `python3 tools/check-i18n.py` validinel len, `node tests/i18n-e2e.js index.html` dikhel sa e čhiba thaj e baripena le ekraneskere).

## Licenca thaj mulatimata

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Datenje le misijakere: NASA/JPL.

Ažutor: https://buymeacoffee.com/echo.of.the.strings
