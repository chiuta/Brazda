# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 1.8.0 · Son güncelleme: 22 Kasım 2026

**Voyager Altın Plağı**nın (Voyager Interstellar Record) adım adım çözücüsü ve kodlayıcısı. Tek bir HTML dosyası (`index.html`), harici bağımlılık yok, sunucu yok, izleyici yok. Çevrimdışı çalışır: dosyayı bir tarayıcıda açmanız yeterli.

Uygulama **8 dilde** sunulmaktadır (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Dili sayfanın üstündeki düğmelerle seçin; seçim hatırlanır ve `index.html?lang=de` belirli bir dili doğrudan açar.

## Ne yapar

Uygulamada 12 numaralı adım ve bir açılış canlı adımı vardır:

1. **Plak ve kapağı**: dokunabileceğiniz bölgelere sahip etkileşimli bir diyagram.
2. **Hız**: 16⅔ devir/dk, diğer hızlarla karşılaştırmalı olarak ve bir çizginin süresine etkisi.
3. **Hidrojen saati**: 1420.405751768 MHz geçişi (periyot ≈ 0.704 ns) ve ikili → zaman dönüştürücüsü.
4. **Pulsar haritası**: saniye cinsinden periyot → hidrojen birimlerinin ikili sayısı.
5. **Bir görüntünün sinyali**: 48 kHz'de 512 çizgi × 8 ms × 384 örnek; dinleyin ve WAV olarak dışa aktarın.
6. **Daire ile kalibrasyon**: çizgi uzunluğunun otomatik kestirimi, dairenin yuvarlaklığıyla inceltilir.
7. **Çizgi çizgi çözme**: animasyon, ayarlanabilir hız, iz gürültüsü.
8. **Renk**: üç kare, R, G, B.
9. **Kendi dosyanız**: bir ses kaydı yükleyin ve yerel olarak çözün (kanal, başlangıç, L, dikey kayma, renk modu, PNG dışa aktarma).
10. **Katkıda bulunun**: herkes yazılı bir selam, bir görüntü veya bir sesli mesaj (en çok 15 sn) gönderebilir; bunlar bir `.json` paketi olarak hazırlanır. Hiçbir şey tarayıcıdan kendiliğinden çıkmaz. `…/index.html#contribute` adresi bu adımı doğrudan açar.
11. **2026–2027 kodlaması**: şimdi fırlatılan bir sondanın plağını oluşturun. Görüntüler (kalibrasyon dairesi ve bir metin sayfasıyla) 48 kHz'lik bir WAV'a dönüşür; halkın katkılarını moderasyondan sonra içe aktarırsınız; yalnızca tamamlanmış bir hak formuyla bir müzik parçası ekleyebilirsiniz; WAV'ı, bir dizini, kapak için sayıları ve fırlatma tarihindeki pulsar periyotlarını dışa aktarırsınız.
12. **Özgün plak (1977)**: 27 müzik parçası, 55 dil, görüntüler, mesajlar ve telif hakkı durumu.

◉ **Bugün Voyager** (uygulamayı açar): Voyager 1'in Dünya'dan uzaklığı gerçek zamanlı olarak, bir ışık günü eşiğine geri sayımla (18 Kasım 2026, 10:16:07 UTC), 24 ışık saatlik bir kadran, “mesajın ışını” zaman çizelgesi ve km, AU, ışık günü veya ışık süresi cinsinden birimler. Yayımlanmış dönüm noktalarına göre kalibre edilmiş bir modelden çevrimdışı hesaplanır; JPL Horizons'tan sapması ölçülmemiştir ve Voyager 2 daha kaba bir kestirimdir (±1 AU). 1. adımda ayrıca kapak diyagramı için erişilebilir bir açıklama bulunur ve 11. adım, kodlanmış plağın bir **PNG kartpostalını** dışa aktarabilir.

1.3.0 şunları ekler: 2. adımda dönen bir plak (bir çizgi her zaman oluğun 0.8°'sini kaplar; bir görüntü 1.14 devirdir), 4. adımda sesli pulsarlar (gerçek periyotta tıklamalar), canlı adımda bir “Grand Tour” ölçeği (gezegenler, 1990'ın Soluk Mavi Noktası, her iki sondanın sonlanma şokları ve heliopozları), adım gezintisinin üstünde dört perdelik bir çubuk ve uygulama https üzerinden sunulduğunda kurulan ve çevrimdışı çalışan bir PWA (manifest, service worker, simgeler); tek dosya olarak açıldığında tam olarak eskisi gibi davranır. Yeni `tools/csp-hash.py`, herhangi bir satır içi betik düzenlemesinden sonra CSP betik özetlerini yeniden hesaplar ve `npm run test:pwa` service worker'ı çevrimdışı denetler.

1.4.0 zengin bağlantı önizlemeleri ekler: 1200×630 bir görüntüyle (`og-image.jpg`) Open Graph ve Twitter Card etiketleri, bir canonical bağlantı ve schema.org verileri; böylece bağlantılar WhatsApp, Telegram, Facebook, X, LinkedIn ve diğerlerinde güzel görünür. Etiketler `https://brazda.chiuta.ro/` adresini gösterir (bkz. `CNAME`); önizleme, sayfa bu adresten sunulduğunda çalışır. `tools/fff-hash.py`, düzenlemelerden sonra canonical özeti ve boyutu yeniler.

1.5.0 her adımın altına paylaşım düğmeleri ekler: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-posta, cihazın yerel paylaşım sayfası (varsa) ve “Bağlantıyı kopyala”. Her biri yalnızca seçilen uygulamayı veya siteyi hazırlanmış bağlantıyla açar; BRAZDA kendisi hiçbir şey göndermez. Paylaşırken önizleme görünmüyorsa sayfa henüz `https://brazda.chiuta.ro/` adresinden sunulmuyordur (GitHub Pages'i etkinleştirin: Settings → Pages → branch `main`, folder root) ya da ağda hâlâ eski bir önbellek önizlemesi vardır (Facebook Sharing Debugger ile yenileyin).

1.6.0 arayüzü masaüstünde, tablette ve telefonda daha kompakt hâle getirir (daha ince başlık, daha sıkı kartlar, geniş ekranlarda “Bugün Voyager” için iki sütun) ve kayan bir “başa dön” düğmesi, bir erişilebilirlik paneli (yazı boyutu %85–160, yüksek karşıtlık, animasyonsuz, daha geniş aralıklı okunaklı metin, altı çizili bağlantılar ve güçlü odak, ve tarayıcının konuşma sentezi aracılığıyla geçerli adımın sesli okunması), bir “İçeriğe geç” bağlantısı ve sistemin hareketi azalt ve yüksek karşıtlık ayarlarına saygı ekler. Seçimler yalnızca cihazınızda saklanır.

1.8.0 “Anahtarların hikâyesi”ni ekler (Adrian Bănuță'nın “Citind în stele” makalesinden, Magazin Voyager'ın “Misiunea Voyager – 50 de ani” köşesinden, kendi sözcüklerimizle yeniden yazılmış altı kısa açıklama: hidrojen saati, plak hızı, selamlar, görüntüler, pulsar haritası, ekip), özgün plak adımında kaydın ve kapağının iki resmî NASA/JPL fotoğrafını ve Voyager 1 için iki günlük “merhaba” gecikmesini.

## Telif hakkı ve müzik

Uygulama hiçbir müzik ve korumalı kayıt **içermez**. 11. adımdaki müzik parçası, sizin sağladığınız bir dosyayı, hak sahiplerini ve bir lisans referansını gerektirir. Hakları belirsiz bir parça eklenemez.

“Here Comes the Sun” (Beatles) örneği, tam da sorunu gösterdiği için başlangıç formu olarak dâhil edilmiştir: şarkı korumalıdır ve özgün Beatles kaydı için hem beste hem de kayıt için lisansa ihtiyacınız vardır. Kendi icranız için yalnızca beste lisansı yeterlidir. Ayrıntılar ve kaynaklar 12. adımdadır.

Bu, hukuki tavsiye değildir.

## Bilinen sınırlamalar

- **1–8. adımlardaki görüntüler şematiktir**, uygulamada üretilmiştir; NASA görüntüleri değildir. Gerçek görüntüler için 9. adımı, plağın bir kaydından alınmış bir ses parçasıyla kullanın.
- **Gerçek bir kaydın çözülmesi sınanmamıştır**, çünkü depoda gerçek bir dosya yoktur. Yöntem sentetik sinyallerde doğrulanmıştır; elle ayar (başlangıç, L, dikey kayma) gerekebilir.
- **Otomatik kalibrasyon** iki aşamalıdır. Özilinti kestirimi L'yi ~1 örnek hassasiyetle verir; bu, 512 sütun boyunca görünür bir eğim demektir. Yalnızca daire ile inceltme ~0.002'ye ulaşır. Periyodik görüntüler (dama tahtaları, çapraz çizgiler) ve saf tonlar doğaları gereği belirsizdir.
- **Pulsar periyotları** (11. adım) yaklaşık referans değerlerinden doğrusal olarak dışdeğerlenmiştir. Gerçek bir plak için ATNF kataloğundaki 14 pulsarın tamamının ölçülmüş periyotlarını kullanın.
- 12. adımdaki **“Sounds of Earth” listesi** hafızadan yazılmıştır ve NASA kaynaklarıyla karşılaştırılmalıdır. Hak sınıflandırması (A–D) gösterge niteliğindedir ve yazara aittir.
- **Bellek**: büyük bir kodlama çok bellek gerektirir. Sınır, masaüstünde 160 kare ve dokunmatik cihazlarda 60 karedir.
- **Çeviriler**: Rumence metin özgündür; diğer diller makine çevirisiyle üretilmiştir ve ana dili konuşanlar tarafından gözden geçirilmemiştir.
- Yalnızca **Chromium**'da (Playwright) sınanmıştır. Safari ve Firefox denenmemiştir; mikrofon kaydı yalnızca benzetimli bir ses aygıtıyla denenmiştir.

## Testler

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Tarayıcı testi her boyutta şunları denetler: tüm adımlar, yatay taşma, dokunma hedeflerinin boyutu, JS hataları, bozuk ses ve görüntü dosyaları, kötü amaçlı katkı paketleri (XSS, frekansı 0 veya çok büyük WAV, kesik base64, prototype pollution), uç alan değerleri, PSNR denetimli kodlama ve hakları olmayan parçaların engellenmesi.

## Çeviri

Metinler `i18n/<lang>.json` içinde bulunur (Rumence dosya kaynaktır). Düzenledikten sonra bunları `index.html` içine gömmek için `python3 tools/build-i18n.py` çalıştırın; `npm run test:i18n`, her dilde her anahtarın aynı yer tutucularla ve aynı satır içi işaretlemeyle bulunduğunu denetler.

## Güvenlik ve gizlilik

Her şey tarayıcıda kalır. Sayfada her türlü ağ bağlantısını yasaklayan bir CSP vardır (`connect-src 'none'`). Katkılar, kullanıcının kendi eliyle gönderdiği dosyalardır; toplama adresi `index.html` içindeki `COLLECT_EMAIL` sabitidir.

## Kaynaklar

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Plak hakkında resmî ayrıntılar: NASA/JPL.

## Destek

Proje size yararlıysa: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Lisans

MIT. Bkz. `LICENSE`.
