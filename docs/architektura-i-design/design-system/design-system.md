# System projektowy

## Kierunek i wybór palety

Produkt ma pomagać organizatorowi szybko ocenić gotowość grupy na ekranie telefonu — również w terenie i przy świetle dziennym. Kolory wspierają spokojny, outdoorowy charakter, ale nigdy nie są jedynym nośnikiem statusu.

## Plansze podglądu

Plansze pokazują system w stałej kolejności — od ogólnego kierunku po przykład ekranu:

1. [01 — Okładka, porównanie i role kolorów](./01-overview-and-colors.svg)
2. [02 — Typografia, skala i odstępy](./02-typography-and-spacing.svg)
3. [03 — Komponenty UI](./03-components-ui.svg)
4. [04 — Przykładowy widok wyjazdu](./04-screen-example.svg)

[design-system-preview.svg](./design-system-preview.svg) pozostaje jako szybki skrót prezentujący paletę, typografię i przykładowy komponent.

| Kryterium | Opcja 1: zieleń, limonka i czerwień | Opcja 2: śliwka, szałwia i limonka |
|---|---|---|
| Kolory | `#B7DABB`, `#F8FCAC`, `#4A1414`, `#C94E4E` | `#4F345A`, `#5D4E6D`, `#8FA998`, `#9CBFA7`, `#C9F299` |
| Kontrast i czytelność | Ciemne bordo `#4A1414` daje mocny tekst na jasnej limonce. Zieleń `#B7DABB` i czerwień `#C94E4E` same w sobie są za mało kontrastowe dla drobnego tekstu na białym tle. | Śliwki `#4F345A` i `#5D4E6D` są bardzo czytelne jako tekst/przyciski na jasnym tle. Szałwie i limonka są akcentami, nie kolorami tekstu na bieli. |
| Telefon w świetle dziennym | Jasna zieleń i żółć mogą wyglądać świeżo, ale czerwony akcent łatwo dominuje; cienki tekst na kolorowych polach wymaga ciemnego foregroundu. | Ciemna śliwka zapewnia wyraźne CTA i nagłówki. Jasne pola pozostają spokojne; statusy muszą mieć ciemny tekst, etykietę i ikonę. |
| Klimat wyjazdowy | Roślinny i energetyczny, z czerwienią kojarzącą się z alarmem lub błędem. | Naturalny i bardziej charakterystyczny: szałwia/lime kojarzą się z terenem, a śliwka daje produktowi rozpoznawalny, uporządkowany charakter. |

**Wybór: opcja 2.** Daje mocną, czytelną bazę interfejsu i wyróżnia się bez wrażenia alarmowego. Opcja 1 pozostaje notatką porównawczą, nie używamy jej w głównym motywie.

### Role kolorów

| Rola | Kolor | Zastosowanie |
|---|---|---|
| Primary | `#4F345A` | Główne CTA, nagłówki, linki i fokus z dodatkowym obrysem |
| Secondary | `#5D4E6D` | Drugorzędne akcenty i warianty przycisków; nie jako mały tekst na bieli, jeśli test kontrastu nie potwierdzi danego rozmiaru |
| Sage | `#8FA998` | Dekoracyjne powierzchnie lub elementy wykresu; nie używać jako tekstu na białym tle |
| Mint | `#9CBFA7` | Tło badge'a „Spakowane” i łagodne powierzchnie; tekst w ciemnym kolorze |
| Lime | `#C9F299` | Drobny akcent, wskaźnik lub tło wybranego elementu; tekst w ciemnym kolorze |
| Tekst | `#1F2937` | Tekst podstawowy na jasnych powierzchniach |
| Tło | `#FFFFFF` / `#F7F7F4` | Powierzchnia aplikacji i delikatne tło sekcji |
| Destructive / brak | `#4F345A` z ikoną ostrzeżenia | W MVP brak osobnej czerwieni w wybranej palecie; komunikat „Brakuje” wyróżniać tekstem, ikoną i obramowaniem, nie samym kolorem |

Orientacyjne kontrasty WCAG 2.2 względem bieli: `#4F345A` 10.65:1, `#5D4E6D` 7.56:1, `#8FA998` 2.53:1, `#9CBFA7` 2.01:1, `#C9F299` 1.26:1. Dlatego tylko ciemne odcienie służą jako tekst na bieli; wartości należy ponownie sprawdzić dla finalnych par foreground/background. Celem jest co najmniej 4.5:1 dla zwykłego tekstu i 3:1 dla dużego tekstu oraz istotnych elementów UI.

## Typografia

- **Krój:** Inter z lokalnym/systemowym fallbackiem `ui-sans-serif, system-ui, sans-serif`. Używać jednego kroju, bez dekoracyjnego fontu w interfejsie.
- **Tekst podstawowy:** 16 px / 24 px; na telefonie nie schodzić poniżej 14 px dla tekstu pomocniczego.
- **Skala:** 12/16 px (etykieta), 14/20 px (pomocniczy), 16/24 px (treść), 20/28 px (nagłówek karty), 24/32 px (nagłówek sekcji), 32/40 px (tytuł strony).
- **Waga:** 400 dla treści, 500 dla etykiet i przycisków, 600–700 dla nagłówków. Nie opierać hierarchii wyłącznie na wadze — używać też rozmiaru i odstępu.
- **Dane i statusy:** liczby, daty i statusy wyrównywać konsekwentnie; etykiety pozostają zrozumiałe bez koloru i ikony.

## Odstępy i układ

- Bazowa siatka **4/8 px**: odstępy 4, 8, 12, 16, 24, 32, 40 i 48 px.
- Wewnętrzny padding kontrolki: 12–16 px; karty: 16–24 px; sekcje strony: 24–32 px.
- Na telefonie stosować jedną kolumnę, szerokie obszary dotykowe i widoczne podsumowanie braków. Większy ekran może rozdzielić listę i panel gotowości.
- Minimalna wysokość głównego celu dotykowego: 44 px (zalecane 48 px dla częstych akcji). Odstęp między sąsiednimi akcjami powinien zapobiegać przypadkowym kliknięciom.
- Treść listy ma pierwszeństwo przed ozdobnikami; nazwa pozycji, osoba odpowiedzialna i status powinny być widoczne bez otwierania modala.

## Komponenty UI

Implementacja: **Tailwind CSS + shadcn/ui + ikony Lucide**. Bazowe komponenty shadcn/ui dostosowujemy przez tokeny i warianty, zamiast tworzyć niezależne, niespójne odpowiedniki.

### Przyciski

- **Primary:** tło `#4F345A`, biały tekst, wyraźny focus ring; tylko jedna dominująca akcja w danym widoku.
- **Secondary:** jasna powierzchnia, tekst `#4F345A`, widoczne obramowanie; akcja pomocnicza, np. „Edytuj listę”.
- **Destructive:** akcja usunięcia/odwołania wymaga jasnej etykiety i potwierdzenia, jeśli jest nieodwracalna. Do czasu zdefiniowania dodatkowego tokenu użyć obramowania i ikony; nie udawać, że kolor podstawowy jest czerwienią.
- Każdy przycisk ma stany hover, focus-visible, disabled i loading. Ikona nie zastępuje tekstu przy akcji nieoczywistej.

### Karty wyjazdów

- shadcn/ui `Card`: neutralne tło, subtelna granica, radius 12–16 px i padding 16–24 px.
- Pokazują nazwę, datę, miejsce, liczbę uczestników oraz krótkie podsumowanie gotowości.
- Cała karta nie powinna być jedynym celem klikalnym, jeśli zawiera osobne akcje; zapewnić poprawną hierarchię i focus.

### Wiersze checklisty sprzętu

- Wiersz zawiera nazwę i ilość, przypisaną osobę, status tekstowy oraz kontrolkę zmiany statusu.
- Obszar dotykowy co najmniej 44 px wysokości; na wąskim ekranie drugorzędne dane przechodzą do kolejnego wiersza, nie zmniejszają tekstu.
- Aktualizacja pokazuje stan zapisywania i błąd; nie oznaczać pozycji jako zapisanej, zanim API potwierdzi zmianę.

### Badge statusów

- **Spakowane:** jasne tło `#9CBFA7`, tekst `#1F2937`, ikona Lucide `Check`.
- **Przypisane:** tło `#8FA998`, tekst `#1F2937`, ikona `UserRound`.
- **Brakuje:** tło jasne, tekst `#4F345A`, obrys i ikona `TriangleAlert`; widoczna etykieta „Brakuje”. Wariant nie zależy od czerwieni, której w palecie nie ma.
- Badge zawsze zawiera tekst; kolor/ikona są dodatkowymi wskazówkami. Status „problem” należy wyświetlać osobno i jasno, nie utożsamiać go z „Brakuje”.

### Inputy

- Używać etykiety widocznej nad kontrolką; placeholder jest przykładem, nigdy jedyną etykietą.
- Input shadcn/ui z tekstem 16 px, wysokością co najmniej 44 px, obramowaniem neutralnym i czytelnym focus-visible.
- Błędy walidacji opisywać tekstem obok pola i wiązać z inputem; zachować wprowadzoną wartość po błędzie.
- Daty i lokalizacja mają czytelne stany: puste, wpisywane, wybrane, błąd i brak prognozy dla terminu.

### Modale / dialogi

- shadcn/ui `Dialog` dla krótkich, ograniczonych zadań (np. potwierdzenie usunięcia). Dłuższy formularz lub zarządzanie listą otwierać jako osobny widok.
- Tytuł i opis określają konsekwencję; domyślny fokus, obsługa Escape i prawidłowe przywrócenie fokusu.
- Na telefonie dialog mieści się w viewport, ma przewijalną treść oraz widoczne przyciski; nie polega na hoverze.

## Gotowy prompt dla agenta AI

> Projektuj kolejne ekrany aplikacji do koordynacji ekwipunku wyjazdów, stosując `docs/architektura-i-design/design-system/design-system.md`. Używaj Tailwind CSS, shadcn/ui i Lucide; palety opcji 2 (`#4F345A`, `#5D4E6D`, `#8FA998`, `#9CBFA7`, `#C9F299`) z ciemnym tekstem na jasnych powierzchniach, typografii Inter/system, siatki odstępów 4/8 px i responsywnego układu mobile-first. Zachowuj opisane warianty komponentów i widoczne etykiety statusów; nigdy nie koduj znaczenia samym kolorem. Uwzględnij focus, dostępność kontrastu, stany ładowania/błędu oraz wygodne cele dotykowe. Nie dodawaj nowej palety ani wzorców UI bez aktualizacji systemu projektowego.
