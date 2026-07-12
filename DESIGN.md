# Design

Motyw przewodni: **nocne okienko**. Budka street food nocą: ciemna ulica, metalowa
roleta, żółte światło neonu. Żółty w tym systemie zawsze zachowuje się jak źródło
światła (świeci, ma poświatę), nigdy jak farba w sprayu. Elementy są proste,
wyrównane do siatki, bez rotacji i „brudu".

## Theme

- Ciemny (jedyny wariant, brak trybu jasnego). Tła ciepłe, przydymione, nigdy czysta czerń.
- Atmosfera: radialne poświaty żółtego światła na tłach, delikatne ziarno (grain overlay).

## Colors

- `--yellow: #ffe600` (oklch ~0.92 0.19 105): kolor światła. Neon, ceny, akcenty, CTA.
- `--yellow-hot: #ffd000`: cieplejszy wariant do hoverów.
- `--bg: #0e0e0c`, `--bg-2: #151513`, `--bg-3: #1c1c19`: ciepłe near-blacki (tint w stronę żółci).
- `--ink: #edecdf`: tekst główny (ciepła biel, nie #fff).
- `--ink-dim: #8f8e82`: tekst pomocniczy, etykiety mono.
- `--line: #2a2a26`: obramowania, kreski, separatory.
- Tekst na żółtym: `#131208` (ciepły near-black, nie #000).
- Strategia: Committed. Żółty świadomie przekracza 10% powierzchni (neon, ticker, ceny, CTA).

## Typography

- Display: **Anton** (nagłówki, logo, duże liczby). Uppercase, line-height ~0.95.
- Body: **Archivo** (opisy, treść). 400/500/700.
- Mono: **IBM Plex Mono** (etykiety, ceny, godziny, ticker). W scenie pełni rolę
  wyświetlacza LED / tabliczki z cenami. Uppercase + letter-spacing 0.1–0.35em.
- Skala: hero clamp(4rem,16vw,12.5rem); tytuły sekcji clamp(2.6rem,8vw,5.5rem); body 16px.

## Components

- **Neon frame**: żółta ramka 2px + `text-shadow`/`box-shadow` z poświatą
  (rgba(255,230,0,.3–.5)). Wzorzec: szyld „CZYNNE", tag na mapie.
- **Roleta (hero)**: metalowe lamele (repeating-linear-gradient), unosi się sterowana
  scrollem (sticky hero 260vh, transform z progressu scrolla), z podpowiedzią
  „przewiń, żeby otworzyć" w neonowym mono.
- **LED ticker**: pozioma linia przewijanego tekstu mono w żółtym na czarnym,
  cienkie linie u góry/dołu. Bez rotacji.
- **Karta menu**: border 1px `--line`, gradient tła bg-2→bg, żółty znacznik u góry,
  pozycje z kropkowanym wypełnieniem i ceną mono w żółtym.
- **Zdjęcia**: proste, wyrównane, cienka ramka `--line` na tle `--bg-3`, podpis mono.
  Bez taśm, rotacji i polaroidów.
- **Przyciski**: mono uppercase, 2px żółta ramka; solid = żółte tło; hover = poświata.

## Motion

- Easing: ease-out-expo / cubic-bezier(.16,1,.3,1). Bez bounce.
- Wejścia sekcji: fade + translateY(26px), stagger przez `--d`.
- Neon „CZYNNE": subtelny flicker (raz na kilka sekund), jedyna animacja pętlowa poza tickerem.
- `prefers-reduced-motion`: roleta znika, wszystkie animacje off, treść widoczna od razu.

## Anti-patterns (zakazy projektu)

- Rotacje elementów, naklejki, taśmy klejące, ścieki farby, tekstury spray.
- Twarde offsetowe cienie (`3px 4px 0 #000`) rodem z naklejek.
- Czysta czerń #000 i biel #fff.
- Gradient text, glassmorphism, side-stripe bordery, siatki identycznych kart z ikonkami.
