# Wykaz funkcjonalności i aktorów

## 1. Funkcjonalności pogrupowane w moduły

| ID | Moduł | Funkcjonalność |
|---|---|---|
| F-01 | Wyjazdy | Zakładanie wyjazdu (nazwa, waluta, termin) |
| F-02 | Wyjazdy | Zapraszanie uczestników kodem lub kodem QR |
| F-03 | Wyjazdy | Dołączanie do wyjazdu na podstawie zaproszenia |
| F-04 | Wyjazdy | Zamykanie wyjazdu po zakończeniu rozliczeń |
| F-05 | Wydatki | Dodawanie wydatku (kto zapłacił, ile, za co, kto uczestniczył) |
| F-06 | Wydatki | Podział nierówny (kwotami lub udziałami) |
| F-07 | Wydatki | Edycja i usuwanie wydatku |
| F-08 | Wydatki | Przeglądanie i filtrowanie listy wydatków |
| F-09 | Rozliczenia | Wyliczanie sald uczestników |
| F-10 | Rozliczenia | Wyznaczanie planu rozliczeń o minimalnej liczbie przelewów |
| F-11 | Rozliczenia | Rejestrowanie spłat |
| F-12 | Rozliczenia | Udostępnianie podsumowania rozliczeń jako tekstu |
| F-13 | Synchronizacja | Praca bez internetu (zapis lokalny) |
| F-14 | Synchronizacja | Synchronizacja i scalanie zmian między urządzeniami uczestników |

## 2. Aktorzy

| ID | Aktor | Typ | Opis roli |
|---|---|---|---|
| A-1 | Uczestnik | główny | Osoba biorąca udział w wyjeździe, która dodaje wydatki, przegląda salda i plan rozliczeń oraz rejestruje spłaty. |
| A-2 | Organizator | główny | Uczestnik, który dodatkowo zakłada wyjazd, zaprasza pozostałych i zamyka rozliczenia (specjalizacja Uczestnika). |
| A-3 | Usługa synchronizacji | wspierający (system zewnętrzny) | Zewnętrzna usługa transportowa (Google Nearby Connections lub Firebase), przez którą urządzenia wymieniają zdarzenia zmian. |

## 3. Powiązanie funkcjonalności z aktorami

| Funkcjonalność | A-1 Uczestnik | A-2 Organizator | A-3 Usługa synchronizacji |
|---|---|---|---|
| F-01 Zakładanie wyjazdu | | ● | |
| F-02 Zapraszanie | | ● | |
| F-03 Dołączanie | ● | | |
| F-04 Zamykanie wyjazdu | | ● | |
| F-05 Dodawanie wydatku | ● | | |
| F-06 Podział nierówny | ● | | |
| F-07 Edycja i usuwanie | ● | | |
| F-08 Lista wydatków | ● | | |
| F-09 Salda | ● | | |
| F-10 Plan rozliczeń | ● | | |
| F-11 Rejestrowanie spłat | ● | | |
| F-12 Udostępnianie podsumowania | ● | | |
| F-13 Praca offline | ● | | |
| F-14 Synchronizacja | ● | | ○ |

● – aktor inicjujący, ○ – aktor wspierający. Organizator dziedziczy wszystkie możliwości Uczestnika.
