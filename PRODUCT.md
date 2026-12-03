# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Klienci indywidualni z Warszawy i okolic (m.in. Wilanów, Mokotów, Śródmieście, Bemowo, Ząbki, Piaseczno, Konstancin-Jeziorna i aglomeracja warszawska), którzy kupili lub planują wykończenie albo remont mieszkania (stan deweloperski, rynek wtórny), domu lub pojedynczego pomieszczenia.

Ich główna sytuacja i zadanie do wykonania: mają inspiracje i budżet, ale obawiają się kosztownych błędów budowlanych (ściany, instalacje), chaosu decyzyjnego oraz przekroczenia kosztów; szukają bezpiecznego, przewidywalnego procesu, który zdejmie z nich ciężar koordynacji projektu i da pewność efektu przed rozpoczęciem prac.

## Product Purpose

Strona i portfolio PWA pracowni **Milewska Design** (Kasia Milewska) prezentuje ofertę projektowania wnętrz i wizualizacji 3D, buduje zaufanie dowodami z realizacji oraz zamienia niepewność klienta przed remontem w decyzję o kontakcie (bezpłatna wstępna konsultacja online/tel lub zapytanie o wycenę i ofertę PDF).

Sukces produktu oznacza pozyskanie dopasowanych zapytań projektowych z odpowiednim wyprzedzeniem (optymalnie przed zgłoszeniem zmian lokatorskich u dewelopera) przy jasnej komunikacji zakresu i budżetu pakietów.

## Positioning

Zamiast samej obietnicy estetyki („ładne obrazki”) lub wyłącznie zdalnych inspiracji, Milewska Design łączy lokalną obecność w Warszawie i okolicach (osobista inwentaryzacja na budowie i spotkania w showroomach) z głęboko ustrukturyzowanym procesem zmniejszającym ryzyko:

- autorska ankieta potrzeb (150+ pytań) przed pierwszą wizualizacją 3D,
- praca na realnym budżecie od początku z akceptacją po każdym etapie i turami poprawek,
- poziom wykonania wizualizacji 3D potwierdzony nagrodą w ogólnopolskim konkursie marki Samsung (plus interaktywna panorama 360°),
- kompletna księga wykonawcza (50–70 stron rysunków technicznych dla ekip) wraz z kosztorysem, listą zakupową z linkami oraz autorską checklistą remontową.

## Operating Context

- **Obszar działania:** Warszawa i aglomeracja warszawska — z osobistą inwentaryzacją na miejscu i spotkaniami w showroomach (w JSON-LD widnieje szerzej „Polska”, ale potwierdzonym, wiążącym obszarem operacyjnym dla kompleksowej współpracy jest Warszawa i okolice).
- **Ścieżka pozyskania i oferty:** 3 progi współpracy o orientacyjnych cenach netto:
  1. **Pakiet „Plan Startowy”** (6 000 zł netto) — 2–3 warianty układu funkcjonalnego 2D, plan elektryki, plan hydrauliki, baza techniczna dla wykonawców.
  2. **Pakiet „Kreatywna Koncepcja”** (11 000 zł netto) — zakres Planu Startowego + 2–3 moodboardy, fotorealistyczne wizualizacje 3D, interaktywna panorama 360°, dobór kluczowych materiałów i spotkanie w showroomie.
  3. **Projekt Całościowy** (16 000 zł netto, najpopularniejszy) — zakres Kreatywnej Koncepcji + kompletna dokumentacja techniczna (50–70 stron „księgi projektu”), szczegółowy kosztorys i lista zakupowa z linkami oraz autorska checklista remontowa.
- **4-etapowy rytm pracy:** 01 Analiza & Briefing → 02 Układ 2D & Moodboardy → 03 Fotorealistyczne 3D → 04 Księga Projektu & Kosztorys.
- **Kanały kontaktu:** telefon (`+48 669 870 306`), e-mail (`kontakt@milewskadesign.pl`), formularz wyceny (EmailJS + reCAPTCHA), Instagram i Facebook.

## Capabilities and Constraints

- **Zakres usług:** projektowanie wnętrz, wizualizacje 3D, dokumentacja techniczna i bezpłatna wstępna konsultacja; **brak** nadzoru autorskiego na budowie oraz realizacji „pod klucz” (klient otrzymuje narzędzia i checklistę odbiorczą do samodzielnej weryfikacji prac ekipy).
- **Ograniczona przepustowość:** w danym miesiącu pracownia przyjmuje ograniczoną liczbę nowych klientów.
- **Potwierdzone liczby na stronie:** `30+` projektów, `7+` lat doświadczenia, `100%` zadowolenia.
- **Ograniczenia techniczne i wdrożeniowe:**
  - Statyczna aplikacja PWA w czystym HTML5 / CSS3 / Vanilla JS (ES6+), bez ciężkich frameworków (React/Vue/Tailwind/bundlerów).
  - Hosting na GitHub Pages pod własną domeną (`milewskadesign.pl` / `milewskadesign.github.io`), lokalny podgląd przez Docker (`docker-compose.yml`, port 3000) lub serwer statyczny.
  - Obowiązujące rygory produkcyjne: `service-worker.js` (podbicie cache po zmianach zasobów), `manifest.json`, ścisły meta tag `Content-Security-Policy` (EmailJS, Google Analytics, Microsoft Clarity, Google reCAPTCHA) oraz obsługa trybu offline (`offline.html`).
- **Spójność nazewnictwa (do uporządkowania przy odświeżeniu):** kanoniczne nazwy pakietów to „Plan Startowy”, „Kreatywna Koncepcja” i „Projekt Całościowy”; w stopce obecnego `index.html` pozostały starsze etykiety („Klarowny Plan”, „Wizja”, „Realizacja”), a w kodzie zdarzają się drobne literówki (np. „Sworzę” w hero).

## Brand Commitments

- **Nazwa i osoba:** **Milewska Design** — autorska pracownia Kasi Milewskiej.
- **Głos i relacja:** bezpośrednia forma **„na Ty”**; ton spokojny, empatyczny, konkretny i transparentny — nastawiony na zdejmowanie stresu z klienta oraz budowanie poczucia bezpieczeństwa i kontroli.
- **Język:** polski (`lang="pl"`).
- **Wiążące zasoby tożsamości:** zachowanie obecnego logo (`images/logo_md.webp`, `images/logo_img_md.webp`) oraz wizerunku założycielki (`images/milewska_design_pic.webp`).
- **Wiążące wymaganie motywów:** wsparcie trybu jasnego i ciemnego (Light & Dark mode).

## Evidence on Hand

- **Portfolio projektowe (`images/renders/`):** 8 istniejących projektów z wizualizacjami 3D (w wariantach `thumbnail`, `medium`, `full` WebP), w tym:
  - mieszkanie na Warszawskim Mokotowie (65 m²),
  - kawalerka na Mokotowie (39 m²),
  - mieszkanie na Białołęce (38 m²),
  - rewitalizacja domu w Łomiankach,
  - projekt zwycięski w ogólnopolskim konkursie marki Samsung oraz 3 warianty konkursowe kuchni (`Project_S1`–`Project_S4`).
- **Rekomendacje klientów (`images/recommendations/1.webp`–`4.webp`):** 4 potwierdzone opinie klientów.
- **Materiały do oferty (`files/Projekt kompleksowy.pdf`):** istniejący plik PDF z ofertą/przykładem zakresu (obecnie niepodpięty linkiem w `index.html`).
- **Braki, których nie wolno zmyślać:** brak zdjęć z rzeczywistych realizacji powykonawczych (portfolio opiera się obecnie na renderach 3D; ewentualne nowe materiały mogą zostać dodane przez właścicielkę później), brak dodatkowych nagród branżowych poza konkursem Samsung, brak nadzoru autorskiego w ofercie.

## Product Principles

1. **Bezpieczeństwo procesu ponad ozdobnik:** każda obietnica na stronie musi odzwierciedlać realny mechanizm redukcji ryzyka (ankieta 150+ pytań, inwentaryzacja w Warszawie, budżet pod kontrolą, dokumentacja 50–70 stron).
2. **Przejrzystość przed pierwszym telefonem:** klient od razu widzi orientacyjne ceny netto, różnice między 3 pakietami, granice usługi (brak nadzoru na budowie) oraz lokalny zasięg współpracy.
3. **Uczciwy dowód zamiast pustych deklaracji:** prezentowane są wyłącznie realne rendery z 8 projektów, potwierdzone 4 rekomendacje oraz fakt nagrody Samsung — bez wymyślonych statystyk czy realizacji.
4. **Lekkość i niezawodność PWA:** strona ładuje się szybko na urządzeniach mobilnych, działa bez ciężkich zależności i zachowuje pełną czytelność w obu motywach.

## Accessibility & Inclusion

- Wymagany kontrast spełniający **WCAG AA (min. 4.5:1)** zarówno w trybie jasnym, jak i ciemnym (weryfikowane przez projektowy audyt kontrastu).
- Semantyczny HTML, kompletne opisy `alt` dla obrazów i wizualizacji 3D, obsługa klawiatury dla interaktywnych elementów (galeria, punkty anatomii projektu, FAQ) oraz responsywność mobile-first.
