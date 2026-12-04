# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Simulazione interattiva delle traiettorie di Voyager 1 e 2 — dal lancio del 1977 a un miliardo di anni nel futuro, dai pianeti alla Via Lattea.

Versione: 1.3.1 · Ultimo aggiornamento: 2026-11-22

## Cosa fa

- Il tempo scorre dai lanci del 1977 fino a +10¹⁰⁰ anni — la fine del tempo, quando le stelle sono sparite e la materia si disgrega, ma Voyager resiste (per ipotesi). L'app si apre alla data di oggi, in tempo reale, e il pulsante 📅 salta a qualsiasi momento del passato o del futuro.
- Tour guidato (20 tappe, dal lancio alla fine del tempo), conto alla rovescia in diretta fino al primo giorno-luce di Voyager 1 (NASA: 18 nov. 2026, 10:16 UTC) con animazione del segnale radio e analogie di scala per la distanza attuale.
- Zoom da 1 UA a decine di migliaia di anni luce, con cerchi di riferimento per l'ora luce, il giorno luce (≈173 UA) e l'anno luce.
- Archi balistici (problema di Lambert) tra le date reali dei sorvoli, poi estrapolazione con la gravità del Sole e la dinamica galattica locale (equazioni epicicliche / di Hill).
- Eliosfera, nube di Oort e 19 stelle vicine con moto proprio, più una tabella dei passaggi più ravvicinati.
- Interfaccia in 8 lingue (EN, RO, FR, IT, ES, PT, DE, HU): si sceglie da Opzioni o aprendo la pagina con `?lang=xx`. La scelta viene ricordata; per impostazione predefinita si usa la lingua del browser.
- Un solo file HTML offline; l'interfaccia si adatta a telefoni, tablet e desktop.

## Uso

Apri `index.html` in un browser moderno — senza installazione né rete. Online: https://voiajor.chiuta.ro/

## Precisione e limiti

- Le posizioni del 5 nov. 2026 (Voyager 1 ≈172,3 UA, Voyager 2 ≈145,1 UA) sono calibrate sulle cifre pubbliche della missione, per il primo giorno-luce (18 nov. 2026, 10:16 UTC, annunciato dalla NASA; la traiettoria di Voyager 1 è regolata su di esso). Sono dati di ingresso del modello, non una convalida indipendente.
- I sorvoli sono trattati come punti (coniche raccordate); nessuna correzione di traiettoria né gravità di altri corpi.
- Il catalogo stellare è approssimativo. Le distanze di avvicinamento dipendono dalla direzione esatta della velocità: Voyager 2–Sirio dà ≈6,4 a.l. nel modello contro ≈4,3 a.l. in letteratura; l'app mostra entrambi i valori.
- Il modello galattico è una linearizzazione attorno all'orbita del Sole: buono su decine di milioni di anni, indicativo oltre qualche centinaio di milioni.
- Oltre qualche miliardo di anni i percorsi sono illustrativi: le sonde sono supposte indistruttibili, la Galassia evapora a ≈10¹⁹ anni e l'espansione cosmica le ferma a pochi milioni di al.
- Le date della fine delle trasmissioni sono stime, non previsioni ufficiali.

## Test

`node tests/model.test.js` verifica il modello (pianeti, sorvoli, posizioni 2026, distanze all'eliopausa, velocità, valori finiti, avvicinamenti a stelle). Translations live in `i18n/*.json` (`python3 tools/build-i18n.py` embeds them, `python3 tools/check-i18n.py` validates them, `node tests/i18n-e2e.js index.html` checks all languages and screen sizes).

## Licenza e crediti

Apache-2.0 © 2026 Alexandru-Ionuț Chiuță (Alexio). Dati della missione: NASA/JPL.

Sostieni il progetto: https://buymeacoffee.com/echo.of.the.strings
