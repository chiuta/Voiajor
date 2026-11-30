# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Interaktivna simulacija putanja Voyagera 1 i 2 — od lansiranja 1977. do trenutka za milijardu godina, od planeta do Mliječne staze.

Verzija: 1.3.1 · Posljednje ažuriranje: 2026-11-15

## Što radi

- Vrijeme teče od lansiranja 1977. do +10¹⁰⁰ godina — kraja vremena, kad zvijezda više nema, a tvar se raspada, ali Voyager (po pretpostavci) opstaje. Aplikacija se otvara na današnjem datumu u stvarnom vremenu, a gumb 📅 skače na bilo koji trenutak u prošlosti ili budućnosti.
- Vođena tura (20 postaja od lansiranja do kraja vremena), živo odbrojavanje do prvog svjetlosnog dana Voyagera 1 (NASA: 18. studenoga 2026., 10:16 UTC) s animacijom radijskog signala te analogije mjerila za trenutačnu udaljenost.
- Zumiranje od 1 AU do desetaka tisuća svjetlosnih godina, s referentnim kružnicama za svjetlosni sat, svjetlosni dan (≈173 AU) i svjetlosnu godinu.
- Balističke putanje (Lambertov problem) između stvarnih datuma preleta, zatim ekstrapolacija sa Sunčevom gravitacijom i lokalnom galaktičkom dinamikom (epiciklične / Hillove jednadžbe).
- Heliosfera, Oortov oblak i 19 obližnjih zvijezda s vlastitim gibanjem, uz tablicu najbližih približavanja.
- Sučelje na 8 jezika (EN, RO, FR, IT, ES, PT, DE, HU): odaberite ga u Opcijama ili otvorite stranicu s `?lang=xx`. Odabir se pamti; zadani jezik prati jezik preglednika.
- Jedna izvanmrežna HTML datoteka; raspored se prilagođava telefonima, tabletima i stolnim računalima.

## Korištenje

Otvorite `index.html` u bilo kojem modernom pregledniku — bez instalacije, bez mreže. Na mreži: https://voiajor.chiuta.ro/

## Točnost i ograničenja

- Položaji od 5. studenoga 2026. (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) kalibrirani su prema javnim podacima misije, za prvi svjetlosni dan (18. studenoga 2026., 10:16 UTC, kako je objavio NASA; putanja Voyagera 1 fino je namještena prema njemu). To su ulazni podaci modela, a ne neovisna potvrda.
- Preleti se tretiraju kao točke (spojene konike); bez korekcija putanje i bez gravitacije drugih tijela.
- Katalog zvijezda je približan. Udaljenosti najbližeg približavanja osjetljive su na točan smjer brzine: Voyager 2 – Sirius daje ≈6,4 sg u modelu naspram ≈4,3 sg u literaturi; aplikacija prikazuje obje vrijednosti.
- Galaktički model je linearizacija oko Sunčeve orbite: dobar za desetke milijuna godina, okvirni nakon nekoliko stotina milijuna.
- Nakon nekoliko milijardi godina putanje su ilustrativne: pretpostavlja se da su sonde neuništive, Galaktika isparava za ≈10¹⁹ godina, a kozmičko širenje ih zaustavlja nekoliko milijuna sg daleko.
- Datumi kraja prijenosa su procjene, a ne službene prognoze.

## Testovi

`node tests/model.test.js` provjerava model (planeti, preleti, položaji 2026., udaljenosti heliopauze, brzine, konačne vrijednosti, približavanja zvijezdama). Prijevodi se nalaze u `i18n/*.json` (`python3 tools/build-i18n.py` ih ugrađuje, `python3 tools/check-i18n.py` ih provjerava, `node tests/i18n-e2e.js index.html` provjerava sve jezike i veličine zaslona).

## Licenca i zasluge

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Podaci misije: NASA/JPL.

Podrška: https://buymeacoffee.com/echo.of.the.strings
