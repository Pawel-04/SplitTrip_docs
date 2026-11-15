# Scenariusze przypadków użycia

Opisano trzy kluczowe przypadki użycia: UC-04 (dodanie wydatku), UC-10 (plan rozliczeń) i UC-14 (synchronizacja).

---

## UC-04 Dodaj wydatek

| Pole | Treść |
|---|---|
| Aktor główny | Uczestnik |
| Cel | zapisać wydatek zapłacony za grupę, tak aby został uwzględniony w rozliczeniu |
| Powiązane wymagania | FR-04, FR-14, NFR-03, NFR-04 |
| Warunki wstępne | użytkownik należy do otwartego (niezamkniętego) wyjazdu; wyjazd ma co najmniej dwóch uczestników |
| Warunki końcowe (sukces) | wydatek jest zapisany lokalnie, widoczny na liście i uwzględniony w saldach; oczekuje na synchronizację |
| Rozszerzenia | UC-05 Podziel wydatek nierówno |

**Scenariusz główny**

1. Uczestnik wybiera na ekranie wyjazdu „Dodaj wydatek”.
2. System wyświetla formularz z polami: opis, kwota, płatnik (domyślnie bieżący użytkownik), data (domyślnie dziś), lista uczestników podziału (domyślnie wszyscy).
3. Uczestnik wpisuje opis i kwotę oraz, jeśli trzeba, zmienia płatnika lub odznacza osoby, które nie brały udziału.
4. Uczestnik zatwierdza formularz.
5. System sprawdza poprawność danych.
6. System dzieli kwotę równo na wybrane osoby w groszach, a resztę z dzielenia przydziela kolejnym osobom po jednym groszu.
7. System zapisuje wydatek lokalnie i wyświetla go na liście.
8. System przelicza salda.

**Scenariusze alternatywne**

- **3a. Podział nierówny.** Uczestnik wybiera „Podziel nierówno”: wykonywany jest UC-05; po jego zakończeniu scenariusz wraca do kroku 4.
- **5a. Błędne dane** (kwota ≤ 0, brak opisu, brak osób w podziale). System wyświetla komunikat przy błędnym polu i nie zapisuje wydatku; scenariusz wraca do kroku 3.
- **5b. Wyjazd został w międzyczasie zamknięty** (po synchronizacji). System informuje, że wyjazd jest zamknięty, i nie zapisuje wydatku; scenariusz kończy się niepowodzeniem.
- **7a. Brak internetu.** Zapis przebiega tak samo (lokalnie); wydatek otrzymuje status „oczekuje na synchronizację”, a wysłanie następuje w UC-14.
- **4a. Rezygnacja.** Uczestnik wychodzi z formularza; system pyta o odrzucenie wprowadzonych danych i po potwierdzeniu nic nie zapisuje.

---

## UC-10 Wygeneruj plan rozliczeń

| Pole | Treść |
|---|---|
| Aktor główny | Uczestnik |
| Cel | dowiedzieć się, kto komu ma przelać pieniądze, aby wszyscy się rozliczyli, w jak najmniejszej liczbie przelewów |
| Powiązane wymagania | FR-09, FR-10, NFR-01, NFR-03 |
| Warunki wstępne | wyjazd zawiera co najmniej jeden wydatek |
| Warunki końcowe (sukces) | wyświetlona lista przelewów; po ich wykonaniu wszystkie salda wynoszą 0,00 zł |
| Włączane | UC-09 Wyświetl salda (include) |
| Rozszerzenia | UC-12 Udostępnij podsumowanie |

**Scenariusz główny**

1. Uczestnik wybiera na ekranie wyjazdu „Rozliczenie”.
2. System wykonuje UC-09: wyznacza salda wszystkich uczestników.
3. System dzieli uczestników na dłużników (saldo ujemne) i wierzycieli (saldo dodatnie).
4. System wyznacza listę przelewów, w której każdy przelew zmniejsza liczbę osób z niezerowym saldem; liczba przelewów nie przekracza n − 1.
5. System wyświetla listę w formie „X przelewa Y kwotę Z zł”.
6. Uczestnik przegląda listę.

**Scenariusze alternatywne**

- **1a. Brak wydatków.** System wyświetla komunikat „Brak wydatków do rozliczenia” i nie pokazuje planu; scenariusz kończy się.
- **4a. Wszystkie salda są równe zero.** System wyświetla komunikat „Wszyscy są rozliczeni”; scenariusz kończy się sukcesem.
- **4b. Rezerwa na grosze.** Jeżeli suma sald różni się od zera (błąd danych), system przerywa, wyświetla komunikat o niespójności i proponuje synchronizację; scenariusz kończy się niepowodzeniem.
- **6a. Udostępnienie.** Uczestnik wybiera „Udostępnij”; wykonywany jest UC-12, po czym scenariusz się kończy.
- **6b. Uczestnik chce oznaczyć przelew jako wykonany.** Wykonywany jest UC-11 Zarejestruj spłatę, a po jego zakończeniu plan jest przeliczany od kroku 2.

---

## UC-14 Zsynchronizuj dane

| Pole | Treść |
|---|---|
| Aktor główny | Uczestnik |
| Aktor wspierający | Usługa synchronizacji |
| Cel | uzyskać na swoim urządzeniu wszystkie zmiany innych uczestników i przekazać im swoje |
| Powiązane wymagania | FR-15, NFR-02, NFR-05 |
| Warunki wstępne | użytkownik należy do wyjazdu; urządzenie ma połączenie z usługą synchronizacji (internet lub bliskość innego telefonu uczestnika) |
| Warunki końcowe (sukces) | wszystkie zmiany z obu stron są scalone, a salda na urządzeniach uczestników są identyczne |

**Scenariusz główny**

1. Uczestnik wybiera „Synchronizuj” (lub synchronizacja uruchamia się po odzyskaniu łączności).
2. System łączy się z Usługą synchronizacji i uwierzytelnia dostęp do wyjazdu kodem zaproszenia.
3. System wysyła Usłudze synchronizacji lokalne zmiany, których jeszcze nie przekazano.
4. Usługa synchronizacji przekazuje systemowi zmiany wprowadzone przez innych uczestników.
5. System scala zmiany z danymi lokalnymi i przelicza salda.
6. System wyświetla informację „Zsynchronizowano” z godziną ostatniej synchronizacji.

**Scenariusze alternatywne**

- **2a. Brak łączności** (brak internetu lub innego telefonu w pobliżu). System informuje o niepowodzeniu; dane lokalne pozostają bez zmian i oczekują na kolejną próbę; scenariusz kończy się niepowodzeniem.
- **2b. Usługa odmawia dostępu** (nieprawidłowy kod lub brak uprawnień). System informuje o odmowie i nie przekazuje żadnych danych.
- **4a. Brak nowych zmian po stronie innych.** System kończy wymianę po kroku 3 i informuje, że dane są aktualne.
- **5a. Równoczesna edycja tego samego wydatku na dwóch urządzeniach.** System stosuje regułę rozstrzygania konfliktów (późniejsza zmiana wygrywa według znacznika czasu i identyfikatora urządzenia), zachowuje obie zmiany w historii i wyświetla informację o skorygowanym wydatku.
- **5b. Wydatek usunięty na jednym urządzeniu i edytowany na drugim.** System uznaje usunięcie za nadrzędne i informuje użytkownika.
- **3a. Połączenie przerwane w trakcie.** System ponawia wymianę od ostatniego potwierdzonego zdarzenia; zdarzenia przekazane wcześniej nie są duplikowane.
