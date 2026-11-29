# Analiza struktury klas

Analiza dotyczy modelu **projektowego**. Źródłem są [wymagania](../02_wymagania/01_wymagania.md) i [scenariusze przypadków użycia](../02_wymagania/03_scenariusze.md) ze spotkania 2.

## 1. Klasy przyjęte

*Tabela 5. Klasy przyjęte do modelu*

| Klasa | Pojęcie z dziedziny | Uzasadnienie | Źródło |
|---|---|---|---|
| `Trip` | wyjazd | centralne pojęcie, grupuje uczestników, wydatki i spłaty; ma stan (otwarty/zamknięty) i kod zaproszenia | FR-01, FR-02, FR-13, UC-01, UC-02, UC-13 |
| `Participant` | uczestnik | osoba w ramach wyjazdu, płatnik i dłużnik; przechowuje nazwę i informację, czy jest organizatorem | FR-03, UC-03 |
| `Expense` | wydatek | zapisuje, kto, ile i za co zapłacił, i dzieli kwotę; edytowany i usuwany | FR-04…FR-07, UC-04…UC-07 |
| `Share` | udział w wydatku | kwota przypadająca na jednego uczestnika w danym wydatku (niezbędna do podziału nierównego i do sald) | FR-04, FR-05 |
| `Payment` | spłata | zapisana informacja, że jeden uczestnik oddał pieniądze drugiemu | FR-11, UC-11 |
| `LogEvent` | zdarzenie w dzienniku zmian | każda zmiana jest zdarzeniem; zdarzenia są wymieniane między urządzeniami i na ich podstawie scalane są dane | FR-14, FR-15, UC-14 |
| `SettlementPlanner` | rozliczenie (salda i plan) | klasa usługowa: wylicza salda, wyznacza plan przelewów i tekst podsumowania | FR-09, FR-10, FR-12, UC-09, UC-10, UC-12 |
| `NearbyTransport` (realizuje interfejs `SyncTransport`) | transport synchronizacji | odgrywa rolę usługi zewnętrznej (aktor); interfejs pozwala podmienić transport na inny (np. Firebase) | FR-15, UC-14 |

Typy pomocnicze, niewliczane do 8 klas: `SyncTransport` (interfejs), `TripStatus` i `EventType` (typy wyliczeniowe) oraz `Transfer` (typ wartości bez tożsamości, wynik planu rozliczeń).

## 2. Kandydaci odrzuceni

*Tabela 6. Pojęcia odrzucone i powód odrzucenia*

| Kandydat | Powód odrzucenia |
|---|---|
| Organizator | rola (aktor), a nie osobna klasa; w modelu to atrybut `Participant.isOrganizer` |
| Użytkownik | synonim Uczestnika |
| Usługa synchronizacji | aktor zewnętrzny, nie element systemu; w modelu reprezentuje ją interfejs `SyncTransport` |
| Saldo | wartość wyliczana z wydatków, udziałów i spłat, nieprzechowywana; wynik operacji `calculateBalances()` |
| Przelew (z planu) | wartość wynikowa bez własnej tożsamości, zachowana jako typ wartości `Transfer` |
| Dłużnik, wierzyciel | role wynikające ze znaku salda, nie osobne byty |
| Płatnik | rola uczestnika w wydatku, wyrażona relacją `Expense → Participant` | 
| Kwota, data, opis, nazwa, waluta | atrybuty |
| Kod zaproszenia, kod QR | atrybut `Trip.inviteCode` (QR jest tylko jego zapisem graficznym) |
| Lista wydatków | kolekcja `Trip → Expense`, nie osobne pojęcie |
| Podsumowanie | tekst wynikowy operacji `formatSummary()` |
| Znacznik czasu, identyfikator urządzenia | atrybuty `LogEvent` |
| System, aplikacja, dane, informacja | zbyt ogólne |
| Internet, telefon | poza systemem (otoczenie) |