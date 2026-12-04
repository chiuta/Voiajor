# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Interaga simulado de la trajektorioj de Voyager 1 kaj 2 — de la lanĉo en 1977 ĝis miliardo da jaroj de nun, de la planedoj ĝis la Lakta Vojo.

Versio: 1.3.1 · Lasta ĝisdatigo: 2026-11-15

## Kion ĝi faras

- La tempo kuras de la lanĉoj en 1977 ĝis +10¹⁰⁰ jaroj — la fino de la tempo, kiam la steloj foriĝis kaj la materio disfalas, sed Voyager eltenas (laŭ supozo). La aplikaĵo malfermiĝas ĉe la hodiaŭa dato en reala tempo, kaj la butono 📅 saltas al iu ajn momento en la pasinteco aŭ estonteco.
- Gvidata ekskurso (20 haltoj de la lanĉo ĝis la fino de la tempo), viva retronombrado ĝis la unua lumtago de Voyager 1 (NASA: 18 novembro 2026, 10:16 UTC) kun animacio de radiosignalo, kaj skalaj analogioj por la nuna distanco.
- Zomado de 1 AU ĝis dekoj da miloj da lumjaroj, kun referencaj ringoj por la lumhoro, la lumtago (≈173 AU) kaj la lumjaro.
- Balistikaj arkoj (problemo de Lambert) inter la realaj datoj de preterflugoj, poste ekstrapolo kun la gravito de la Suno kaj loka galaksia dinamiko (epiciklaj / Hill-ekvacioj).
- Heliosfero, nubo de Oort kaj 19 proksimaj steloj kun propra movo, plus tabelo de la plej proksimaj alproksimiĝoj.
- Interfaco en 8 lingvoj (EN, RO, FR, IT, ES, PT, DE, HU): elektu ĝin en Opcioj aŭ malfermu la paĝon per `?lang=xx`. La elekto estas memorata; la implicito sekvas la lingvon de la retumilo.
- Unu senreta HTML-dosiero; la aranĝo adaptiĝas al telefonoj, tabulkomputiloj kaj labortabloj.

## Uzo

Malfermu `index.html` per iu ajn moderna retumilo — sen instalo, sen reto. Rete: https://voiajor.chiuta.ro/

## Precizeco kaj limoj

- La pozicioj de la 5-a de novembro 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) estas kalibritaj laŭ la publikaj ciferoj de la misio, por la unua lumtago (18 novembro 2026, 10:16 UTC, kiel anoncis NASA; la vojo de Voyager 1 estas fajne agordita al ĝi). Ili estas enigaĵoj de la modelo, ne sendependa validigo.
- Preterflugoj estas traktataj kiel punktoj (kunmetitaj konikoj); sen trajektoriaj korektoj kaj sen gravito de aliaj korpoj.
- La stela katalogo estas proksimuma. Distancoj de plej proksima alproksimiĝo estas sentemaj al la preciza direkto de la rapido: Voyager 2–Siriuso donas ≈6,4 lj en la modelo kontraŭ ≈4,3 lj en la literaturo; la aplikaĵo montras ambaŭ.
- La galaksia modelo estas linearigo ĉirkaŭ la orbito de la Suno: bona por dekoj da milionoj da jaroj, indika preter kelkaj cent milionoj.
- Preter kelkaj miliardoj da jaroj la vojoj estas ilustraj: la sondiloj estas supozataj nedetruebla, la Galaksio vaporiĝas post ≈10¹⁹ jaroj, kaj la kosma vastiĝo haltigas ilin kelkajn milionojn da lj for.
- La datoj de la fino de la dissendo estas taksoj, ne oficialaj prognozoj.

## Testoj

`node tests/model.test.js` kontrolas la modelon (planedoj, preterflugoj, pozicioj de 2026, distancoj de la heliopaŭzo, rapidoj, finiaj valoroj, alproksimiĝoj al steloj). Tradukoj troviĝas en `i18n/*.json` (`python3 tools/build-i18n.py` enigas ilin, `python3 tools/check-i18n.py` validigas ilin, `node tests/i18n-e2e.js index.html` kontrolas ĉiujn lingvojn kaj ekrangrandojn).

## Licenco kaj dankoj

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Misiaj datumoj: NASA/JPL.

Subteno: https://buymeacoffee.com/echo.of.the.strings
