# LDR1 — Historie podle funkcí

Aktuální verze: 2.1.17. Rozsahy sdružují zjištěné změny; nezaručují vyčerpávající přiřazení ke každé dílčí verzi. Pojmenované prototypy jsou popsány podle názvů a kontextu; číslované milníky vycházejí ze symbolů přidaných do kódu a stávajících poznámek. Žádný potvrzený test PROD ani datum nasazení.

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

## Sjednocený komunitní portál
- v2.0.9 : Členové hlásí, upravují a ruší nepřítomnost nebo omezenou aktivitu bez schválení. R4/R5 mohou jednat i za člena a prohlížet týdenní či měsíční plán s vyhledáváním a historií. Obě data včetně podle času serveru, upozornění na překryv, záznam autora a posledního editora, zachované zrušené záznamy a zabezpečený přístup. Vyžaduje migraci 18. Bez automatických změn vlaků, DS nebo cílů.
- v2.0.8 : Korejština je jedenáctým jazykem veřejného, členského a administračního rozhraní, exportu obrázků, nastavení a místních testů oznámení i obou historií verzí. Deset stávajících jazyků a zobrazení arabštiny zprava doleva zůstává zachováno. Korejská push oznámení odesílaná serverem je ještě nutné ověřit.
- v2.0.7 : Moje výkonnost již nenačítá ani nezobrazuje historii vlaků, která zůstává dostupná v sekci Moje vlaky a v administraci. Můj osobní profil sdružuje žádosti o změnu přezdívky a narozenin do sekce vyžadující schválení R4/R5, oddělené od zabezpečení účtu. Formuláře, schvalování a oprávnění zůstávají beze změny. Správa členů: přizpůsobitelný sloupec Poslední aktivita s řazením, filtrováním podle data, indikátorem přítomnosti a automatickou aktualizací. Pouze jeden časový údaj na účet, aktualizovaný při skutečném používání nejvýše jednou za dvě minuty; bez historie aktivity. Vyžaduje migraci 17.
- v2.0.6 : Moje T1 zobrazuje pět motivačních kategorií, anonymní rozložení skupiny bez individuálního žebříčku, vlastní kategorii a účast. Počítají se pouze hodnoty aktivních členů aktualizované před méně než 21 dny. Nastavení (R4/R5): čtyři hranice v milionech, původně 10 / 20 / 35 / 50 M, upravitelné bez kvót, s kontrolou, historií a ochranou před souběžnými úpravami. Osobní pokrok za 30 dní využívá poslední dostupné měření k danému datu, pokud existuje. Migrace 16: přístup prostřednictvím zabezpečených funkcí; individuální síly ostatních členů zůstávají soukromé. DS nadále používá skutečnou sílu.
- v2.0.5 : Členové zadávají vlastní sílu T1; oprávnění R4/R5 spravují sílu všech aktivních členů. Historie s daty a upozornění od 21 dnů. Předběžné přiřazení Desert Storm podle pořadí a strategie V1, upravitelný náhled P1/P2 bez zámků a automatického převzetí předchozího plánu, počty obsazení a potvrzení před uložením. Filtry stavu T1, počítadla a řazení podle přezdívky, síly nebo data. Přepínatelné hodiny mezi časem serveru a místním časem s volbou uloženou v prohlížeči; časy upozornění a událostí se řídí režimem ST/LT s převodem podle data a označením změny dne. Data kalendáře, uložené údaje a plánování oznámení zůstávají v čase serveru. Horní lišta se zalamuje bez překrývání a sestava DS se přizpůsobí dostupné šířce bez vodorovného posouvání. Pole T1 používá formát 31.86 s viditelnou jednotkou M a jasným příkladem. Kompaktní pole obsahuje M vpravo od hodnoty. Mobilní záhlaví zachovává nabídku a hodiny na stejném řádku; ovládací prvky Desert Storm jsou vycentrované a zarovnané. Členská sekce nabízí Můj výkon (Hráč, Aliance, Historie VS, Historie darů), Moje vlaky (osobní historie a budoucí přiřazení označená jako změnitelná a nezapočítaná do součtů) a poznámky k vydání přesunuté ze správy. Známé omezení: horní lišta může při některých středních šířkách stále zabírat tři řádky; sjednocení CSS je plánováno na pozdější verzi. Osobní profil byl přesunut do členské sekce; prázdná sekce nastavení byla odstraněna.
- v2.0.4 : Účty se spravují v profilu člena s posledním přihlášením a aliasem pro přihlášení/OCR. Povýšení na R4/R5 zůstává výslovné; snížení hodnosti zachová účet bez ručních omezení. Nezávislé správce lze propojit ručně. Kompaktní seznam členů s nastavením sloupců uloženým v zařízení a postranním panelem se třemi kartami (informace, webový účet a vlaky). Filtry a řazení zůstávají dostupné; oprávnění beze změny. Kompaktnější seznam členů na počítači i mobilu, přirozené posouvání stránky, filtry stavu účtu a mobilní řazení. Neznámé hodnosti jsou označeny bez změny dat nebo oprávnění.
- v2.0.3 : Historie výkonu a žebříčky členů se přizpůsobí úzkým obrazovkám; upraveny byly rotace R4 a přihlašovací formuláře. Zprávy rozlišují nesprávné údaje, limity pokusů a technické chyby, aniž by prozrazovaly existenci účtu.
- v2.0.2 : Správci mohou zobrazit a seřadit poslední úspěšná přihlášení členů a správců. Nevytvořené účty, účty bez přihlášení a nedostupná data se rozlišují; barvy označují stáří.
- v2.0.1 : Žádosti o změnu přezdívky a narozenin jsou nahoře ve správě členů; panel se automaticky otevře, pokud existují nevyřízené žádosti. V členské sekci se sledování VS a darů přejmenovává na Historie VS a Historie darů. V administraci se sekce nyní jmenují Správa plánování, Správa členů a Účty webu.
- v2.0.0 : Společná navigace pro návštěvníky, členy a správce podle oprávnění; osobní profil, výchozí výběr vlastního výkonu, datum den/měsíc a schvalování narozenin jiným R4/R5. Dočasné heslo nastavitelné na serveru.

## v1.59.0
- Přehlednější referenční týdny, jednotný formát čísel a protokol oprav cílů.

## Adresy stránek správy
- v1.58.1 : Opravena smyčka přesměrování při otevření správy na Netlify.
- v1.57.57 : Stránky správy jsou seskupeny pod /admin/. Původní adresy přesměrovávají na odpovídající stránky.

## Překlady historie a průměry vlaků
- v1.57.56 : Byly opraveny překlady starších záznamů. Ruční výběr se řadí podle počtů do neděle s minimální dobou členství jeden týden.

## Nadpisy poznámek k vydání
- v1.57.55 : Opraven název historie podle funkcí v češtině a arabštině.

## Řazení v seznamech pro ruční výběr do vlaků
- v1.57.54 : U obou vlaků se seznamy strojvedoucích a VIP řadí podle týdenních průměrů pro jednotlivé role a poté podle přezdívky. Členové bez platného data vstupu následují za členy s vypočitatelnými průměry. Obě počítadla i automatické přiřazování zůstávají zachovány.

## Vícejazyčné poznámky k vydání
- v1.57.53 : Obě úplné historie se zobrazují ve zvoleném jazyce. Arabština se zobrazuje zprava doleva a při chybějícím překladu se použije francouzština.

## Správa vlaků
- Prototypy z 2.–3. prosince: správa členů a vlaků, měsíční zobrazení, ruční výběr, vyloučení R4 a dvou předchozích týdnů; oprava rotace R4.
- Tactical V24–26: oznámení ve volitelném jazyce, automatické ukládání plánu, narozeninové zmínky.
- Tactical V30–36: dva vlaky denně, řešení narozeninových konfliktů, týden žebříčku a varování při losování.
- v1.56.4: samostatný ruční výběr.
- v1.57.21–27: oznámení se třemi sloupci, barvy podle dne, styl Premium a umístění narozenin.
- v1.57.31–40: původ každého místa, historická počítadla, statistiky podle délky členství, narozeniny mimo výpočet, spravedlnost 25 %, oddělená počítadla a kontextové řazení.
- v1.57.41–47: původní zámek J+14 nahrazen S-2, sbalitelné bloky, automatická nastavení a zarovnání.
- v1.58.5 : Zelené zaškrtnutí označuje standardní generování a všechny tři řádky legendy jsou zarovnané.
- v1.58.4 : Červený rámeček a vykřičník označují úplné přegenerování plánu vlaku.
- v1.58.3 : Ruční přidělení místa členovi s hodností R1 až R3 posune pořadí R4. Popis vysvětluje, co jednotlivá tlačítka zachovají nebo nahradí.
- v1.58.2 : Standardní generování zachovává ruční přidělení ve vlaku. Volba „Vygenerovat vše znovu“ po potvrzení nahradí běžná ruční přidělení.
- v1.57.63 : Losování obsadí co nejvíce platných míst. Narozeniny posunou místo v rotaci R4 a narozeniny z 29. února se v nepřestupném roce slaví 28. února.

## Správa členů
- v1.58.6 : Přehled výkonu spojuje profil člena, žebříčky darů a VS a historii vlaků.
- v1.58.3 : Seznam členů zobrazuje aktivní filtry a počet výsledků.
- Prototypy z 2. prosince: filtry, samostatný formulář přidání, potvrzení odstranění a migrace členů/vlaků.
- Tactical V48: fronta ukládání změn členů.
- v1.53.2–3: vrácení odstranění a úprava rozvržení.
- v1.55.7 (varianta): zpracování přejmenování.
- v1.57.28–30: mobilní podrobnosti, počítadla podle rolí, ukazatel uložení a zjednodušené hledání.

## Žebříčky a OCR
- v1.59.0 : Porovnávejte výkony hráčů a aliance, sledujte cíle s datem a vyhledávejte podklady v archivu OCR. Tabulka aliance je přehlednější a k dispozici je srbština v latince.
- v1.58.7 : Snímky se nahrávají při skenování a při potvrzení se přiřadí k žebříčku. Přehledy darů a VS umožňují stáhnout podklady týdne.
- v1.58.6 : Původní snímky OCR se ukládají do soukromého archivu dostupného v přehledu výkonu.
- Tactical V39–41: import snímků obrazovky, rozpoznávání řádků, kontrola pořadí a skóre, zjišťování nejistot.
- Tactical V44–46: konsolidace podle pořadí, vymazání žebříčků a kontrola nesrovnalostí.
- v1.56: samostatné stránky VS a darů a sledování historie.
- v1.56.7–11: detekce osobních snímků, párování přezdívek a zpráva o čtení.
- v1.57.0–4: paměť OCR, čtení seskupených skóre, diagnostika a párování skóre.
- v1.57.7–11: medián, cíle a zvýraznění výsledků, historie.
- v1.57.12–18: rekonstrukce bloků darů, konsolidace pozorování, čtení pořadí a obnovení nejistých pořadí.
- v1.57.20: další úpravy čtení.

## Desert Storm
- Prototypy z 3. prosince: dvě fáze, cíle, společná záloha a mobilní jednotka, zachování přidělení a export obrázku.
- Archivy ze 4. prosince: veřejný vícejazyčný nástroj, sdílení upravitelných kopií, výběr týmu, ergonomie a mobilní export; oficiální integrace a sbalitelná sestava.
- Tactical V3–22: legenda, poznámky, sestava v tabulce, úpravy rámování a překlady exportu.
- v1.53: popisky fází.
- v1.55–55.6: rychlé přidělení, kódy pozic, legenda stavu, přiblížení a nomenklatura.
- v1.56.5–6: zobrazení bojových seznamů a kódů pozic.

## Události a oznámení
- Archivy z 2. prosince: vícebarevné události, ďábelská upozornění, výběr oznámení a hodiny ST; varianty hodin v reálném čase a kompaktní.
- Archivy ze 4. prosince: seskupení upozornění a oprava tlačítek.
- v1.49: přítomnost modulů kalendáře, potvrzených událostí, hodin a push oznámení.

## Administrace a zabezpečení
- v1.57.58 : Zámek vedle tlačítka Motiv otevře správu s využitím stávající relace a oprávnění.
- Archivy z 2.–4. prosince: jmenné účty, zrušení jednotného kódu, ruční správa administrátorů, stejná práva a ochrana účtu adminldr1.
- v1.51–53.3: historie aktivity, obnovení, zobrazení změn a označení obnovení.
- v1.57.41–42: ochrana historie vlaků na straně rozhraní; ochrana SQL distribuována samostatně.
- v1.57.44: integrované poznámky k vydání; v1.57.48–51: funkční historie a konsolidovaná chronologie bez překryvů.

## Rozhraní a jazyky
- Archivy z 2.–4. prosince: společný jazyk z devíti jazyků, jednotná mobilní navigace, harmonizace motivů a ikon.
- Tactical V27–29: boční menu, ovládání jazyka a motivu, zobrazení verze.
- v1.49–50: navigace a mobilní menu, správa pozadí a modálního okna.
- v1.57.36: lokalizace motivů a statistik.
- v1.57.43–47: sbalitelné bloky a zarovnání nastavení a grafů.

## Simulátory a nástroje
- Archiv ze 4. prosince: obnovení legendy hvězd UR/SSR simulátoru.
- v1.49: přítomnost simulátoru, kalkulačky truhel, tajných úkolů a adresáře serverů; jejich původní datum vytvoření není stanoveno.

## Infrastruktura
- v1.58.0 : Tato verze spojuje rotaci R4, optimalizované losování vlaku, zabezpečené sdílení Desert Storm a kontroly vydání. Turnstile zůstává deaktivován.
- v1.57.64 : Sdílení Desert Storm používá zabezpečené funkce a zachovává platné odkazy. Přihlášení může používat Turnstile po nastavení Supabase Auth.
- v1.57.62 : Opraveny hodiny správy, doplněny chybějící popisky a zpřísněny kontroly vydání. Pokud se žebříčky nepodaří načíst, plán se vrátí na poslední načtený týden. Losování používá pouze žebříčky z předchozího týdne.
- v1.57.61 : Společný výpočet data v modulu vlaků, dokumentace, kontroly a ověřené balení produkční verze.
- v1.57.60 : Prémiové pozadí má vlastní složku pro snazší přidávání dalších stylů oznámení.
- v1.57.59 : Soubory stylů jsou seskupeny v /styles/. Nepoužívané obrázky a samostatná ukázka oznámení vlaku byly odebrány.
- v1.57.58 : Skripty jsou seskupeny podle modulů. Netlify nadále přesměrovává původní adresy správy.
- Archiv migrace členů/vlaků z 2. prosince: migrační skripty do PROD.
- v1.49: přítomny moduly databáze, autentizace, manifestu a service worker.
- Archivy dokládají stavy kódu, nikoli data nasazení ani úspěšnost migrací.
