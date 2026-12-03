# AGENTS.md — Milewska Design Website

Zasady projektu obowiązujące wszystkich agentów AI pracujących nad repozytorium `milewska_design_website`.

## Architektura i Stack
- **Zero Framework Overhead:** Czysty HTML5, nowoczesny CSS3 (custom properties, glassmorphism) oraz Vanilla JavaScript (ES6+). Nie wprowadzaj Reacta, Vue, Tailwinda ani ciężkich bundlerów, chyba że użytkownik wyraźnie o to poprosi.
- **PWA i Dostępność:** Dbaj o semantyczny HTML, atrybuty `alt`, obrazy WebP z fallbackiem, wysoki kontrast (Light & Dark mode) oraz aktualizację cache Service Workera.

## Obowiązkowe Skille przy Pracy nad Stroną

Przed przystąpieniem do prac frontendowych (HTML, CSS, JS wpływający na UI, układ, typografia, kolory, animacje, copy UX) **MUSISZ** wczytać i zastosować odpowiednie skille z `.agents/skills/`:

1. **`impeccable`** (`.agents/skills/impeccable/SKILL.md`) — **WYMAGANY ZAWSZE** przy:
   - jakimkolwiek projektowaniu, redesignie, poprawkach wizualnych, refaktoryzacji CSS/układu, dopieszczaniu detali (`polish`), zmianie typografii (`typeset`), palety (`colorize`), animacji (`animate`), responsywności (`adapt`), copy (`clarify`) oraz audycie/krytyce UI (`audit`, `critique`).
   - **Procedura obowiązkowa:**
     - Na początku sesji uruchom `.agents/skills/impeccable/scripts/impeccable context` (lub przejdź do fallbacku opisanego w `SKILL.md`, jeśli launcher jest niedostępny).
     - Bezpośrednio przed jakąkolwiek edycją UI wczytaj `.agents/skills/impeccable/reference/craft-floor.md` oraz odpowiedni plik z `.agents/skills/impeccable/reference/`.
     - Po zakończeniu zmian UI uruchom detektor jakości: `.agents/skills/impeccable/scripts/impeccable detect --json --changed`.

2. **`frontend-design`** (`.agents/skills/frontend-design/SKILL.md`) — **WYMAGANY** przy:
   - tworzeniu **nowych sekcji, podstron, komponentów lub większym redesignie wizualnym** strony (np. hero, galeria, oferta, sekcja kontaktowa).
   - Wymusza zaplanowanie spójnego kierunku estetycznego, palety, typografii i struktury układu w dwóch przejściach (plan + weryfikacja pod kątem unikania generycznego „AI looku”) przed pisaniem kodu.

3. **Istniejące skille kontrolne projektu (obowiązkowe po zmianach):**
   - **`theme-contrast-auditor`** (`.agents/skills/theme-contrast-auditor/SKILL.md`) — wymagany po zmianach kolorów, teł, przezroczystości lub typografii, aby potwierdzić kontrast WCAG AA w trybie jasnym i ciemnym.
   - **`pwa-cache-bumper`** (`.agents/skills/pwa-cache-bumper/SKILL.md`) — wymagany przy każdej modyfikacji `styles.css`, `script.js` lub zasobów statycznych (`python3 scripts/bump_cache.py`).
