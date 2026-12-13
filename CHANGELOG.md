# Jurnal de modificări — BRAZDA

## Neversionat — 2026-12 (îmbunătățiri)

- Accesibilitate: toate cele 13 canvasuri au rol și nume accesibil tradus în cele 8 limbi (`ax.*`); imaginea de ansamblu a înregistrării reale (pasul 9) se poate acum folosi de la tastatură (săgeți ±0,1 s, Shift ±1 s, Home/End) ca un glisor, cu inel de focalizare vizibil.
- Teste: `tests/unit.js` verifică numele accesibile ale canvasurilor și paritatea cheilor în toate limbile.

## 1.8.4 — 2026-12-13

Audit adversarial din 13 decembrie 2026.

- Reparație: scriptul principal al aplicației era blocat de propria politică CSP (hash-ul `sha256-…` rămăsese în urmă după relicențiere), deci pagina se încărca fără funcționalitate. Hash-urile au fost recalculate; verificat în Chrome la 320×640 și 1280×800, fără încălcări CSP și fără erori în consolă.
- Securitate: un link de forma `?lang=constructor` (sau altă proprietate moștenită a obiectelor) nu mai oprește pornirea aplicației; limba din adresă și din stocarea locală se verifică strict.
- Metadate: JSON-LD indică acum licența reală a depozitului (Apache-2.0, înainte «MIT») și autorul cu adresă.
- SEO: `<link rel="canonical">`, Open Graph și Twitter Card completate (adresă, imagine, limbă), JSON-LD cu autor, licență și limbile interfeței, `<meta name="referrer">` unde lipsea, `robots.txt` și `sitemap.xml`. Blocul stă imediat după `<meta charset>`.

## 1.8.3 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 1.8.2 — 2026-11-19

- Butoanele de navigare ale pașilor (pe ecrane late, ≥ 900 px) au acum cel puțin 24 px înălțime, față de 22 px, conform dimensiunii minime a țintei din WCAG 2.2 (criteriul 2.5.8) (constatat de bateria adversarială din 19 noiembrie 2026)

## 1.8.1 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.
