# VOIAJOR

[English](README.md) · **Română** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Simulare interactivă a traseelor Voyager 1 și 2 — de la lansarea din 1977 până peste un miliard de ani, de la planete până în Calea Lactee.

Versiune: 1.3.1 · Ultima actualizare: 2026-11-22

## Ce face

- Timpul curge de la lansările din 1977 până la +10¹⁰⁰ ani — sfârșitul timpului, când stelele au dispărut și materia se destramă, dar Voyager rezistă (prin ipoteză). Aplicația se deschide la data de azi, în timp real, iar butonul 📅 sare la orice moment din trecut sau viitor.
- Tur ghidat (20 popasuri, de la lansare până la sfârșitul timpului), numărătoare inversă live până la prima zi-lumină a lui Voyager 1 (NASA: 18 nov. 2026, 10:16 UTC) cu animație a semnalului radio și analogii de scară pentru distanța curentă.
- Zoom de la 1 UA la zeci de mii de ani-lumină, cu cercuri de referință pentru ora-lumină, ziua-lumină (≈173 UA) și anul-lumină.
- Arce balistice (problema Lambert) între datele reale ale zborurilor, apoi extrapolare cu gravitația Soarelui și dinamica galactică locală (ecuațiile epiciclice / Hill).
- Heliosferă, Norul Oort și 19 stele apropiate cu mișcare proprie, plus un tabel al celor mai mici apropieri.
- Interfață în 8 limbi (EN, RO, FR, IT, ES, PT, DE, HU): se alege din Opțiuni sau deschizând pagina cu `?lang=xx`. Alegerea se reține; implicit se folosește limba browserului.
- Un singur fișier HTML, offline; interfața se adaptează la telefon, tabletă și desktop.

## Utilizare

Deschide `index.html` în orice browser modern — fără instalare, fără rețea. Online: https://voiajor.chiuta.ro/

## Precizie și limite

- Pozițiile din 5 nov. 2026 (Voyager 1 ≈172,3 UA, Voyager 2 ≈145,1 UA) sunt calibrate după cifrele publice ale misiunii, pentru prima zi-lumină (18 nov. 2026, 10:16 UTC, cum a anunțat NASA; traseul lui Voyager 1 e ajustat fin după el). Sunt date de intrare ale modelului, nu o validare independentă.
- Zborurile pe lângă planete sunt tratate ca puncte (conice îmbinate); fără corecții de traiectorie și fără gravitația altor corpuri.
- Catalogul de stele este aproximativ. Distanțele de apropiere depind de direcția exactă a vitezei: Voyager 2–Sirius dă ≈6,4 a.l. în model față de ≈4,3 a.l. în literatură; aplicația le arată pe amândouă.
- Modelul galactic este o liniarizare în jurul orbitei Soarelui: bun pe zeci de milioane de ani, orientativ după câteva sute de milioane.
- Dincolo de câteva miliarde de ani, traseele sunt ilustrative: sondele sunt presupuse indestructibile, Galaxia se evaporă la ≈10¹⁹ ani, iar expansiunea cosmică le oprește la câteva milioane de a.l.
- Datările despre sfârșitul transmisiei sunt estimări, nu previziuni oficiale.

## Teste

`node tests/model.test.js` verifică modelul (planete, zboruri, poziții 2026, distanțe la heliopauză, viteze, valori finite, apropieri de stele). Translations live in `i18n/*.json` (`python3 tools/build-i18n.py` embeds them, `python3 tools/check-i18n.py` validates them, `node tests/i18n-e2e.js index.html` checks all languages and screen sizes).

## Licență și credite

Apache-2.0 © 2026 Alexandru-Ionuț Chiuță (Alexio). Date despre misiune: NASA/JPL.

Susține proiectul: https://buymeacoffee.com/echo.of.the.strings
