# 💻 Projekt: Systemy Operacyjne (2026/2027)
## Temat 6 – Serwis komputerów

| Pole | Informacja |
| :--- | :--- |
| **Autor** | Dawid Szewczyk |
| **Nr albumu** | 158239 |
| **Grupa laboratoryjna** | 5 |
| **Repozytorium GitHub** | [InDaviX/Projekt-z-Systemow-Operacyjnych](https://github.com/InDaviX/Projekt-z-Systemow-Operacyjnych) |

---

## 1. Opis zadania i założenia

Projekt to symulacja serwisu komputerowego w Krakowie, czynnego w godzinach od $T_p$ do $T_k$. Program powstanie w języku C/C++ z myślą o kompilacji i uruchomieniu na serwerze `torus.uck.pk.edu.pl`. Całość ma działać wieloprocesowo (osobne programy odpalane przez `fork()` i `exec()`), bez scentralizowanego sterowania i bez aktywnego czekania (*busy waiting*).

### 1.1. Obsługiwane marki i stanowiska naprawcze

Serwis obsługuje tylko komputery marek **A, E, I, O, U** oraz warunkowo **Y** (spośród wszystkich 26 marek A–Z — pozostałe są odsyłane).

> [!IMPORTANT]
> Komputery marki **Y** można przyjąć do naprawy tylko wtedy, gdy w kolejce nie czeka aktualnie żaden komputer marki **U**.

| Stanowisko | Obsługiwane marki | Uwagi |
| :---: | :---: | :--- |
| **Stanowisko 1** | `A`, `E` | Naprawa przez technika IT |
| **Stanowisko 2** | `I` | Naprawa przez technika IT |
| **Stanowisko 3** | `O` | Naprawa przez technika IT |
| **Stanowisko 4** | `U`, `Y` | Marka `Y` tylko przy braku `U` w kolejce |

---

### 1.2. Zasady obsługi klientów

* **Pojawianie się klientów:** klienci z komputerami (losowa marka A–Z) przychodzą o losowych porach — również poza godzinami otwarcia serwisu.
* **Czekanie przed otwarciem:** jeśli ktoś przyjdzie przed godziną $T_p$, może zostać w kolejce tylko wtedy, gdy do otwarcia zostało mniej niż $T_1$ **albo** zgłasza jedną z **3 usterek krytycznych**:
  1. Brak zasilania / zwarcie na płycie głównej.
  2. Awaria dysku systemowego z pilnym odzyskiwaniem danych.
  3. Krytyczne przegrzewanie procesora (uszkodzone chłodzenie uniemożliwiające start systemu).
* **Limit roboczogodzin:** na dany dzień jest ustalona pula roboczogodzin dla stanowisk 1–4. Jak się skończy, nowe komputery nie są już przyjmowane.
* **Wycena i cennik:** pracownik serwisu ocenia szacowany czas naprawy (zależny od marki i zakresu) oraz koszt na podstawie cennika (min. **20 usług**, np. diagnostyka, wymiana matrycy, dysku, baterii, klawiatury, RAM-u, czyszczenie chłodzenia, naprawa gniazda zasilania, reinstalacja systemu, odzyskiwanie danych itd.).
* **Rezygnacja:** ok. **5%** klientów nie akceptuje wyceny albo czasu naprawy i wychodzi.
* **Dodatkowe usterki:** w ok. **20%** przypadków technik IT znajduje w trakcie diagnostyki kolejne usterki. Przekazuje to pracownikowi serwisu, a ten dopytuje klienta, czy dopisujemy to do naprawy. Ok. **25%** klientów odmawia. Zgoda może (ale nie musi) wydłużyć czas naprawy.
* **Odbiór i płatność:** po naprawie technik IT oddaje formularz z wykonanymi pracami do pracownika serwisu. Ten wylicza ostateczną kwotę i informuje klienta. Klient płaci w kasie, odbiera sprzęt od pracownika i wychodzi.

---

### 1.3. Stanowiska obsługi klientów

* W serwisie są **2 stanowiska obsługi** — zawsze działa co najmniej jedno.
* Klienci ustawiają się tam, gdzie jest krótsza kolejka.
* 🟢 **Otwarcie 2. stanowiska:** gdy w kolejce stoi więcej niż $K_1$ osób ($K_1 \ge 4$).
* 🔴 **Zamknięcie 2. stanowiska:** gdy łączna liczba klientów w kolejkach spadnie do $\le 4$. Zamyka się stanowisko z krótszą kolejką, ale najpierw musi obsłużyć osoby, które już przy nim stoją.

---

### 1.4. Polecenia kierownika (sygnały)

| Sygnał | Odbiorca | Działanie |
| :---: | :---: | :--- |
| 🟡 **Sygnał 1** | Wybrany technik IT | Zamyka wskazane stanowisko. Jeśli trwa naprawa, technik kończy obecny komputer i dopiero zamyka stanowisko. Czekające zlecenia trafiają na inne stanowisko (jeśli jest taka możliwość). |
| 🔵 **Sygnał 2** | Wybrany technik IT | Przyspiesza czas naprawy na stanowisku o **50%**. Działa tylko w trybie normalnym — kolejne wysłanie jest ignorowane. |
| 🟢 **Sygnał 3** | Wybrany technik IT | Przywraca normalny czas naprawy. Działa tylko wtedy, gdy proces wcześniej dostał Sygnał 2. |
| 🔴 **Sygnał 4** | Cały serwis *(pożar)* | Natychmiastowe zamknięcie serwisu — technicy, obsługa, kasa i klienci przerywają wszystko i wychodzą. |

---

## 2. Planowana struktura programu i mechanizmy systemowe

* **Procesy:** osobne programy uruchamiane przez `fork()` i `exec()`:
  `kierownik`, `pracownik_serwisu`, `technik_it`, `kasjer`, `klient` (z odbieraniem procesów potomnych przez `wait()` / `waitpid()`, żeby nie zostawiać procesów zombie).
* **Sygnały:** `sigaction()` i `kill()` do obsługi 4 poleceń kierownika.
* **Komunikacja i synchronizacja (planowane mechanizmy IPC):**
  * **Pamięć dzielona** – wspólny stan serwisu (liczba osób w kolejkach, otwarte stanowiska, pozostałe roboczogodziny, liczba komputerów marki U w kolejce).
  * **Kolejki komunikatów** – wymiana zgłoszeń, wycen, pytań o dodatkowe usterki, formularzy po naprawie i potwierdzeń z kasy.
  * **Semafory** – synchronizacja dostępu do współdzielonych danych i stanowisk bez *busy waiting*.
* **Wymagania techniczne:**
  * sprawdzanie błędów funkcji systemowych przez `perror()` i `errno`,
  * walidacja danych podawanych przez użytkownika (np. limit procesów),
  * minimalne prawa dostępu do tworzonych struktur IPC i ich usuwanie przy zamykaniu programu,
  * zapis logów z przebiegu symulacji do pliku tekstowego.

---

## 3. Planowane testy

Testy nie dotyczą sprawdzania poprawności wpisywanych danych przez użytkownika, tylko działania komunikacji między procesami, synchronizacji, sygnałów oraz zachowania programu pod dużym obciążeniem (czy nic się nie blokuje, nie zakleszcza i nie zostawia śmieci w systemie).

---

### 🧪 Test 1: Przeciążenie kolejki i otwieranie/zamykanie 2. stanowiska obsługi
* **Cel:** sprawdzenie, czy komunikacja i synchronizacja wytrzymują nagły napływ dużej liczby procesów klientów oraz czy 2. stanowisko poprawnie się otwiera i zamyka.
* **Jak testujemy:** uruchamiamy naraz dużą falę klientów (np. 100–200 procesów w krótkim czasie), żeby przekroczyć próg $K_1 \ge 4$, a potem zatrzymujemy generowanie nowych, aż kolejka zejdzie do $\le 4$.
* **Oczekiwany wynik:** drugie stanowisko otwiera się od razu po przekroczeniu $K_1$, a po spadku do $\le 4$ zamyka się to z krótszą kolejką (dopiero po obsłużeniu stojących już przy nim klientów). Nic się nie wiesza, nie gubią się komunikaty i nie przekraczamy limitu procesów.

---

### 🧪 Test 2: Kolejka dla marek `U` i `Y` na stanowisku 4
* **Cel:** sprawdzenie synchronizacji na stanowisku 4 oraz poprawnego odrzucania nieobsługiwanych marek.
* **Jak testujemy:** puszczamy jednocześnie kilkudziesięciu klientów z markami `U`, `Y` oraz nieobsługiwanymi (np. `B`, `Z`). Część klientów z `Y` pojawia się, gdy `U` stoją jeszcze w kolejce, a część dopiero po ich obsłużeniu.
* **Oczekiwany wynik:** marki spoza `{A, E, I, O, U, Y}` są od razu odsyłane. Żaden komputer `Y` nie wchodzi na stanowisko 4, dopóki w kolejce jest jakikolwiek `U`. Po obsłużeniu `U` komputery `Y` normalnie przechodzą do naprawy, a procesy nie marnują CPU na *busy waiting*.

---

### 🧪 Test 3: Dodatkowe usterki pod dużym obciążeniem (brak zakleszczenia)
* **Cel:** sprawdzenie, czy dwukierunkowa komunikacja `Technik IT <-> Pracownik serwisu <-> Klient` nie powoduje zakleszczenia (*deadlock*) przy pełnym obłożeniu serwisu.
* **Jak testujemy:** na czas testu podnosimy szansę na wykrycie dodatkowej usterki (np. do 100%) przy zajętych wszystkich 4 stanowiskach i stałym napływie nowych klientów.
* **Oczekiwany wynik:** pytania o dodatkowe naprawy trafiają do właściwych klientów (po PID), odpowiedzi wracają do techników, a obsługa nowych osób nie zostaje zablokowana.

---

### 🧪 Test 4: Sygnały kierownika (`Sygnał 1`, `2`, `3`) i błędna kolejność
* **Cel:** sprawdzenie obsługi sygnałów przez `sigaction()` i pilnowania aktualnego stanu stanowiska.
* **Jak testujemy:**
  1. Wysyłamy `Sygnał 3` (powrót do normy) do technika pracującego normalnie.
  2. Wysyłamy dwa razy pod rząd `Sygnał 2` (przyspieszenie o 50%) do tego samego technika.
  3. Wysyłamy `Sygnał 3` po przyspieszeniu.
  4. Wysyłamy `Sygnał 1` (zamknięcie stanowiska) w trakcie trwającej naprawy, gdy w kolejce czekają kolejne komputery.
* **Oczekiwany wynik:** krok 1 i drugie przyspieszenie w kroku 2 są ignorowane; krok 3 przywraca zwykły czas; w kroku 4 technik kończy bieżący komputer i dopiero zamyka stanowisko.

---

### 🧪 Test 5: Pożar (`Sygnał 4`) i sprzątanie zasobów systemu
* **Cel:** sprawdzenie natychmiastowego zakończenia całej symulacji oraz tego, czy po programie nie zostają procesy zombie ani nieusunięte struktury IPC.
* **Jak testujemy:** w momencie pełnego ruchu (wszystkie stanowiska zajęte, kolejki pełne) kierownik wysyła `Sygnał 4`. Po zamknięciu programu sprawdzamy system poleceniami `ps` i `ipcs`.
* **Oczekiwany wynik:** wszystkie procesy natychmiast przerywają pracę i się kończą. W `ps` nie ma żadnych procesów zombie, a `ipcs` pokazuje, że wszystkie kolejki, semafory i pamięć dzielona zostały usunięte.

---

### 🧪 Test 6: Limit roboczogodzin i kolejka przed otwarciem ($T_p$)
* **Cel:** sprawdzenie synchronizacji wspólnego licznika roboczogodzin przy dwóch działających stanowiskach obsługi oraz zasad czekania przed otwarciem.
* **Jak testujemy:** ustawiamy niski limit roboczogodzin (na ok. 3–4 naprawy) i wysyłamy kilkunastu klientów przed godziną $T_p$ (część z usterką krytyczną, część bez, w czasie krótszym i dłuższym niż $T_1$).
* **Oczekiwany wynik:** przed otwarciem czekają tylko klienci z usterką krytyczną lub czasem $< T_1$. Po otwarciu oba stanowiska równolegle przyjmują zlecenia, ale suma roboczogodzin nigdy nie przekracza ustalonego limitu, a reszta klientów jest odsyłana.
