# Diagram klas i opis relacji

![Rysunek 2. Diagram klas systemu SplitTrip](diagrams/klasy_splittrip.png)

*Rysunek 2. Diagram klas systemu SplitTrip (źródło: [klasy_splittrip.puml](diagrams/klasy_splittrip.puml))*

Rysunek 2 przedstawia model projektowy: 8 klas, interfejs, dwa typy wyliczeniowe i typ wartości. Kwoty są przechowywane jako liczby całkowite w groszach (`amountCents : Long`), zgodnie z NFR-03. Metody dostępowe (get/set) pominięto.

## Opis relacji (tabela 7)

*Tabela 7. Relacje między klasami*

| Relacja | Rodzaj | Krotności | Uzasadnienie |
|---|---|---|---|
| `Trip` – `Participant` | kompozycja | 1 : 1..* | uczestnik istnieje tylko w ramach wyjazdu (jego tożsamość to nazwa w danym wyjeździe), a wyjazd ma co najmniej jednego uczestnika (organizatora); usunięcie wyjazdu usuwa uczestników |
| `Trip` – `Expense` | kompozycja | 1 : 0..* | wydatek nie istnieje bez wyjazdu; wyjazd może nie mieć żadnych wydatków |
| `Trip` – `Payment` | kompozycja | 1 : 0..* | spłata dotyczy jednego wyjazdu i nie istnieje poza nim |
| `Trip` – `LogEvent` | kompozycja | 1 : 0..* | dziennik zdarzeń jest częścią wyjazdu; zdarzenia nie mają sensu bez wyjazdu |
| `Expense` – `Share` | kompozycja | 1 : 1..* | udział jest częścią wydatku, powstaje i znika razem z nim; wydatek musi mieć co najmniej jeden udział, a suma udziałów równa się kwocie wydatku |
| `Share` → `Participant` | asocjacja skierowana | 0..* : 1 | udział obciąża dokładnie jednego uczestnika; uczestnik może mieć wiele udziałów |
| `Expense` → `Participant` (zapłacił) | asocjacja skierowana | 0..* : 1 | wydatek ma dokładnie jednego płatnika; uczestnik może zapłacić za wiele wydatków; uczestnik istnieje niezależnie od wydatku (dlatego asocjacja, a nie kompozycja) |
| `Payment` → `Participant` (płacący) | asocjacja skierowana | 0..* : 1 | spłata ma jednego płacącego |
| `Payment` → `Participant` (odbiorca) | asocjacja skierowana | 0..* : 1 | spłata ma jednego odbiorcę |
| `SettlementPlanner` ⇢ `Trip` | zależność «use» | – | planista tylko czyta dane wyjazdu (bez trwałego powiązania), dlatego zależność, a nie asocjacja |
| `SettlementPlanner` ⇢ `Transfer` | zależność «create» | – | planista tworzy obiekty wynikowe, ale ich nie przechowuje |
| `NearbyTransport` ⇢▷ `SyncTransport` | realizacja interfejsu | – | konkretny transport spełnia kontrakt `send/receive`; dzięki temu można dodać `FirestoreTransport` bez zmian w reszcie systemu (bez zmian w `LogEvent` i logice) |

### Dlaczego kompozycja, a nie agregacja

Kryterium: *czy część istnieje bez całości*. Uczestnik, wydatek, spłata, zdarzenie i udział mają sens tylko w obrębie jednego wyjazdu (lub wydatku), więc użyto kompozycji. Agregacja (pusty romb) nie została użyta, bo w modelu nie ma części, która żyłaby niezależnie od całości. Relacje `Expense → Participant` to zwykłe asocjacje, ponieważ uczestnik nie należy do wydatku.

### Dlaczego realizacja interfejsu, a nie dziedziczenie

`NearbyTransport` nie jest *rodzajem* czegoś, co ma wspólny kod: to wymienna implementacja zachowania (`SyncTransport`). Dziedziczenie użyte tylko do współdzielenia kodu byłoby błędem projektowym.
