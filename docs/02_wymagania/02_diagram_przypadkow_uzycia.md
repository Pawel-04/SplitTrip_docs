# Diagram przypadków użycia

![Rysunek 1. Diagram przypadków użycia systemu SplitTrip](diagrams/uc_splittrip.png)

*Rysunek 1. Diagram przypadków użycia systemu SplitTrip (źródło: [uc_splittrip.puml](diagrams/uc_splittrip.puml))*

Rysunek 1 przedstawia 14 przypadków użycia, 3 aktorów oraz relacje między nimi.

## Aktorzy

| Aktor | Rola |
|---|---|
| Uczestnik | osoba biorąca udział w wyjeździe; główny użytkownik aplikacji |
| Organizator | uczestnik z dodatkowymi uprawnieniami (zakłada wyjazd, zaprasza, zamyka); na diagramie jest uogólnieniem relacji Organizator → Uczestnik, więc może wykonywać także wszystkie przypadki użycia Uczestnika |
| Usługa synchronizacji | zewnętrzny system transportowy (Nearby / Firebase), aktor wspierający w UC-14 |

## Przypadki użycia

*Tabela 3. Wykaz przypadków użycia*

| ID | Nazwa | Aktor | Cel aktora |
|---|---|---|---|
| UC-01 | Utwórz wyjazd | Organizator | założyć wyjazd, w którym będzie rozliczana grupa |
| UC-02 | Zaproś uczestników | Organizator | przekazać pozostałym kod lub QR umożliwiający dołączenie |
| UC-03 | Dołącz do wyjazdu | Uczestnik | zostać członkiem wyjazdu |
| UC-04 | Dodaj wydatek | Uczestnik | zapisać, że zapłacił za wspólną rzecz |
| UC-05 | Podziel wydatek nierówno | Uczestnik | rozdzielić koszt niejednakowo między osoby |
| UC-06 | Edytuj wydatek | Uczestnik | poprawić błędnie zapisany wydatek |
| UC-07 | Usuń wydatek | Uczestnik | usunąć wydatek zapisany omyłkowo |
| UC-08 | Przeglądaj wydatki | Uczestnik | sprawdzić, co i kto zapłacił |
| UC-09 | Wyświetl salda | Uczestnik | dowiedzieć się, kto jest na plusie, a kto na minusie |
| UC-10 | Wygeneruj plan rozliczeń | Uczestnik | poznać minimalną listę przelewów rozliczających grupę |
| UC-11 | Zarejestruj spłatę | Uczestnik | odnotować, że oddał lub otrzymał pieniądze |
| UC-12 | Udostępnij podsumowanie | Uczestnik | wysłać grupie wyniki rozliczenia |
| UC-13 | Zamknij wyjazd | Organizator | zakończyć rozliczenia i zablokować zmiany |
| UC-14 | Zsynchronizuj dane | Uczestnik; Usługa synchronizacji (wspierający) | uzyskać u siebie wydatki dodane przez innych i przekazać swoje |

## Relacje

| Relacja | Opis |
|---|---|
| UC-10 «include» UC-09 | wygenerowanie planu zawsze wymaga wyliczenia sald, więc UC-09 jest częścią UC-10 |
| UC-05 «extend» UC-04 | podział nierówny jest opcjonalnym rozszerzeniem dodawania wydatku; strzałka wskazuje przypadek rozszerzany (UC-04) |
| UC-12 «extend» UC-10 | udostępnienie podsumowania jest opcjonalnym rozszerzeniem planu rozliczeń; strzałka wskazuje UC-10 |

## Uwagi do modelu

- Wersja źródłowa: `diagrams/uc_splittrip.puml`; eksport: `java -jar plantuml.jar -tpng diagrams/uc_splittrip.puml`.
