# Diagramy sekwencji

## 1. Wybór scenariuszy

*Tabela 13. Wybrane scenariusze do analizy*

| Scenariusz | Przypadek użycia | Funkcjonalność | Uzasadnienie wyboru |
|---|---|---|---|
| Dodanie wydatku | UC-04 | F-05 | Znaczenie dla użytkownika: to najczęstsza operacja w aplikacji i źródło wszystkich danych. Złożoność: podział kwoty na udziały w groszach (NFR-03). |
| Plan rozliczeń | UC-10 (z UC-09 i UC-12) | F-10, F-09, F-12 | Główna wartość aplikacji i najbardziej złożona logika; ma ścieżki alternatywne (brak długów) i opcjonalne udostępnienie. |
| Synchronizacja danych | UC-14 | F-14 | Największe ryzyko techniczne: dwa urządzenia, system zewnętrzny, przerwana łączność. Przebieg jest nieoczywisty i wymaga dokładnego opisu. |

Pozostałe przypadki użycia (np. UC-01 Utwórz wyjazd, UC-13 Zamknij wyjazd) mają trywialny przebieg, więc nie rysowano ich diagramów.

Uczestnikami są aktor oraz komponenty z [diagramu komponentów](05_komponenty.md). Tam, gdzie komunikat dotyczy konkretnej operacji modelu dziedziny, uczestnikiem jest klasa z [diagramu klas](02_diagram_klas.md).

## 2. Dodanie wydatku, scenariusz główny (UC-04)

![Rysunek 5. Diagram sekwencji: dodanie wydatku](diagrams/sekwencja_dodaj_wydatek.png)

*Rysunek 5. Diagram sekwencji: dodanie wydatku (źródło: [sekwencja_dodaj_wydatek.puml](diagrams/sekwencja_dodaj_wydatek.puml))*

Przebieg odpowiada krokom 4–8 scenariusza głównego z [opisu scenariuszy](../02_wymagania/03_scenariusze.md). Rdzeń wczytuje wyjazd, sprawdza, że nie jest zamknięty, tworzy wydatek, dzieli go równo na udziały (reszta z dzielenia w groszach trafia do kolejnych osób), zapisuje wydatek i zdarzenie w dzienniku i zwraca wynik. Zapis zdarzenia (`LogEvent`) jest podstawą późniejszej synchronizacji.

## 3. Plan rozliczeń z wariantami (UC-10)

![Rysunek 6. Diagram sekwencji: plan rozliczeń](diagrams/sekwencja_plan_rozliczen.png)

*Rysunek 6. Diagram sekwencji: plan rozliczeń (źródło: [sekwencja_plan_rozliczen.puml](diagrams/sekwencja_plan_rozliczen.puml))*

Diagram zawiera dwa fragmenty złożone:
- **alt** rozróżnia przypadek bez długów (brak wydatków lub wszystkie salda równe zero, scenariusze alternatywne 1a i 4a) od przypadku z saldami niezerowymi;
- **opt** pokazuje krok opcjonalny: udostępnienie podsumowania (UC-12, rozszerzenie UC-10).

Wyliczenie sald jest realizowane przez UC-09 włączany do UC-10 (relacja «include»).

## 4. Synchronizacja z wariantem błędu (UC-14)

![Rysunek 7. Diagram sekwencji: synchronizacja](diagrams/sekwencja_synchronizacja.png)

*Rysunek 7. Diagram sekwencji: synchronizacja (źródło: [sekwencja_synchronizacja.puml](diagrams/sekwencja_synchronizacja.puml))*

Diagram zawiera:
- **alt**, który odróżnia udane nawiązanie połączenia od braku łączności lub odmowy dostępu (scenariusze alternatywne 2a i 2b); w drugim przypadku dane lokalne pozostają bez zmian;
- **loop**, który stosuje każde nowe zdarzenie do danych lokalnych (`LogEvent.apply`), czyli scala zmiany z innych urządzeń.

Uczestnikiem zewnętrznym jest Usługa Nearby, czyli aktor wspierający z UC-14. Reguła rozstrzygania konfliktów (późniejsza zmiana wygrywa) jest ukryta w operacji `apply`, aby diagram nie zamieniał się w algorytm.
