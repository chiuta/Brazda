# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 1.8.0 · Palutni nevi-kerdi: 22 novembri 2026

Dekoderi thaj enkoderi pa **Somnakuni Plata e Voyager-eskiri** (Voyager Interstellar Record), pas-pe-pas. Ek HTML file (`index.html`), bi avrutne chingarimasko, bi server, bi trackeri. Kerel buti offline: putrad e file ande browseri.

E aplikatsia si ande **8 chiba** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Alos e chib le butonenca opral ando phuv e pagina; o alosaripe achol ando sikaripe, thaj `index.html?lang=de` putrel direkt ek chib.

## So kerel

E aplikatsia si 12 numerime pasa thaj ek putardo djivdo pas:

1. **E plata thaj lakro kapaki**: interaktivno diagrama le zonenca so šaj das pe lende.
2. **Zoralipe**: 16⅔ ture ando minuto paruvde avre zoralimasa, thaj so kerel ando bajipe e linjako.
3. **O hidrogenosko ceasi**: o transizia 1420.405751768 MHz (perioda ≈ 0.704 ns) thaj ek konvertori binaro → vreme.
4. **E harta le pulsarenqiri**: perioda ande sekundi → binaro numero e hidrogenoske jedinitsenqiro.
5. **O signali e sikavimaskoro**: 512 linji × 8 ms × 384 prindjaripe pe 48 kHz; asun thaj eksportin WAV.
6. **Kalibrarea le kruzosa**: automatiko kalkulo e lungimasko e linjako, mištardo le kruglimasa e kruzosko.
7. **Dekodarea linja pa linja**: animatsia, zoralipe so šaj paruvdol, zgomoto e drumesko.
8. **Ranga**: trin kadre, R, G, B.
9. **Teri korkori file**: pel ek audio zapisi thaj dekodin les lokalno (kanali, ankalipe, L, vertikalo paruvipe, moda e rangako, eksporto PNG).
10. **Del tut kotor**: sako šaj bičhal ek lekhardo najis, ek sikavimasko vaj ek glaso lava (dži ka 15 s) sar `.json` pakheto. Ni so na nikljol korkoro andar o browseri. E adresa `…/index.html#contribute` putrel direkt custo pas.
11. **Enkodarea 2026–2027**: keri e plata ke ek sonda so si bičhaldi akana. E sikavimata (le kalibrimasko kruzosa thaj ek lekhardi pagina) ginjon WAV pe 48 kHz; importin le kotora le publikako pala moderarea; šaj čhives ek muzikali traka, numa le kheribnasa pherdi lila le čačimaske; eksportin o WAV, ek indeksi, o numera ando kapaki thaj e periodi le pulsarenqiri pe data e bičhaldipaski.
12. **E purani plata (1977)**: e 27 muzikake kotora, e 55 chiba, e sikavimata, e lava thaj e situatsia le autorsko čačimasqiri.

◉ **Voyager adjes** (putrel e aplikatsia): e dromaripe le Voyager 1 katar e Phuv ande čačutni vreme, le numaripe palpale dži ka o prago jekh svetlosko dies (18 novembri 2026, 10:16:07 UTC), ek ceasi pa 24 svetlosko ore, e vremeskiri linia „o ray le lavesko” thaj jedinitsi ande km, AU, svetlosko dies vaj svetlosko vreme. Si kalkulimi offline katar ek model kalibrimo pe publikimi važna than; lako paruvipe katar JPL Horizons na si marimo, thaj o Voyager 2 si ek majbaro kalkulo (±1 AU). O pas 1 si ke ek legenda so šaj dikhel pa o diagrama le kapakoski, thaj o pas 11 šaj eksportinel ek **postcard PNG** le enkodimi platako.

O 1.3.0 čhivel: ek plata so phirel ando pas 2 (ek linia sakoneska lel 0.8° katar o šanci; jekh sikavimasko si 1.14 phirimata), pulsari so šunjon pe ando pas 4 (klikuri le čačune periodasa), ek skala „Grand Tour” ando djivdo pas (planeti, o Pale Blue Dot katar 1990, e termination shock thaj e heliopausi le duje sondenqiri), ek bara le štar aktonqiri opral e navigatsia le pasenqiri, thaj ek PWA (manifest, service worker, ikoni) so instalinol thaj kerel offline kana e aplikatsia si diji pe https; putrado sar jekh file, kerel sar angleder. O nevo `tools/csp-hash.py` palpale kalkulinel e hashi le CSP skriptenqere pala sakoi paruvdi andar-skripti, thaj `npm run test:pwa` dikhel o service worker offline.

O 1.4.0 čhivel barvale angledikhipe le linkenqere: tagi Open Graph thaj Twitter Card le sikavimasa 1200×630 (`og-image.jpg`), ek kanonikalo link thaj datumi schema.org, so le linkura te dikhen šukar ande WhatsApp, Telegram, Facebook, X, LinkedIn thaj avre. E tagi sikaven pe `https://brazda.chiuta.ro/` (dikh `CNAME`); o angledikhipe kerel buti kana e pagina si dini katar kodi adresa. `tools/fff-hash.py` nevo kerel o kanonikalo hashi thaj o baripe pala paruvipa.

O 1.5.0 čhivel butonuri pa kovlipe tela sakoneste pas: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-mail, o nativo menyu pa kovlipe le mashinako (kaj si) thaj „Kopiin o link”. Sakoneste numa putrel e alosardi aplikatsia vaj sajto le linkosa dikhlo; BRAZDA korkoro ni so na bičhalel. Te o angledikhipe na ašel kana kovlines, e pagina na si ci dini pe `https://brazda.chiuta.ro/` (kher GitHub Pages: Settings → Pages → branch `main`, folder root), vaj e rjeta ačhol ek purano cache angledikhipe (nevo les le Facebook Sharing Debugger).

O 1.6.0 kerel o interfejsi majkompakto pe desktop, tablet thaj telefoni (majphanglo header, majphande kartsa, duj kolonji ando „Voyager adjes” pe bare ekrani) thaj čhivel ek plutitoro buton „palpale opre”, ek panel pa dikhljarimasko (baripe e lekharipaskoro 85–160 %, bari kontrasto, bi animatsie, drabarno lekharipe majbare themasa maškar o lava, link le tele-line thaj zoralo fokuso, thaj akhardipe e akanutne pasa le browserosko glasosko sintezasa), ek link „Džal ko kuntentso”, thaj godinipe le sistemoske rodimasko pa tikno gindo vaj bari kontrasto. O alosarimata ačhon numa pe ćiro mašina.

O 1.8.0 čhivel „E rakhiba le čhavengiri” (šov cine ramomata katar o artikolo „Citind în stele” le Adrian Bănuță, rubrika Magazin Voyager „Misiunea Voyager – 50 de ani”, nevo ramome amare lavenca: o hidrogenosko ceasi, o zoralipe e platako, e najisa, e sikavimata, e harta le pulsarenqiri, o ekipa), duj oficialo fotografie NASA/JPL le zapisoske thaj lako kapaki ando pas le purane platako, thaj o duj dengo „sastipe” cinuardo ando Voyager 1.

## Autorsko čačimos thaj muzika

E aplikatsia **na si** ni muzika thaj ni jekh arakhado zapisi. E muzikali traka ando pas 11 mangel ek file so del tu, thaj le čačimaske gazde thaj ek referentsa le licencake. Ek traka le na-sikavde čačimasa na šaj čhivel.

O misal „Here Comes the Sun” (Beatles) si čhivdo sar ek angluni lil numa vašoda kaj sikavel e problema: o gili si arakhli, thaj pale o purano Beatles zapisi si tut trobul ek licenca vaš o kompozitsia thaj vaš o zapisi. Vaš ćiro korkoro kerdipe trobul tut numa e licenca pa kompozitsia. E detaljura thaj e izvora si ando pas 12.

Kava na si juridikano sfato.

## Dikhle limiti

- **E sikavimata ando pasa 1–8 si šematikane**, kerde ande aplikatsia; na si e NASA sikavimata. Vaš e čačune sikavimata kheri o pas 9 le ek audio kotor katar ek zapisi e platako.
- **O dekodarimos ek čačuno zapisoskoro na si dikhlo**, kaj ande repozitori na si čačuno file. O metoda si verificimi pe sintetikane signali; šaj trobulo manualo kheribe (ankalipe, L, vertikalo paruvipe).
- **E automatiko kalibrarea** si duj etapi. O kalkulo le autokorelatsiasa del o L le precizia ~1 prindjaripe, so sikavel ek dikhlo mangipe pe 512 kolonji. Numa o mištaripe le kruzosa del ~0.002. E periodikane sikavimata (šahi, diagonale bare) thaj e čiste tonuri si bi-dikhlo pa lengo anav.
- **E periodi le pulsarenqiri** (pas 11) si extrapolimi linearno katar e aproksimativne referentsa vrednosti. Vaš ek čačuni plata kheri e meritne periodi le 14 pulsarenqiri katar o katalogo ATNF.
- **O lilvari „Sounds of Earth”** ando pas 12 si katar o gindo thaj trubul te dikhel pe o NASA izvora. E klasifikatsia le čačimaskiri (A–D) si indikativi thaj si le autorosqiri.
- **Memoria**: ek bari enkodarea mangel but memoria. O limiti si 160 kadre pe desktop thaj 60 pe touch mašini.
- **Prevodi**: o romanikano lekharipe si o originali; e avre chiba sine kerde mašinako prevodosa thaj na si dikhle katar o nativo vorbitorura.
- Testimo numa ande **Chromium** (Playwright). Safari thaj Firefox na sine probime; o zapisi katar o mikrofoni sine probimo numa le simulimi audio mašinasa.

## Testi

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

O browserosko testi dikhel, pe sako baripe: sare e pasa, e horizontalo pherdipe, o baripe e touch ciljenqiro, e JS greshi, e phagle audio thaj sikavimasko file, e bilačhe pakheti le kotorenqiri (XSS, WAV le frekventsiasa 0 vaj bari, phagli base64, prototype pollution), e ekstremo vrednosti le poljenqiri, enkodarea le PSNR dikhlimasa thaj o phandipe e trakenqiro bi čačimasa.

## Prevodi

E lekharipa bešen ande `i18n/<lang>.json` (o romanikano file si o izvori). Palal o kheripe, kher `python3 tools/build-i18n.py` te čhives len ande `index.html`; `npm run test:i18n` dikhel kaj sako chib si sako klidi, le ista placeholderonenca thaj le ista inline markuposa.

## Siguranca thaj privatnost

Sa ačhol ando browseri. E pagina si CSP so phandel sako rjetako zurdipe (`connect-src 'none'`). E kotora si filea so o manuš bičhalel korkoro; e adresa pa o khedipe si e konstanta `COLLECT_EMAIL` ando `index.html`.

## Izvora

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Oficialo detaljura pa e plata: NASA/JPL.

## Pomoš

Te o projekti si tuke upotrebimo: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licenca

MIT. Dikh `LICENSE`.
