# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Interaktivní simulace drah Voyageru 1 a 2 — od startu v roce 1977 až po okamžik za miliardu let, od planet až po Mléčnou dráhu.

Verze: 1.3.1 · Poslední aktualizace: 2026-11-15

## Co dělá

- Čas plyne od startů v roce 1977 do +10¹⁰⁰ let — konce času, kdy hvězdy zmizely a hmota se rozpadá, ale Voyager (podle předpokladu) vytrvá. Aplikace se otevře na dnešním datu v reálném čase a tlačítko 📅 skočí na libovolný okamžik v minulosti či budoucnosti.
- Průvodcovská prohlídka (20 zastávek od startu až po konec času), živé odpočítávání do prvního světelného dne Voyageru 1 (NASA: 18. listopadu 2026, 10:16 UTC) s animací rádiového signálu a měřítkové analogie pro aktuální vzdálenost.
- Přibližování od 1 AU po desítky tisíc světelných let s referenčními kruhy pro světelnou hodinu, světelný den (≈173 AU) a světelný rok.
- Balistické oblouky (Lambertova úloha) mezi skutečnými daty průletů, poté extrapolace se sluneční gravitací a místní galaktickou dynamikou (epicyklické / Hillovy rovnice).
- Heliosféra, Oortův oblak a 19 blízkých hvězd s vlastním pohybem, plus tabulka nejbližších přiblížení.
- Rozhraní v 8 jazycích (EN, RO, FR, IT, ES, PT, DE, HU): vyberte jej v Možnostech nebo otevřete stránku s `?lang=xx`. Volba se zapamatuje; výchozí jazyk se řídí jazykem prohlížeče.
- Jeden offline soubor HTML; rozložení se přizpůsobuje telefonům, tabletům i stolním počítačům.

## Použití

Otevřete `index.html` v libovolném moderním prohlížeči — bez instalace, bez sítě. Online: https://voiajor.chiuta.ro/

## Přesnost a omezení

- Polohy z 5. listopadu 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) jsou kalibrovány podle veřejných údajů mise, na první světelný den (18. listopadu 2026, 10:16 UTC, jak oznámila NASA; dráha Voyageru 1 je na něj jemně doladěna). Jsou to vstupy modelu, nikoli nezávislé ověření.
- Průlety se berou jako body (slepené kuželosečky); bez korekcí dráhy a bez gravitace jiných těles.
- Katalog hvězd je přibližný. Vzdálenosti nejbližšího přiblížení jsou citlivé na přesný směr rychlosti: Voyager 2 – Sirius dává v modelu ≈6,4 sv. r. oproti ≈4,3 sv. r. v literatuře; aplikace ukazuje obě hodnoty.
- Galaktický model je linearizace kolem dráhy Slunce: dobrý pro desítky milionů let, orientační za několik set milionů.
- Po několika miliardách let jsou dráhy ilustrativní: sondy se považují za nezničitelné, Galaxie se vypaří za ≈10¹⁹ let a kosmická expanze je zastaví několik milionů sv. r. daleko.
- Data konce přenosu jsou odhady, nikoli oficiální předpovědi.

## Testy

`node tests/model.test.js` kontroluje model (planety, průlety, polohy z roku 2026, vzdálenosti heliopauzy, rychlosti, konečné hodnoty, přiblížení ke hvězdám). Překlady jsou v `i18n/*.json` (`python3 tools/build-i18n.py` je vloží, `python3 tools/check-i18n.py` je ověří, `node tests/i18n-e2e.js index.html` zkontroluje všechny jazyky a velikosti obrazovky).

## Licence a poděkování

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Data mise: NASA/JPL.

Podpora: https://buymeacoffee.com/echo.of.the.strings
