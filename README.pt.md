# VOIAJOR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Simulação interativa das trajetórias da Voyager 1 e 2 — do lançamento em 1977 até daqui a mil milhões de anos, dos planetas à Via Láctea.

Versão: 1.3.1 · Última atualização: 2026-11-22

## O que faz

- O tempo corre dos lançamentos de 1977 até +10¹⁰⁰ anos — o fim do tempo, quando as estrelas desapareceram e a matéria se desfaz, mas a Voyager resiste (por hipótese). A app abre na data de hoje, em tempo real, e o botão 📅 salta para qualquer momento do passado ou do futuro.
- Visita guiada (20 paragens, do lançamento ao fim do tempo), contagem decrescente em direto até ao primeiro dia-luz da Voyager 1 (NASA: 18 nov. 2026, 10:16 UTC) com animação do sinal de rádio e analogias de escala para a distância atual.
- Zoom de 1 UA a dezenas de milhares de anos-luz, com círculos de referência para a hora-luz, o dia-luz (≈173 UA) e o ano-luz.
- Arcos balísticos (problema de Lambert) entre as datas reais dos sobrevoos e depois extrapolação com a gravidade do Sol e a dinâmica galáctica local (equações epicíclicas / de Hill).
- Heliosfera, nuvem de Oort e 19 estrelas próximas com movimento próprio, mais uma tabela das aproximações mais próximas.
- Interface em 8 idiomas (EN, RO, FR, IT, ES, PT, DE, HU): escolhe-se em Opções ou abrindo a página com `?lang=xx`. A escolha é guardada; por defeito usa-se o idioma do navegador.
- Um único ficheiro HTML offline; a interface adapta-se a telemóveis, tablets e computadores.

## Utilização

Abra `index.html` num navegador moderno — sem instalação nem rede. Online: https://voiajor.chiuta.ro/

## Precisão e limites

- As posições de 5 nov. 2026 (Voyager 1 ≈172,3 UA, Voyager 2 ≈145,1 UA) estão calibradas com os números públicos da missão, para o primeiro dia-luz (18 nov. 2026, 10:16 UTC, anunciado pela NASA; a trajetória da Voyager 1 é ajustada a ele). São dados de entrada do modelo, não uma validação independente.
- Os sobrevoos são tratados como pontos (cónicas ligadas); sem correções de trajetória nem gravidade de outros corpos.
- O catálogo de estrelas é aproximado. As distâncias de aproximação dependem da direção exata da velocidade: Voyager 2–Sírio dá ≈6,4 a.l. no modelo contra ≈4,3 a.l. na literatura; a aplicação mostra ambos.
- O modelo galáctico é uma linearização em torno da órbita do Sol: bom ao longo de dezenas de milhões de anos, indicativo para além de algumas centenas de milhões.
- Além de alguns milhares de milhões de anos, as trajetórias são ilustrativas: as sondas são supostas indestrutíveis, a Galáxia evapora-se a ≈10¹⁹ anos e a expansão cósmica pára-as a alguns milhões de al.
- As datas do fim da transmissão são estimativas, não previsões oficiais.

## Testes

`node tests/model.test.js` verifica o modelo (planetas, sobrevoos, posições de 2026, distâncias à heliopausa, velocidades, valores finitos, aproximações a estrelas). Translations live in `i18n/*.json` (`python3 tools/build-i18n.py` embeds them, `python3 tools/check-i18n.py` validates them, `node tests/i18n-e2e.js index.html` checks all languages and screen sizes).

## Licença e créditos

Apache-2.0 © 2026 Alexandru-Ionuț Chiuță (Alexio). Dados da missão: NASA/JPL.

Apoie o projeto: https://buymeacoffee.com/echo.of.the.strings
