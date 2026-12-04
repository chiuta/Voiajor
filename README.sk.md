# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Interaktívna simulácia dráh Voyageru 1 a 2 — od štartu v roku 1977 až po čas o miliardu rokov, od planét až po Mliečnu cestu.

Verzia: 1.3.1 · Posledná aktualizácia: 2026-11-15

## Čo robí

- Čas plynie od štartov v roku 1977 do +10¹⁰⁰ rokov — konca času, keď hviezdy zmizli a hmota sa rozpadá, ale Voyager (podľa predpokladu) pretrváva. Aplikácia sa otvára na dnešnom dátume v reálnom čase a tlačidlo 📅 preskočí na ľubovoľný okamih v minulosti alebo budúcnosti.
- Sprevádzaná prehliadka (20 zastávok od štartu až po koniec času), živé odpočítavanie do prvého svetelného dňa Voyageru 1 (NASA: 18. novembra 2026, 10:16 UTC) s animáciou rádiového signálu a mierkové analógie pre aktuálnu vzdialenosť.
- Priblíženie od 1 AU po desaťtisíce svetelných rokov s referenčnými kruhmi pre svetelnú hodinu, svetelný deň (≈173 AU) a svetelný rok.
- Balistické oblúky (Lambertova úloha) medzi skutočnými dátumami preletov, potom extrapolácia so slnečnou gravitáciou a miestnou galaktickou dynamikou (epicyklické / Hillove rovnice).
- Heliosféra, Oortov oblak a 19 blízkych hviezd s vlastným pohybom, ako aj tabuľka najbližších priblížení.
- Rozhranie v 8 jazykoch (EN, RO, FR, IT, ES, PT, DE, HU): vyberte ho v Možnostiach alebo otvorte stránku s `?lang=xx`. Voľba sa zapamätá; predvolený jazyk sa riadi jazykom prehliadača.
- Jeden offline súbor HTML; rozloženie sa prispôsobuje telefónom, tabletom a stolným počítačom.

## Použitie

Otvorte `index.html` v ľubovoľnom modernom prehliadači — bez inštalácie, bez siete. Online: https://voiajor.chiuta.ro/

## Presnosť a obmedzenia

- Polohy z 5. novembra 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) sú kalibrované podľa verejných údajov misie na prvý svetelný deň (18. novembra 2026, 10:16 UTC, ako oznámila NASA; dráha Voyageru 1 je na ňu jemne doladená). Sú to vstupy modelu, nie nezávislé overenie.
- Prelety sa považujú za body (zlepené kužeľosečky); bez korekcií dráhy a bez gravitácie iných telies.
- Katalóg hviezd je približný. Vzdialenosti najbližšieho priblíženia sú citlivé na presný smer rýchlosti: Voyager 2 – Sírius dáva v modeli ≈6,4 sv. r. oproti ≈4,3 sv. r. v literatúre; aplikácia zobrazuje obe hodnoty.
- Galaktický model je linearizácia okolo dráhy Slnka: dobrý na desiatky miliónov rokov, orientačný za niekoľko sto miliónov.
- Po niekoľkých miliardách rokov sú dráhy ilustratívne: sondy sa považujú za nezničiteľné, Galaxia sa vyparí za ≈10¹⁹ rokov a kozmická expanzia ich zastaví niekoľko miliónov sv. r. ďaleko.
- Dátumy konca prenosu sú odhady, nie oficiálne predpovede.

## Testy

`node tests/model.test.js` kontroluje model (planéty, prelety, polohy z roku 2026, vzdialenosti heliopauzy, rýchlosti, konečné hodnoty, priblíženia k hviezdam). Preklady sú v `i18n/*.json` (`python3 tools/build-i18n.py` ich vloží, `python3 tools/check-i18n.py` ich overí, `node tests/i18n-e2e.js index.html` skontroluje všetky jazyky a veľkosti obrazovky).

## Licencia a poďakovanie

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Údaje misie: NASA/JPL.

Podpora: https://buymeacoffee.com/echo.of.the.strings
