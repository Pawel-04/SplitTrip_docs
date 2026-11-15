# RFP – Zapytanie ofertowe (szkic)

**Przedmiot zamówienia:** wykonanie i opublikowanie w Google Play aplikacji mobilnej SplitTrip

**Zamawiający (założony):** Koło turystyczne studentów
**Wersja:** szkic 0.1, 15.11.2026

## 1. Streszczenie

Zamawiający poszukuje wykonawcy, który zaprojektuje, wykona, przetestuje i opublikuje w sklepie Google Play aplikację SplitTrip na Androida. Aplikacja umożliwia grupie uczestników wyjazdu zapisywanie wspólnych wydatków (także bez internetu), synchronizowanie ich między urządzeniami oraz wyliczenie planu rozliczeń z minimalną liczbą przelewów. Oferta ma zawierać proponowane rozwiązanie techniczne, harmonogram i cenę.

## 2. Zakres zamówienia

### 2.1 W zakresie

- Zakładanie wyjazdów, zapraszanie i dołączanie uczestników.
- Dodawanie, edycja i usuwanie wydatków z podziałem równym i nierównym.
- Wyliczanie sald i planu rozliczeń; rejestracja spłat; udostępnianie podsumowania jako tekstu.
- Praca bez internetu i synchronizacja między urządzeniami.
- Testy jednostkowe logiki rozliczeń, dokumentacja techniczna, polityka prywatności.
- Przygotowanie i przeprowadzenie publikacji w Google Play (testy zamknięte, opis sklepu, formularz bezpieczeństwa danych).

### 2.2 Poza zakresem

- Realizacja płatności i przelewów w aplikacji.
- Zdjęcia paragonów i rozpoznawanie tekstu.
- Aktualne kursy walut i automatyczne przeliczanie.
- Wersje na iOS i wersja webowa.
- Konta użytkowników z hasłem, czat, reklamy.

## 3. Wstępne wymagania

| Nr | Wymaganie |
|---|---|
| R-01 | System umożliwia założenie wyjazdu i zaproszenie uczestników kodem lub kodem QR. |
| R-02 | System umożliwia dodanie wydatku z określeniem płatnika, kwoty, opisu i uczestników podziału. |
| R-03 | System obsługuje podział nierówny (kwoty lub udziały) z kontrolą, że suma udziałów równa się kwocie wydatku. |
| R-04 | System umożliwia edycję i usunięcie wydatku przez uczestnika wyjazdu. |
| R-05 | System wylicza salda wszystkich uczestników, a ich suma wynosi zero. |
| R-06 | System wyznacza plan rozliczeń zawierający nie więcej niż n − 1 przelewów dla n uczestników. |
| R-07 | Wszystkie operacje na wydatkach działają bez dostępu do internetu. |
| R-08 | System synchronizuje dane między urządzeniami, a po synchronizacji wszystkie urządzenia pokazują te same salda. |
| R-09 | Kwoty są przechowywane jako liczby całkowite w groszach, bez błędów zaokrągleń. |
| R-10 | Aplikacja działa na Androidzie 7.0 (API 24) i nowszym. |
| R-11 | Aplikacja nie zawiera reklam ani modułów śledzących i przetwarza minimum danych osobowych. |
| R-12 | Plan rozliczeń dla 20 uczestników i 500 wydatków jest wyliczany w czasie poniżej 1 sekundy. |

## 4. Ograniczenia

- **Technologiczne:** natywna aplikacja na Androida w Kotlinie, lokalna baza danych na urządzeniu, architektura offline-first.
- **Prawne:** zgodność z RODO i polityką Google Play; wymagana polityka prywatności.
- **Organizacyjne:** wymagane testy zamknięte przed publikacją (wg aktualnych zasad Google Play dla nowych kont deweloperskich, do weryfikacji).
- **Kosztowe:** budżet zamawiającego wynosi do 5 000 PLN brutto (założenie); koszty infrastruktury do 50 PLN miesięcznie.
- **Dane:** brak przetwarzania danych wrażliwych; dane wyjazdu mogą widzieć tylko jego uczestnicy.

## 5. Harmonogram

| Kamień milowy | Zawartość | Termin |
|---|---|---|
| M1 | Podpisanie umowy, warsztat wymagań, zatwierdzenie specyfikacji | 30.12.2026 |
| M2 | Działający rdzeń offline: wyjazdy, wydatki, salda, plan rozliczeń, testy jednostkowe | 15.01.2027 |
| M3 | Synchronizacja między urządzeniami i testy scenariuszy wielourządzeniowych | 15.02.2027 |
| M4 | Wersja do testów zamkniętych w Google Play | 15.03.2027 |
| M5 | Publikacja w Google Play, przekazanie dokumentacji | 15.04.2027 |

## 6. Kryteria oceny ofert

| Kryterium | Waga |
|---|---|
| Zgodność proponowanego rozwiązania z wymaganiami (zakres i jakość) | 30% |
| Jakość rozwiązania synchronizacji i pracy offline | 20% |
| Cena (koszt wykonania i roczne utrzymanie) | 20% |
| Termin realizacji | 10% |
| Doświadczenie i referencje (Android, Google Play) | 10% |
| Wsparcie i gwarancja | 10% |
| **Razem** | **100%** |

## 7. Wymagana zawartość oferty

Opis rozwiązania technicznego (w tym wybór technologii synchronizacji), harmonogram, wycena z podziałem na etapy, referencje, warunki gwarancji, zespół realizujący.

## 8. Warunki formalne

Termin składania ofert: 15.12.2026. Oferty oceniane wg kryteriów z punktu 6. Zamawiający zastrzega sobie prawo do unieważnienia postępowania bez podania przyczyny.
