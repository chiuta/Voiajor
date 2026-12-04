# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Interaktywna symulacja trajektorii Voyagera 1 i 2 — od startu w 1977 roku do chwili za miliard lat, od planet po Drogę Mleczną.

Wersja: 1.3.1 · Ostatnia aktualizacja: 2026-11-15

## Co robi

- Czas biegnie od startów w 1977 roku do +10¹⁰⁰ lat — końca czasu, gdy gwiazd już nie ma, a materia się rozpada, ale Voyager (z założenia) trwa. Aplikacja otwiera się na dzisiejszej dacie w czasie rzeczywistym, a przycisk 📅 przenosi do dowolnej chwili w przeszłości lub przyszłości.
- Wycieczka z przewodnikiem (20 przystanków od startu do końca czasu), odliczanie na żywo do pierwszej doby świetlnej Voyagera 1 (NASA: 18 listopada 2026, 10:16 UTC) z animacją sygnału radiowego oraz analogie skali dla bieżącej odległości.
- Powiększanie od 1 AU do dziesiątek tysięcy lat świetlnych, z pierścieniami odniesienia dla godziny świetlnej, doby świetlnej (≈173 AU) i roku świetlnego.
- Łuki balistyczne (zagadnienie Lamberta) między rzeczywistymi datami przelotów, następnie ekstrapolacja z grawitacją Słońca i lokalną dynamiką galaktyczną (epicykliczne / równania Hilla).
- Heliosfera, obłok Oorta i 19 pobliskich gwiazd z ruchem własnym, a także tabela najbliższych zbliżeń.
- Interfejs w 8 językach (EN, RO, FR, IT, ES, PT, DE, HU): wybierz go w Opcjach lub otwórz stronę z `?lang=xx`. Wybór jest zapamiętywany; domyślnie obowiązuje język przeglądarki.
- Jeden plik HTML działający offline; układ dostosowuje się do telefonów, tabletów i komputerów stacjonarnych.

## Użycie

Otwórz `index.html` w dowolnej nowoczesnej przeglądarce — bez instalacji, bez sieci. Online: https://voiajor.chiuta.ro/

## Dokładność i ograniczenia

- Pozycje z 5 listopada 2026 (Voyager 1 ≈172,3 AU, Voyager 2 ≈145,1 AU) są skalibrowane według publicznych danych misji, na pierwszą dobę świetlną (18 listopada 2026, 10:16 UTC, jak ogłosiła NASA; tor Voyagera 1 jest do niej precyzyjnie dostrojony). Są to dane wejściowe modelu, a nie niezależne potwierdzenie.
- Przeloty traktuje się jako punkty (sklejane stożkowe); bez korekt toru i bez grawitacji innych ciał.
- Katalog gwiazd jest przybliżony. Odległości największego zbliżenia są wrażliwe na dokładny kierunek prędkości: Voyager 2–Syriusz daje w modelu ≈6,4 l. św. wobec ≈4,3 l. św. w literaturze; aplikacja pokazuje obie wartości.
- Model galaktyczny to linearyzacja wokół orbity Słońca: dobra na dziesiątki milionów lat, orientacyjna powyżej kilkuset milionów.
- Po kilku miliardach lat tory są ilustracyjne: sondy uznaje się za niezniszczalne, Galaktyka wyparowuje po ≈10¹⁹ lat, a ekspansja kosmiczna zatrzymuje je kilka milionów l. św. dalej.
- Daty końca transmisji to szacunki, a nie oficjalne prognozy.

## Testy

`node tests/model.test.js` sprawdza model (planety, przeloty, pozycje z 2026, odległości heliopauzy, prędkości, wartości skończone, zbliżenia do gwiazd). Tłumaczenia znajdują się w `i18n/*.json` (`python3 tools/build-i18n.py` osadza je, `python3 tools/check-i18n.py` je waliduje, `node tests/i18n-e2e.js index.html` sprawdza wszystkie języki i rozmiary ekranu).

## Licencja i podziękowania

MIT © 2026 Alexandru-Ionuț Chiuță (Alexio). Dane misji: NASA/JPL.

Wsparcie: https://buymeacoffee.com/echo.of.the.strings
