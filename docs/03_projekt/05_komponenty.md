# Architektura: komponenty i interfejsy

## 1. Wyodrębnione komponenty

*Tabela 10. Komponenty systemu SplitTrip*

| Komponent | Odpowiedzialność | Interfejsy dostarczane | Interfejsy wymagane | Uzasadnienie podziału |
|---|---|---|---|---|
| Interfejs użytkownika | ekrany aplikacji (telefon i tablet), obsługa dotknięć, wyświetlanie wyników | – | `IWyjazdy`, `IRozliczenia`, `ISynchronizacja` | Oddzielenie ekranów od logiki pozwala utrzymać dwa układy (telefon i tablet, NFR-04, NFR-06) bez zmian w obliczeniach. |
| Rdzeń: wyjazdy i rozliczenia | reguły dziedziny: wyjazdy, uczestnicy, wydatki, podział kwot, spłaty, salda i plan rozliczeń | `IWyjazdy`, `IRozliczenia` | `IRepozytorium` | Rdzeń nie zależy od Androida, więc można go testować jednostkowo bez emulatora (NFR-07, NFR-03). |
| Dane lokalne | trwały zapis wyjazdów, wydatków i dziennika zdarzeń w bazie na urządzeniu | `IRepozytorium` | SQLite (komponent zewnętrzny) | Cały zapis jest lokalny, dlatego aplikacja działa bez internetu (FR-14, NFR-02). Zmiana sposobu zapisu nie dotyka reszty. |
| Synchronizacja | wymiana zdarzeń z innymi urządzeniami i scalanie zmian | `ISynchronizacja` | `IRepozytorium`, `IWyjazdy`, `INearby` | Transport jest wymienny: Nearby można zastąpić Firebase bez zmian w reszcie (FR-15, ryzyko techniczne synchronizacji). |

Komponenty zewnętrzne: **SQLite (Room)**, baza danych w telefonie, oraz **Nearby Connections (Usługi Google Play)**, system zewnętrzny, który jest aktorem wspierającym w UC-14 (`INearby`).

## 2. Interfejsy i ich operacje

*Tabela 11. Interfejsy komponentów*

| Interfejs | Dostarcza | Operacje | Realizacja w klasach modelu |
|---|---|---|---|
| `IWyjazdy` | Rdzeń | `createTrip`, `joinTrip`, `addExpense`, `editExpense`, `deleteExpense`, `registerPayment`, `closeTrip`, `applyEvents` | `Trip.generateInviteCode()`, `Trip.join()`, `Trip.close()`, `Expense.splitEqually()`, `Expense.splitByAmounts()`, `Expense.splitByWeights()`, `Expense.edit()`, `Expense.markDeleted()`, `LogEvent.apply()` |
| `IRozliczenia` | Rdzeń | `getBalances`, `getTransferPlan`, `getSummary` | `SettlementPlanner.calculateBalances()`, `planTransfers()`, `formatSummary()` |
| `IRepozytorium` | Dane lokalne | `loadTrip`, `saveTrip`, `saveExpense`, `appendEvent`, `appendEvents`, `loadEventsSince` | zapis klas `Trip`, `Expense`, `Payment`, `LogEvent` |
| `ISynchronizacja` | Synchronizacja | `synchronize`, `getSyncStatus` | `SyncTransport.send()`, `receive()` (realizacja: `NearbyTransport`) |
| `INearby` | Nearby (zewnętrzny) | `connect`, `sendPayload`, `receivePayload` | używany przez `NearbyTransport` |

## 3. Diagram komponentów

![Rysunek 4. Diagram komponentów systemu SplitTrip](diagrams/komponenty_splittrip.png)

*Rysunek 4. Diagram komponentów systemu SplitTrip (źródło: [komponenty_splittrip.puml](diagrams/komponenty_splittrip.puml))*

## 4. Zależności

Zależności są jednokierunkowe i nie tworzą cykli:

`Interfejs użytkownika → Rdzeń, Synchronizacja` · `Synchronizacja → Rdzeń, Dane lokalne, Nearby` · `Rdzeń → Dane lokalne` · `Dane lokalne → SQLite`

Rdzeń nie zna ani interfejsu użytkownika, ani synchronizacji, dlatego zmiana ekranu lub transportu nie wymaga zmian w regułach rozliczeń.
