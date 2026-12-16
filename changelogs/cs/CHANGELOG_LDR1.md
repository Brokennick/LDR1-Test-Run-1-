# LDR1 — Chronologie změn

Aktuální verze: 2.1.17. Rozsahy označují funkční cykly, nikoli jediné vydání. Data nasazení nejsou stanovena. Starší milníky vycházejí z předchozí funkční analýzy, jejíž některé části jsou stále založeny na názvech prototypů.

## v2.1.17 — Výběr písma
- Kompaktní překryvná nabídka s vyhledáváním a náhledem.

## v2.1.16 — Knihovna písem
- Třicet místních písem WOFF2, vyhledávání, náhledy, kurzíva a rozestupy.

## v2.1.15 — Magnetická vodítka
- Odpovídající texty obou vlaků se zarovnají na účaří s tyrkysovým vodítkem.

## v2.1.14 — Styly plakátů
- Ostřejší text Premium, místní písma, styly prvků a magnetická vodítka.

## v2.1.13 — Sdílené šablony
- Knihovna R4/R5 s revizemi, soukromými pozadími a chráněnou původní šablonou Premium.

## v2.1.12 — Šablony plakátů
- Nabídka tvorby má větší náhled. Šablony Premium ukládají viditelnost a vlastní text.

## v2.1.11 — Vlakové plakáty
- Vyberte pozadí Premium a upravte text. PNG zachová původní rozměry.

## v2.1.10 — Kalendář
- Jedna značka pro každého hráče a den zobrazí všechna hlášení.

## v2.1.9 — Nepřítomnosti
- Seznam členů, rotace R4 a Desert Storm ukazují současné i budoucí nepřítomnosti. Denní upozornění u vlaků nemění přiřazení.
- Upravený plakát Premium, přímý náhled a přizpůsobivé tabulky. Přístup členů vyžaduje aktivaci na serveru.

## v2.1.8 — Výkon VS
- Štítky a graf zobrazují dotčené dny. Stejné značky v kalendáři jsou seskupeny a tlačítko zdrojů je čitelnější.

## v2.1.7 — Historie VS
- Úplná nepřítomnost a omezená aktivita se zobrazují po týdnech beze změny skóre.

## v2.1.6 — Přepracování a optimalizace OCR — VS a dary
- Hromadný import na mobilu: okamžitá binární kopie, náhradní dekódování a archivace přes místní HTTP. Diagnostika je ve výchozím stavu skrytá. Bez změn SQL.
- Rozpoznávání pořadí a skóre, paměť OCR, kontextové ověření, diagnostika JSON, mezipaměť a přesný percentil, adaptivní paralelizace se sekvenčním režimem na mobilních zařízeních. Korunky pouze pro VIP pozice. Bez změn SQL.
- Nezávislé čtení probíhá paralelně na vhodných zařízeních bez dalších workerů. Sekvenční režim na mobilních zařízeních nebo při omezených zdrojích, případně přes ?ocr=sequential. Přidána diagnostika souběhu; pravidla rozpoznávání a SQL beze změny.
- Přesný výpočet percentilu na kopii hodnot jasu bez změny pořadí pixelů. Mezipaměť, rozpoznávání, validace a SQL beze změny.
- Dodatečné potvrzení darů pomocí shodných čtení, počtu číslic a spolehlivých mezí; potvrzení pozic mezi opěrnými body na jednom snímku. Nezachycené koncové pozice se odlišují od chyb. Rozpoznávání, výkon a SQL beze změny.
- Dodatečné potvrzení skóre na základě tří shodných čtení, dvou s dostatečnou kladnou jistotou, potvrzeného počtu číslic, spolehlivého pořadí a identity a konzistentních mezí. Zbývající upozornění zůstávají. Rozpoznávání, výkon a SQL beze změny.
- Místní export JSON řádků OCR, důkazů, alternativ, upozornění, ručních oprav a výkonu. Rozpoznávání beze změny. Bez změn SQL.
- Místní přehled časů etap, volání Tesseract a souběžných přenosů s kopírováním a exportem JSON. Rozpoznávání a ověřování beze změn. Bez změn SQL.
- Společné hranice skóre pro obnovu a ověření, potvrzení pořadí podle spolehlivých sousedních řádků a zohlednění shodných čtení. Věrohodné nejasnosti spouštějí cílené opakované čtení; odmítnuté výsledky zůstávají v diagnostice. Diagnostika pořadí ve VS. Bez změn SQL.
- Společné vyhodnocení důkazů pro pořadí, identity a skóre VS a darů. Potvrzená skóre lze předvybrat v rámci spolehlivých mezí; neslučitelné alternativy zůstávají v diagnostice. Uložená přiřazení jsou zachována. Bez změn SQL.
- Uložená přiřazení se znovu používají bez prahu podobnosti, po přesných jménech a aliasech. Chybějící cíle a nejednoznačné shody zůstávají blokovány. Bez změn SQL.
- Přesné shody mají přednost; nejisté shody vyžadují kontrolu a duplicity se nepřiřazují libovolně. Přidána diagnostika identity. Bez změn SQL.
- Zjednodušená konsolidace OCR: izolace podezřelých skóre, využití shodných čtení a kontrola duplicitních identit. Bez změn SQL.
- Diagnostika skóre je dostupná pro dary a VS. Po sloučení lze spustit cílené opakované čtení; opravy vyžadují ruční kontrolu. Bez změn SQL.
- Nesrovnalosti mezi dvěma spolehlivými sousedními pozicemi spustí nové čtení skóre. Opravy vyžadují shodná čtení a ruční kontrolu. Bez změn SQL.
- Rekonstrukce pořadí využívá také surové výsledky čtení a potvrzené sekvence. Konflikty mezi pozorováními se posuzují pomocí spolehlivých sousedních skóre. Alternativy a mezery zůstávají zachovány. Bez změn SQL.
- Zjištěná pořadí se zachovávají bez přečíslování podle skóre. Dostatečně potvrzené sekvence umožňují opravit jednotlivé chyby a zachovat mezery. Nejednoznačná skóre vyžadují kontrolu. Bez změn SQL.

## v2.1.1 — Návrat k běžné navigaci
- Režim samostatné stránky je dostupný v Administrace > Řešení problémů pouze pro administrátory. Tlačítko návratu obnoví trvalou navigaci v aktuálním modulu i v již samostatných relacích. Bez změn SQL nebo aplikačních pravidel.

## v2.1.0 — Trvalé identity členů, navigace a základ CSS
- Vlaky, rotace R4/R5 a oficiální přiřazení Desert Storm používají ID členů a zachovávají historické názvy. Nabídka a lišta zůstávají při změně modulu; samostatné stránky zůstávají dostupné. Společné styly jsou sjednoceny. Jsou nutné migrace 19–22 a DS; produkční ověření zbývá provést.
- Oficiální přiřazení DS lze propojit s ID členů pomocí stávajícího ukládání po kontrole revize a uložených jmen. Navigace načítá původní moduly v izolovaném rámci stejného původu; nabídka a lišta zůstávají na místě s možností návratu na samostatnou stránku.
- Losování, vyloučení, statistiky a historie vlaků i rotace R4/R5 používají ID členů. Historické přezdívky jsou zachovány a ruční volby mají při běžném generování přednost.

## v2.0.9 — Správa nepřítomností
- Členové hlásí, upravují a ruší nepřítomnost nebo omezenou aktivitu bez schválení. R4/R5 mohou jednat i za člena a prohlížet týdenní či měsíční plán s vyhledáváním a historií. Obě data včetně podle času serveru, upozornění na překryv, záznam autora a posledního editora, zachované zrušené záznamy a zabezpečený přístup. Vyžaduje migraci 18. Bez automatických změn vlaků, DS nebo cílů.

## v2.0.8 — Korejština
- Korejština je jedenáctým jazykem veřejného, členského a administračního rozhraní, exportu obrázků, nastavení a místních testů oznámení i obou historií verzí. Deset stávajících jazyků a zobrazení arabštiny zprava doleva zůstává zachováno. Korejská push oznámení odesílaná serverem je ještě nutné ověřit.

## v2.0.7 — Profil a výkonnost členů
- Moje výkonnost již nenačítá ani nezobrazuje historii vlaků, která zůstává dostupná v sekci Moje vlaky a v administraci. Můj osobní profil sdružuje žádosti o změnu přezdívky a narozenin do sekce vyžadující schválení R4/R5, oddělené od zabezpečení účtu. Formuláře, schvalování a oprávnění zůstávají beze změny.
- Správa členů: přizpůsobitelný sloupec Poslední aktivita s řazením, filtrováním podle data, indikátorem přítomnosti a automatickou aktualizací. Pouze jeden časový údaj na účet, aktualizovaný při skutečném používání nejvýše jednou za dvě minuty; bez historie aktivity. Vyžaduje migraci 17.

## v2.0.6 — Kategorie síly T1
- Moje T1 zobrazuje pět motivačních kategorií, anonymní rozložení skupiny bez individuálního žebříčku, vlastní kategorii a účast. Počítají se pouze hodnoty aktivních členů aktualizované před méně než 21 dny. Nastavení (R4/R5): čtyři hranice v milionech, původně 10 / 20 / 35 / 50 M, upravitelné bez kvót, s kontrolou, historií a ochranou před souběžnými úpravami. Osobní pokrok za 30 dní využívá poslední dostupné měření k danému datu, pokud existuje. Migrace 16: přístup prostřednictvím zabezpečených funkcí; individuální síly ostatních členů zůstávají soukromé. DS nadále používá skutečnou sílu.

## v2.0.5 — Síla T1 a předběžné přiřazení DS
- Členové zadávají vlastní sílu T1; oprávnění R4/R5 spravují sílu všech aktivních členů. Historie s daty a upozornění od 21 dnů. Předběžné přiřazení Desert Storm podle pořadí a strategie V1, upravitelný náhled P1/P2 bez zámků a automatického převzetí předchozího plánu, počty obsazení a potvrzení před uložením. Filtry stavu T1, počítadla a řazení podle přezdívky, síly nebo data. Pole T1 používá formát 31.86 s viditelnou jednotkou M a jasným příkladem. Kompaktní pole obsahuje M vpravo od hodnoty.
- Přepínatelné hodiny mezi časem serveru a místním časem s volbou uloženou v prohlížeči; časy upozornění a událostí se řídí režimem ST/LT s převodem podle data a označením změny dne. Data kalendáře, uložené údaje a plánování oznámení zůstávají v čase serveru. Horní lišta se zalamuje bez překrývání a sestava DS se přizpůsobí dostupné šířce bez vodorovného posouvání.
- Mobilní záhlaví zachovává nabídku a hodiny na stejném řádku; ovládací prvky Desert Storm jsou vycentrované a zarovnané. Členská sekce nabízí Můj výkon (Hráč, Aliance, Historie VS, Historie darů), Moje vlaky (osobní historie a budoucí přiřazení označená jako změnitelná a nezapočítaná do součtů) a poznámky k vydání přesunuté ze správy.
- Známé omezení: horní lišta může při některých středních šířkách stále zabírat tři řádky; sjednocení CSS je plánováno na pozdější verzi.
- Osobní profil byl přesunut do členské sekce; prázdná sekce nastavení byla odstraněna.

## v2.0.4 — Jednotná správa členů a účtů
- Účty se spravují v profilu člena s posledním přihlášením a aliasem pro přihlášení/OCR. Povýšení na R4/R5 zůstává výslovné; snížení hodnosti zachová účet bez ručních omezení. Nezávislé správce lze propojit ručně.
- Kompaktní seznam členů s nastavením sloupců uloženým v zařízení a postranním panelem se třemi kartami (informace, webový účet a vlaky). Filtry a řazení zůstávají dostupné; oprávnění beze změny.
- Kompaktnější seznam členů na počítači i mobilu, přirozené posouvání stránky, filtry stavu účtu a mobilní řazení. Neznámé hodnosti jsou označeny bez změny dat nebo oprávnění.

## v2.0.3 — Responzivní zobrazení a přihlášení
- Historie výkonu a žebříčky členů se přizpůsobí úzkým obrazovkám; upraveny byly rotace R4 a přihlašovací formuláře. Zprávy rozlišují nesprávné údaje, limity pokusů a technické chyby, aniž by prozrazovaly existenci účtu.

## v2.0.2 — Poslední přihlášení k účtům
- Správci mohou zobrazit a seřadit poslední úspěšná přihlášení členů a správců. Nevytvořené účty, účty bez přihlášení a nedostupná data se rozlišují; barvy označují stáří.

## v2.0.1 — Přednostní žádosti o změnu
- Žádosti o změnu přezdívky a narozenin jsou nahoře ve správě členů; panel se automaticky otevře, pokud existují nevyřízené žádosti. V členské sekci se sledování VS a darů přejmenovává na Historie VS a Historie darů. V administraci se sekce nyní jmenují Správa plánování, Správa členů a Účty webu.

## v2.0.0 — Sjednocený komunitní portál
- Společná navigace pro návštěvníky, členy a správce podle oprávnění; osobní profil, výchozí výběr vlastního výkonu, datum den/měsíc a schvalování narozenin jiným R4/R5. Dočasné heslo nastavitelné na serveru.

## v1.59.0 — Analýza výkonu
- Přehlednější referenční týdny, jednotný formát čísel a protokol oprav cílů.
- Porovnávejte výkony hráčů a aliance, sledujte cíle s datem a vyhledávejte podklady v archivu OCR. Tabulka aliance je přehlednější a k dispozici je srbština v latince.

## v1.58.7 — Archivy importů OCR
- Snímky se nahrávají při skenování a při potvrzení se přiřadí k žebříčku. Přehledy darů a VS umožňují stáhnout podklady týdne.

## v1.58.6 — Výkon hráče
- Přehled výkonu spojuje profil člena, žebříčky darů a VS a historii vlaků.
- Původní snímky OCR se ukládají do soukromého archivu dostupného v přehledu výkonu.

## v1.58.5 — Legenda vlaku
- Zelené zaškrtnutí označuje standardní generování a všechny tři řádky legendy jsou zarovnané.

## v1.58.4 — Generování plánu vlaku
- Červený rámeček a vykřičník označují úplné přegenerování plánu vlaku.

## v1.58.3 — Posun rotace R4
- Ruční přidělení místa členovi s hodností R1 až R3 posune pořadí R4. Popis vysvětluje, co jednotlivá tlačítka zachovají nebo nahradí.
- Seznam členů zobrazuje aktivní filtry a počet výsledků.

## v1.58.2 — Ruční přidělení ve vlaku
- Standardní generování zachovává ruční přidělení ve vlaku. Volba „Vygenerovat vše znovu“ po potvrzení nahradí běžná ruční přidělení.

## v1.58.1 — Přístup ke správě
- Opravena smyčka přesměrování při otevření správy na Netlify.

## v1.58.0 — Konsolidace a dlouhodobá údržba
- Tato verze spojuje rotaci R4, optimalizované losování vlaku, zabezpečené sdílení Desert Storm a kontroly vydání. Turnstile zůstává deaktivován.

## v1.57.64 — Zabezpečení před vydáním
- Sdílení Desert Storm používá zabezpečené funkce a zachovává platné odkazy. Přihlášení může používat Turnstile po nastavení Supabase Auth.

## v1.57.63 — Pravidla vlaku a kontroly vydání
- Losování obsadí co nejvíce platných míst. Narozeniny posunou místo v rotaci R4 a narozeniny z 29. února se v nepřestupném roce slaví 28. února.

## v1.57.62 — Závěrečné technické opravy
- Opraveny hodiny správy, doplněny chybějící popisky a zpřísněny kontroly vydání.
- Pokud se žebříčky nepodaří načíst, plán se vrátí na poslední načtený týden. Losování používá pouze žebříčky z předchozího týdne.

## v1.57.61 — Technická konsolidace
- Společný výpočet data v modulu vlaků, dokumentace, kontroly a ověřené balení produkční verze.

## v1.57.60 — Prémiová grafika vlaku
- Prémiové pozadí má vlastní složku pro snazší přidávání dalších stylů oznámení.

## v1.57.59 — Uspořádání stylů
- Soubory stylů jsou seskupeny v /styles/. Nepoužívané obrázky a samostatná ukázka oznámení vlaku byly odebrány.

## v1.57.58 — Přístup ke správě z veřejného webu
- Zámek vedle tlačítka Motiv otevře správu s využitím stávající relace a oprávnění.
- Skripty jsou seskupeny podle modulů. Netlify nadále přesměrovává původní adresy správy.

## v1.57.57 — Adresy stránek správy
- Stránky správy jsou seskupeny pod /admin/. Původní adresy přesměrovávají na odpovídající stránky.

## v1.57.56 — Překlady historie a průměry vlaků
- Byly opraveny překlady starších záznamů. Ruční výběr se řadí podle počtů do neděle s minimální dobou členství jeden týden.

## v1.57.55 — Nadpisy poznámek k vydání
- Opraven název historie podle funkcí v češtině a arabštině.

## v1.57.54 — Řazení v seznamech pro ruční výběr do vlaků
- U obou vlaků se seznamy strojvedoucích a VIP řadí podle týdenních průměrů pro jednotlivé role a poté podle přezdívky. Členové bez platného data vstupu následují za členy s vypočitatelnými průměry. Obě počítadla i automatické přiřazování zůstávají zachovány.

## v1.57.53 — Vícejazyčné poznámky k vydání
- Obě úplné historie se zobrazují ve zvoleném jazyce. Arabština se zobrazuje zprava doleva a při chybějícím překladu se použije francouzština.

## v1.57.48 → v1.57.52 — Rozšíření poznámek k vydání
- Rozšíření historie o starší archivy a následné uspořádání podle funkcí.
- Sloučená chronologie otevřená ve výchozím nastavení; zobrazení podle funkcí jako druhá možnost.
- Oprava překryvů: každá verze patří do jediného chronologického bloku.
- Zjednodušené názvy: zobrazí se pouze poslední verze cyklu, podrobný rozsah po rozbalení.

## v1.57.45 → v1.57.47 — Nastavení a ergonomie vlaků
- Sloučení rotace R4 a spravedlivého přidělování do sbalitelného bloku, ve výchozím nastavení zavřeného.
- Automatické ukládání platných hodnot; odstranění tlačítek Uložit.
- Dva sloupce na PC, jeden na mobilu; stav uložen místně.
- Zarovnání polí, nadpisů a grafů; celkový průměr ve společném přehledu.

## v1.57.44 — Zavedení poznámek k vydání
- Vytvoření stránky Nastavení > Poznámky k vydání a začlenění protokolu změn do webu.

## v1.57.41 → v1.57.43 — Ochrana a prohlížení vlaků
- Uzamčení týdnů S-2 a starších; předchozí, aktuální a budoucí týdny zůstávají upravitelné. Původní lhůta J+14 (den +14) je nahrazena tímto týdenním pravidlem.
- Zámky a vypnutí příslušných úprav a generování; volitelná ochrana SQL distribuovaná samostatně.
- Týdenní přidělování a měsíční zobrazení lze sbalit nezávisle, s místním uložením stavu.

## v1.57.37 → v1.57.40 — Spravedlnost a výběr příjemců
- Narozeniny vyřazeny z běžných počítadel a omezení; oprava konfliktů a varování.
- Víkendové losování R2/R3: výchozí podíl 75 % náhody a 25 % spravedlnosti podle deficitu vlaků na měsíc členství; nastavitelná váha.
- Samostatná počítadla strojvedoucího a VIP, kontextové řazení podle role v prioritních skupinách a poté abecedně.

## v1.57.31 → v1.57.36 — Historie a statistiky vlaků
- Individuální původ přidělení (ruční, automatický nebo neznámý), uložený v slot_origins.
- Bývalí členové vyřazeni z ručního výběru; neaktivní členové nadále dostupní ručně.
- Počítadla omezená do konce aktuálního týdne, bez budoucích týdnů.
- Sbalitelné statistiky podle měsíce vstupu a délky členství, filtry stavu a role; spolehlivější inicializace.
- Překlad statistik a výběru motivů do všech devíti jazyků.

## v1.57.28 → v1.57.30 — Ergonomie správy členů
- Mobilní podrobnosti, počítadla strojvedoucího, VIP a celkem.
- Ukazatel uložení vedle přezdívky a zjednodušené hledání.

## v1.57.23 → v1.57.27 — Plakát Premium
- Zavedení ilustrovaného stylu Premium, výběru stylu a ukázkové stránky.
- Jednotné ilustrované pozadí na výšku 1024 × 1536; optimalizace kalendáře a textů.
- Úprava okna generování a narozeninových zmínek u příslušného dne.

## v1.57.21 → v1.57.22 — Oznámení dvou denních vlaků
- Kalendář se třemi sloupci: den, vlak 1 a vlak 2; strojvedoucí a VIP pod sebou.
- Barvy podle dne: růžová pondělí/úterý, azurová středa, červená čtvrtek/pátek, žlutá sobota/neděle.

## v1.57.12 → v1.57.20 — Zvýšení spolehlivosti OCR žebříčků
- Rekonstrukce bloků darů, konsolidace pozorování, kontrola konfliktů pořadí a obnovení nejistých pořadí.
- Úpravy čtení skóre a diagnostiky; podrobnosti v1.57.19 nebyly odděleně zjištěny.

## v1.57.7 → v1.57.11 — Sledování žebříčků
- Medián, cíle a zvýraznění výsledků; zobrazení historie.

## v1.57.0 → v1.57.6 — Paměť a diagnostika OCR
- Paměť rozpoznávání, čtení seskupených skóre, diagnostika a párování skóre.

## v1.56 → v1.56.11 — Sledování VS/darů a OCR
- Samostatné stránky sledování, ruční výběr, lepší rozpoznávání přezdívek a snímků obrazovky.
- Bojové seznamy Desert Storm a kódy pozic.

## v1.55 → v1.55.7 — Mapa Desert Storm
- Rychlé přidělení, kódy pozic, legenda, přiblížení a nomenklatura; zpracování přejmenování členů v jedné variantě.

## v1.51 → v1.54 — Historie a ergonomie
- Historie aktivity, obnovení, zobrazení rozdílů, vrácení odstranění a úprava rozhraní členů.

## v1.49 → v1.50 — Navigace
- Mobilní menu a společná navigace; první dostupná číslovaná základní verze.

## Tactical V24 → V48 — Vlaky, navigace a OCR
- Vícejazyčná oznámení, automatické ukládání, narozeniny, dvojitý vlak, varování, import OCR a kontrola žebříčků.

## Tactical V2 → V22 — Taktická mapa
- Vývoj legendy, poznámek, sestavy a exportů.

## Prototypy z 2.–4. prosince 2026
- Správa členů a vlaků, oznámení, administrace, motivy a veřejný, následně oficiální Desert Storm.
