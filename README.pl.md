# BRAZDA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 1.8.0 · Ostatnia aktualizacja: 22 listopada 2026

Dekoder i koder krok po kroku dla **Złotej Płyty Voyagerów** (Voyager Interstellar Record). Jeden plik HTML (`index.html`), bez zewnętrznych zależności, bez serwera, bez śledzenia. Działa offline: otwórz plik w przeglądarce.

Aplikacja jest dostępna w **8 językach** (English, Română, Français, Italiano, Español, Português, Deutsch, Magyar). Język wybiera się przyciskami u góry strony; wybór jest zapamiętywany, a `index.html?lang=de` otwiera od razu dany język.

## Co robi

Aplikacja ma 12 ponumerowanych kroków oraz otwierający krok na żywo:

1. **Płyta i jej okładka**: interaktywny diagram ze strefami, które można stuknąć.
2. **Prędkość**: 16⅔ obr./min w porównaniu z innymi prędkościami oraz wpływ na czas trwania linii.
3. **Zegar wodorowy**: przejście 1420.405751768 MHz (okres ≈ 0.704 ns) i konwerter binarny → czas.
4. **Mapa pulsarów**: okres w sekundach → liczba binarna jednostek wodorowych.
5. **Sygnał obrazu**: 512 linii × 8 ms × 384 próbek przy 48 kHz; posłuchaj i wyeksportuj WAV.
6. **Kalibracja za pomocą okręgu**: automatyczne oszacowanie długości linii, doprecyzowane okrągłością okręgu.
7. **Dekodowanie linia po linii**: animacja, regulowana prędkość, szum ścieżki.
8. **Kolor**: trzy klatki, R, G, B.
9. **Twój własny plik**: wczytaj nagranie dźwiękowe i zdekoduj je lokalnie (kanał, początek, L, przesunięcie pionowe, tryb koloru, eksport PNG).
10. **Wnieś wkład**: każdy może wysłać pisemne pozdrowienie, obraz lub wiadomość głosową (do 15 s) jako pakiet `.json`. Nic samo nie opuszcza przeglądarki. Adres `…/index.html#contribute` otwiera ten krok bezpośrednio.
11. **Kodowanie 2026–2027**: zbuduj płytę dla sondy wysyłanej teraz. Obrazy (z okręgiem kalibracyjnym i stroną tekstową) stają się plikiem WAV 48 kHz; po moderacji importujesz wkłady publiczności; możesz dodać ścieżkę muzyczną, tylko z wypełnioną kartą praw; eksportujesz WAV, indeks, liczby na okładkę i okresy pulsarów na datę startu.
12. **Oryginalna płyta (1977)**: 27 utworów muzycznych, 55 języków, obrazy, wiadomości i sytuacja praw autorskich.

◉ **Voyager dzisiaj** (otwiera aplikację): odległość Voyagera 1 od Ziemi w czasie rzeczywistym, z odliczaniem do progu jednego dnia świetlnego (18 listopada 2026, 10:16:07 UTC), tarczą 24 godzin świetlnych, osią czasu „promień wiadomości” i jednostkami w km, AU, dniach świetlnych lub czasie światła. Jest obliczana offline z modelu skalibrowanego na opublikowanych kamieniach milowych; jego odchylenie od JPL Horizons nie zostało zmierzone, a Voyager 2 to bardziej zgrubne oszacowanie (±1 AU). Krok 1 ma też dostępną legendę do diagramu okładki, a krok 11 może wyeksportować **pocztówkę PNG** zakodowanej płyty.

Wersja 1.3.0 dodaje: obracającą się płytę w kroku 2 (jedna linia zawsze zajmuje 0,8° rowka; jeden obraz to 1,14 obrotu), słyszalne pulsary w kroku 4 (kliknięcia w prawdziwym okresie), skalę „Grand Tour” w kroku na żywo (planety, Blady Błękitny Punkt z 1990 r., szoki krańcowe i heliopauzy obu sond), pasek czterech aktów nad nawigacją kroków oraz PWA (manifest, service worker, ikony), które instaluje się i działa offline, gdy aplikacja jest serwowana przez https; otwarta jako pojedynczy plik zachowuje się dokładnie jak wcześniej. Nowy `tools/csp-hash.py` przelicza skróty skryptów CSP po każdej edycji skryptu wbudowanego, a `npm run test:pwa` sprawdza service worker offline.

Wersja 1.4.0 dodaje bogate podglądy linków: znaczniki Open Graph i Twitter Card z obrazem 1200×630 (`og-image.jpg`), link kanoniczny i dane schema.org, dzięki czemu linki dobrze wyglądają w WhatsAppie, Telegramie, na Facebooku, X, LinkedInie i gdzie indziej. Znaczniki wskazują na `https://brazda.chiuta.ro/` (zob. `CNAME`); podgląd działa, gdy strona jest serwowana z tego adresu. `tools/fff-hash.py` odświeża po edycjach skrót kanoniczny i rozmiar.

Wersja 1.5.0 dodaje przyciski udostępniania na dole każdego kroku: WhatsApp, Telegram, Facebook, X, LinkedIn, Reddit, e-mail, natywne menu udostępniania urządzenia (tam, gdzie jest dostępne) i „Kopiuj link”. Każdy z nich tylko otwiera wybraną aplikację lub witrynę z przygotowanym linkiem; BRAZDA sama niczego nie wysyła. Jeśli podgląd nie pojawia się przy udostępnianiu, strona nie jest jeszcze serwowana pod adresem `https://brazda.chiuta.ro/` (włącz GitHub Pages: Settings → Pages → branch `main`, folder root) albo sieć nadal trzyma stary podgląd w pamięci podręcznej (odśwież go za pomocą Facebook Sharing Debugger).

Wersja 1.6.0 czyni interfejs bardziej zwartym na komputerze, tablecie i telefonie (węższy nagłówek, ciaśniejsze karty, dwie kolumny dla „Voyager dzisiaj” na szerokich ekranach) i dodaje pływający przycisk „wróć na górę”, panel dostępności (rozmiar tekstu 85–160 %, wysoki kontrast, brak animacji, czytelny tekst z większymi odstępami, podkreślone linki z mocnym wyróżnieniem fokusu oraz czytanie na głos bieżącego kroku za pomocą syntezy mowy przeglądarki), link „Przejdź do treści” i uwzględnianie systemowych ustawień ograniczonego ruchu i wysokiego kontrastu. Wybory są zapisywane tylko na Twoim urządzeniu.

Wersja 1.8.0 dodaje „Historię kluczy” (sześć krótkich objaśnień z artykułu „Citind în stele” Adriana Bănuțy, rubryka „Misiunea Voyager – 50 de ani” w Magazin Voyager, napisanych własnymi słowami: zegar wodorowy, prędkość płyty, pozdrowienia, obrazy, mapa pulsarów, zespół), dwa oficjalne zdjęcia NASA/JPL płyty i jej okładki w kroku oryginalnej płyty oraz dwudniowe opóźnienie „cześć” dla Voyagera 1.

## Prawa autorskie i muzyka

Aplikacja **nie zawiera** muzyki ani chronionego nagrania. Ścieżka muzyczna w kroku 11 wymaga pliku, który sam dostarczasz, oraz właścicieli praw i odniesienia do licencji. Ścieżki o niejasnych prawach nie można dodać.

Przykład „Here Comes the Sun” (Beatles) jest dołączony jako karta startowa właśnie dlatego, że pokazuje problem: piosenka jest chroniona, a do oryginalnego nagrania Beatlesów potrzebna jest licencja zarówno na kompozycję, jak i na nagranie. Do własnego wykonania potrzebna jest tylko licencja na kompozycję. Szczegóły i źródła są w kroku 12.

To nie jest porada prawna.

## Znane ograniczenia

- **Obrazy w krokach 1–8 są schematyczne**, generowane w aplikacji; nie są to obrazy NASA. Aby uzyskać prawdziwe obrazy, użyj kroku 9 z fragmentem audio z nagrania płyty.
- **Dekodowanie prawdziwego nagrania nie zostało przetestowane**, ponieważ w repozytorium nie ma prawdziwego pliku. Metoda jest zweryfikowana na sygnałach syntetycznych; może być potrzebne ręczne dostrojenie (początek, L, przesunięcie pionowe).
- **Automatyczna kalibracja** ma dwa etapy. Oszacowanie autokorelacją daje L z dokładnością ~1 próbki, co oznacza widoczne pochylenie na 512 kolumnach. Dopiero doprecyzowanie okręgiem osiąga ~0.002. Obrazy okresowe (szachownice, ukośne pasy) i czyste tony są z natury niejednoznaczne.
- **Okresy pulsarów** (krok 11) są ekstrapolowane liniowo z przybliżonych wartości odniesienia. Dla prawdziwej płyty użyj zmierzonych okresów wszystkich 14 pulsarów z katalogu ATNF.
- **Lista „Sounds of Earth”** w kroku 12 pochodzi z pamięci i musi zostać sprawdzona ze źródłami NASA. Klasyfikacja praw (A–D) jest orientacyjna i jest dziełem autora.
- **Pamięć**: duże kodowanie wymaga dużo pamięci. Limit to 160 klatek na komputerze i 60 na urządzeniach dotykowych.
- **Tłumaczenia**: tekst rumuński jest oryginałem; pozostałe języki powstały w tłumaczeniu maszynowym i nie zostały sprawdzone przez rodzimych użytkowników.
- Testowano tylko w **Chromium** (Playwright). Safari i Firefoksa nie próbowano; nagrywanie z mikrofonu wypróbowano tylko na symulowanym urządzeniu audio.

## Testy

```bash
npm install            # only for the browser tests
npm run test:unit      # checks without a browser
npm run test:e2e       # Playwright, 5 screen sizes (320 px – 1920 px)
npm run test:i18n      # key, placeholder and markup parity across the 8 languages
npm run test:e2e-i18n   # all 8 languages × 2 viewports: overflow, raw keys, Romanian leakage, live language switch
```

Test w przeglądarce sprawdza przy każdym rozmiarze: wszystkie kroki, poziome przepełnienie, rozmiar celów dotykowych, błędy JS, uszkodzone pliki audio i obrazów, złośliwe pakiety wkładu (XSS, WAV o częstotliwości 0 lub ogromnej, ucięty base64, prototype pollution), skrajne wartości pól, kodowanie z kontrolą PSNR oraz blokowanie ścieżek bez praw.

## Tłumaczenie

Teksty znajdują się w `i18n/<lang>.json` (plik rumuński jest źródłem). Po edycji uruchom `python3 tools/build-i18n.py`, aby osadzić je w `index.html`; `npm run test:i18n` sprawdza, czy każdy język ma każdy klucz, z tymi samymi symbolami zastępczymi i tym samym znacznikowaniem wbudowanym.

## Bezpieczeństwo i prywatność

Wszystko zostaje w przeglądarce. Strona ma CSP, które zabrania jakiegokolwiek połączenia sieciowego (`connect-src 'none'`). Wkłady to pliki, które użytkownik wysyła sam; adres zbierania to stała `COLLECT_EMAIL` w `index.html`.

## Źródła

- [Contents of the Voyager Golden Record](https://en.wikipedia.org/wiki/Contents_of_the_Voyager_Golden_Record)
- [Voyager Golden Record](https://en.wikipedia.org/wiki/Voyager_Record)
- [Here Comes the Sun](https://en.wikipedia.org/wiki/Here_Comes_the_Sun)
- [Ozma Records, Voyager](https://ozmarecords.com/pages/voyager)

Oficjalne szczegóły o płycie: NASA/JPL.

## Wsparcie

Jeśli projekt jest dla Ciebie przydatny: [Buy Me a Coffee](https://www.buymeacoffee.com/echo.of.the.strings).

## Licencja

MIT. Zob. `LICENSE`.
