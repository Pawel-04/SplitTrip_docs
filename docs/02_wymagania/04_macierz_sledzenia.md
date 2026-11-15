# Macierz śledzenia FR ↔ UC

*Tabela 4. Macierz śledzenia wymagań funkcjonalnych i przypadków użycia (● – wymaganie realizowane przez przypadek użycia)*

| | UC-01 | UC-02 | UC-03 | UC-04 | UC-05 | UC-06 | UC-07 | UC-08 | UC-09 | UC-10 | UC-11 | UC-12 | UC-13 | UC-14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-01 | ● | | | | | | | | | | | | | |
| FR-02 | | ● | | | | | | | | | | | | |
| FR-03 | | | ● | | | | | | | | | | | |
| FR-04 | | | | ● | | | | | | | | | | |
| FR-05 | | | | | ● | | | | | | | | | |
| FR-06 | | | | | | ● | | | | | | | | |
| FR-07 | | | | | | | ● | | | | | | | |
| FR-08 | | | | | | | | ● | | | | | | |
| FR-09 | | | | | | | | | ● | ● | | | | |
| FR-10 | | | | | | | | | | ● | | | | |
| FR-11 | | | | | | | | | | | ● | | | |
| FR-12 | | | | | | | | | | | | ● | | |
| FR-13 | | | | | | | | | | | | | ● | |
| FR-14 | | | | ● | | ● | ● | | | | ● | | | |
| FR-15 | | | | | | | | | | | | | | ● |

## Kontrola kompletności

- Każde wymaganie FR-01…FR-15 jest powiązane z co najmniej jednym przypadkiem użycia (brak wymagań bez pokrycia).
- Każdy przypadek użycia UC-01…UC-14 realizuje co najmniej jedno wymaganie (brak przypadków użycia bez uzasadnienia).
- Wymagania niefunkcjonalne (NFR-01…NFR-07) nie są odwzorowane na przypadki użycia, bo dotyczą cech całego systemu. Powiązania NFR z kluczowymi UC podano w [scenariuszach](03_scenariusze.md).
