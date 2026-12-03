# Plan odświeżenia strony Milewska Design (`REFRESH_PLAN.md`)

Ten dokument utrwala bazową diagnozę (`Critique` + `Technical Audit` z `2026-12-03`) oraz uzgodniony plan przebudowy strony przed rozpoczęciem prac w trybie `comp-first`.

## Punkty bazowe (do porównania po wdrożeniu)

- **Kontekst produktu i marki:** [PRODUCT.md](PRODUCT.md)
- **Konfiguracja trybu pracy:** [.impeccable/config.json](.impeccable/config.json) (`"buildPath": "comp"`) oraz [.impeccable/live/config.json](.impeccable/live/config.json)
- **Bazowy Critique (`16 / 40` — Poor):** [.impeccable/critique/2026-12-03T21-15-55Z__index-html.md](.impeccable/critique/2026-12-03T21-15-55Z__index-html.md)
- **Bazowy Technical Audit (`9 / 20` — Poor):** [.impeccable/audit/2026-12-03T21-15-55Z__index-html.md](.impeccable/audit/2026-12-03T21-15-55Z__index-html.md)

## Potwierdzone decyzje produktowe i zakres

1. **Tryb przebudowy:** pełne odświeżenie od architektury informacji i makiety **`comp-first`** (`$impeccable shape` → makieta koncepcyjna → implementacja w HTML/CSS/JS zgodnie z [AGENTS.md](AGENTS.md)).
2. **Spójność oferty i faktów (F3, F7):**
   - Przywrócenie orientacyjnych cen netto pakietów (**6 000 / 11 000 / 16 000 zł netto** — zdjęcie tymczasowego `display: none !important`).
   - Podpięcie istniejącego pliku oferty [Projekt kompleksowy.pdf](files/Projekt%20kompleksowy.pdf).
   - Ujednolicenie imienia autorki na **Kasia / Katarzyna Milewska** (usunięcie błędnego `Anna Milewska`), uzgodnienie prawdziwych dzielnic i metraży projektów między HTML a `script.js`, aktualizacja nazw pakietów w stopce oraz wyraźne dopisanie granicy usługi (**brak nadzoru autorskiego** i realizacji pod klucz).
3. **Zakres prac:** kompleksowo wszystkie problemy **P0–P2** w obu motywach (**Light i Dark Mode**) na desktopie (`1440×900`) i mobile (`390×844`).

---

## Plan wdrożenia (4 fazy)

### Faza 1 — Architektura informacji i kierunek wizualny (`$impeccable shape` + `frontend-design`)
- **Nowy układ sekcji (najpierw zaufanie i dowód, potem wybór pakietu):**
  `Hero` → `O mnie` → `Jak wygląda współpraca (4 etapy)` → `Portfolio (z filtrem i nagrodą Samsung)` → `Anatomia Projektu` → `Oferta i Pakiety (ceny netto + porównanie + PDF)` → `Rekomendacje` → `FAQ` → `Kontakt & Wycena`.
- **Jedna spójna nawigacja:** usunięcie zdublowanego „STUDIO”, przeniesienie przełącznika **Light / Dark** bezpośrednio do głównego paska nawigacji oraz dodanie wyraźnego CTA do bezpłatnej konsultacji.
- **Makieta `comp-first` i paleta marki (`DESIGN.md`):** ustalenie finalnych kolorów marki (Light & Dark), typografii oraz kompozycji Hero, kart Portfolio i kart Pakietów przed edycją kodu produkcyjnego.

### Faza 2 — Tokeny Light & Dark + Naprawa A11y (`$impeccable colorize` + `$impeccable harden`)
- **Konsolidacja tokenów CSS (`styles.css`):** usunięcie ~294 twardo wpisanych kolorów i zduplikowanego `[data-theme="dark"]`; zdefiniowanie wysokokontrastowego `--focus-ring` (naprawa `outlineStyle: none` spowodowanego brakującym `--primary-color`/`--accent-color`).
- **Kontrast WCAG AA (`>= 4.5:1` / `>= 3.0:1`):**
  - Jasny wariant logo marki w trybie Dark Mode (`#1c2726` tło).
  - Poprawa `.compare-header`, `.category-header td`, `.preview-badge` w Dark Mode (koniec z białym tekstem na `#d2b7ac`).
  - Poprawa `.about-text h3`, `.popular-badge`, `.process-step-num`, `.footer-brand p`, `.menu-link.highlight` i `.pwa-install-btn` w Light Mode.
- **Stabilność stanu i skryptów:**
  - Przeniesienie stylu przewiniętego paska nawigacji z inline `navbar.style.background` do klasy CSS `.navbar.scrolled` (naprawa desynchronizacji w Dark Mode).
  - Usunięcie fałszywego komunikatu „Aktualizacja dostępna” przy pierwszym wejściu (`service-worker.js` / `script.js` — reakcja tylko przy istniejącym wcześniej kontrolerze) i dopasowanie `.notification.info` do palety marki.
  - Usunięcie JS-owego `section { opacity: 0 }` blokującego wysokie sekcje na mobile oraz usunięcie sztucznego opóźnienia `#pageLoader`.
  - Naprawa `prefers-reduced-motion` (wyłączanie wyłącznie animacji ruchu/parallaxu zamiast globalnego `0.01ms`) i poprawa hierarchii nagłówków w `#anatomy` (`h2 -> h3`).
  - Dodanie `role="dialog"`, `aria-modal="true"` oraz focus trapa i przywracania fokusu do `#fullscreenMenu`, `#compareModal` i `#lightboxOverlay`.

### Faza 3 — Przebudowa sekcji i detali UI (`$impeccable layout` + `$impeccable adapt` + `$impeccable clarify`)
- **Hero (Desktop & Mobile):** na mobile `min-height: 100svh; height: auto` z bezpiecznym górnym paddingiem (koniec z uciętym `<h1>`), 3-kolumnowe statystyki na mocniejszym scrimie/gradiencie, krótsze CTA oraz poprawa literówki `"Stworzę"`.
- **Portfolio:** stałe podpisy pod zdjęciem lub dolny pasek (tytuł, dzielnica/m², licznik zdjęć), wyróżniona odznaka konkursu **Samsung Bespoke**, przywrócenie przycisków filtrów (`.filter-btn`), obsługa z klawiatury oraz wyraźna wskazówka zoomu 2.2× w lightboxie (i usunięcie pustego `src=""` w `#lightboxImage`).
- **Anatomia Projektu:** numerowane chipy (`01`–`04`) przełączane kliknięciem i klawiaturą (bez migotania `mouseenter`) oraz poprawione współrzędne na zdjęciu.
- **Oferta & Porównanie Pakietów:** zwięzłe karty z cenami netto, linkiem do PDF, informacją o braku nadzoru autorskiego, przekazywaniem wybranego pakietu do formularza kontaktowego oraz responsywnym widokiem porównania na mobile (karty/zakładki zamiast uciętej 3. kolumny) i stopką CTA `.compare-footer`.
- **Rekomendacje:** natywne karty cytatów `<blockquote>` wspierające Light i Dark Mode (zamiast jasnych zrzutów ekranu z Facebooka), obsługa swipe dotykowego i respektowanie `prefers-reduced-motion`.
- **Formularz i Stopka:** czytelne stałe etykiety nad polami (zamiast niespójnych floating labels), pełna walidacja każdego pola i zgody RODO, trwałe potwierdzenie wysłania z czasem odpowiedzi, przesunięcie `.back-to-top` znad plakietki reCAPTCHA, ujednolicenie tonu „na Ty” i poprawa nazw pakietów w stopce.

### Faza 4 — Optymalizacja, narzędzia i odbiór (`$impeccable optimize` + `$impeccable polish`)
- Podpięcie zaktualizowanych zasobów `.min`, dodanie `defer` na `email.min.js`, usunięcie `* { transition: 0.3s }` oraz martwego kodu CSS/JS (`.hero-gallery`, `.service-card`, `.process-stage`), odchudzenie nadmiarowych `backdrop-filter` i powiększenie celów dotykowych do `>= 44×44 px`.
- Naprawa [scripts/audit_runner.js](scripts/audit_runner.js) (usunięcie zahardcodowanego `chromium-1237`, skan modali, najjaśniejszych stopów gradientów i pełnych tekstów).
- Weryfikacja końcowa:
  1. `.agents/skills/impeccable/scripts/impeccable detect --json --changed`
  2. `python3 scripts/audit_theme_contrast.py http://localhost:3000` (`theme-contrast-auditor`)
  3. `python3 scripts/bump_cache.py` (`pwa-cache-bumper`)
  4. Ponowne `$impeccable critique` oraz `$impeccable audit` w celu potwierdzenia wzrostu wyników względem bazy `16/40` i `9/20`.

---

## Jak kontynuować na drugiej maszynie

1. Pobierz gałąź z repozytorium:
   ```bash
   git fetch origin
   git checkout redesign/prep
   ```
2. Wrzuć ewentualne nowe rendery/zdjęcia do `images/renders/` i dopisz je do `## Evidence on Hand` w [PRODUCT.md](PRODUCT.md).
3. Uruchom `agy` w katalogu projektu i napisz np.:
   > *„Przeczytaj PRODUCT.md, REFRESH_PLAN.md i bazowe raporty z .impeccable/; chcę dodać nowe materiały/kolory marki i zacząć od `$impeccable shape`.”*
