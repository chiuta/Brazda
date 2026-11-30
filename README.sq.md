# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 1.8.0 · Përditësuar së fundi: 22 nëntor 2026

Një dekodues dhe kodues hap pas hapi për **Diskun e Artë të Voyagerit** (Voyager Interstellar Record). Një skedar HTML (`index.html`), pa varësi të jashtme, pa server, pa gjurmues. Funksionon offline: hapeni skedarin në një shfletues.

Aplikacioni është i disponueshëm në **8 gjuhë** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Zgjidhni gjuhën me butonat në krye të faqes; zgjedhja mbahet mend dhe `index.html?lang=de` hap drejtpërdrejt një gjuhë të caktuar.

## Çfarë bën

Aplikacioni ka 12 hapa të numëruar plus një hap hapës të drejtpërdrejtë:

1. **Disku dhe kopertina e tij**: një diagram ndërveprues me zona që mund t'i prekni.
2. **Shpejtësia**: 16⅔ rrotullime në minutë krahasuar me shpejtësi të tjera, dhe efekti në kohëzgjatjen e një rreshti.
3. **Ora e hidrogjenit**: kalimi 1420.405751768 MHz (periudha ≈ 0.704 ns) dhe një konvertues binar → kohë.
4. **Harta e pulsarëve**: periudha në sekonda → numri binar i njësive të hidrogjenit.
5. **Sinjali i një imazhi**: 512 rreshta × 8 ms × 384 mostra në 48 kHz; dëgjojeni dhe eksportoni WAV.
6. **Kalibrimi me rrethin**: vlerësim automatik i gjatësisë së rreshtit, saktësuar nga rrumbullakësia e rrethit.
7. **Dekodimi rresht pas rreshti**: animacion, shpejtësi e rregullueshme, zhurmë e brazdës.
8. **Ngjyra**: tri kuadro, R, G, B.
9. **Skedari juaj**: ngarkoni një incizim audio dhe dekodojeni lokalisht (kanali, fillimi, L, zhvendosja vertikale, mënyra e ngjyrës, eksporti PNG).
10. **Kontribuoni**: kushdo mund të dërgojë një përshëndetje të shkruar, një imazh ose një mesazh zanor (deri në 15 s) si paketë `.json`. Asgjë nuk del vetë nga shfletuesi. Adresa `…/index.html#contribute` e hap drejtpërdrejt këtë hap.
11. **Kodimi 2026–2027**: ndërtoni diskun e një sonde që nisët tani. Imazhet (me një rreth kalibrimi dhe një faqe teksti) bëhen një WAV 48 kHz; importoni kontributet e publikut pas moderimit; mund të shtoni një pjesë muzikore, vetëm me një fletë të drejtash të plotësuar; eksportoni WAV-in, një indeks, numrat për kopertinën dhe periudhat e pulsarëve në datën e nisjes.
12. **Disku origjinal (1977)**: 27 pjesët muzikore, 55 gjuhët, imazhet, mesazhet dhe situata e së drejtës së autorit.

◉ **Voyager sot** (hap aplikacionin): largësia e Voyager 1 nga Toka në kohë reale, me një numërim mbrapsht drejt pragut të një dite drite (18 nëntor 2026, 10:16:07 UTC), një numërator 24 orësh drite, boshtin kohor „rrezja e një mesazhi” dhe njësi në km, AU, ditë drite ose kohë drite. Llogaritet offline nga një model i kalibruar mbi piketat e botuara; devijimi i tij nga JPL Horizons nuk është matur, dhe Voyager 2 është një vlerësim më i përafërt (±1 AU). Hapi 1 ka edhe një legjendë të aksesueshme për diagramin e kopertinës, dhe hapi 11 mund të eksportojë një **kartolinë PNG** të diskut të koduar.

1.3.0 shton: një disk rrotullues në hapin 2 (një rresht zë gjithmonë 0,8° të brazdës; një imazh është 1,14 rrotullime), pulsarë të dëgjueshëm në hapin 4 (klikime në periudhën e vërtetë), një shkallë „Grand Tour” në hapin e drejtpërdrejtë (planetët, Pika e Zbehtë Blu e 1990, shokët e terminimit dhe heliopauzat e të dy sondave), një shirit me katër akte mbi navigimin e hapave, dhe një PWA (manifest, service worker, ikona) që instalohet dhe funksionon offline kur aplikacioni shërbehet përmes https; i hapur si skedar i vetëm sillet saktësisht si më parë. `tools/csp-hash.py` i ri rillogarit hash-et CSP të skripteve pas çdo ndryshimi të një skripti të brendshëm, dhe `npm run test:pwa` kontrollon service worker-in offline.

1.4.0 shton pamje paraprake të pasura të lidhjeve: etiketa Open Graph dhe Twitter Card me një imazh 1200×630 (`og-image.jpg`), një lidhje kanonike dhe të dhëna schema.org, që lidhjet të duken mirë në WhatsApp, Telegram, Facebook, X, LinkedIn dhe gjetkë. Etiketat tregojnë te `https://brazda.chiuta.ro/` (shih `CNAME`); pamja paraprake funksionon sapo faqja shërbehet nga ajo adresë. `tools/fff-hash.py` rifreskon hash-in kanonik dhe madhësinë pas ndryshimeve.

1.5.0 shton butona ndarjeje në fund të çdo hapi: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-mail, menunë e ndarjes së pajisjes (ku ofrohet) dhe „Kopjo lidhjen”. Secili hap vetëm aplikacionin ose sajtin e zgjedhur me lidhjen të gatshme; BRAZDA nuk dërgon vetë asgjë. Nëse pamja paraprake nuk shfaqet kur ndani, faqja ende nuk shërbehet te `https://brazda.chiuta.ro/` (aktivizoni GitHub Pages: Settings → Pages → branch `main`, folder root), ose rrjeti ende mban një pamje paraprake të vjetër në cache (rifreskojeni me Facebook Sharing Debugger).

1.6.0 e bën ndërfaqen më kompakte në kompjuter, tablet dhe telefon (kokë më e hollë, karta më të ngjeshura, dy kolona për „Voyager sot” në ekrane të gjera) dhe shton një buton lundrues „kthehu lart”, një panel aksesueshmërie (madhësia e tekstit 85–160 %, kontrast i lartë, pa animacione, tekst i lexueshëm me hapësira më të gjera, lidhje të nënvizuara me theksim të fortë të fokusit dhe lexim me zë të hapit aktual përmes sintezës së të folurit të shfletuesit), një lidhje „Kalo te përmbajtja” dhe respektim të cilësimeve të sistemit për lëvizje të reduktuar dhe kontrast të lartë. Zgjedhjet ruhen vetëm në pajisjen tuaj.

1.8.0 shton „Historinë e çelësave” (gjashtë shpjegime të shkurtra nga artikulli „Citind în stele” i Adrian Bănuță, rubrika „Misiunea Voyager – 50 de ani” e Magazin Voyager, rishkruar me fjalët tona: ora e hidrogjenit, shpejtësia e diskut, përshëndetjet, imazhet, harta e pulsarëve, ekipi), dy fotografi zyrtare NASA/JPL të diskut dhe të kopertinës së tij në hapin e diskut origjinal, dhe vonesën dyditore të „përshëndetjes” për Voyager 1.

## E drejta e autorit dhe muzika

Aplikacioni **nuk përmban** muzikë dhe asnjë incizim të mbrojtur. Pjesa muzikore në hapin 11 kërkon një skedar që e jepni ju, plus mbajtësit e të drejtave dhe një referencë licence. Një pjesë me të drejta të paqarta nuk mund të shtohet.

Shembulli "Here Comes the Sun" (Beatles) përfshihet si fletë nisjeje pikërisht sepse tregon problemin: kënga është e mbrojtur dhe për incizimin origjinal të Beatles ju duhet licencë si për kompozimin ashtu edhe për incizimin. Për interpretimin tuaj ju duhet vetëm licenca e kompozimit. Detajet dhe burimet janë në hapin 12.

Ky nuk është këshillë ligjore.

## Kufizime të njohura

- **Imazhet në hapat 1–8 janë skematike**, të gjeneruara në aplikacion; nuk janë imazhet e NASA-s. Për imazhet e vërteta përdorni hapin 9 me një segment audio nga një incizim i diskut.
- **Dekodimi i një incizimi të vërtetë nuk është provuar**, sepse nuk ka skedar të vërtetë në depo. Metoda është verifikuar në sinjale sintetike; mund të nevojitet akordim manual (fillimi, L, zhvendosja vertikale).
- **Kalibrimi automatik** ka dy faza. Vlerësimi me autokorrelacion e jep L me saktësi ~1 mostre, që do të thotë pjerrësi e dukshme nëpër 512 kolona. Vetëm saktësimi me rreth arrin ~0.002. Imazhet periodike (damë, vija diagonale) dhe tonet e pastra janë në natyrë të paqarta.
- **Periudhat e pulsarëve** (hapi 11) ekstrapolohen në mënyrë lineare nga vlera referimi të përafërta. Për një disk të vërtetë përdorni periudhat e matura të të 14 pulsarëve nga katalogu ATNF.
- **Lista „Sounds of Earth”** në hapin 12 është nga kujtesa dhe duhet verifikuar me burimet e NASA-s. Klasifikimi i të drejtave (A–D) është orientues dhe është i vetë autorit.
- **Kujtesa**: një kodim i madh kërkon shumë kujtesë. Kufiri është 160 kuadro në kompjuter dhe 60 në pajisje me prekje.
- **Përkthimet**: teksti rumun është origjinali; gjuhët e tjera u prodhuan me përkthim automatik dhe nuk janë shqyrtuar nga folës amtarë.
- Provuar vetëm në **Chromium** (Playwright). Safari dhe Firefox nuk u provuan; incizimi me mikrofon u provua vetëm me një pajisje audio të simuluar.

## Testet

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Testi në shfletues kontrollon, në çdo madhësi: të gjithë hapat, tejmbushjen horizontale, madhësinë e objektivave të prekjes, gabimet JS, skedarët audio dhe imazhi të dëmtuar, paketat keqdashëse të kontributeve (XSS, WAV me frekuencë 0 ose gjigante, base64 i cunguar, prototype pollution), vlerat ekstreme të fushave, kodimin me kontroll PSNR dhe bllokimin e pjesëve pa të drejta.

## Përkthimi

Tekstet jetojnë në `i18n/<lang>.json` (skedari rumun është burimi). Pas ndryshimit, ekzekutoni `python3 tools/build-i18n.py` për t'i ngulitur në `index.html`; `npm run test:i18n` kontrollon që çdo gjuhë ka çdo çelës, me të njëjtat zëvendësues dhe të njëjtin shënim të brendshëm.

## Siguria dhe privatësia

Gjithçka mbetet në shfletues. Faqja ka një CSP që ndalon çdo lidhje rrjeti (`connect-src 'none'`). Kontributet janë skedarë që përdoruesi i dërgon vetë; adresa e mbledhjes është konstantja `COLLECT_EMAIL` në `index.html`.

## Burimet

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Detaje zyrtare për diskun: NASA/JPL.

## Mbështetje

Nëse projekti ju bën punë: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licenca

MIT. Shih `LICENSE`.
