# Diagram pakietów

![Rysunek 3. Diagram pakietów systemu SplitTrip](diagrams/pakiety_splittrip.png)

*Rysunek 3. Diagram pakietów systemu SplitTrip (źródło: [pakiety_splittrip.puml](diagrams/pakiety_splittrip.puml))*

## Pakiety

*Tabela 8. Podział na pakiety*

| Pakiet | Zawartość | Odpowiedzialność |
|---|---|---|
| `domain` | `Trip`, `Participant`, `Expense`, `Share`, `Payment`, `LogEvent`, typy wyliczeniowe | model dziedziny i jego reguły (podział kwoty, zamykanie wyjazdu); bez zależności od Androida |
| `logic` | `SettlementPlanner` (salda, plan rozliczeń, podsumowanie) | algorytmy rozliczeń; testowane jednostkowo (NFR-07) |
| `data` | Room: DAO i repozytoria (klasy w kolejnych etapach) | trwały zapis lokalny, praca offline (FR-14) |
| `sync` | `SyncTransport`, `NearbyTransport` | wymiana zdarzeń z innymi urządzeniami (FR-15) |
| `ui` | ekrany Compose i ViewModel (klasy w kolejnych etapach) | prezentacja i obsługa interakcji użytkownika |

## Zależności

| Od | Do | Powód |
|---|---|---|
| `ui` | `logic`, `sync`, `domain` | ekrany wywołują rozliczenia i synchronizację oraz wyświetlają obiekty domeny |
| `logic` | `domain`, `data` | liczy na obiektach domeny, odczytuje dane przez repozytoria |
| `sync` | `domain`, `data` | przesyła zdarzenia domeny i zapisuje otrzymane |
| `data` | `domain` | zapisuje obiekty domeny |

## Ocena podziału

- **Brak cykli:** graf zależności jest skierowany i acykliczny (`ui → logic/sync → data → domain`); `domain` nie zależy od żadnego pakietu, dlatego `LogEvent` leży w `domain`, a nie w `sync` (inaczej `data` i `sync` zależałyby od siebie nawzajem).
- **Wysoka spójność:** każdy pakiet ma jedną odpowiedzialność.
- **Niskie sprzężenie:** `domain` jest niezależna, a zmiana transportu (np. Firebase) dotyczy tylko `sync`.
- Pakiety `ui` i `data` zawierają klasy, które zostaną opisane w diagramie komponentów (spotkanie 4); nie są częścią 8 klas modelu domenowego.
