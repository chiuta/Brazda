# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 1.8.0 · Soñki yañartma: 2026 senesi noyabrniñ 22

**Voyager Altın Plastinkasınıñ** (Voyager Interstellar Record) adım-adım çözücisi ve kodlayıcısı. Bir HTML dosyası (`index.html`), haricî bağlılıqsız, serversiz, izlevcisiz. Oflayn çalışa: dosyanı brauzerde açıñız.

Uyğulama **8 tilde** mevcut (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Tilni saifeniñ üstündeki töbelerinen saylañız; saylav ögünde saqlana ve `index.html?lang=de` belli bir tilni doğrudan açar.

## Neler yapa

Uyğulamada 12 nomeralı adım ve bir açılış canlı adımı bar:

1. **Plastinka ve onıñ qapağı**: basılabilgen bölgelerli interaktiv diagrama.
2. **Tezlik**: 16⅔ aylanış/daqiqa, başqa tezliklerinen qıyaslanıp, ve bir sızığıñ devamlığına tesiri.
3. **Gidrogen saatı**: 1420.405751768 MHz keçişi (devir ≈ 0.704 ns) ve ikilik → vaqıt çevirici.
4. **Pulsarlar haritası**: saniyelerle devir → gidrogen birimlerniñ ikilik sayısı.
5. **Resimniñ sinyali**: 48 kHz'de 512 sızıq × 8 ms × 384 nümüne; dinleñiz ve WAV olaraq ihraç etiñiz.
6. **Daire ile kalibrasiya**: sızıq uzunlığınıñ avtomatik tahmini, daireniñ yuvarlaqlığı ile inceltile.
7. **Sızıq-sızıq çözüv**: animasiya, ayarlanabilgen tezlik, iz gürültüsi.
8. **Renk**: üç kadr, R, G, B.
9. **Öz dosyañız**: ses yazısını yüklep, yerli çözüñiz (kanal, başlanğıç, L, tik sürüşme, renk rejimi, PNG ihraçı).
10. **Hısse qoşuñız**: er kes yazılı bir selâm, bir resim yaki ses haberi (15 san.ğa qadar) `.json` paketi olaraq yibere bile. Brauzerden öz-özünden hiç bir şey çıqmay. `…/index.html#contribute` adresi bu adımnı doğrudan açar.
11. **2026–2027 kodlavı**: şimdi uçurılğan bir zondnıñ plastinkasını yasañız. Resimler (kalibrasiya dairesi ve metin saifesi ile) 48 kHz'lik WAV'ğa aylana; cemaatniñ hısselerini moderasiyadan soñ ithal etersiñiz; tek tamamlanğan aq varağı ile musiqa izi ilâve etip olasıñız; WAV'nı, indeksni, qapaq içün sayılarnı ve uçuruv tarihindeki pulsar devirlerini ihraç etersiñiz.
12. **Asıl plastinka (1977)**: 27 musiqa parçası, 55 til, resimler, haberler ve müellif aqları vaziyeti.

◉ **Bugünki Voyager** (uyğulamanı açar): Voyager 1'niñ Yerden uzaqlığı real vaqıtta, bir yarıq küni eşigine sayım ile (2026 senesi noyabrniñ 18'i, 10:16:07 UTC), 24 yarıq saatlik ciftlik, “haber şuası” vaqıt sızığı ve km, AU, yarıq küni yaki yarıq vaqıtı birimleri. Neşir etilgen kilometr taşlarına köre kalibrlengen modelden oflayn esaplana; onıñ JPL Horizons'tan ayrılığı ölçülmegen, ve Voyager 2 daa qaba tahmin (±1 AU). 1-nci adımda ayrıca qapaq diagramı içün irişilir tarif bar, ve 11-nci adım kodlanğan plastinkanıñ **PNG açıqhatını** ihraç ete bile.

1.3.0 şunı ilâve ete: 2-nci adımda aylanğan plastinka (bir sızıq daima oluqnıñ 0.8°'ini ala; bir resim 1.14 aylanıştır), 4-nci adımda sesli pulsarlar (aqiqiy devirde tıqıllar), canlı adımda “Grand Tour” ölçegi (sayyarlar, 1990 senesiniñ Soluq Mavı Noqtası, eki zondnıñ terminal şoklarını ve geliyopauzaları), adım navigasiyasınıñ üstünde dört perdelik çubuq ve uyğulama https vastasınen berilgende quruluvçı ve oflayn çalışqan PWA (manifest, service worker, simgeler); bir dosya olaraq açılğanda evelkisi kibi çalışa. Yañı `tools/csp-hash.py` er bir içki-skript tüzetmesinden soñ CSP skript hashlerini yañıdan esaplay, ve `npm run test:pwa` service worker'nı oflayn teşkere.

1.4.0 zengin bağlantı ögünden körüvlerini ilâve ete: 1200×630 resimli (`og-image.jpg`) Open Graph ve Twitter Card etiketleri, canonical bağlantı ve schema.org malümatı; bağlantılar WhatsApp, Telegram, Facebook, X, LinkedIn ve başqalarında kozel körünsinler dep. Etiketler `https://brazda.chiuta.ro/` adresine işaret ete (bak. `CNAME`); ögünden körüv saife bu adresten berilgende çalışa. `tools/fff-hash.py` tüzetmelerden soñ canonical hashni ve büyüklikni yañırta.

1.5.0 er adımnıñ töbesine paylaşuv töbelerini ilâve ete: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-poçta, cihaznıñ yerli paylaşuv saifesi (bar olğanda) ve “Bağlantını köçür”. Er biri yalñız saylanğan uyğulamanı yaki saytnı azırlanğan bağlantı ile açar; BRAZDA özü hiç bir şey yibermey. Paylaşqanda ögünden körüv körünmese, saife daa `https://brazda.chiuta.ro/` adresinde berilmey (GitHub Pages'ni açıñız: Settings → Pages → branch `main`, folder root) yaki şebekede daa eski keş ögünden körüv bar (Facebook Sharing Debugger ile yañırtıñız).

1.6.0 interfeysni masaüstü, planşet ve telefonda daa kompakt ete (daa ince başlıq, daa sıq kartlar, keniş ekranlarda “Bugünki Voyager” içün eki sütun) ve yüzgen “başqa qayt” töbesi, irişilirlik paneli (yazı büyüklgi %85–160, yüksek qarşılıq, animasiyasız, keniş aralıqlı oquvlı metin, astı sızılğan bağlantılar ve küçlü fokus, ve brauzerniñ lâf sintezi vastasınen cari adımnıñ ses ile oquvı), “Mazmunğa keç” bağlantısı ve sistemniñ areketni azalt ve yüksek qarşılıq ayarlarına hürmet ilâve ete. Saylavlar yalñız cihazıñızda saqlana.

1.8.0 “Açarlarnıñ ikâyesi”ni ilâve ete (Adrian Bănuță'nıñ “Citind în stele” maqalesinden, Magazin Voyager'niñ “Misiunea Voyager – 50 de ani” sütunından, öz sözlerimiz ile yañıdan yazılğan altı qısqa izaat: gidrogen saatı, plastinka tezligi, selâmlar, resimler, pulsarlar haritası, taqım), asıl plastinka adımında yazı ve onıñ qapağınıñ eki resmiy NASA/JPL fotosı ve Voyager 1 içün eki künlik “merhaba” keçikmesi.

## Müellif aqları ve musiqa

Uyğulamada hiç bir musiqa ve qorunğan yazı **yoq**. 11-nci adımdaki musiqa izi siz berğen dosyanı, aq saiplerini ve lisenziya referansını talap ete. Aqları añlaşılmağan izni ilâve etmek mümkün degil.

“Here Comes the Sun” (Beatles) misali başlanğıç varağı olaraq tam meselâni köstergeni içün kirsetilgen: ğazel qorunğan ve asıl Beatles yazısı içün ekisi içün de, kompozisiya ve yazı içün, lisenziya kerek. Öz icranız içün yalñız kompozisiya lisenziyası kerek. Teferruat ve menbalar 12-nci adımdadır.

Bu, aquqiy tavsiye degil.

## Belli çeklemeler

- **1–8-nci adımlardaki resimler şematikdir**, uyğulamada yasalğan; NASA resimleri degil. Aqiqiy resimler içün 9-ncı adımnı plastinka yazısından alınğan ses parçası ile qullanıñız.
- **Aqiqiy yazınıñ çözüvi sınalmağan**, çünki depoda aqiqiy dosya yoq. Usul sintetik sinyallerde teşkerilgen; qol ile ayarlav (başlanğıç, L, tik sürüşme) kerek ola bile.
- **Avtomatik kalibrasiya** eki devreli. Avtokorrelâsiya tahmini L'ni ~1 nümüne anıqlığı ile bere; bu 512 sütun boyunda körünir eğilme demek. Yalñız daire ile inceltüv ~0.002'ge yete. Devriy resimler (dama tahtaları, diagonal sızıqlar) ve saf tonlar tabiatları ile añlaşılmazdır.
- **Pulsar devirleri** (11-nci adım) yaqın referans qıymetlerden sızıqlı ekstrapolâsiya etilgen. Aqiqiy plastinka içün ATNF kataloğındaki 14 pulsarnıñ ölçülgen devirlerini qullanıñız.
- 12-nci adımdaki **“Sounds of Earth” cedveli** esten yazılğan ve NASA menbaları ile teşkerilmeli. Aq tasnifi (A–D) işaretlevdir ve müellifniñ özüne aittir.
- **Hafıza**: büyük kodlav çoq hafıza talap ete. Cedit masaüstünde 160 kadr ve sezgi cihazlarda 60 kadrdır.
- **Tercimeler**: Rumen metni asıldır; başqa tiller maşina tercimesi ile yasalğan ve ana tilli olğanlar tarafından közden keçirilmegen.
- Yalñız **Chromium**'da (Playwright) sınalğan. Safari ve Firefox sınalmağan; mikrofon yazısı yalñız taqlit etilgen ses cihazı ile sınalğan.

## Sınavlar

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Brauzer sınavı er büyüklikte şunı teşkere: bütün adımlar, ufqıy taşuv, sezgi nışanlarınıñ büyüklgi, JS hataları, bozuq ses ve resim dosyaları, zararlı hısse paketleri (XSS, sıqlığı 0 yaki pek büyük WAV, kesilgen base64, prototype pollution), çetki saa qıymetleri, PSNR teşkerüvli kodlav ve aqsız izlerniñ bloklanuvı.

## Tercime

Metinler `i18n/<lang>.json` içinde saqlana (Rumen dosyası menba). Tüzetkenden soñ olarnı `index.html`'ge kömmek içün `python3 tools/build-i18n.py` çalıştırıñız; `npm run test:i18n` er tilde er açarnıñ, añı yer tutqucılar ve añı içki işaretleme ile bulunğanını teşkere.

## Emniyet ve mahremiyet

Er şey brauzerde qala. Saifede er türlü şebeke bağlantısını yasaq etken CSP bar (`connect-src 'none'`). Hısseler qullanıcınıñ öz eli ile yiberilgen dosyalardır; toplav adresi `index.html` içindeki `COLLECT_EMAIL` sabitidir.

## Menbalar

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Plastinka aqqında resmiy teferruat: NASA/JPL.

## Destek

Proyekt sizge fayda bere ise: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Lisenziya

MIT. Bak. `LICENSE`.
