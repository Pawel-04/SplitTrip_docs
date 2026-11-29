# Pokrycie funkcjonalności klasami

*Tabela 9. Klasy realizujące przypadki użycia i funkcjonalności*

| Przypadek użycia | Funkcjonalność | Klasy |
|---|---|---|
| UC-01 Utwórz wyjazd | F-01 | `Trip`, `Participant`, `LogEvent` |
| UC-02 Zaproś uczestników | F-02 | `Trip` (`generateInviteCode`) |
| UC-03 Dołącz do wyjazdu | F-03 | `Trip` (`join`), `Participant`, `LogEvent` |
| UC-04 Dodaj wydatek | F-05, F-13 | `Expense`, `Share`, `Participant`, `LogEvent` |
| UC-05 Podziel wydatek nierówno | F-06 | `Expense` (`splitByAmounts`, `splitByWeights`), `Share` |
| UC-06 Edytuj wydatek | F-07 | `Expense` (`edit`), `Share`, `LogEvent` |
| UC-07 Usuń wydatek | F-07 | `Expense` (`markDeleted`), `LogEvent` |
| UC-08 Przeglądaj wydatki | F-08 | `Trip`, `Expense`, `Participant` |
| UC-09 Wyświetl salda | F-09 | `SettlementPlanner` (`calculateBalances`), `Expense`, `Share`, `Payment` |
| UC-10 Wygeneruj plan rozliczeń | F-10 | `SettlementPlanner` (`planTransfers`), `Transfer` |
| UC-11 Zarejestruj spłatę | F-11 | `Payment`, `Participant`, `LogEvent` |
| UC-12 Udostępnij podsumowanie | F-12 | `SettlementPlanner` (`formatSummary`) |
| UC-13 Zamknij wyjazd | F-04 | `Trip` (`close`, `TripStatus`), `LogEvent` |
| UC-14 Zsynchronizuj dane | F-14 | `LogEvent`, `SyncTransport`, `NearbyTransport` |

## Kontrola

- **Funkcjonalność bez klasy:** brak. F-01…F-14 mają co najmniej jedną klasę (F-13, praca offline, jest realizowana przez zapis `LogEvent` i pakiet `data`).
- **Klasa bez związku z funkcjonalnością:** brak. `Trip` – UC-01…03, 08, 13; `Participant` – UC-01, 03, 04, 08, 11; `Expense` – UC-04…09; `Share` – UC-04…06, 09; `Payment` – UC-09, 11; `LogEvent` – UC-01, 03, 04, 06, 07, 11, 13, 14; `SettlementPlanner` – UC-09, 10, 12; `NearbyTransport` – UC-14.
