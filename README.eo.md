# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 1.8.0 · Laste ĝisdatigita: 2026-11-22

Paŝo-post-paŝa malkodilo kaj kodilo por la **Ora Disko de Voyager** (Voyager Interstellar Record). Unu HTML-dosiero (`index.html`), sen eksteraj dependecoj, sen servilo, sen spurilo. Ĝi funkcias senrete: malfermu la dosieron en retumilo.

La aplikaĵo disponeblas en **8 lingvoj** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Elektu la lingvon per la butonoj ĉe la supro de la paĝo; la elekto estas memorata, kaj `index.html?lang=de` malfermas rekte difinitan lingvon.

## Kion ĝi faras

La aplikaĵo havas 12 numeritajn paŝojn kaj unu enkondukan vivan paŝon:

1. **La disko kaj ĝia kovrilo**: interaga diagramo kun zonoj, kiujn vi povas tuŝi.
2. **Rapideco**: 16⅔ rpm kompare kun aliaj rapidecoj, kaj la efiko al la daŭro de unu linio.
3. **La hidrogena horloĝo**: la transiro de 1420,405751768 MHz (periodo ≈ 0,704 ns) kaj konvertilo de binara nombro al tempo.
4. **La pulsara mapo**: periodo en sekundoj → binara nombro de hidrogenaj unuoj.
5. **La signalo de bildo**: 512 linioj × 8 ms × 384 specimenoj je 48 kHz; aŭskultu kaj eksportu WAV.
6. **Kalibrado per la cirklo**: aŭtomata takso de la longo de la linio, precizigita per la rondeco de la cirklo.
7. **Malkodado linio post linio**: animacio, alĝustigebla rapideco, bruo de la spuro.
8. **Koloro**: tri kadroj, R, G, B.
9. **Via propra dosiero**: ŝargu sonregistraĵon kaj malkodu ĝin loke (kanalo, komenco, L, vertikala ŝovo, kolora reĝimo, eksporto al PNG).
10. **Kontribuu**: iu ajn povas sendi skribitan saluton, bildon aŭ voĉmesaĝon (ĝis 15 s) kiel `.json`-pakaĵon. Nenio forlasas la retumilon per si mem. La adreso `…/index.html#contribute` rekte malfermas ĉi tiun paŝon.
11. **Kodado 2026–2027**: konstruu la diskon de nun lanĉota enketilo. Bildoj (kun kalibra cirklo kaj tekstpaĝo) fariĝas WAV je 48 kHz; vi enportas la kontribuojn de la publiko post moderado; vi povas aldoni muzikaĵon, nur kun plenigita rajta folio; vi eksportas la WAV, indekson, la nombrojn por la kovrilo kaj la pulsarajn periodojn je la dato de lanĉo.
12. **La originala disko (1977)**: la 27 muzikaĵoj, la 55 lingvoj, la bildoj, la mesaĝoj kaj la situacio pri kopirajto.

◉ **Voyager hodiaŭ** (malfermas la aplikaĵon): la distanco de Voyager 1 for de la Tero en reala tempo, kun kontraŭnombrado ĝis la sojlo de unu lumtago (18 novembro 2026, 10:16:07 UTC), 24-lumhora ciferplato, la templinio „radio de mesaĝo“ kaj unuoj en km, AU, lumtagoj aŭ lumtempo. Ĝi estas kalkulata senrete el modelo kalibrita laŭ publikigitaj mejlopostenoj; ĝia devio disde JPL Horizons ne estis mezurita, kaj Voyager 2 estas pli kruda takso (±1 AU). La paŝo 1 ankaŭ havas alireblan legendon por la diagramo de la kovrilo, kaj la paŝo 11 povas eksporti **PNG-poŝtkarton** de la kodita disko.

1.3.0 aldonas: turniĝantan diskon en paŝo 2 (linio ĉiam okupas 0,8° de la kanelo; unu bildo estas 1,14 turnoj), aŭdeblajn pulsarojn en paŝo 4 (klakoj laŭ la vera periodo), skalon „Grand Tour“ en la viva paŝo (planedoj, la Pale Blue Dot de 1990, terminaj ŝokoj kaj heliopaŭzoj de ambaŭ enketiloj), breton de kvar aktoj super la paŝa navigado, kaj PWA (manifesto, service worker, piktogramoj), kiu instaliĝas kaj funkcias senrete kiam la aplikaĵo estas servata per https; malfermita kiel unu dosiero ĝi sin kondutas ĝuste kiel antaŭe. La nova `tools/csp-hash.py` rekalkulas la CSP-haketojn de la skriptoj post ĉiu redakto de enŝtopita skripto, kaj `npm run test:pwa` kontrolas la service worker senrete.

1.4.0 aldonas riĉajn ligilajn antaŭrigardojn: etikedojn Open Graph kaj Twitter Card kun bildo 1200×630 (`og-image.jpg`), kanonan ligilon kaj datenojn de schema.org, tiel ke ligiloj aspektas bone en WhatsApp, Telegram, Facebook, X, LinkedIn kaj aliaj. La etikedoj montras al `https://brazda.chiuta.ro/` (vidu `CNAME`); la antaŭrigardo funkcias kiam la paĝo estas servata de tiu adreso. `tools/fff-hash.py` refreŝigas la kanonan haketon kaj grandon post redaktoj.

1.5.0 aldonas komunigajn butonojn ĉe la fino de ĉiu paŝo: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, retpoŝto, la denaskan komunigan menuon de la aparato (kie disponebla) kaj „Kopii ligilon“. Ĉiu el ili nur malfermas la elektitan aplikaĵon aŭ retejon kun preparita ligilo; BRAZDA mem nenion sendas. Se la antaŭrigardo ne aperas kiam vi komunigas, la paĝo ankoraŭ ne estas servata ĉe `https://brazda.chiuta.ro/` (ŝaltu GitHub Pages: Settings → Pages → branch `main`, folder root), aŭ la reto ankoraŭ havas malnovan kaŝmemorigitan antaŭrigardon (refreŝigu ĝin per la Facebook Sharing Debugger).

1.6.0 igas la interfacon pli kompakta sur labortablo, tabulkomputilo kaj telefono (pli maldika kapo, pli streĉaj kartoj, du kolumnoj por „Voyager hodiaŭ“ sur larĝaj ekranoj) kaj aldonas ŝvebantan butonon „reen al la supro“, alirebleco-panelon (teksta grando 85–160 %, alta kontrasto, sen animacioj, legebla teksto kun pli larĝaj interspacoj, substrekitaj ligiloj kun forta fokuso, kaj laŭtlegado de la aktuala paŝo per la voĉsintezo de la retumilo), ligilon „Salti al la enhavo“, kaj respekton al la sistemaj agordoj pri malpliigita moviĝo kaj alta kontrasto. La elektoj estas konservataj nur en via aparato.

1.8.0 aldonas „La historio de la ŝlosiloj“ (ses mallongaj klarigoj el la artikolo „Citind în stele“ de Adrian Bănuță, rubriko „Misiunea Voyager – 50 de ani“ de Magazin Voyager, reverkitaj per niaj propraj vortoj: la hidrogena horloĝo, la rapideco de la disko, la salutoj, la bildoj, la pulsara mapo, la teamo), du oficialajn fotojn de NASA/JPL de la disko kaj ĝia kovrilo en la paŝo pri la originala disko, kaj la du-tagan prokraston de la „saluton“ por Voyager 1.

## Kopirajto kaj muziko

La aplikaĵo **enhavas neniun** muzikon nek protektitan registraĵon. La muzikaĵo en paŝo 11 postulas dosieron, kiun vi mem provizas, kaj la rajtulojn kaj referencon al licenco. Muzikaĵo kun neklaraj rajtoj ne povas esti aldonita.

La ekzemplo „Here Comes the Sun“ (Beatles) estas inkluzivita kiel startfolio ĝuste ĉar ĝi montras la problemon: la kanto estas protektita, kaj por la originala registraĵo de la Beatles vi bezonas licencon kaj por la komponaĵo kaj por la registraĵo. Por via propra plenumo vi bezonas nur la licencon por la komponaĵo. Detaloj kaj fontoj troviĝas en paŝo 12.

Ĉi tio ne estas jura konsilo.

## Konataj limigoj

- **La bildoj en la paŝoj 1–8 estas skemaj**, generitaj en la aplikaĵo; ili ne estas la bildoj de NASA. Por la veraj bildoj uzu la paŝon 9 kun sonsegmento el registraĵo de la disko.
- **La malkodado de vera registraĵo ne estis testita**, ĉar ne ekzistas vera dosiero en la deponejo. La metodo estas kontrolita per sintezaj signaloj; mana agordo (komenco, L, vertikala ŝovo) povas esti necesa.
- **La aŭtomata kalibrado** havas du stadiojn. La takso per aŭtokorelacio donas L kun precizeco de ~1 specimeno, kio signifas videblan klinon tra 512 kolumnoj. Nur la precizigo per la cirklo atingas ~0,002. Periodaj bildoj (ŝakaj tabuloj, diagonalaj strioj) kaj puraj tonoj estas laŭnature ambiguaj.
- **La pulsaraj periodoj** (paŝo 11) estas linie ekstrapolataj el proksimumaj referencaj valoroj. Por vera disko uzu la mezuritajn periodojn de ĉiuj 14 pulsaroj el la katalogo ATNF.
- **La listo „Sounds of Earth“** en paŝo 12 estas laŭmemora kaj devas esti kontrolita kontraŭ fontoj de NASA. La klasado de rajtoj (A–D) estas indika kaj propra de la aŭtoro.
- **Memoro**: granda kodado bezonas multe da memoro. La limo estas 160 kadroj sur labortablo kaj 60 sur tuŝekranaj aparatoj.
- **Tradukoj**: la rumana teksto estas la originalo; la aliaj lingvoj estis produktitaj per maŝintradukado kaj ne estis kontrolitaj de denaskaj parolantoj.
- Testita nur en **Chromium** (Playwright). Safari kaj Firefox ne estis provitaj; mikrofona registrado estis provita nur per simulita sonaparato.

## Testoj

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

La retumila testo kontrolas, ĉe ĉiu grando: ĉiujn paŝojn, horizontalan superfluon, grandon de tuŝceloj, JS-erarojn, difektitajn son- kaj bilddosierojn, malicajn kontribu-pakaĵojn (XSS, WAV kun frekvenco 0 aŭ grandega, detranĉita base64, poluo de prototipo), ekstremajn valorojn de kampoj, kodadon kun kontrolo de PSNR kaj la blokadon de muzikaĵoj sen rajtoj.

## Tradukado

La tekstoj loĝas en `i18n/<lang>.json` (la rumana dosiero estas la fonto). Post redaktado, rulu `python3 tools/build-i18n.py` por enigi ilin en `index.html`; `npm run test:i18n` kontrolas, ke ĉiu lingvo havas ĉiun ŝlosilon, kun samaj lokokupiloj kaj sama enteksta markado.

## Sekureco kaj privateco

Ĉio restas en la retumilo. La paĝo havas CSP, kiu malpermesas ajnan retan konekton (`connect-src 'none'`). Kontribuoj estas dosieroj, kiujn la uzanto mem sendas; la kolekta adreso estas la konstanto `COLLECT_EMAIL` en `index.html`.

## Fontoj

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Oficialaj detaloj pri la disko: NASA/JPL.

## Subteno

Se la projekto utilas al vi: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licenco

MIT. Vidu `LICENSE`.
