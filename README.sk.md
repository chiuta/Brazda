# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 1.8.0 · Posledná aktualizácia: 22. novembra 2026

Dekodér a kodér **Zlatého záznamu sondy Voyager** (Voyager Interstellar Record) krok za krokom. Jeden súbor HTML (`index.html`), bez externých závislostí, bez servera, bez sledovačov. Funguje offline: otvorte súbor v prehliadači.

Aplikácia je dostupná v **8 jazykoch** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Jazyk vyberiete tlačidlami v hornej časti stránky; voľba sa zapamätá a `index.html?lang=de` otvorí daný jazyk priamo.

## Čo robí

Aplikácia má 12 číslovaných krokov a úvodný živý krok:

1. **Disk a jeho obal**: interaktívny diagram so zónami, na ktoré možno ťuknúť.
2. **Rýchlosť**: 16⅔ ot./min v porovnaní s inými rýchlosťami a vplyv na trvanie riadku.
3. **Vodíkové hodiny**: prechod 1420.405751768 MHz (perióda ≈ 0.704 ns) a prevodník binárne číslo → čas.
4. **Mapa pulzarov**: perióda v sekundách → binárne číslo vodíkových jednotiek.
5. **Signál obrazu**: 512 riadkov × 8 ms × 384 vzoriek pri 48 kHz; počúvajte a exportujte WAV.
6. **Kalibrácia pomocou kruhu**: automatický odhad dĺžky riadku, spresnený podľa okrúhlosti kruhu.
7. **Dekódovanie riadok po riadku**: animácia, nastaviteľná rýchlosť, šum stopy.
8. **Farba**: tri snímky, R, G, B.
9. **Váš vlastný súbor**: nahrajte zvukovú nahrávku a dekódujte ju lokálne (kanál, začiatok, L, vertikálny posun, farebný režim, export do PNG).
10. **Prispejte**: ktokoľvek môže poslať písaný pozdrav, obraz alebo hlasovú správu (do 15 s) ako balík `.json`. Z prehliadača nič neodíde samo od seba. Adresa `…/index.html#contribute` otvorí tento krok priamo.
11. **Kódovanie 2026–2027**: vytvorte disk pre sondu vypustenú teraz. Obrazy (s kalibračným kruhom a textovou stranou) sa zmenia na WAV s 48 kHz; po moderovaní importujete príspevky verejnosti; môžete pridať hudobnú stopu, len s vyplneným listom práv; exportujete WAV, index, čísla pre obal a periódy pulzarov k dátumu štartu.
12. **Pôvodný disk (1977)**: 27 hudobných skladieb, 55 jazykov, obrazy, odkazy a situácia s autorskými právami.

◉ **Voyager dnes** (otvorí aplikáciu): vzdialenosť sondy Voyager 1 od Zeme v reálnom čase s odpočtom k hranici jedného svetelného dňa (18. novembra 2026, 10:16:07 UTC), ciferníkom s 24 svetelnými hodinami, časovou osou „lúč správy“ a jednotkami v km, AU, svetelných dňoch alebo svetelnom čase. Počíta sa offline z modelu kalibrovaného podľa zverejnených medzníkov; jeho odchýlka od JPL Horizons sa nemerala a Voyager 2 je hrubší odhad (±1 AU). Krok 1 má tiež prístupnú legendu k diagramu obalu a krok 11 môže exportovať **pohľadnicu PNG** zakódovaného disku.

Verzia 1.3.0 pridáva: otáčajúci sa disk v kroku 2 (riadok vždy zaberie 0.8° drážky; jeden obraz je 1.14 otáčky), počuteľné pulzary v kroku 4 (kliknutia v skutočnej perióde), stupnicu „Grand Tour“ v živom kroku (planéty, Bledomodrý bod z roku 1990, terminačné rázy a heliopauzy oboch sond), lištu so štyrmi dejstvami nad navigáciou krokov a PWA (manifest, service worker, ikony), ktorá sa nainštaluje a funguje offline, keď sa aplikácia poskytuje cez https; otvorená ako jediný súbor sa správa presne ako predtým. Nový `tools/csp-hash.py` prepočíta hashe skriptov CSP po každej úprave vloženého skriptu a `npm run test:pwa` overí service worker offline.

Verzia 1.4.0 pridáva bohaté ukážky odkazov: značky Open Graph a Twitter Card s obrázkom 1200×630 (`og-image.jpg`), kanonický odkaz a údaje schema.org, aby odkazy pekne vyzerali vo WhatsApp, Telegrame, Facebooku, X, LinkedIne a inde. Značky smerujú na `https://brazda.chiuta.ro/` (pozri `CNAME`); ukážka funguje, keď sa stránka poskytuje z tejto adresy. `tools/fff-hash.py` po úpravách obnoví kanonický hash a veľkosť.

Verzia 1.5.0 pridáva tlačidlá na zdieľanie dole pri každom kroku: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-mail, natívnu ponuku zdieľania zariadenia (ak je k dispozícii) a „Kopírovať odkaz“. Každé z nich len otvorí zvolenú aplikáciu alebo stránku s pripraveným odkazom; BRAZDA sám nič neodosiela. Ak sa ukážka pri zdieľaní nezobrazí, stránka sa ešte neposkytuje na `https://brazda.chiuta.ro/` (zapnite GitHub Pages: Settings → Pages → branch `main`, folder root) alebo sieť ešte drží starú ukážku z vyrovnávacej pamäte (obnovte ju pomocou Facebook Sharing Debugger).

Verzia 1.6.0 robí rozhranie kompaktnejším na počítači, tablete a telefóne (užšia hlavička, tesnejšie karty, dva stĺpce pre „Voyager dnes“ na širokých obrazovkách) a pridáva plávajúce tlačidlo „späť hore“, panel prístupnosti (veľkosť textu 85–160 %, vysoký kontrast, bez animácií, čitateľný text s väčšími medzerami, podčiarknuté odkazy so silným zvýraznením fokusu a čítanie aktuálneho kroku nahlas cez syntézu reči prehliadača), odkaz „Preskočiť na obsah“ a rešpektovanie systémových nastavení zníženého pohybu a vysokého kontrastu. Voľby sa uchovávajú iba vo vašom zariadení.

Verzia 1.8.0 pridáva „Príbeh kľúčov“ (šesť krátkych vysvetlení z článku „Citind în stele“ od Adriana Bănuțu, rubrika „Misiunea Voyager – 50 de ani“ v Magazin Voyager, prepísaných našimi slovami: vodíkové hodiny, rýchlosť disku, pozdravy, obrazy, mapa pulzarov, tím), dve oficiálne fotografie NASA/JPL záznamu a jeho obalu v kroku pôvodného disku a dvojdňové oneskorenie „ahoj“ pre Voyager 1.

## Autorské práva a hudba

Aplikácia **neobsahuje** žiadnu hudbu ani chránenú nahrávku. Hudobná stopa v kroku 11 vyžaduje súbor, ktorý poskytnete vy, spolu s držiteľmi práv a odkazom na licenciu. Stopu s nejasnými právami nemožno pridať.

Príklad „Here Comes the Sun“ (Beatles) je zahrnutý ako štartovací list práve preto, že ukazuje problém: pieseň je chránená a pre pôvodnú nahrávku Beatles potrebujete licenciu na skladbu aj na nahrávku. Pre vlastné vyhotovenie potrebujete iba licenciu na skladbu. Podrobnosti a zdroje sú v kroku 12.

Nejde o právnu radu.

## Známe obmedzenia

- **Obrazy v krokoch 1–8 sú schematické**, vygenerované v aplikácii; nie sú to obrazy NASA. Pre skutočné obrazy použite krok 9 s úsekom zvuku z nahrávky disku.
- **Dekódovanie skutočnej nahrávky nebolo testované**, pretože v repozitári nie je skutočný súbor. Metóda je overená na syntetických signáloch; môže byť potrebné ručné doladenie (začiatok, L, vertikálny posun).
- **Automatická kalibrácia** má dve fázy. Odhad autokoreláciou dáva L s presnosťou ~1 vzorka, čo znamená viditeľný sklon cez 512 stĺpcov. Až spresnenie pomocou kruhu dosiahne ~0.002. Periodické obrazy (šachovnice, uhlopriečne pruhy) a čisté tóny sú svojou povahou nejednoznačné.
- **Periódy pulzarov** (krok 11) sú lineárne extrapolované z približných referenčných hodnôt. Pre skutočný disk použite namerané periódy všetkých 14 pulzarov z katalógu ATNF.
- **Zoznam „Sounds of Earth“** v kroku 12 je spísaný z pamäti a treba ho overiť podľa zdrojov NASA. Klasifikácia práv (A–D) je orientačná a pochádza od autora.
- **Pamäť**: veľké kódovanie vyžaduje veľa pamäte. Limit je 160 snímok na počítači a 60 na dotykových zariadeniach.
- **Preklady**: rumunský text je originál; ostatné jazyky vznikli strojovým prekladom a rodení hovorcovia ich nekontrolovali.
- Testované iba v **Chromiu** (Playwright). Safari a Firefox sa neskúšali; nahrávanie z mikrofónu sa skúšalo len so simulovaným zvukovým zariadením.

## Testy

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Test v prehliadači kontroluje pri každej veľkosti: všetky kroky, horizontálne pretekanie, veľkosť dotykových cieľov, chyby JS, poškodené zvukové a obrazové súbory, škodlivé balíky príspevkov (XSS, WAV s frekvenciou 0 alebo obrovskou, orezaný base64, prototype pollution), extrémne hodnoty polí, kódovanie s kontrolou PSNR a blokovanie stôp bez práv.

## Preklad

Texty sa nachádzajú v `i18n/<lang>.json` (rumunský súbor je zdroj). Po úprave spustite `python3 tools/build-i18n.py`, aby sa vložili do `index.html`; `npm run test:i18n` kontroluje, že každý jazyk má každý kľúč, s rovnakými zástupnými znakmi a rovnakým vloženým značkovaním.

## Bezpečnosť a súkromie

Všetko zostáva v prehliadači. Stránka má CSP, ktorá zakazuje akékoľvek sieťové spojenie (`connect-src 'none'`). Príspevky sú súbory, ktoré používateľ posiela sám; adresa na zber je konštanta `COLLECT_EMAIL` v `index.html`.

## Zdroje

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Oficiálne podrobnosti o disku: NASA/JPL.

## Podpora

Ak je vám projekt užitočný: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licencia

MIT. Pozri `LICENSE`.
