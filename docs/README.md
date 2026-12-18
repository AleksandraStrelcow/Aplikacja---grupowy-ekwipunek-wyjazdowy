# Analiza pomysłu: koordynacja ekwipunku na wyjazdy grupowe

Dokumentacja opisuje dwie wersje koncepcji. Materiały V1 pozostają zachowane bez zmian; V2 rozwija pivot w stronę koordynacji wspólnego sprzętu i logistyki.

## Wersje

### V1 — przed PIVOT

Pierwotny pomysł: planer pakowania, który generuje checklistę według rodzaju i długości wyjazdu, z prognozą pogody, szablonami i współdzieleniem.

Dokumenty z pierwotnej analizy są zachowane w [docs/v1-przed-PIVOT/](./v1-przed-PIVOT/).

### V2 — po PIVOT

Hipoteza: narzędzie dla organizatorów powtarzalnych wyjazdów grupowych do tworzenia list wspólnego sprzętu, przypisywania rzeczy uczestnikom, śledzenia gotowości i korzystania z ograniczonych sugestii pogodowych.

Pełna analiza czterech etapów znajduje się w [docs/v2-po-PIVOT/](./v2-po-PIVOT/README.md):

1. **Discovery** — [walidacja pomysłu](./v2-po-PIVOT/01-discovery/idea-validation.md)
2. **Market Fit** — [audyt konkurencji](./v2-po-PIVOT/02-market-fit/competitor-audit.md) i [ICP/JTBD](./v2-po-PIVOT/02-market-fit/icp-persona-jtbd.md)
3. **Product Scope** — [MVP i ścieżka użytkownika](./v2-po-PIVOT/03-product-scope/mvp-scoping-and-user-journey.md) oraz [monetyzacja](./v2-po-PIVOT/03-product-scope/monetization-strategy.md)
4. **Feasibility** — [stack, zasoby i GTM](./v2-po-PIVOT/04-feasibility/feasibility-audit.md)

**Werdykt V2:** GO na ograniczoną walidację problemu i płatny pilot; nie na pełną budowę. Packr już oferuje pogodę, współdzielenie i wspólne przedmioty, więc powodzenie zależy od potwierdzenia odrębnej potrzeby profesjonalnych organizatorów.

## Architektura i design

Dokumentacja proponowanej architektury technicznej, systemu projektowego i podglądów UI znajduje się w katalogu [architektura-i-design/](./architektura-i-design/).

Plansze systemu projektowego — w kolejności:

1. [Okładka i kolory](./architektura-i-design/design-system/01-overview-and-colors.svg)
2. [Typografia i odstępy](./architektura-i-design/design-system/02-typography-and-spacing.svg)
3. [Komponenty UI](./architektura-i-design/design-system/03-components-ui.svg)
4. [Przykładowy ekran wyjazdu](./architektura-i-design/design-system/04-screen-example.svg)

[System projektowy](./architektura-i-design/design-system/design-system.md) opisuje zasady, a [design-system-preview.svg](./architektura-i-design/design-system/design-system-preview.svg) zostaje jako szybki skrót wizualny.