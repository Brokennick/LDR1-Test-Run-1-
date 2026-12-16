# LDR1 — Historia funkcjonalna

Aktualna wersja: 2.1.17. Zakresy grupują zidentyfikowane zmiany; nie gwarantują wyczerpującego przypisania do każdej podwersji. Nazwane prototypy opisano na podstawie ich tytułów i kontekstu; numerowane kamienie milowe opierają się na symbolach dodanych do kodu i istniejących notatkach. Brak potwierdzonego testu PROD i daty wdrożenia.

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

## Ujednolicony portal społecznościowy
- v2.0.9 : Członkowie zgłaszają, edytują i anulują nieobecności lub ograniczoną aktywność bez zatwierdzenia. R4/R5 mogą działać w imieniu członka oraz przeglądać tygodniowy lub miesięczny plan z wyszukiwaniem i historią. Daty włącznie według czasu serwera, ostrzeżenie o nakładaniu terminów, zapis zgłaszającego i ostatniego edytora, zachowane anulowania i bezpieczny dostęp. Wymagana migracja 18. Bez automatycznych zmian pociągów, DS i celów.
- v2.0.8 : Koreański został dodany jako jedenasty język interfejsu publicznego, członkowskiego i administracyjnego, eksportu obrazów, ustawień i lokalnych testów powiadomień oraz obu historii zmian. Zachowano dziesięć dotychczasowych języków i kierunek RTL dla arabskiego. Powiadomienia push wysyłane z serwera po koreańsku wymagają weryfikacji.
- v2.0.7 : Moje wyniki nie wczytują ani nie wyświetlają już historii pociągów, która nadal jest dostępna w sekcji Moje pociągi i w administracji. Mój profil osobisty grupuje wnioski o zmianę nicku i daty urodzin w sekcji wymagającej zatwierdzenia R4/R5, oddzielonej od bezpieczeństwa konta. Formularze, zatwierdzenia i uprawnienia pozostają bez zmian. Zarządzanie członkami: konfigurowalna kolumna Ostatnia aktywność z sortowaniem, filtrem daty, wskaźnikiem obecności i automatycznym odświeżaniem. Jeden znacznik czasu na konto, aktualizowany najwyżej co dwie minuty podczas rzeczywistego korzystania; bez historii aktywności. Wymagana migracja 17.
- v2.0.6 : Moja T1 pokazuje pięć motywujących kategorii, anonimowy rozkład grupy bez indywidualnego rankingu, własną kategorię i udział sojuszu. Uwzględniane są tylko wartości aktywnych członków zaktualizowane mniej niż 21 dni temu. Ustawienia (R4/R5): cztery progi w milionach, początkowo 10 / 20 / 35 / 50 M, edytowalne bez limitów liczebności, z walidacją, historią i ochroną przed jednoczesnymi zmianami. Osobisty postęp za 30 dni wykorzystuje ostatni dostępny pomiar z tamtej daty, jeśli istnieje. Migracja 16: dostęp przez zabezpieczone funkcje; indywidualne siły innych członków pozostają prywatne. DS nadal używa rzeczywistej siły.
- v2.0.5 : Członkowie wpisują własną siłę T1; uprawnieni R4/R5 zarządzają siłą wszystkich aktywnych członków. Historia z datami i ostrzeżenie po 21 dniach. Wstępny przydział Desert Storm według pozycji i strategii V1, edytowalny podgląd P1/P2 bez blokad i automatycznego używania poprzedniego planu, liczniki obsady i potwierdzenie przed zapisem. Filtry statusu T1, liczniki i sortowanie według pseudonimu, siły lub daty. Zegar przełączany między czasem serwera a czasem lokalnym, z preferencją zapisywaną w przeglądarce; godziny alertów i wydarzeń są zgodne z trybem ST/LT, z przeliczeniem według daty i wskazaniem zmiany dnia. Daty kalendarza, zapisane dane i harmonogram powiadomień pozostają w czasie serwera. Górny pasek zawija się bez nakładania elementów, a skład DS dostosowuje się do dostępnej szerokości bez przewijania w poziomie. Pole T1 używa formatu 31.86 z widocznym oznaczeniem M i czytelnym przykładem. Kompaktowe pole zawiera M po prawej stronie wartości. W mobilnym nagłówku menu i zegar pozostają w jednym wierszu, a elementy sterujące Desert Storm są wyśrodkowane i wyrównane. Strefa członków zawiera Moje wyniki (Gracz, Sojusz, Historia VS, Historia darowizn), Moje pociągi (historia osobista i przyszłe przydziały oznaczone jako zmienne, bez wliczania do sum) oraz informacje o wersji przeniesione z administracji. Znane ograniczenie: przy niektórych pośrednich szerokościach górny pasek nadal może zajmować trzy wiersze; ujednolicenie CSS nastąpi w późniejszej wersji. Profil osobisty przeniesiono do strefy członków; usunięto pustą sekcję ustawień.
- v2.0.4 : Kontami zarządza się w profilu członka, z ostatnim logowaniem i aliasem logowania/OCR. Awans do R4/R5 wymaga potwierdzenia; degradacja zachowuje konto, o ile nie ma ręcznych ograniczeń. Niezależnych administratorów można powiązać ręcznie. Kompaktowa lista członków z zapamiętywaniem kolumn na urządzeniu i panelem bocznym z trzema kartami (informacje, konto strony i pociągi). Filtry i sortowanie pozostają dostępne; uprawnienia bez zmian. Zwięźlejsza lista członków na komputerze i telefonie, naturalne przewijanie strony, filtry stanu konta i sortowanie mobilne. Nieznane stopnie są oznaczone bez zmiany danych ani uprawnień.
- v2.0.3 : Historia wyników i rankingi członków dostosowują się do wąskich ekranów; poprawiono rotację R4 i formularze logowania. Komunikaty rozróżniają błędne dane, limity prób i błędy techniczne bez ujawniania istnienia konta.
- v2.0.2 : Administratorzy mogą przeglądać i sortować datę ostatniego udanego logowania członków i administratorów. Rozróżniane są konta nieutworzone, bez logowania i niedostępne dane; kolory wskazują upływ czasu.
- v2.0.1 : Wnioski o zmianę nicku i daty urodzin są na górze zarządzania członkami; panel otwiera się automatycznie, gdy są oczekujące wnioski. W strefie członków statystyki VS i darowizn noszą teraz nazwy Historia VS i Historia darowizn. W administracji sekcje noszą teraz nazwy Zarządzanie harmonogramem, Zarządzanie członkami i Konta serwisu.
- v2.0.0 : Wspólna nawigacja dla gości, członków i administratorów zgodnie z uprawnieniami; profil osobisty, domyślnie własne wyniki, daty dzień/miesiąc oraz zatwierdzanie urodzin przez innego R4/R5. Hasło tymczasowe konfigurowane na serwerze.

## v1.59.0
- Czytelniejsze tygodnie odniesienia, spójne formatowanie liczb i rejestr korekt celów.

## Adresy panelu administracji
- v1.58.1 : Naprawiono pętlę przekierowań podczas otwierania panelu administracyjnego na Netlify.
- v1.57.57 : Strony administracyjne znajdują się pod /admin/. Poprzednie adresy przekierowują do odpowiednich stron.

## Tłumaczenia historii i średnie dla pociągów
- v1.57.56 : Poprawiono tłumaczenia starszych wpisów. Ręczne listy są sortowane według liczników do niedzieli i z uwzględnieniem co najmniej tygodnia członkostwa.

## Nagłówki informacji o wydaniach
- v1.57.55 : Poprawiono tytuł historii według funkcji w językach czeskim i arabskim.

## Sortowanie na listach ręcznego wyboru do pociągów
- v1.57.54 : W obu pociągach listy maszynistów i VIP-ów są sortowane według średnich tygodniowych dla ról, a następnie według pseudonimu. Członkowie bez prawidłowej daty dołączenia są umieszczani za osobami z obliczalną średnią. Oba liczniki i automatyczny przydział pozostają bez zmian.

## Wielojęzyczne informacje o wydaniach
- v1.57.53 : Obie pełne historie są wyświetlane w wybranym języku. Tekst arabski czyta się od prawej do lewej, a przy braku tłumaczenia wyświetlana jest wersja francuska.

## Zarządzanie pociągami
- Prototypy z 2–3 grudnia: zarządzanie członkami i pociągami, widok miesięczny, ręczny wybór, wykluczenie R4 i dwóch poprzednich tygodni; poprawka rotacji R4.
- Tactical V24–26: ogłoszenie w wybranym języku, automatyczny zapis harmonogramu, informacje o urodzinach.
- Tactical V30–36: dwa pociągi dziennie, obsługa konfliktów urodzinowych, tydzień rankingu i ostrzeżenia losowania.
- v1.56.4: dedykowany ręczny selektor.
- v1.57.21–27: ogłoszenie w trzech kolumnach, kolory dni, styl Premium i umiejscowienie urodzin.
- v1.57.31–40: źródło dla każdego miejsca, liczniki historyczne, statystyki według stażu, urodziny poza obliczeniami, sprawiedliwość 25%, osobne liczniki i sortowanie kontekstowe.
- v1.57.41–47: początkowa blokada J+14 zastąpiona przez S-2, zwijane bloki, automatyczne ustawienia i wyrównania.
- v1.58.5 : Zielony znacznik oznacza standardowe generowanie, a trzy wiersze legendy są wyrównane.
- v1.58.4 : Czerwona ramka i wykrzyknik oznaczają pełne ponowne generowanie planu pociągu.
- v1.58.3 : Ręczne przydzielenie miejsca członkowi o randze od R1 do R3 przesuwa kolejkę R4. Objaśnienie opisuje działanie obu przycisków.
- v1.58.2 : Standardowe generowanie zachowuje ręczne przydziały w pociągu. Opcja „Wygeneruj wszystko od nowa” zastępuje zwykłe ręczne przydziały po potwierdzeniu.
- v1.57.63 : Losowanie obsadza możliwie najwięcej dostępnych miejsc. Urodziny przesuwają kolejkę R4, a urodziny z 29 lutego obchodzi się 28 lutego w latach nieprzestępnych.

## Zarządzanie członkami
- v1.58.6 : Widok wyników łączy profil członka, rankingi darowizn i VS oraz historię pociągów.
- v1.58.3 : Lista członków pokazuje aktywne filtry i liczbę wyników.
- Prototypy z 2 grudnia: filtry, osobny formularz dodawania, potwierdzenie usunięcia i migracja członków/pociągów.
- Tactical V48: kolejka zapisu zmian członków.
- v1.53.2–3: cofanie usunięcia i dostosowanie układu.
- v1.55.7 (wariant): obsługa zmiany nazwy.
- v1.57.28–30: szczegóły mobilne, liczniki według roli, wskaźnik zapisu i uproszczone wyszukiwanie.

## Rankingi i OCR
- v1.59.0 : Porównuj wyniki graczy i sojuszu, śledź cele z datą i przeglądaj dowody w osobnym archiwum OCR. Tabela sojuszu jest czytelniejsza i dostępny jest serbski zapis łaciński.
- v1.58.7 : Zrzuty są przesyłane podczas skanowania i przypisywane po zatwierdzeniu. W widokach darowizn i VS można pobrać źródła tygodnia.
- v1.58.6 : Oryginalne obrazy OCR są przechowywane w prywatnym archiwum dostępnym w widoku wyników.
- Tactical V39–41: import zrzutów, rozpoznawanie wierszy, przegląd miejsc i wyników, wykrywanie niepewności.
- Tactical V44–46: konsolidacja według miejsca, czyszczenie rankingów i kontrola niespójności.
- v1.56: osobne strony VS i darowizn oraz monitorowanie historii.
- v1.56.7–11: wykrywanie osobistych zrzutów, dopasowanie pseudonimów i raport odczytu.
- v1.57.0–4: pamięć OCR, odczyt zgrupowanych wyników, diagnostyka i dopasowanie wyników.
- v1.57.7–11: mediana, cele i wyróżnianie wyników, historia.
- v1.57.12–18: odtworzenie bloków darowizn, konsolidacja obserwacji, odczyt miejsc i odzyskiwanie niepewnych miejsc.
- v1.57.20: dodatkowe poprawki odczytu.

## Desert Storm
- Prototypy z 3 grudnia: dwie fazy, cele, wspólna rezerwa i mobilny oddział, zachowanie przydziałów i eksport obrazu.
- Archiwa z 4 grudnia: publiczne wielojęzyczne narzędzie, udostępnianie edytowalnych kopii, selektor drużyny, ergonomia i eksport mobilny; oficjalna integracja i zwijany skład.
- Tactical V3–22: legenda, notatki, skład w tabeli, poprawki kadrowania i tłumaczenia eksportu.
- v1.53: etykiety faz.
- v1.55–55.6: szybki przydział, kody pozycji, legenda statusu, powiększenie i nomenklatura.
- v1.56.5–6: wyświetlanie list bojowych i kodów pozycji.

## Wydarzenia i powiadomienia
- Archiwa z 2 grudnia: wielokolorowe wydarzenia, diabelskie alerty, wybór powiadomień i zegar ST; warianty zegara czasu rzeczywistego i kompaktowego.
- Archiwa z 4 grudnia: grupowanie alertów i poprawka przycisków.
- v1.49: obecność modułów kalendarza, potwierdzonych wydarzeń, zegara i push.

## Administracja i bezpieczeństwo
- v1.57.58 : Kłódka obok przycisku Motyw otwiera panel administracji z użyciem bieżącej sesji i uprawnień.
- Archiwa z 2–4 grudnia: konta imienne, rezygnacja ze wspólnego kodu, ręczne zarządzanie administratorami, jednakowe uprawnienia i ochrona konta adminldr1.
- v1.51–53.3: historia aktywności, przywracanie, prezentacja zmian i oznaczenia przywróceń.
- v1.57.41–42: ochrona historii pociągów po stronie interfejsu; zabezpieczenie SQL udostępniane osobno.
- v1.57.44: zintegrowane informacje o wersjach; v1.57.48–51: historia funkcjonalna i skonsolidowana chronologia bez nakładania się zakresów.

## Interfejs i języki
- Archiwa z 2–4 grudnia: wspólny język spośród dziewięciu, jednolita nawigacja mobilna, harmonizacja motywów i ikon.
- Tactical V27–29: menu boczne, sterowanie językiem i motywem, wyświetlanie wersji.
- v1.49–50: nawigacja i menu mobilne, zarządzanie tłem i oknem modalnym.
- v1.57.36: lokalizacja motywów i statystyk.
- v1.57.43–47: zwijane bloki i wyrównanie ustawień oraz wykresów.

## Symulatory i narzędzia
- Archiwum z 4 grudnia: przywrócenie legendy gwiazdek UR/SSR symulatora.
- v1.49: obecność symulatora, kalkulatora skrzyń, tajnych zadań i katalogu serwerów; początkowa data ich utworzenia nie jest ustalona.

## Infrastruktura
- v1.58.0 : Ta wersja łączy rotację R4, zoptymalizowane losowanie pociągów, chronione udostępnianie Desert Storm i kontrole publikacji. Turnstile pozostaje wyłączony.
- v1.57.64 : Udostępnianie Desert Storm korzysta z chronionych funkcji i zachowuje ważne linki. Logowanie może używać Turnstile po konfiguracji w Supabase Auth.
- v1.57.62 : Poprawiono zegar administracji, uzupełniono brakujące etykiety i zaostrzono kontrole publikacji. Jeśli nie uda się wczytać rankingów, harmonogram wraca do ostatniego wczytanego tygodnia. Losowanie korzysta wyłącznie z rankingów z poprzedniego tygodnia.
- v1.57.61 : Wspólne obliczanie daty w module pociągów, dokumentacja, kontrole i sprawdzone pakowanie wersji produkcyjnej.
- v1.57.60 : Tło Premium jest w osobnym folderze, co ułatwi dodanie innych stylów ogłoszeń.
- v1.57.59 : Arkusze stylów zebrano w /styles/. Usunięto nieużywane obrazy i osobną stronę demonstracyjną ogłoszenia pociągu.
- v1.57.58 : Skrypty pogrupowano według modułów. Netlify nadal przekierowuje dawne adresy panelu administracji.
- Archiwum migracji członków/pociągów z 2 grudnia: skrypty migracji do PROD.
- v1.49: obecne moduły bazy danych, uwierzytelniania, manifestu i service worker.
- Archiwa potwierdzają stany kodu, a nie daty wdrożeń ani powodzenie migracji.
