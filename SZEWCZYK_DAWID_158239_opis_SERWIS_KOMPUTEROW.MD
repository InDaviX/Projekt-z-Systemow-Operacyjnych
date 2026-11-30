# Projekt z przedmiotu Systemy Operacyjne (2026/2027)
## Temat 6 – Serwis komputerów

**Autor:** Dawid Szewczyk  
**Numer albumu:** 158239  
**Grupa laboratoryjna:**  5
**Repozytorium GitHub:** [\[https://github.com/InDaviX/Projekt-z-Systemow-Operacyjnych\]](https://github.com/InDaviX/Projekt-z-Systemow-Operacyjnych)

---

## 1. Opis zadania i założenia projektu

Symulacja przedstawia działanie serwisu komputerowego w Krakowie, czynnego w godzinach od $T_p$ do $T_k$. Rozwiązanie zostanie zaimplementowane w języku C/C++ z przeznaczeniem do kompilacji i uruchomienia na serwerze `torus.uck.pk.edu.pl`. Architektura programu ma charakter rozproszony (zdecentralizowany) – poszczególne role realizowane są jako niezależne procesy tworzone za pomocą funkcji `fork()` i `exec()`, komunikujące się i synchronizujące za pomocą systemowych mechanizmów IPC bez stosowania aktywnego czekania (*busy waiting*).

### 1.1. Obsługiwane marki i stanowiska naprawcze
* Serwis przyjmuje wyłącznie komputery marek: **A, E, I, O, U** oraz warunkowo **Y** (spośród 26 marek A–Z; pozostałe marki są odrzucane).
* Komputery marki **Y** przyjmowane są wyłącznie pod warunkiem, że w kolejce do naprawy nie oczekuje aktualnie żaden komputer marki **U**.
* W serwisie działają 4 wyspecjalizowane stanowiska naprawcze (obsługiwane przez procesy techników IT):
  * **Stanowisko 1:** marki A, E
  * **Stanowisko 2:** marka I
  * **Stanowisko 3:** marka O
  * **Stanowisko 4:** marki U, Y

### 1.2. Zasady przyjmowania i obsługi klientów
* Procesy klientów pojawiają się w losowych momentach czasu (również poza godzinami otwarcia).
* **Oczekiwanie poza godzinami pracy:** klient przybyły przed otwarciem może pozostać w kolejce wyłącznie wtedy, gdy czas do otwarcia jest krótszy niż $T_1$ lub zgłasza jedną z **3 zdefiniowanych usterek krytycznych**:
  1. Awaria płyty głównej / całkowity brak zasilania (zwarcie w układzie zasilania).
  2. Uszkodzenie dysku systemowego z koniecznością pilnego odzyskiwania danych.
  3. Krytyczne przegrzewanie się procesora / awaria układu chłodzenia uniemożliwiająca uruchomienie systemu.
* **Limit roboczogodzin:** na dany dzień przewidziano z góry określoną pulę roboczogodzin dla stanowisk 1–4. Po jej wyczerpaniu nowe komputery nie są przyjmowane.
* **Wycena i cennik:** pracownik serwisu ustala szacowany czas naprawy (zależny od marki i zakresu prac) oraz koszt na podstawie cennika zawierającego **co najmniej 20 usług serwisowych** (np. diagnostyka, wymiana matrycy, wymiana dysku, czyszczenie układu chłodzenia, wymiana baterii, naprawa gniazda zasilania, reinstalacja systemu, odzyskiwanie danych, wymiana klawiatury, wymiana pamięci RAM itd.).
* **Akceptacja warunków:** ok. 5% klientów nie akceptuje wyceny/czasu i rezygnuje z naprawy.
* **Dodatkowe usterki w trakcie diagnostyki:** w ok. 20% przypadków technik IT wykrywa dodatkowe usterki i zgłasza je pracownikowi serwisu, który konsultuje rozszerzenie naprawy z klientem. Ok. 25% klientów odrzuca rozszerzenie zakresu prac. Akceptacja może wydłużyć czas naprawy.
* **Odbiór i płatność:** po zakończeniu naprawy technik IT przekazuje formularz wykonanych prac do pracownika serwisu, który wylicza ostateczną kwotę i powiadamia klienta. Klient opłaca usługę w kasie, odbiera sprzęt od pracownika serwisu i opuszcza serwis.

### 1.3. Stanowiska obsługi klientów
* W serwisie funkcjonują 2 stanowiska obsługi klientów (minimum 1 jest zawsze czynne).
* Klienci wybierają kolejkę zgodnie z zasadą najkrótszej kolejki.
* Gdy liczba oczekujących klientów przekracza $K_1$ (gdzie $K_1 \ge 4$), uruchamiane jest drugie stanowisko obsługi.
* Drugie stanowisko zamyka się, gdy łączna liczba oczekujących klientów jest mniejsza lub równa 4 – zamykane jest stanowisko z krótszą kolejką, przy czym musi ono najpierw obsłużyć klientów już w niej stojących.

### 1.4. Sygnały sterujące (Kierownik serwisu)
* **Sygnał 1 (do wybranego technika IT):** zamknięcie wskazanego stanowiska naprawczego. Jeśli trwa naprawa, technik kończy bieżący komputer według ustalonego zakresu i zamyka stanowisko; oczekujące zlecenia są w miarę możliwości przekierowywane (w przypadku braku innego kompatybilnego stanowiska – zwracane/anulowane z odpowiednim wpisem w logach).
* **Sygnał 2 (do wybranego technika IT):** skrócenie czasu naprawy na danym stanowisku o 50%. Działa wyłącznie w trybie normalnym; ponowne wysłanie sygnału dla już przyspieszonego procesu jest ignorowane.
* **Sygnał 3 (do wybranego technika IT):** przywrócenie pierwotnego czasu naprawy. Akceptowany wyłącznie wtedy, gdy stanowisko otrzymało wcześniej Sygnał 2.
* **Sygnał 4 (pożar):** natychmiastowe zamknięcie całego serwisu – wszyscy technicy IT, obsługa klientów, kasjer oraz klienci przerywają pracę i opuszczają serwis, a system zwalnia zasoby.

---

## 2. Planowana architektura i mechanizmy systemowe

* **Procesy:** oddzielne programy uruchamiane przez `fork()` i `exec()`: `kierownik`, `pracownik_serwisu`, `technik_it`, `kasjer`, `klient` (z kontrolowanym odbieraniem procesów potomnych przez `wait()`/`waitpid()` w celu uniknięcia procesów zombie).
* **Mechanizmy komunikacji międzyprocesowej (IPC):**
  * **Kolejki komunikatów (System V – `msgget`, `msgsnd`, `msgrcv`, `msgctl`):** przekazywanie zgłoszeń klientów, zapytań o dodatkowe usterki, formularzy po naprawie i potwierdzeń płatności (z wykorzystaniem pola `mtype` do adresowania konkretnych stanowisk/PID-ów).
  * **Pamięć dzielona (System V – `shmget`, `shmat`, `shmdt`, `shmctl`):** przechowywanie stanu serwisu (liczba klientów w kolejkach, status stanowisk obsługi i napraw, dostępna pula roboczogodzin, liczba komputerów marki U w kolejce).
* **Synchronizacja:** zestawy semaforów (System V – `semget`, `semop`, `semctl`) chroniące sekcje krytyczne w pamięci dzielonej i synchronizujące dostęp do stanowisk bez aktywnego czekania.
* **Obsługa sygnałów:** `sigaction()` oraz `kill()` do realizacji 4 poleceń kierownika oraz bezpiecznej obsługi przerwań funkcji systemowych (`EINTR`).
* **Obsługa błędów, uprawnienia i logowanie:** sprawdzanie zwracanych wartości wszystkich wywołań systemowych z użyciem `perror()` i `errno`, minimalne prawa dostępu (np. `0600`) dla struktur IPC, automatyczne usuwanie wszystkich struktur IPC po zakończeniu symulacji, zapis pełnego raportu (logów) do pliku tekstowego oraz walidacja parametrów wejściowych użytkownika (w tym limitu procesów).

---

## 3. Opis testów

Testy mają na celu weryfikację poprawności zaimplementowanych mechanizmów komunikacji międzyprocesowej (IPC), synchronizacji, obsługi sygnałów oraz odporności symulacji na przeciążenia i sytuacje brzegowe (brak zakleszczeń, wyścigów i wycieków zasobów).

### Test 1: Przeciążenie kolejki obsługi i dynamiczne skalowanie stanowisk (IPC + semafory)
* **Cel:** Sprawdzenie stabilności kolejki komunikatów oraz mechanizmów synchronizacji przy gwałtownym napływie procesów klientów, a także poprawności otwierania i zamykania 2. stanowiska obsługi.
* **Przebieg:** Wygenerowanie dużej fali procesów klientów (np. 100–300 procesów w bardzo krótkim odstępie czasu) przekraczającej próg $K_1 \ge 4$, a następnie wstrzymanie napływu nowych klientów, aż kolejka spadnie do $\le 4$.
* **Oczekiwany rezultat:** Drugie stanowisko obsługi otwiera się natychmiast po przekroczeniu $K_1$. Klienci rozkładają się równomiernie wg zasady najkrótszej kolejki. Przy spadku łącznej liczby klientów do $\le 4$ zamyka się stanowisko z krótszą kolejką dopiero po obsłużeniu wszystkich już oczekujących w niej procesów. Brak zakleszczeń (*deadlock*), utraconych komunikatów i przekroczenia limitu procesów.

### Test 2: Warunkowe kolejkowanie marek U i Y na stanowisku 4 (synchronizacja i brak *busy waiting*)
* **Cel:** Weryfikacja poprawności arbitrażu dostępu do stanowiska 4 oraz eliminacji warunków wyścigu (*race condition*) przy sprawdzaniu obecności komputerów marki U.
* **Przebieg:** Jednoczesne uruchomienie kilkudziesięciu procesów klientów z komputerami marek U, Y oraz nieobsługiwanych (np. B, Z). Część klientów z marką Y przybywa w trakcie, gdy w kolejce czekają komputery marki U, a część po opróżnieniu kolejki z marki U.
* **Oczekiwany rezultat:** Marki spoza zbioru `{A, E, I, O, U, Y}` są natychmiast odrzucane. Żaden komputer marki Y nie zostaje przyjęty na stanowisko 4, dopóki w kolejce znajduje się choć jeden komputer marki U. Po rozładowaniu kolejki U komputery Y są poprawnie obsługiwane. Procesy oczekujące usypiają na semaforach/kolejkach bez aktywnego czekania.

### Test 3: Asynchroniczna komunikacja zwrotna przy wykryciu dodatkowych usterek (odporność na zakleszczenie)
* **Cel:** Sprawdzenie, czy równoczesna dwukierunkowa komunikacja na linii `Technik IT <-> Pracownik serwisu <-> Klient` nie powoduje blokady kanału IPC (np. zakleszczenia kolejki komunikatów przy pełnym buforze lub oczekiwania na odpowiedź).
* **Przebieg:** Tymczasowe zwiększenie prawdopodobieństwa wykrycia dodatkowych usterek (np. do 100%) przy jednoczesnym pełnym obłożeniu wszystkich 4 stanowisk naprawczych i ciągłym napływie nowych klientów do stanowisk obsługi.
* **Oczekiwany rezultat:** Zgłoszenia dodatkowych usterek od techników są na bieżąco przekazywane do właściwych klientów (adresowanie po PID), klienci odsyłają decyzję (akceptacja/odmowa), a naprawy są kontynuowane lub kończone zgodnie z wyborem bez zablokowania obsługi nowych klientów.

### Test 4: Obsługa sygnałów sterujących stanowiskami (`sygnał1`, `sygnał2`, `sygnał3`) i błędnych sekwencji
* **Cel:** Weryfikacja poprawności obsługi sygnałów (`sigaction`), ochrony wywołań systemowych przed przerwaniem `EINTR` oraz przestrzegania maszyny stanów stanowiska naprawczego.
* **Przebieg:**
  1. Wysłanie `sygnał3` (powrót do normy) do technika pracującego w trybie normalnym.
  2. Dwukrotne wysłanie `sygnał2` (przyspieszenie o 50%) do tego samego technika.
  3. Wysłanie `sygnał3` po uprzednim przyspieszeniu.
  4. Wysłanie `sygnał1` (zamknięcie stanowiska) w momencie, gdy technik jest w połowie naprawy, a w kolejce czekają kolejne zlecenia.
* **Oczekiwany rezultat:** Krok 1 zostaje zignorowany; w kroku 2 drugie przyspieszenie zostaje zignorowane (czas skraca się tylko raz o 50%); krok 3 przywraca normalny czas; w kroku 4 technik kończy bieżącą naprawę i dopiero potem zamyka stanowisko, a wszystkie operacje zapisują się w logach bez błędów `EINTR`.

### Test 5: Ewakuacja awaryjna (`sygnał4` – pożar) i weryfikacja sprzątania zasobów IPC
* **Cel:** Sprawdzenie natychmiastowego, kontrolowanego przerwania symulacji w szczytowym momencie obciążenia oraz weryfikacja braku procesów zombie i wycieków zasobów systemowych.
* **Przebieg:** Wysłanie `sygnał4` przez proces kierownika w momencie, gdy działają wszystkie stanowiska naprawcze, otwarte są oba stanowiska obsługi, a klienci czekają w kolejkach i przy kasie. Po zakończeniu programu sprawdzenie stanu systemu poleceniami `ipcs` oraz `ps`.
* **Oczekiwany rezultat:** Wszystkie procesy (`technik_it`, `pracownik_serwisu`, `kasjer`, `klient`) natychmiast przerywają pracę i kończą działanie. Proces macierzysty odbiera kody zakończenia wszystkich dzieci (brak procesów w stanie `Z` – zombie). Polecenie `ipcs` potwierdza usunięcie wszystkich kolejek komunikatów, semaforów i segmentów pamięci dzielonej.

### Test 6: Atomowość limitu roboczogodzin oraz obsługa klientów poza godzinami pracy
* **Cel:** Sprawdzenie poprawności synchronizacji modyfikacji wspólnego licznika roboczogodzin w pamięci dzielonej oraz logiki kolejkowania przed godziną $T_p$.
* **Przebieg:** Uruchomienie symulacji z niskim limitem roboczogodzin (np. wystarczającym na 3–4 naprawy) i jednoczesne wysłanie kilkunastu klientów przed otwarciem serwisu (część z usterkami krytycznymi, część bez, w czasie $> T_1$ i $< T_1$ przed $T_p$).
* **Oczekiwany rezultat:** Przed otwarciem w kolejce pozostają wyłącznie klienci z usterką krytyczną lub przybyli w oknie $< T_1$. Po otwarciu serwisu oba stanowiska obsługi równolegle przydzielają naprawy, ale łączny czas przyjętych zleceń nigdy nie przekracza dziennego limitu roboczogodzin (brak przekroczenia limitu wskutek wyścigu między stanowiskami). Klienci po wyczerpaniu limitu są odsyłani.