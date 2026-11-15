# Wymagania SplitTrip

Wymagania wynikają z wykazu funkcjonalności ([F-01…F-14](../01_opis_systemu/02_funkcjonalnosci_i_aktorzy.md)). Priorytety wg MoSCoW. Wymagania opisują *co* system ma robić lub *jaki* ma być, bez narzucania rozwiązań technicznych.

## 1. Wymagania funkcjonalne

*Tabela 1. Wymagania funkcjonalne*

| ID | Typ | Opis | Priorytet | Aktor / źródło | Kryterium akceptacji |
|---|---|---|---|---|---|
| FR-01 | FR | System umożliwia założenie wyjazdu z nazwą, walutą i terminem. | Must | Organizator | Po zapisaniu wyjazd widnieje na liście wyjazdów użytkownika, a użytkownik jest jego organizatorem. Zapis bez nazwy jest odrzucany z komunikatem. |
| FR-02 | FR | System generuje zaproszenie do wyjazdu w postaci kodu i kodu QR. | Must | Organizator | Dla każdego wyjazdu dostępny jest unikalny kod zaproszenia i kod QR, który po zeskanowaniu zawiera ten sam kod. |
| FR-03 | FR | System umożliwia dołączenie do wyjazdu po wprowadzeniu lub zeskanowaniu kodu i podaniu nazwy wyświetlanej. | Must | Uczestnik | Po podaniu poprawnego kodu użytkownik pojawia się na liście uczestników wyjazdu. Niepoprawny kod daje komunikat błędu i nie zmienia danych. |
| FR-04 | FR | System umożliwia dodanie wydatku z płatnikiem, kwotą, opisem, datą i listą uczestników podziału; domyślnie dzieli kwotę równo. | Must | Uczestnik | Wydatek 100,00 zł dla 3 osób daje udziały 33,34 / 33,33 / 33,33 zł (suma = 100,00 zł). Wydatek bez płatnika lub z kwotą ≤ 0 nie zostaje zapisany. |
| FR-05 | FR | System umożliwia podział nierówny wydatku kwotami lub udziałami. | Should | Uczestnik | Przy podziale kwotami system nie pozwala zapisać wydatku, gdy suma udziałów różni się od kwoty wydatku. Przy podziale udziałami (np. 2:1:1) kwoty są wyliczone automatycznie. |
| FR-06 | FR | System umożliwia edycję zapisanego wydatku. | Must | Uczestnik | Po zmianie kwoty wydatku salda i plan rozliczeń są przeliczone zgodnie z nową wartością. |
| FR-07 | FR | System umożliwia usunięcie wydatku. | Must | Uczestnik | Usunięty wydatek znika z listy i nie wpływa na salda; po synchronizacji znika na wszystkich urządzeniach. |
| FR-08 | FR | System wyświetla listę wydatków wyjazdu z możliwością filtrowania po płatniku i uczestniku. | Should | Uczestnik | Po wybraniu filtru płatnika lista zawiera wyłącznie wydatki zapłacone przez tę osobę. |
| FR-09 | FR | System wyznacza saldo każdego uczestnika (suma zapłaconych kwot minus suma udziałów, z uwzględnieniem spłat). | Must | Uczestnik | Suma sald wszystkich uczestników wynosi dokładnie 0,00 zł. Dane testowe: A płaci 90 zł za A, B, C → A: +60, B: −30, C: −30. |
| FR-10 | FR | System wyznacza plan rozliczeń, czyli listę przelewów rozliczających wszystkie salda. | Must | Uczestnik | Po wykonaniu wszystkich przelewów z planu wszystkie salda wynoszą 0,00 zł, a liczba przelewów nie przekracza n − 1 dla n uczestników z niezerowym saldem. |
| FR-11 | FR | System umożliwia zarejestrowanie spłaty między dwoma uczestnikami. | Must | Uczestnik | Po zarejestrowaniu spłaty 30 zł przez B dla A saldo B rośnie o 30 zł, a saldo A maleje o 30 zł; plan rozliczeń jest przeliczony. |
| FR-12 | FR | System umożliwia udostępnienie podsumowania rozliczeń jako tekstu do wysłania innymi aplikacjami. | Could | Uczestnik | Po wybraniu „Udostępnij” otwiera się systemowe okno udostępniania z tekstem zawierającym nazwę wyjazdu i listę przelewów. |
| FR-13 | FR | System umożliwia organizatorowi zamknięcie wyjazdu, po czym dane są dostępne tylko do odczytu. | Should | Organizator | Po zamknięciu wyjazdu próba dodania, edycji lub usunięcia wydatku jest zablokowana; wyjazd może zamknąć tylko organizator. |
| FR-14 | FR | System umożliwia wykonanie operacji FR-04…FR-11 bez dostępu do internetu. | Must | Uczestnik | Przy wyłączonej transmisji danych i Wi-Fi wydatek zostaje zapisany i widoczny po ponownym uruchomieniu aplikacji. |
| FR-15 | FR | System synchronizuje zmiany wprowadzone na różnych urządzeniach uczestników tego samego wyjazdu. | Must | Uczestnik, Usługa synchronizacji | Dwa urządzenia, które dodały po jednym wydatku offline, po synchronizacji pokazują oba wydatki i identyczne salda. |

## 2. Wymagania niefunkcjonalne

*Tabela 2. Wymagania niefunkcjonalne wg kategorii jakości ISO/IEC 25010*

| ID | Typ | Kategoria ISO/IEC 25010 | Opis | Priorytet | Źródło | Kryterium akceptacji |
|---|---|---|---|---|---|---|
| NFR-01 | NFR | Efektywność wydajnościowa | Wyznaczenie planu rozliczeń jest szybkie nawet dla dużej grupy. | Should | Uczestnik | Dla 20 uczestników i 500 wydatków plan jest wyliczony w czasie poniżej 1 s na urządzeniu z Androidem 10 i 4 GB RAM (pomiar średni z 10 uruchomień). |
| NFR-02 | NFR | Niezawodność | Zapisane dane nie giną, a urządzenia dochodzą do tego samego stanu. | Must | Uczestnik | Po wymuszonym zamknięciu aplikacji tuż po zapisaniu wydatku wydatek jest dostępny po ponownym uruchomieniu. Po synchronizacji dowolnej kolejności zdarzeń wszystkie urządzenia mają identyczne salda. |
| NFR-03 | NFR | Poprawność funkcjonalna | Obliczenia finansowe są dokładne. | Must | Uczestnik | Kwoty są liczbami całkowitymi (grosze), suma udziałów równa się kwocie wydatku w 100% przypadków, a suma sald wynosi 0 w testach z min. 1000 losowych zestawów danych. |
| NFR-04 | NFR | Użyteczność | Dodawanie wydatku jest proste dla nowego użytkownika. | Should | Uczestnik | Nowy użytkownik dodaje wydatek w nie więcej niż 4 krokach i do 30 sekund (test z min. 5 osobami); interfejs jest w języku polskim. |
| NFR-05 | NFR | Bezpieczeństwo | Dane wyjazdu widzą tylko jego uczestnicy, a aplikacja zbiera minimum danych. | Must | Zarząd koła, RODO | Dane wyjazdu nie są dostępne osobie bez kodu zaproszenia; transmisja między urządzeniami jest szyfrowana; aplikacja nie zawiera reklam ani modułów śledzących; dostępna jest polityka prywatności. |
| NFR-06 | NFR | Kompatybilność | Aplikacja działa na typowych telefonach z Androidem. | Must | Uczestnik, Google Play | Aplikacja instaluje się i działa na Androidzie 7.0 (API 24) i nowszym, na ekranach od 5″, bez błędów krytycznych w testach na min. 2 urządzeniach i 1 emulatorze. |
| NFR-07 | NFR | Łatwość modyfikacji (utrzymywalność) | Logika rozliczeń jest przetestowana automatycznie. | Should | Autor, prowadzący | Testy jednostkowe pokrywają min. 80% linii kodu modułu obliczeń (salda, plan rozliczeń) i wszystkie przechodzą w CI. |
