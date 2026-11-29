# Karta systemu SplitTrip

## 1. Dane podstawowe

| Pole | Wartość |
|---|---|
| Nazwa systemu | SplitTrip |
| Rodzaj | aplikacja mobilna na Androida (Kotlin), z synchronizacją danych między urządzeniami |
| Autor | Paweł Wołoszyn |
| Zamawiający (założony) | Koło turystyczne studentów, organizujące wyjazdy grupowe po kilkanaście osób |
| Wersja dokumentu | 1.0 |

## 2. Kontekst i problem

Zamawiającym jest koło turystyczne studentów, które kilka razy w roku organizuje wyjazdy grupowe. Podczas wyjazdu różne osoby płacą za wspólne rzeczy (nocleg, paliwo, zakupy, bilety), a rozliczenie robi się dopiero po powrocie, na podstawie notatek i pamięci, co prowadzi do pomyłek i sporów. Istniejące aplikacje do dzielenia wydatków wymagają stałego dostępu do internetu lub konta, a w górach i za granicą zasięgu często brakuje. SplitTrip ma pozwolić każdemu uczestnikowi zapisywać wydatki na bieżąco, także bez zasięgu, a po odzyskaniu łączności (lub po zbliżeniu telefonów) zsynchronizować dane tak, aby wszyscy widzieli to samo. Na końcu system wylicza, kto komu ile oddaje, przy możliwie najmniejszej liczbie przelewów. Z systemu korzystają uczestnicy wyjazdu, a jeden z nich, organizator, zakłada wyjazd i zaprasza resztę.


## 3. Cel i zakres

**Cel:** umożliwić grupie rzetelne, bieżące i bezkonfliktowe rozliczenie wspólnych kosztów wyjazdu bez konieczności stałego dostępu do internetu.

**W zakresie systemu:** zakładanie wyjazdów i zapraszanie uczestników; rejestrowanie, edycja i usuwanie wydatków z podziałem równym lub nierównym; wyliczanie sald i planu rozliczeń; rejestrowanie spłat; praca offline; synchronizacja między urządzeniami; udostępnianie podsumowania w postaci tekstu.

**Poza zakresem:** realizacja przelewów i płatności; zdjęcia paragonów i rozpoznawanie tekstu; przeliczanie walut po kursach rynkowych; wersja na iOS i wersja webowa; księgowość i rozliczenia podatkowe; czat grupowy.

## 4. Interesariusze

| Interesariusz | Rola wobec systemu | Oczekiwania |
|---|---|---|
| Uczestnik wyjazdu | użytkownik końcowy | szybkie dodawanie wydatków, działanie bez zasięgu, czytelne i sprawiedliwe saldo |
| Organizator wyjazdu | użytkownik, zamawiający w imieniu grupy | proste założenie wyjazdu i zaproszenie ludzi, kontrola nad zamknięciem rozliczeń |
| Zarząd koła (zamawiający) | sponsor | brak kosztów licencji, brak reklam, aplikacja dostępna w sklepie Google Play |
| Dostawca synchronizacji (Google: Nearby, Firebase) | system zewnętrzny | zgodność z regulaminem usług i limitami |

## 5. Wstępny model pojęciowy

Klasy kandydujące do diagramu klas (zaktualizowane na spotkaniu 3, zob. [analiza klas](../03_projekt/01_analiza_klas.md)):

1. `Trip` (wyjazd)
2. `Participant` (uczestnik)
3. `Expense` (wydatek)
4. `Share` (udział uczestnika w wydatku)
5. `Payment` (spłata zarejestrowana przez uczestników)
6. `LogEvent` (zdarzenie w dzienniku zmian, podstawa synchronizacji)
7. `SettlementPlanner` (wyliczanie sald i planu rozliczeń)
8. `NearbyTransport` (transport synchronizacji, realizuje interfejs `SyncTransport`)