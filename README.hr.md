# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 1.8.0 · Zadnje ažuriranje: 22. studenoga 2026.

Dekoder i koder korak po korak za **Voyagerovu zlatnu ploču** (Voyager Interstellar Record). Jedna HTML datoteka (`index.html`), bez vanjskih ovisnosti, bez poslužitelja, bez alata za praćenje. Radi izvan mreže: otvorite datoteku u pregledniku.

Aplikacija je dostupna na **8 jezika** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Jezik odaberite gumbima na vrhu stranice; odabir se pamti, a `index.html?lang=de` izravno otvara zadani jezik.

## Što radi

Aplikacija ima 12 numeriranih koraka i jedan uvodni korak uživo:

1. **Ploča i njezin omot**: interaktivni dijagram sa zonama koje možete dodirnuti.
2. **Brzina**: 16⅔ okretaja u minuti u usporedbi s drugim brzinama te učinak na trajanje jedne linije.
3. **Vodikov sat**: prijelaz od 1420.405751768 MHz (period ≈ 0.704 ns) i pretvornik iz binarnog zapisa u vrijeme.
4. **Karta pulsara**: period u sekundama → binarni broj vodikovih jedinica.
5. **Signal slike**: 512 linija × 8 ms × 384 uzorka pri 48 kHz; poslušajte i izvezite WAV.
6. **Kalibracija kružnicom**: automatska procjena duljine linije, doterana okruglinom kružnice.
7. **Dekodiranje liniju po liniju**: animacija, podesiva brzina, šum staze.
8. **Boja**: tri okvira, R, G, B.
9. **Vaša vlastita datoteka**: učitajte audiosnimku i dekodirajte je lokalno (kanal, početak, L, okomiti pomak, način boje, izvoz PNG-a).
10. **Doprinesite**: svatko može poslati pisani pozdrav, sliku ili glasovnu poruku (do 15 s) kao paket `.json`. Ništa ne napušta preglednik samo od sebe. Adresa `…/index.html#contribute` izravno otvara ovaj korak.
11. **Kodiranje 2026.–2027.**: izradite ploču za sondu koja se lansira sada. Slike (s kalibracijskom kružnicom i tekstualnom stranicom) postaju WAV od 48 kHz; nakon moderiranja uvozite doprinose javnosti; možete dodati glazbeni zapis, samo uz ispunjen list o pravima; izvozite WAV, indeks, brojeve za omot i periode pulsara na datum lansiranja.
12. **Izvorna ploča (1977.)**: 27 glazbenih djela, 55 jezika, slike, poruke i stanje autorskih prava.

◉ **Voyager danas** (otvara aplikaciju): udaljenost Voyagera 1 od Zemlje u stvarnom vremenu, s odbrojavanjem do praga od jednog svjetlosnog dana (18. studenoga 2026., 10:16:07 UTC), brojčanikom od 24 svjetlosna sata, vremenskom crtom „zraka poruke” i jedinicama u km, AJ, svjetlosnim danima ili svjetlosnom vremenu. Izračunava se izvan mreže iz modela kalibriranog prema objavljenim prekretnicama; njegovo odstupanje od JPL Horizonsa nije izmjereno, a Voyager 2 gruba je procjena (±1 AJ). Korak 1 ima i pristupačnu legendu za dijagram omota, a korak 11 može izvesti **razglednicu u PNG-u** kodirane ploče.

1.3.0 dodaje: rotirajuću ploču u koraku 2 (jedna linija uvijek zauzima 0,8° utora; jedna slika je 1,14 okretaja), čujne pulsare u koraku 4 (klikovi u stvarnom periodu), ljestvicu „Grand Tour” u koraku uživo (planeti, Blijedoplava točka iz 1990., terminacijski šokovi i heliopauze obiju sondi), traku s četiri čina iznad navigacije po koracima te PWA (manifest, service worker, ikone) koji se instalira i radi izvan mreže kad se aplikacija poslužuje preko https-a; otvorena kao jedna datoteka ponaša se potpuno kao prije. Novi `tools/csp-hash.py` ponovno izračunava CSP sažetke skripti nakon svake izmjene umetnute skripte, a `npm run test:pwa` provjerava service worker izvan mreže.

1.4.0 dodaje bogate pretpreglede poveznica: oznake Open Graph i Twitter Card sa slikom 1200×630 (`og-image.jpg`), kanonsku poveznicu i podatke schema.org, tako da poveznice lijepo izgledaju na WhatsAppu, Telegramu, Facebooku, X-u, LinkedInu i drugdje. Oznake upućuju na `https://brazda.chiuta.ro/` (vidi `CNAME`); pretpregled radi kad se stranica poslužuje s te adrese. `tools/fff-hash.py` osvježava kanonski sažetak i veličinu nakon izmjena.

1.5.0 dodaje gumbe za dijeljenje na dnu svakog koraka: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-poštu, izvorni izbornik za dijeljenje uređaja (gdje je dostupan) i „Kopiraj poveznicu”. Svaki samo otvara odabranu aplikaciju ili stranicu s pripremljenom poveznicom; BRAZDA sama ništa ne šalje. Ako se pretpregled ne pojavi pri dijeljenju, stranica se još ne poslužuje na `https://brazda.chiuta.ro/` (uključite GitHub Pages: Settings → Pages → branch `main`, folder root) ili mreža još ima stari predmemorirani pretpregled (osvježite ga pomoću Facebook Sharing Debuggera).

1.6.0 čini sučelje kompaktnijim na računalu, tabletu i telefonu (uže zaglavlje, gušće kartice, dva stupca za „Voyager danas” na širokim zaslonima) te dodaje plutajući gumb „natrag na vrh”, ploču za pristupačnost (veličina teksta 85–160 %, visoki kontrast, bez animacija, čitljiv tekst s većim razmacima, podcrtane poveznice s jakim isticanjem fokusa i čitanje naglas trenutnog koraka putem preglednikove sinteze govora), poveznicu „Preskoči na sadržaj” i poštovanje sustavnih postavki smanjenog kretanja i visokog kontrasta. Odabiri se čuvaju samo na vašem uređaju.

1.8.0 dodaje „Priču o ključevima” (šest kratkih objašnjenja iz članka „Citind în stele” Adriana Bănuțe, rubrika „Misiunea Voyager – 50 de ani” u Magazinu Voyager, prepisano našim riječima: vodikov sat, brzina ploče, pozdravi, slike, karta pulsara, tim), dvije službene fotografije NASA-e/JPL-a ploče i njezina omota u koraku izvorne ploče te dvodnevno kašnjenje „pozdrava” za Voyager 1.

## Autorska prava i glazba

Aplikacija **ne sadrži** glazbu ni zaštićenu snimku. Glazbeni zapis u koraku 11 zahtijeva datoteku koju sami dostavite, uz nositelje prava i referencu licencije. Zapis s nejasnim pravima ne može se dodati.

Primjer „Here Comes the Sun” (Beatles) uključen je kao početni list upravo zato što pokazuje problem: pjesma je zaštićena, a za izvornu snimku Beatlesa potrebna vam je licencija i za skladbu i za snimku. Za vlastito izvođenje treba vam samo licencija za skladbu. Pojedinosti i izvori nalaze se u koraku 12.

Ovo nije pravni savjet.

## Poznata ograničenja

- **Slike u koracima 1–8 su shematske**, generirane u aplikaciji; nisu NASA-ine slike. Za prave slike upotrijebite korak 9 s audiosegmentom iz snimke ploče.
- **Dekodiranje prave snimke nije testirano**, jer u repozitoriju nema prave datoteke. Metoda je provjerena na sintetičkim signalima; možda će biti potrebno ručno podešavanje (početak, L, okomiti pomak).
- **Automatska kalibracija** ima dvije faze. Procjena autokorelacijom daje L s preciznošću od ~1 uzorka, što znači vidljiv nagib na 512 stupaca. Tek doterivanje kružnicom doseže ~0.002. Periodične slike (šahovnice, dijagonalne pruge) i čisti tonovi po prirodi su dvosmisleni.
- **Periodi pulsara** (korak 11) linearno su ekstrapolirani iz približnih referentnih vrijednosti. Za pravu ploču upotrijebite izmjerene periode svih 14 pulsara iz kataloga ATNF.
- **Popis „Sounds of Earth”** u koraku 12 napisan je po sjećanju i mora se provjeriti prema izvorima NASA-e. Klasifikacija prava (A–D) je okvirna i vlastita je autorova.
- **Memorija**: veliko kodiranje zahtijeva puno memorije. Ograničenje je 160 okvira na računalu i 60 na uređajima na dodir.
- **Prijevodi**: rumunjski tekst je izvornik; ostali jezici nastali su strojnim prevođenjem i nisu ih pregledali izvorni govornici.
- Testirano samo u **Chromiumu** (Playwright). Safari i Firefox nisu isprobani; snimanje mikrofonom isprobano je samo sa simuliranim audiouređajem.

## Testovi

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Preglednički test na svakoj veličini provjerava: sve korake, vodoravno preljevanje, veličinu ciljeva dodira, JS pogreške, oštećene audio i slikovne datoteke, zlonamjerne pakete doprinosa (XSS, WAV s frekvencijom 0 ili ogromnom, skraćeni base64, prototype pollution), ekstremne vrijednosti polja, kodiranje s provjerom PSNR-a i blokiranje zapisa bez prava.

## Prevođenje

Tekstovi se nalaze u `i18n/<lang>.json` (rumunjska datoteka je izvornik). Nakon uređivanja pokrenite `python3 tools/build-i18n.py` da ih ugradite u `index.html`; `npm run test:i18n` provjerava ima li svaki jezik svaki ključ, s istim rezerviranim mjestima i istom umetnutom oznakom.

## Sigurnost i privatnost

Sve ostaje u pregledniku. Stranica ima CSP koji zabranjuje svaku mrežnu vezu (`connect-src 'none'`). Doprinosi su datoteke koje korisnik šalje sam; adresa za prikupljanje je konstanta `COLLECT_EMAIL` u `index.html`.

## Izvori

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Službene pojedinosti o ploči: NASA/JPL.

## Podrška

Ako vam je projekt koristan: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licencija

MIT. Vidi `LICENSE`.
