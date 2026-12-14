# System aukcyjny

## Wprowadzenie

Specyfikacja wymagań funkcjonalnych w ramach informatyzacji procesu sprzedaży produktów w oparciu o mechanizm aukcyjny.

## Procesy biznesowe

---
<a id="bc1"></a>
### BC1: Sprzedaż aukcyjna

**Aktorzy:** [Sprzedający](#ac1), [Kupujący](#ac2)

**Opis:** Proces biznesowy opisujący sprzedaż za pomocą mechanizmu aukcyjnego.

**Scenariusz główny:**
1. [Sprzedający](#ac1) wystawia produkt na aukcję. ([UC1](#uc1))
2. [Kupujący](#ac2) oferuje kwotę za produkt wyższą od aktualnie najwyższej oferty. ([UC2](#uc2), [BR1](#br1), [BR5](#br5))
3. [Kupujący](#ac2) wygrywa aukcję. ([UC3](#uc3), [BR2](#br2))
4. [Kupujący](#ac2) przekazuje należność [Sprzedającemu](#ac1). ([UC4](#uc4), [BR4](#br4))
5. [Sprzedający](#ac1) przekazuje produkt [Kupującemu](#ac2). *(Fizyczne przekazanie produktu odbywa się poza systemem; w systemie rejestrowane jest potwierdzenie wysłania oraz odbioru: [UC5](#uc5), [UC6](#uc6))*

**Scenariusze alternatywne:**

2.A. Oferta [Kupującego](#ac2) została przebita, a [Kupujący](#ac2) pragnie przebić aktualnie najwyższą ofertę. ([UC2](#uc2))
* 2.A.1. Przejdź do kroku 2.

3.A. Czas aukcji upłynął i [Kupujący](#ac2) przegrał aukcję. ([UC3](#uc3), [BR2](#br2))
* 3.A.1. Koniec procesu biznesowego.

---

## Aktorzy

<a id="ac1"></a>
### AC1: Sprzedający

Osoba oferująca towar na aukcji.

<a id="ac2"></a>
### AC2: Kupujący

Osoba chcąca zakupić produkt na aukcji.

<a id="ac3"></a>
### AC3: System płatności

Zewnętrzny system (aktor wspomagający) realizujący i autoryzujący płatności elektroniczne pomiędzy [Kupującym](#ac2) a [Sprzedającym](#ac1).

<a id="ac4"></a>
### AC4: Czas

Aktor czasowy (zegar systemowy) wyzwalający w systemie zdarzenia zależne od upływu czasu, takie jak zakończenie i rozstrzygnięcie aukcji.

---

## Przypadki użycia poziomu użytkownika

### Aktorzy i ich cele

**[Sprzedający](#ac1):**
* [UC1](#uc1): Wystawienie produktu na aukcję
* [UC5](#uc5): Potwierdzenie wysłania produktu
* UC7: Przeglądanie i wyszukiwanie aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC8: Edycja aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC9: Anulowanie aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC10: Przeglądanie historii ofert w aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC12: Przeglądanie historii płatności *(zidentyfikowany na podstawie analizy CRUDL)*
* UC13: Zwrot płatności *(zidentyfikowany na podstawie analizy CRUDL)*
* UC14: Przeglądanie listy i statusu przesyłek *(zidentyfikowany na podstawie analizy CRUDL)*

**[Kupujący](#ac2):**
* [UC2](#uc2): Złożenie oferty w aukcji
* [UC4](#uc4): Opłacenie wygranej aukcji
* [UC6](#uc6): Potwierdzenie otrzymania produktu
* UC7: Przeglądanie i wyszukiwanie aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC10: Przeglądanie historii ofert w aukcji *(zidentyfikowany na podstawie analizy CRUDL)*
* UC11: Wycofanie oferty *(zidentyfikowany na podstawie analizy CRUDL)*
* UC12: Przeglądanie historii płatności *(zidentyfikowany na podstawie analizy CRUDL)*
* UC14: Przeglądanie listy i statusu przesyłek *(zidentyfikowany na podstawie analizy CRUDL)*

**[Czas](#ac4):**
* [UC3](#uc3): Rozstrzygnięcie aukcji

---

<a id="uc1"></a>
### UC1: Wystawienie produktu na aukcję

**Aktorzy:** [Sprzedający](#ac1)

**Scenariusz główny:**
1. [Sprzedający](#ac1) zgłasza do systemu chęć wystawienia produktu na aukcję.
2. System prosi o podanie danych produktu, ceny wywoławczej oraz czasu trwania aukcji.
3. [Sprzedający](#ac1) podaje dane produktu, cenę wywoławczą oraz czas trwania aukcji.
4. System weryfikuje poprawność danych oraz zgodność czasu trwania aukcji z regułą ([BR3](#br3)).
5. System tworzy [Produkt](#bo2) i otwiera [Aukcję](#bo1), a następnie informuje [Sprzedającego](#ac1) o pomyślnym wystawieniu produktu na aukcję.

**Scenariusze alternatywne:**

4.A. Podano niepoprawne, niekompletne dane produktu lub nieprawidłowy czas trwania aukcji ([BR3](#br3)).
* 4.A.1. System informuje [Sprzedającego](#ac1) o błędnie podanych danych.
* 4.A.2. Przejdź do kroku 2.

---

<a id="uc2"></a>
### UC2: Złożenie oferty w aukcji

**Aktorzy:** [Kupujący](#ac2)

**Scenariusz główny:**
1. [Kupujący](#ac2) wybiera aktywną [Aukcję](#bo1) i zgłasza chęć złożenia [Oferty](#bo3).
2. System wyświetla szczegóły [Produktu](#bo2), aktualnie najwyższą kwotę (lub cenę wywoławczą) oraz prosi o podanie proponowanej kwoty.
3. [Kupujący](#ac2) wprowadza proponowaną kwotę oferty i potwierdza jej złożenie.
4. System weryfikuje, czy aukcja jest nadal aktywna, czy [Kupujący](#ac2) nie jest [Sprzedającym](#ac1) ([BR6](#br6)) oraz czy kwota spełnia wymagania minimalne ([BR1](#br1), [BR5](#br5)).
5. System rejestruje [Ofertę](#bo3), aktualizuje bieżącą cenę [Aukcji](#bo1) i informuje [Kupującego](#ac2) o przyjęciu oferty.
6. System powiadamia poprzedniego lidera licytacji (jeśli istniał) o przebiciu jego oferty.

**Scenariusze alternatywne:**

4.A. Zaproponowana kwota jest za niska ([BR1](#br1), [BR5](#br5)).
* 4.A.1. System informuje [Kupującego](#ac2) o minimalnej wymaganej kwocie oferty.
* 4.A.2. Przejdź do kroku 2.

4.B. Aukcja została już zakończona.
* 4.B.1. System informuje [Kupującego](#ac2), że aukcja dobiegła końca i nie można już składać ofert.
* 4.B.2. Koniec przypadku użycia.

4.C. [Kupujący](#ac2) jest jednocześnie [Sprzedającym](#ac1) w wybranej aukcji ([BR6](#br6)).
* 4.C.1. System odrzuca ofertę i informuje o braku możliwości licytowania własnej aukcji.
* 4.C.2. Koniec przypadku użycia.

---

<a id="uc3"></a>
### UC3: Rozstrzygnięcie aukcji

**Aktorzy:** [Czas](#ac4), [Sprzedający](#ac1) *(aktor wspomagający / odbiorca powiadomień)*, [Kupujący](#ac2) *(aktor wspomagający / odbiorca powiadomień)*

**Scenariusz główny:**
1. [Czas](#ac4) sygnalizuje systemowi upłynięcie terminu zakończenia aktywnej [Aukcji](#bo1).
2. System blokuje możliwość składania kolejnych [Ofert](#bo3) i wyłania zwycięzcę zgodnie z regułą ([BR2](#br2)).
3. System zmienia status [Aukcji](#bo1) na zakończoną z wyłonionym zwycięzcą oraz tworzy oczekującą [Płatność](#bo4) na kwotę zwycięskiej oferty.
4. System powiadamia zwycięskiego [Kupującego](#ac2) o wygranej i konieczności opłacenia zakupu ([BR4](#br4)) oraz informuje pozostałych licytujących o przegranej.
5. System powiadamia [Sprzedającego](#ac1) o zakończeniu aukcji i danych zwycięzcy.

**Scenariusze alternatywne:**

2.A. W trakcie trwania aukcji nie złożono żadnej [Oferty](#bo3).
* 2.A.1. System zmienia status [Aukcji](#bo1) na zakończoną bez sprzedaży.
* 2.A.2. System powiadamia [Sprzedającego](#ac1) o zakończeniu aukcji bez złożonych ofert.
* 2.A.3. Koniec przypadku użycia.

---

<a id="uc4"></a>
### UC4: Opłacenie wygranej aukcji

**Aktorzy:** [Kupujący](#ac2), [System płatności](#ac3)

**Scenariusz główny:**
1. [Kupujący](#ac2) wybiera wygraną, nieopłaconą [Aukcję](#bo1) i zgłasza chęć dokonania [Płatności](#bo4).
2. System weryfikuje, czy nie upłynął termin płatności ([BR4](#br4)), wyświetla kwotę należności oraz prosi o podanie danych do wysyłki i metody płatności.
3. [Kupujący](#ac2) podaje dane do wysyłki, wybiera metodę płatności i zleca realizację płatności.
4. System przekazuje żądanie autoryzacji transakcji do [Systemu płatności](#ac3).
5. [System płatności](#ac3) potwierdza poprawne zaksięgowanie środków.
6. System zmienia status [Płatności](#bo4) na opłaconą, tworzy rekord [Przesyłki](#bo5) ze statusem „do wysłania” oraz informuje [Kupującego](#ac2) o potwierdzeniu płatności.
7. System powiadamia [Sprzedającego](#ac1) o otrzymaniu płatności i gotowości produktu do wysyłki.

**Scenariusze alternatywne:**

2.A. Termin na opłacenie wygranej aukcji upłynął ([BR4](#br4)).
* 2.A.1. System informuje [Kupującego](#ac2) o przekroczeniu terminu płatności i anulowaniu transakcji.
* 2.A.2. System oznacza [Płatność](#bo4) jako anulowaną i powiadamia [Sprzedającego](#ac1).
* 2.A.3. Koniec przypadku użycia.

5.A. [System płatności](#ac3) odrzuca transakcję (np. brak środków lub błąd autoryzacji).
* 5.A.1. System informuje [Kupującego](#ac2) o niepowodzeniu płatności i zachowuje jej status jako oczekującej.
* 5.A.2. Przejdź do kroku 2.

---

<a id="uc5"></a>
### UC5: Potwierdzenie wysłania produktu

**Aktorzy:** [Sprzedający](#ac1)

**Scenariusz główny:**
1. [Sprzedający](#ac1) wybiera opłaconą [Aukcję](#bo1) i zgłasza chęć potwierdzenia wysłania [Produktu](#bo2).
2. System weryfikuje, czy powiązana [Płatność](#bo4) ma status opłaconej, a następnie prosi o podanie danych nadania (np. sposobu dostawy i numeru przesyłki).
3. [Sprzedający](#ac1) wprowadza dane nadania i potwierdza wysłanie produktu.
4. System weryfikuje poprawność wprowadzonych danych nadania.
5. System aktualizuje status [Przesyłki](#bo5) na „wysłana”, zapisuje dane nadania i informuje [Sprzedającego](#ac1) o zarejestrowaniu wysyłki.
6. System powiadamia [Kupującego](#ac2) o nadaniu przesyłki wraz z danymi do jej śledzenia.

**Scenariusze alternatywne:**

2.A. [Płatność](#bo4) za aukcję nie została jeszcze opłacona.
* 2.A.1. System informuje [Sprzedającego](#ac1), że nie można potwierdzić wysyłki przed zaksięgowaniem płatności.
* 2.A.2. Koniec przypadku użycia.

4.A. Podano niepoprawne lub niekompletne dane nadania.
* 4.A.1. System informuje [Sprzedającego](#ac1) o błędnych danych nadania.
* 4.A.2. Przejdź do kroku 2.

---

<a id="uc6"></a>
### UC6: Potwierdzenie otrzymania produktu

**Aktorzy:** [Kupujący](#ac2)

**Scenariusz główny:**
1. [Kupujący](#ac2) wybiera wygraną [Aukcję](#bo1) ze statusem [Przesyłki](#bo5) „wysłana” i zgłasza chęć potwierdzenia otrzymania [Produktu](#bo2).
2. System prezentuje dane dotyczące [Przesyłki](#bo5) i prosi o potwierdzenie jej odbioru.
3. [Kupujący](#ac2) potwierdza otrzymanie produktu.
4. System zmienia status [Przesyłki](#bo5) na „dostarczona”, oznacza proces realizacji [Aukcji](#bo1) jako zakończony i informuje [Kupującego](#ac2) o zamknięciu transakcji.
5. System powiadamia [Sprzedającego](#ac1) o potwierdzeniu odbioru produktu przez [Kupującego](#ac2).

**Scenariusze alternatywne:**

3.A. [Kupujący](#ac2) zgłasza problem z przesyłką (brak przesyłki lub produkt niezgodny z opisem).
* 3.A.1. System prosi o opisanie problemu.
* 3.A.2. [Kupujący](#ac2) przekazuje opis zgłoszenia.
* 3.A.3. System zmienia status [Przesyłki](#bo5) na „reklamacja” i powiadamia [Sprzedającego](#ac1) o zgłoszeniu problemu.
* 3.A.4. Koniec przypadku użycia.

---

## Obiekty biznesowe (inaczej obiekty dziedzinowe lub informacyjne)

<a id="bo1"></a>
### BO1: Aukcja

Aukcja jest formą zawierania transakcji kupna-sprzedaży, w której [Sprzedający](#ac1) określa cenę wywoławczą produktu oraz czas trwania aukcji, natomiast [Kupujący](#ac2) mogą składać własne oferty zakupu, każdorazowo proponując kwotę wyższą od aktualnie oferowanej. Aukcja kończy się po upływie określonego czasu. Jeśli złożona została co najmniej jedna oferta zakupu, produkt nabywa ten [Kupujący](#ac2), który zaproponował najwyższą kwotę.

<a id="bo2"></a>
### BO2: Produkt

Fizyczny lub cyfrowy obiekt, który ma zostać sprzedany w ramach aukcji.

<a id="bo3"></a>
### BO3: Oferta

Propozycja zakupu produktu złożona przez [Kupującego](#ac2) w ramach trwającej aukcji, określająca proponowaną kwotę oraz znacznik czasu złożenia.

<a id="bo4"></a>
### BO4: Płatność

Rozliczenie finansowe pomiędzy [Kupującym](#ac2) a [Sprzedającym](#ac1) powiązane z rozstrzygniętą aukcją, przechowujące kwotę należności, termin płatności oraz jej aktualny status (np. oczekująca, opłacona, anulowana, zwrócona).

<a id="bo5"></a>
### BO5: Przesyłka

Informacja o realizacji przekazania produktu od [Sprzedającego](#ac1) do [Kupującego](#ac2), zawierająca adres dostawy, dane nadania (np. numer przesyłki) oraz status dostarczenia.

---

## Reguły biznesowe

<a id="br1"></a>
### BR1: Złożenie oferty

Złożenie oferty w aukcji, w której istnieje już wcześniejsza oferta, wymaga zaproponowania kwoty wyższej niż aktualnie oferowana o minimum 1,00 PLN.

<a id="br2"></a>
### BR2: Rozstrzygnięcie aukcji

Aukcję wygrywa ten z [Kupujących](#ac2), który w momencie jej zakończenia (upłynięcia czasu) złożył najwyższą ofertę.

<a id="br3"></a>
### BR3: Czas trwania aukcji

Czas trwania nowo wystawianej aukcji musi mieścić się w przedziale od 1 dnia do 30 dni od momentu jej utworzenia.

<a id="br4"></a>
### BR4: Termin płatności

Zwycięzca aukcji zobowiązany jest do opłacenia wygranego produktu w terminie 7 dni kalendarzowych od momentu rozstrzygnięcia aukcji.

<a id="br5"></a>
### BR5: Kwota pierwszej oferty

Jeśli w aukcji nie złożono jeszcze żadnej oferty, pierwsza oferta musi być równa co najmniej cenie wywoławczej określonej przez [Sprzedającego](#ac1).

<a id="br6"></a>
### BR6: Zakaz licytowania własnej aukcji

[Sprzedający](#ac1) nie może składać ofert zakupu w aukcji, którą sam wystawił.

---

## Macierz CRUDL

### Analiza początkowa (dla głównych przypadków użycia UC1–UC6)

| Przypadek użycia | Aukcja | Produkt | Oferta | Płatność | Przesyłka |
| --- | :---: | :---: | :---: | :---: | :---: |
| [UC1](#uc1): Wystawienie produktu na aukcję | C | C | | | |
| [UC2](#uc2): Złożenie oferty w aukcji | R, U | R | C, R | | |
| [UC3](#uc3): Rozstrzygnięcie aukcji | R, U | | L, R | C | |
| [UC4](#uc4): Opłacenie wygranej aukcji | R | | | R, U | C |
| [UC5](#uc5): Potwierdzenie wysłania produktu | R | R | | R | R, U |
| [UC6](#uc6): Potwierdzenie otrzymania produktu | R, U | | | | R, U |
| **Podsumowanie (UC1–UC6)** | **C, R, U** | **C, R** | **C, R, L** | **C, R, U** | **C, R, U** |
| **Brakujące operacje** | **D, L** | **U, D, L** | **D (oraz L dla użytkowników)** | **D, L** | **L (ew. D)** |

**Wnioski z analizy kompletności:**
* **Aukcja** i **Produkt**: brak możliwości przeglądania i wyszukiwania listy aukcji (`L`), edycji wystawionej aukcji i danych produktu (`U`) oraz anulowania/usunięcia aukcji (`D`).
* **Oferta**: operacja `L` występuje wyłącznie wewnętrznie podczas rozstrzygania aukcji — brakuje podglądu historii ofert przez użytkowników (`L`) oraz możliwości wycofania złożonej oferty (`D`).
* **Płatność**: brakuje przeglądania historii płatności (`L`) oraz obsługi zwrotu/anulowania płatności (`D`/`U` w przypadku reklamacji lub anulowania aukcji).
* **Przesyłka**: brakuje podglądu listy przesyłek i ich statusów (`L`).

### Rozszerzona macierz CRUDL (po dodaniu brakujących przypadków użycia UC7–UC14)

| Przypadek użycia | Aukcja | Produkt | Oferta | Płatność | Przesyłka |
| --- | :---: | :---: | :---: | :---: | :---: |
| [UC1](#uc1): Wystawienie produktu na aukcję | C | C | | | |
| [UC2](#uc2): Złożenie oferty w aukcji | R, U | R | C, R | | |
| [UC3](#uc3): Rozstrzygnięcie aukcji | R, U | | L, R | C | |
| [UC4](#uc4): Opłacenie wygranej aukcji | R | | | R, U | C |
| [UC5](#uc5): Potwierdzenie wysłania produktu | R | R | | R | R, U |
| [UC6](#uc6): Potwierdzenie otrzymania produktu | R, U | | | | R, U |
| UC7: Przeglądanie i wyszukiwanie aukcji | L, R | L, R | | | |
| UC8: Edycja aukcji | R, U | R, U | | | |
| UC9: Anulowanie aukcji | R, D | R, D | D | | |
| UC10: Przeglądanie historii ofert w aukcji | R | | L, R | | |
| UC11: Wycofanie oferty | R, U | | R, D | | |
| UC12: Przeglądanie historii płatności | R | | | L, R | |
| UC13: Zwrot płatności | R | | | R, U/D | |
| UC14: Przeglądanie listy i statusu przesyłek | R | | | | L, R |
| **Podsumowanie (UC1–UC14)** | **C, R, U, D, L** | **C, R, U, D, L** | **C, R, D, L** *(oferty są niemutowalne — brak U)* | **C, R, U, D, L** | **C, R, U, L** *(przesyłki nie są usuwane, tylko zmieniają status)* |
