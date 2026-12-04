# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Simulatio interactiva viarum Voyageri 1 et 2 — a emissione anni 1977 usque ad tempus post miliardum annorum, a planetis usque ad Viam Lacteam.

Versio: 1.3.1 · Ultima renovatio: 2026-11-15

## Quid faciat

- Tempus ab emissionibus anni 1977 usque ad +10¹⁰⁰ annos currit — finem temporis, cum stellae evanuerunt et materia dissolvitur, sed Voyager (ex hypothesi) perdurat. Applicatio die hodierno in tempore vero aperitur, et clavis 📅 ad quemvis momentum praeteritum vel futurum transilit.
- Iter ductum (20 stationes ab emissione usque ad finem temporis), numeratio inversa viva usque ad primum diem lucis Voyageri 1 (NASA: 18 Novembris 2026, 10:16 UTC) cum animatione signi radiophonici, et analogiae mensurae pro distantia praesenti.
- Prospectus ampliatus ab 1 AU usque ad multa decem milia annorum lucis, cum anulis referentiae pro hora lucis, die lucis (≈173 AU) et anno lucis.
- Arcus ballistici (problema Lambertianum) inter dies veros praetervolationum, deinde extrapolatio cum gravitate Solis et dynamica galactica locali (aequationes epicyclicae / Hillianae).
- Heliosphaera, nubes Oortiana et 19 stellae propinquae cum motu proprio, tabulaque appropinquationum proximarum.
- Interfacies octo linguis (EN, RO, FR, IT, ES, PT, DE, HU): eam in Optionibus elige vel paginam cum `?lang=xx` aperi. Electio memoriae mandatur; lingua praestituta linguam navigatri sequitur.
- Unum fasciculum HTML sine nexu; dispositio telephonis, tabulis et mensis computatralibus se accommodat.

## Usus

`index.html` in quolibet navigatro recenti aperi — sine installatione, sine rete. In rete: https://voiajor.chiuta.ro/

## Accuratio et fines

- Positiones diei 5 Novembris 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) ad numeros publicos missionis calibratae sunt, pro primo die lucis (18 Novembris 2026, 10:16 UTC, ut NASA nuntiavit; via Voyageri 1 ad eum subtiliter accommodata est). Sunt data initialia exemplaris, non independens confirmatio.
- Praetervolationes ut puncta tractantur (coni compositi); sine correctionibus viae et sine gravitate aliorum corporum.
- Catalogus stellarum approximatus est. Distantiae appropinquationis proximae ad rectam directionem velocitatis sensibiles sunt: Voyager 2–Sirius in exemplari ≈6,4 annos lucis praebet, in litteris ≈4,3 annos lucis; applicatio utrumque ostendit.
- Exemplar galacticum linearizatio circa orbitam Solis est: bonum per decem miliones annorum, indicativum ultra aliquot centum miliones annorum.
- Ultra aliquot milliarda annorum viae illustrativae sunt: sondae indestructibiles esse ponuntur, Galaxia intra ≈10¹⁹ annos evaporat, et expansio cosmica eas paucos miliones annorum lucis procul sistit.
- Dies finis transmissionis aestimationes sunt, non praedictiones officiales.

## Probationes

`node tests/model.test.js` exemplar probat (planetae, praetervolationes, positiones anni 2026, distantiae heliopausae, velocitates, valores finiti, appropinquationes ad stellas). Translationes in `i18n/*.json` inveniuntur (`python3 tools/build-i18n.py` eas inserit, `python3 tools/check-i18n.py` eas comprobat, `node tests/i18n-e2e.js index.html` omnes linguas et magnitudines screni probat).

## Licentia et gratiae

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Data missionis: NASA/JPL.

Auxilium: https://buymeacoffee.com/echo.of.the.strings
