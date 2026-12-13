# Weryfikacja spójności modeli

Zestawienie sprawdza, czy każdy komunikat z diagramów sekwencji ma odpowiednik w operacji z [diagramu klas](02_diagram_klas.md) albo w interfejsie z [diagramu komponentów](05_komponenty.md).

*Tabela 14. Zgodność komunikatów z modelem*

| Diagram | Komunikat | Źródło w modelu | Zgodność |
|---|---|---|---|
| Dodanie wydatku | `addExpense(...)` | interfejs `IWyjazdy` | tak |
| Dodanie wydatku | `loadTrip(tripId)` | interfejs `IRepozytorium` | tak |
| Dodanie wydatku | `isClosed()` | klasa `Trip` | tak |
| Dodanie wydatku | «create» `Expense` | konstruktor klasy `Expense` | tak (konstruktor jest domyślny) |
| Dodanie wydatku | `splitEqually(participantIds)` | klasa `Expense` | tak |
| Dodanie wydatku | «create» `LogEvent` | konstruktor klasy `LogEvent` | tak (konstruktor jest domyślny) |
| Dodanie wydatku | `saveExpense(expense)`, `appendEvent(event)` | interfejs `IRepozytorium` | tak |
| Plan rozliczeń | `getTransferPlan(tripId)`, `getSummary(tripId)` | interfejs `IRozliczenia` | tak |
| Plan rozliczeń | `loadTrip(tripId)` | interfejs `IRepozytorium` | tak |
| Plan rozliczeń | `calculateBalances(trip)`, `planTransfers(balances)`, `formatSummary(trip, transfers)` | klasa `SettlementPlanner` | tak |
| Synchronizacja | `synchronize(tripId)` | interfejs `ISynchronizacja` | tak |
| Synchronizacja | `loadEventsSince(...)`, `appendEvents(...)`, `loadTrip(...)`, `saveTrip(...)` | interfejs `IRepozytorium` | tak |
| Synchronizacja | `send(localEvents)`, `receive()` | interfejs `SyncTransport` w klasie `NearbyTransport` | tak |
| Synchronizacja | `connect(inviteCode)`, `sendPayload(...)`, `receivePayload()` | interfejs `INearby` | tak |
| Synchronizacja | `applyEvents(tripId, remoteEvents)` | interfejs `IWyjazdy` | tak |
| Synchronizacja | `apply(trip)` | klasa `LogEvent` | tak |

## Wnioski

- Wszystkie komunikaty mają odpowiednik w modelu. Nie trzeba było dopisywać operacji do klas.
- Operacje o nazwach `loadTrip`, `saveTrip` itd. należą do interfejsu komponentu „Dane lokalne”, a nie do klas dziedziny, bo zapis jest odpowiedzialnością komponentu danych (klasy dziedziny nie znają bazy).
- Interfejsy `IWyjazdy` i `IRozliczenia` mają operacje wyższego poziomu niż klasy (np. `addExpense` używa `Trip.isClosed()` i `Expense.splitEqually()`). Są realizowane przez klasy usługowe (use cases) w warstwie aplikacji, które nie należą do modelu dziedziny, więc nie ma ich na diagramie klas. Zostaną dodane w implementacji.
- Wszystkie interfejsy zostały użyte w co najmniej jednym diagramie sekwencji, z wyjątkiem `createTrip`, `joinTrip`, `editExpense`, `deleteExpense`, `registerPayment`, `closeTrip`, `getBalances` i `getSyncStatus`. Dotyczą one przypadków użycia, dla których diagramów sekwencji nie rysowano (zob. uzasadnienie w [wyborze scenariuszy](06_sekwencje.md)).
