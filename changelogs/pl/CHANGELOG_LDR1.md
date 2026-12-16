# LDR1 — Chronologia zmian

Aktualna wersja: 2.1.17. Zakresy oznaczają cykle funkcjonalne, a nie pojedyncze wydanie. Daty wdrożeń nie są ustalone. Starsze kamienie milowe opierają się na wcześniejszej analizie funkcjonalnej, której część nadal bazuje na tytułach prototypów.

## v2.1.17 — Wybór czcionek
- Kompaktowe menu nakładkowe z wyszukiwaniem i podglądem.

## v2.1.16 — Biblioteka czcionek
- Trzydzieści lokalnych czcionek WOFF2, wyszukiwanie, podgląd, kursywa i odstępy.

## v2.1.15 — Prowadnice magnetyczne
- Odpowiadające sobie teksty obu pociągów wyrównują się do linii bazowej z turkusową prowadnicą.

## v2.1.14 — Style plakatów
- Ostrzejszy tekst Premium, lokalne czcionki, style elementów i prowadnice magnetyczne.

## v2.1.13 — Wspólne szablony
- Biblioteka R4/R5 z wersjami, prywatnymi tłami i chronionym szablonem Premium.

## v2.1.12 — Szablony plakatów
- Menu generowania oferuje większy podgląd. Szablony Premium zapisują widoczność i własne teksty.

## v2.1.11 — Plakaty pociągów
- Wybierz tło Premium i ustaw tekst. PNG zachowuje oryginalne wymiary.

## v2.1.10 — Kalendarz
- Jeden symbol na gracza i dzień otwiera wszystkie zgłoszenia.

## v2.1.9 — Nieobecności
- Lista członków, rotacja R4 i Desert Storm pokazują bieżące i przyszłe nieobecności. Dzienne oznaczenia w pociągach nie zmieniają przydziałów.
- Poprawiono plakat Premium, bezpośredni podgląd i tabele. Dostęp członków wymaga aktywacji na serwerze.

## v2.1.8 — Wyniki VS
- Oznaczenia i wykres pokazują dni nieobecności. Połączono powtarzające się symbole i poprawiono czytelność przycisku źródeł.

## v2.1.7 — Historia VS
- Pełna nieobecność i ograniczona aktywność są oznaczone w poszczególnych tygodniach bez zmiany wyników.

## v2.1.6 — Przebudowa i optymalizacja OCR — VS i darowizny
- Import wielu obrazów na telefonie: natychmiastowa kopia binarna, dekodowanie awaryjne i archiwizacja przez lokalny HTTP. Diagnostyka domyślnie ukryta. Bez zmian SQL.
- Rozpoznawanie pozycji i wyników, pamięć OCR, walidacja kontekstowa, diagnostyka JSON, pamięć podręczna i dokładny percentyl, adaptacyjna współbieżność z trybem sekwencyjnym na urządzeniach mobilnych. Korony tylko dla pozycji VIP. Bez zmian SQL.
- Niezależne odczyty równoległe na zgodnych urządzeniach bez dodatkowych workerów. Tryb sekwencyjny na urządzeniach mobilnych lub przy ograniczonych zasobach, także przez ?ocr=sequential. Dodano diagnostykę współbieżności; reguły rozpoznawania i SQL bez zmian.
- Dokładne obliczanie percentyla na kopii wartości luminancji bez zmiany kolejności pikseli. Pamięć podręczna, rozpoznawanie, walidacja i SQL bez zmian.
- Dodatkowe potwierdzanie darowizn przez zgodne odczyty, liczbę cyfr i wiarygodne granice; potwierdzanie pozycji między punktami odniesienia na jednym zrzucie. Niezaobserwowane końcowe pozycje odróżniono od błędów. Bez zmian rozpoznawania, wydajności i SQL.
- Dodatkowe potwierdzenie wyniku na podstawie trzech zgodnych odczytów, w tym dwóch z wystarczającą dodatnią pewnością, potwierdzonej liczby cyfr, wiarygodnej pozycji i tożsamości oraz spójnych granic. Pozostałe ostrzeżenia zachowano. Bez zmian rozpoznawania, wydajności i SQL.
- Lokalny eksport JSON wierszy OCR, dowodów, alternatyw, ostrzeżeń, ręcznych korekt i wydajności. Rozpoznawanie bez zmian. Bez zmian SQL.
- Lokalny raport czasów etapów, wywołań Tesseract i równoległego przesyłania, z kopiowaniem i eksportem JSON. Rozpoznawanie i walidacja bez zmian. Bez zmian SQL.
- Wspólne granice punktów dla odzyskiwania i walidacji, potwierdzanie pozycji przez wiarygodne sąsiednie wiersze oraz zgodne odczyty. Wiarygodne niejednoznaczności uruchamiają ponowny odczyt; odrzucone wyniki pozostają w diagnostyce. Diagnostyka pozycji w VS. Bez zmian SQL.
- Wspólna ocena danych dotyczących pozycji, tożsamości i wyników VS oraz darowizn. Potwierdzone wyniki mogą być wstępnie wybierane w wiarygodnych granicach; niezgodne alternatywy pozostają w diagnostyce. Zapisane dopasowania są zachowane. Bez zmian SQL.
- Zapisane dopasowania są ponownie używane bez progu podobieństwa, po dokładnych nazwach i aliasach. Brakujące cele i niejednoznaczne dopasowania pozostają zablokowane. Bez zmian SQL.
- Dokładne dopasowania mają pierwszeństwo; niepewne wymagają sprawdzenia, a duplikaty nie są przypisywane dowolnie. Dodano diagnostykę tożsamości. Bez zmian SQL.
- Uproszczona konsolidacja OCR: izolowanie podejrzanych wyników, wykorzystanie zgodnych odczytów i kontrola duplikatów. Bez zmian SQL.
- Diagnostyka wyników jest dostępna dla darowizn i VS. Po scaleniu możliwy jest ponowny odczyt; korekty wymagają ręcznej kontroli. Bez zmian SQL.
- Niespójne wyniki między dwiema wiarygodnymi sąsiednimi pozycjami są odczytywane ponownie. Korekty wymagają zgodnych odczytów i ręcznej kontroli. Bez zmian SQL.
- Odtwarzanie pozycji wykorzystuje również surowe odczyty i potwierdzone sekwencje. Konflikty obserwacji są oceniane na podstawie wiarygodnych sąsiednich wyników. Alternatywy i puste miejsca zostają zachowane. Bez zmian SQL.
- Odczytane pozycje są zachowywane bez ponownego numerowania według punktów. Dostatecznie potwierdzone sekwencje pozwalają poprawiać pojedyncze błędy i zachowywać luki. Niejednoznaczne wyniki wymagają weryfikacji. Bez zmian SQL.

## v2.1.1 — Powrót do normalnej nawigacji
- Tryb osobnej strony jest dostępny w Administracja > Rozwiązywanie problemów tylko dla administratorów. Przycisk powrotu przywraca stałą nawigację w bieżącym module, także w już niezależnych sesjach. Bez zmian SQL i logiki biznesowej.

## v2.1.0 — Stałe identyfikatory członków, nawigacja i podstawa CSS
- Pociągi, rotacja R4/R5 i oficjalne przydziały Desert Storm używają identyfikatorów członków, zachowując historyczne nazwy. Menu i pasek pozostają przy zmianie modułu; osobne strony nadal są dostępne. Wspólne style ujednolicono. Wymagane są migracje 19–22 i DS; odbiór produkcyjny pozostaje do wykonania.
- Oficjalne przydziały DS można powiązać z identyfikatorami członków za pomocą istniejącego zapisu po sprawdzeniu rewizji i zapisanych nazw. Nawigacja ładuje dotychczasowe moduły w izolowanej ramce z tego samego źródła; menu i pasek pozostają na miejscu, z możliwością powrotu do samodzielnej strony.
- Losowania, wykluczenia, statystyki i historia pociągów oraz rotacja R4/R5 korzystają z identyfikatorów członków. Historyczne pseudonimy zostają zachowane, a ręczne przydziały mają pierwszeństwo podczas zwykłego generowania.

## v2.0.9 — Zarządzanie nieobecnościami
- Członkowie zgłaszają, edytują i anulują nieobecności lub ograniczoną aktywność bez zatwierdzenia. R4/R5 mogą działać w imieniu członka oraz przeglądać tygodniowy lub miesięczny plan z wyszukiwaniem i historią. Daty włącznie według czasu serwera, ostrzeżenie o nakładaniu terminów, zapis zgłaszającego i ostatniego edytora, zachowane anulowania i bezpieczny dostęp. Wymagana migracja 18. Bez automatycznych zmian pociągów, DS i celów.

## v2.0.8 — Język koreański
- Koreański został dodany jako jedenasty język interfejsu publicznego, członkowskiego i administracyjnego, eksportu obrazów, ustawień i lokalnych testów powiadomień oraz obu historii zmian. Zachowano dziesięć dotychczasowych języków i kierunek RTL dla arabskiego. Powiadomienia push wysyłane z serwera po koreańsku wymagają weryfikacji.

## v2.0.7 — Profil i wyniki członków
- Moje wyniki nie wczytują ani nie wyświetlają już historii pociągów, która nadal jest dostępna w sekcji Moje pociągi i w administracji. Mój profil osobisty grupuje wnioski o zmianę nicku i daty urodzin w sekcji wymagającej zatwierdzenia R4/R5, oddzielonej od bezpieczeństwa konta. Formularze, zatwierdzenia i uprawnienia pozostają bez zmian.
- Zarządzanie członkami: konfigurowalna kolumna Ostatnia aktywność z sortowaniem, filtrem daty, wskaźnikiem obecności i automatycznym odświeżaniem. Jeden znacznik czasu na konto, aktualizowany najwyżej co dwie minuty podczas rzeczywistego korzystania; bez historii aktywności. Wymagana migracja 17.

## v2.0.6 — Kategorie siły T1
- Moja T1 pokazuje pięć motywujących kategorii, anonimowy rozkład grupy bez indywidualnego rankingu, własną kategorię i udział sojuszu. Uwzględniane są tylko wartości aktywnych członków zaktualizowane mniej niż 21 dni temu. Ustawienia (R4/R5): cztery progi w milionach, początkowo 10 / 20 / 35 / 50 M, edytowalne bez limitów liczebności, z walidacją, historią i ochroną przed jednoczesnymi zmianami. Osobisty postęp za 30 dni wykorzystuje ostatni dostępny pomiar z tamtej daty, jeśli istnieje. Migracja 16: dostęp przez zabezpieczone funkcje; indywidualne siły innych członków pozostają prywatne. DS nadal używa rzeczywistej siły.

## v2.0.5 — Siła T1 i wstępny przydział DS
- Członkowie wpisują własną siłę T1; uprawnieni R4/R5 zarządzają siłą wszystkich aktywnych członków. Historia z datami i ostrzeżenie po 21 dniach. Wstępny przydział Desert Storm według pozycji i strategii V1, edytowalny podgląd P1/P2 bez blokad i automatycznego używania poprzedniego planu, liczniki obsady i potwierdzenie przed zapisem. Filtry statusu T1, liczniki i sortowanie według pseudonimu, siły lub daty. Pole T1 używa formatu 31.86 z widocznym oznaczeniem M i czytelnym przykładem. Kompaktowe pole zawiera M po prawej stronie wartości.
- Zegar przełączany między czasem serwera a czasem lokalnym, z preferencją zapisywaną w przeglądarce; godziny alertów i wydarzeń są zgodne z trybem ST/LT, z przeliczeniem według daty i wskazaniem zmiany dnia. Daty kalendarza, zapisane dane i harmonogram powiadomień pozostają w czasie serwera. Górny pasek zawija się bez nakładania elementów, a skład DS dostosowuje się do dostępnej szerokości bez przewijania w poziomie.
- W mobilnym nagłówku menu i zegar pozostają w jednym wierszu, a elementy sterujące Desert Storm są wyśrodkowane i wyrównane. Strefa członków zawiera Moje wyniki (Gracz, Sojusz, Historia VS, Historia darowizn), Moje pociągi (historia osobista i przyszłe przydziały oznaczone jako zmienne, bez wliczania do sum) oraz informacje o wersji przeniesione z administracji.
- Znane ograniczenie: przy niektórych pośrednich szerokościach górny pasek nadal może zajmować trzy wiersze; ujednolicenie CSS nastąpi w późniejszej wersji.
- Profil osobisty przeniesiono do strefy członków; usunięto pustą sekcję ustawień.

## v2.0.4 — Wspólne zarządzanie członkami i kontami
- Kontami zarządza się w profilu członka, z ostatnim logowaniem i aliasem logowania/OCR. Awans do R4/R5 wymaga potwierdzenia; degradacja zachowuje konto, o ile nie ma ręcznych ograniczeń. Niezależnych administratorów można powiązać ręcznie.
- Kompaktowa lista członków z zapamiętywaniem kolumn na urządzeniu i panelem bocznym z trzema kartami (informacje, konto strony i pociągi). Filtry i sortowanie pozostają dostępne; uprawnienia bez zmian.
- Zwięźlejsza lista członków na komputerze i telefonie, naturalne przewijanie strony, filtry stanu konta i sortowanie mobilne. Nieznane stopnie są oznaczone bez zmiany danych ani uprawnień.

## v2.0.3 — Responsywny układ i logowanie
- Historia wyników i rankingi członków dostosowują się do wąskich ekranów; poprawiono rotację R4 i formularze logowania. Komunikaty rozróżniają błędne dane, limity prób i błędy techniczne bez ujawniania istnienia konta.

## v2.0.2 — Ostatnie logowanie do kont
- Administratorzy mogą przeglądać i sortować datę ostatniego udanego logowania członków i administratorów. Rozróżniane są konta nieutworzone, bez logowania i niedostępne dane; kolory wskazują upływ czasu.

## v2.0.1 — Priorytetowe wnioski o zmianę
- Wnioski o zmianę nicku i daty urodzin są na górze zarządzania członkami; panel otwiera się automatycznie, gdy są oczekujące wnioski. W strefie członków statystyki VS i darowizn noszą teraz nazwy Historia VS i Historia darowizn. W administracji sekcje noszą teraz nazwy Zarządzanie harmonogramem, Zarządzanie członkami i Konta serwisu.

## v2.0.0 — Ujednolicony portal społecznościowy
- Wspólna nawigacja dla gości, członków i administratorów zgodnie z uprawnieniami; profil osobisty, domyślnie własne wyniki, daty dzień/miesiąc oraz zatwierdzanie urodzin przez innego R4/R5. Hasło tymczasowe konfigurowane na serwerze.

## v1.59.0 — Analiza wyników
- Czytelniejsze tygodnie odniesienia, spójne formatowanie liczb i rejestr korekt celów.
- Porównuj wyniki graczy i sojuszu, śledź cele z datą i przeglądaj dowody w osobnym archiwum OCR. Tabela sojuszu jest czytelniejsza i dostępny jest serbski zapis łaciński.

## v1.58.7 — Archiwum importów OCR
- Zrzuty są przesyłane podczas skanowania i przypisywane po zatwierdzeniu. W widokach darowizn i VS można pobrać źródła tygodnia.

## v1.58.6 — Wyniki gracza
- Widok wyników łączy profil członka, rankingi darowizn i VS oraz historię pociągów.
- Oryginalne obrazy OCR są przechowywane w prywatnym archiwum dostępnym w widoku wyników.

## v1.58.5 — Legenda pociągu
- Zielony znacznik oznacza standardowe generowanie, a trzy wiersze legendy są wyrównane.

## v1.58.4 — Generowanie planu pociągu
- Czerwona ramka i wykrzyknik oznaczają pełne ponowne generowanie planu pociągu.

## v1.58.3 — Przesunięcie kolejki R4
- Ręczne przydzielenie miejsca członkowi o randze od R1 do R3 przesuwa kolejkę R4. Objaśnienie opisuje działanie obu przycisków.
- Lista członków pokazuje aktywne filtry i liczbę wyników.

## v1.58.2 — Ręczne przydziały w pociągu
- Standardowe generowanie zachowuje ręczne przydziały w pociągu. Opcja „Wygeneruj wszystko od nowa” zastępuje zwykłe ręczne przydziały po potwierdzeniu.

## v1.58.1 — Dostęp do panelu administracyjnego
- Naprawiono pętlę przekierowań podczas otwierania panelu administracyjnego na Netlify.

## v1.58.0 — Konsolidacja i długoterminowe utrzymanie
- Ta wersja łączy rotację R4, zoptymalizowane losowanie pociągów, chronione udostępnianie Desert Storm i kontrole publikacji. Turnstile pozostaje wyłączony.

## v1.57.64 — Bezpieczeństwo przed publikacją
- Udostępnianie Desert Storm korzysta z chronionych funkcji i zachowuje ważne linki. Logowanie może używać Turnstile po konfiguracji w Supabase Auth.

## v1.57.63 — Zasady pociągu i kontrola publikacji
- Losowanie obsadza możliwie najwięcej dostępnych miejsc. Urodziny przesuwają kolejkę R4, a urodziny z 29 lutego obchodzi się 28 lutego w latach nieprzestępnych.

## v1.57.62 — Końcowe poprawki techniczne
- Poprawiono zegar administracji, uzupełniono brakujące etykiety i zaostrzono kontrole publikacji.
- Jeśli nie uda się wczytać rankingów, harmonogram wraca do ostatniego wczytanego tygodnia. Losowanie korzysta wyłącznie z rankingów z poprzedniego tygodnia.

## v1.57.61 — Konsolidacja techniczna
- Wspólne obliczanie daty w module pociągów, dokumentacja, kontrole i sprawdzone pakowanie wersji produkcyjnej.

## v1.57.60 — Grafika Premium pociągu
- Tło Premium jest w osobnym folderze, co ułatwi dodanie innych stylów ogłoszeń.

## v1.57.59 — Organizacja arkuszy stylów
- Arkusze stylów zebrano w /styles/. Usunięto nieużywane obrazy i osobną stronę demonstracyjną ogłoszenia pociągu.

## v1.57.58 — Dostęp do administracji z publicznej strony
- Kłódka obok przycisku Motyw otwiera panel administracji z użyciem bieżącej sesji i uprawnień.
- Skrypty pogrupowano według modułów. Netlify nadal przekierowuje dawne adresy panelu administracji.

## v1.57.57 — Adresy panelu administracji
- Strony administracyjne znajdują się pod /admin/. Poprzednie adresy przekierowują do odpowiednich stron.

## v1.57.56 — Tłumaczenia historii i średnie dla pociągów
- Poprawiono tłumaczenia starszych wpisów. Ręczne listy są sortowane według liczników do niedzieli i z uwzględnieniem co najmniej tygodnia członkostwa.

## v1.57.55 — Nagłówki informacji o wydaniach
- Poprawiono tytuł historii według funkcji w językach czeskim i arabskim.

## v1.57.54 — Sortowanie na listach ręcznego wyboru do pociągów
- W obu pociągach listy maszynistów i VIP-ów są sortowane według średnich tygodniowych dla ról, a następnie według pseudonimu. Członkowie bez prawidłowej daty dołączenia są umieszczani za osobami z obliczalną średnią. Oba liczniki i automatyczny przydział pozostają bez zmian.

## v1.57.53 — Wielojęzyczne informacje o wydaniach
- Obie pełne historie są wyświetlane w wybranym języku. Tekst arabski czyta się od prawej do lewej, a przy braku tłumaczenia wyświetlana jest wersja francuska.

## v1.57.48 → v1.57.52 — Rozszerzenie informacji o wersjach
- Rozszerzenie historii o starsze archiwa, a następnie uporządkowanie według funkcji.
- Skonsolidowana chronologia otwierana domyślnie; widok według funkcji dostępny jako drugi.
- Usunięcie nakładania się zakresów: każda wersja należy do jednego bloku chronologicznego.
- Uproszczone tytuły: wyświetlana jest tylko ostatnia wersja cyklu, a szczegółowy zakres po rozwinięciu.

## v1.57.45 → v1.57.47 — Ustawienia i ergonomia pociągów
- Połączenie rotacji R4 i sprawiedliwości przydziałów w zwijanym, domyślnie zamkniętym bloku.
- Automatyczny zapis poprawnych wartości; usunięcie przycisków Zapisz.
- Dwie kolumny na komputerze, jedna na urządzeniu mobilnym; stan zapisywany lokalnie.
- Wyrównanie pól, tytułów i wykresów; średnia ogólna we wspólnym podsumowaniu.

## v1.57.44 — Wprowadzenie informacji o wersjach
- Utworzenie strony Ustawienia > Informacje o wersji i integracja dziennika zmian z witryną.

## v1.57.41 → v1.57.43 — Ochrona i przeglądanie pociągów
- Blokada tygodni S-2 i wcześniejszych; poprzedni, bieżący i przyszłe tygodnie pozostają edytowalne. Początkowy termin J+14 (dzień +14) zastąpiono tą regułą tygodniową.
- Kłódki oraz wyłączenie odpowiednich zmian i generowania; opcjonalne zabezpieczenie SQL udostępniane osobno.
- Tygodniowy przydział i widok miesięczny zwijane niezależnie, ze stanem zapisywanym lokalnie.

## v1.57.37 → v1.57.40 — Sprawiedliwość i wybór beneficjentów
- Urodziny wyłączone ze zwykłych liczników i ograniczeń; poprawione konflikty i ostrzeżenia.
- Weekendowe losowanie R2/R3: domyślnie 75% losowości i 25% sprawiedliwości według niedoboru pociągów na miesiąc członkostwa; konfigurowalne wagi.
- Oddzielne liczniki Maszynisty i VIP, sortowanie zależne od roli w grupach priorytetów, następnie alfabetyczne.

## v1.57.31 → v1.57.36 — Historia i statystyki pociągów
- Indywidualne źródło przydziałów (ręczne, automatyczne lub nieznane), zapisywane w slot_origins.
- Byli członkowie wykluczeni z ręcznego selektora; nieaktywni członkowie nadal dostępni ręcznie.
- Liczniki ograniczone do końca bieżącego tygodnia, bez przyszłych tygodni.
- Zwijane statystyki według miesiąca dołączenia i stażu, filtry statusu i roli; poprawiona niezawodność inicjalizacji.
- Tłumaczenie statystyk i selektora motywów na dziewięć języków.

## v1.57.28 → v1.57.30 — Ergonomia zarządzania członkami
- Szczegóły mobilne, liczniki Maszynisty, VIP i łączny.
- Wskaźnik zapisu obok pseudonimu i uproszczone wyszukiwanie.

## v1.57.23 → v1.57.27 — Plakat Premium
- Wprowadzenie ilustrowanego stylu Premium, selektora stylu i strony demonstracyjnej.
- Jednolite ilustrowane tło w formacie pionowym 1024 × 1536; optymalizacja kalendarza i tekstów.
- Dostosowanie okna generowania i informacji o urodzinach przy odpowiednim dniu.

## v1.57.21 → v1.57.22 — Ogłoszenie dwóch codziennych pociągów
- Kalendarz z trzema kolumnami: dzień, pociąg 1 i pociąg 2; Maszynista i VIP jeden pod drugim.
- Kolory dni: różowy poniedziałek/wtorek, cyjan środa, czerwony czwartek/piątek, żółty sobota/niedziela.

## v1.57.12 → v1.57.20 — Poprawa niezawodności OCR rankingów
- Odtworzenie bloków darowizn, konsolidacja obserwacji, kontrola konfliktów miejsc i odzyskiwanie niepewnych miejsc.
- Dostosowanie odczytu wyników i diagnostyki; szczegóły v1.57.19 nie zostały wyodrębnione.

## v1.57.7 → v1.57.11 — Monitorowanie rankingów
- Mediana, cele i wyróżnianie wyników; prezentacja historii.

## v1.57.0 → v1.57.6 — Pamięć i diagnostyka OCR
- Pamięć rozpoznawania, odczyt zgrupowanych wyników, diagnostyka i dopasowanie wyników.

## v1.56 → v1.56.11 — Monitorowanie VS/darowizn i OCR
- Oddzielne strony monitorowania, ręczny wybór, lepsze rozpoznawanie pseudonimów i zrzutów ekranu.
- Listy bojowe Desert Storm i kody pozycji.

## v1.55 → v1.55.7 — Mapa Desert Storm
- Szybkie przydzielanie, kody pozycji, legenda, powiększenie i nomenklatura; obsługa zmiany nazw członków w jednym wariancie.

## v1.51 → v1.54 — Historia i ergonomia
- Historia aktywności, przywracanie, prezentacja różnic, cofanie usunięcia i dostosowanie interfejsu członków.

## v1.49 → v1.50 — Nawigacja
- Menu mobilne i wspólna nawigacja; pierwsza dostępna numerowana baza.

## Tactical V24 → V48 — Pociągi, nawigacja i OCR
- Wielojęzyczne ogłoszenia, automatyczny zapis, urodziny, podwójny pociąg, ostrzeżenia, import OCR i przegląd rankingów.

## Tactical V2 → V22 — Mapa taktyczna
- Rozwój legendy, notatek, składu i eksportów.

## Prototypy z 2–4 grudnia 2026 r.
- Zarządzanie członkami i pociągami, powiadomienia, administracja, motywy oraz publiczny, a następnie oficjalny Desert Storm.
