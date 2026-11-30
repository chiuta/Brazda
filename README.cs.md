# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 1.8.0 · Naposledy aktualizováno: 22. 11. 2026

Dekodér a kodér krok za krokem pro **Zlatou desku sond Voyager** (Voyager Interstellar Record). Jediný soubor HTML (`index.html`), bez externích závislostí, bez serveru, bez sledovacích prvků. Funguje offline: otevřete soubor v prohlížeči.

Aplikace je dostupná v **8 jazycích** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Jazyk vyberete tlačítky v horní části stránky; volba se pamatuje a `index.html?lang=de` otevře přímo zvolený jazyk.

## Co dělá

Aplikace má 12 číslovaných kroků a úvodní živý krok:

1. **Deska a její obal**: interaktivní diagram se zónami, na které lze klepnout.
2. **Rychlost**: 16⅔ ot./min ve srovnání s jinými rychlostmi a vliv na délku řádku.
3. **Vodíkové hodiny**: přechod 1420.405751768 MHz (perioda ≈ 0.704 ns) a převodník binární číslo → čas.
4. **Mapa pulsarů**: perioda v sekundách → binární číslo vodíkových jednotek.
5. **Signál obrazu**: 512 řádků × 8 ms × 384 vzorků při 48 kHz; poslechněte si ho a exportujte WAV.
6. **Kalibrace pomocí kruhu**: automatický odhad délky řádku, zpřesněný kulatostí kruhu.
7. **Dekódování řádek po řádku**: animace, nastavitelná rychlost, šum drážky.
8. **Barva**: tři snímky, R, G, B.
9. **Váš vlastní soubor**: nahrajte zvukový záznam a dekódujte ho lokálně (kanál, začátek, L, svislý posun, barevný režim, export PNG).
10. **Přispějte**: kdokoli může poslat písemný pozdrav, obraz nebo hlasovou zprávu (do 15 s) jako balíček `.json`. Nic neopustí prohlížeč samo od sebe. Adresa `…/index.html#contribute` otevře tento krok přímo.
11. **Kódování 2026–2027**: sestavte desku pro sondu vypouštěnou nyní. Obrazy (s kalibračním kruhem a textovou stránkou) se stanou souborem WAV s 48 kHz; po moderaci importujete příspěvky veřejnosti; můžete přidat hudební stopu, a to pouze s vyplněným listem práv; exportujete WAV, rejstřík, čísla pro obal a periody pulsarů k datu startu.
12. **Původní deska (1977)**: 27 hudebních skladeb, 55 jazyků, obrazy, pozdravy a situace autorských práv.

◉ **Voyager dnes** (otevře aplikaci): vzdálenost Voyageru 1 od Země v reálném čase s odpočtem do hranice jednoho světelného dne (18. listopadu 2026, 10:16:07 UTC), ciferníkem o 24 světelných hodinách, časovou osou „paprsek zprávy“ a jednotkami v km, AU, světelných dnech nebo světelném čase. Počítá se offline z modelu kalibrovaného na zveřejněné milníky; jeho odchylka od JPL Horizons nebyla změřena a Voyager 2 je hrubší odhad (±1 AU). Krok 1 má také přístupnou legendu k diagramu obalu a krok 11 umí exportovat **pohlednici PNG** zakódované desky.

Verze 1.3.0 přidává: otáčející se desku v kroku 2 (jeden řádek zabírá vždy 0,8° drážky; jeden obraz je 1,14 otáčky), slyšitelné pulsary v kroku 4 (kliknutí ve skutečné periodě), stupnici „Grand Tour“ v živém kroku (planety, Světle modrá tečka z roku 1990, terminační rázy a heliopauzy obou sond), lištu čtyř dějství nad navigací kroků a PWA (manifest, service worker, ikony), které se instaluje a funguje offline, pokud je aplikace servírována přes https; otevřena jako jediný soubor se chová přesně jako dříve. Nový `tools/csp-hash.py` přepočítá hashe skriptů pro CSP po každé úpravě vloženého skriptu a `npm run test:pwa` zkontroluje service worker offline.

Verze 1.4.0 přidává bohaté náhledy odkazů: značky Open Graph a Twitter Card s obrázkem 1200×630 (`og-image.jpg`), kanonický odkaz a data schema.org, takže odkazy vypadají dobře ve WhatsAppu, Telegramu, na Facebooku, X, LinkedInu a jinde. Značky ukazují na `https://brazda.chiuta.ro/` (viz `CNAME`); náhled funguje, jakmile je stránka servírována z této adresy. `tools/fff-hash.py` po úpravách obnoví kanonický hash a velikost.

Verze 1.5.0 přidává tlačítka pro sdílení dole v každém kroku: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-mail, nativní nabídku sdílení zařízení (je-li k dispozici) a „Kopírovat odkaz“. Každé jen otevře zvolenou aplikaci nebo web s připraveným odkazem; BRAZDA sama nic neodesílá. Pokud se náhled při sdílení nezobrazí, stránka ještě není servírována na `https://brazda.chiuta.ro/` (zapněte GitHub Pages: Settings → Pages → branch `main`, folder root), nebo síť stále drží starý náhled v mezipaměti (obnovte ho pomocí Facebook Sharing Debugger).

Verze 1.6.0 činí rozhraní kompaktnějším na počítači, tabletu i telefonu (užší záhlaví, těsnější karty, dva sloupce pro „Voyager dnes“ na širokých obrazovkách) a přidává plovoucí tlačítko „zpět nahoru“, panel přístupnosti (velikost textu 85–160 %, vysoký kontrast, bez animací, čitelný text s větším řádkováním a mezerami, podtržené odkazy se silným zvýrazněním zaměření a předčítání aktuálního kroku pomocí řečové syntézy prohlížeče), odkaz „Přeskočit na obsah“ a respektování systémových nastavení omezeného pohybu a vysokého kontrastu. Volby se uchovávají pouze ve vašem zařízení.

Verze 1.8.0 přidává „Příběh klíčů“ (šest krátkých vysvětlení z článku „Citind în stele“ od Adriana Bănuțy, rubrika „Misiunea Voyager – 50 de ani“ v Magazin Voyager, přepsáno vlastními slovy: vodíkové hodiny, rychlost desky, pozdravy, obrazy, mapa pulsarů, tým), dvě oficiální fotografie NASA/JPL desky a jejího obalu v kroku původní desky a dvoudenní zpoždění „pozdravu“ pro Voyager 1.

## Autorská práva a hudba

Aplikace **neobsahuje** žádnou hudbu ani chráněnou nahrávku. Hudební stopa v kroku 11 vyžaduje soubor, který dodáte, spolu s nositeli práv a odkazem na licenci. Stopu s nejasnými právy nelze přidat.

Příklad „Here Comes the Sun“ (Beatles) je zahrnut jako úvodní list právě proto, že ukazuje problém: píseň je chráněna a pro původní nahrávku Beatles potřebujete licenci jak ke skladbě, tak k nahrávce. Pro vlastní provedení potřebujete jen licenci ke skladbě. Podrobnosti a zdroje jsou v kroku 12.

Toto není právní poradenství.

## Známá omezení

- **Obrazy v krocích 1–8 jsou schematické**, generované v aplikaci; nejsou to snímky NASA. Pro skutečné obrazy použijte krok 9 s úsekem zvuku z nahrávky desky.
- **Dekódování skutečné nahrávky nebylo testováno**, protože v repozitáři není žádný skutečný soubor. Metoda je ověřena na syntetických signálech; může být nutné ruční doladění (začátek, L, svislý posun).
- **Automatická kalibrace** má dvě fáze. Odhad autokorelací dává L s přesností ~1 vzorek, což znamená viditelný sklon napříč 512 sloupci. Teprve zpřesnění kruhem dosáhne ~0.002. Periodické obrazy (šachovnice, úhlopříčné pruhy) a čisté tóny jsou ze své podstaty nejednoznačné.
- **Periody pulsarů** (krok 11) jsou lineárně extrapolovány z přibližných referenčních hodnot. Pro skutečnou desku použijte změřené periody všech 14 pulsarů z katalogu ATNF.
- **Seznam „Sounds of Earth“** v kroku 12 je z paměti a musí být ověřen podle zdrojů NASA. Klasifikace práv (A–D) je orientační a je vlastní autorovou.
- **Paměť**: velké kódování potřebuje hodně paměti. Limit je 160 snímků na počítači a 60 na dotykových zařízeních.
- **Překlady**: rumunský text je originál; ostatní jazyky vznikly strojovým překladem a rodilí mluvčí je nezkontrolovali.
- Testováno pouze v **Chromiu** (Playwright). Safari a Firefox nebyly vyzkoušeny; nahrávání z mikrofonu bylo vyzkoušeno jen se simulovaným zvukovým zařízením.

## Testy

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Test v prohlížeči kontroluje při každé velikosti: všechny kroky, vodorovné přetékání, velikost dotykových cílů, chyby JS, poškozené zvukové a obrazové soubory, škodlivé balíčky příspěvků (XSS, WAV s frekvencí 0 nebo obrovskou, useknuté base64, prototype pollution), extrémní hodnoty polí, kódování s kontrolou PSNR a blokování stop bez práv.

## Překlad

Texty jsou v `i18n/<lang>.json` (rumunský soubor je zdroj). Po úpravě spusťte `python3 tools/build-i18n.py`, aby se vložily do `index.html`; `npm run test:i18n` kontroluje, že každý jazyk má každý klíč, se stejnými zástupnými symboly a stejným vloženým značkováním.

## Zabezpečení a soukromí

Vše zůstává v prohlížeči. Stránka má CSP, která zakazuje jakékoli síťové připojení (`connect-src 'none'`). Příspěvky jsou soubory, které uživatel odesílá sám; sběrná adresa je konstanta `COLLECT_EMAIL` v `index.html`.

## Zdroje

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Oficiální podrobnosti o desce: NASA/JPL.

## Podpora

Pokud je vám projekt užitečný: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licence

MIT. Viz `LICENSE`.
