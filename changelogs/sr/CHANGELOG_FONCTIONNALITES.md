# LDR1 — Pregled funkcija

Trenutna verzija: 2.1.17. Razmaci grupišu identifikovane promene; oni ne garantuju iscrpnu atributaciju na svaku subverziju. Imenovani prototipovi su opisani iz njihovih naslova i konteksta; brojevne prekretnice se baziraju na simbolima dodatim kodu i postojećim bilješkama. Nije potvrđen datum postavljanja PROD testova ili rasporeda.

## v2.1.17 — Izbor fonta
- Kompaktni preklopni meniji sa pretragom i pregledom.

## v2.1.16 — Biblioteka fontova
- Trideset lokalnih WOFF2 fontova sa pretragom, pregledom, kurzivom i razmakom.

## v2.1.15 — Magnetne vođice
- Odgovarajući tekstovi oba voza poravnavaju se po osnovnoj liniji uz cijan vođicu.

## v2.1.14 — Stilovi plakata
- Oštriji Premium tekst, lokalni fontovi, stilovi elemenata i magnetne vođice.

## v2.1.13 — Zajednički šabloni
- Biblioteka R4/R5 sa revizijama, privatnim pozadinama i zaštićenim originalnim Premium šablonom.

## v2.1.12 — Šabloni plakata
- Meni za generisanje ima veći pregled. Premium šabloni čuvaju vidljivost i prilagođene tekstove.

## v2.1.11 — Plakati vozova
- Izaberi Premium pozadinu i pomeri tekst. PNG zadržava izvorne dimenzije.

## v2.1.10 — Raspored
- Jedan simbol po igraču i danu otvara sve odgovarajuće prijave.

## v2.1.9 — Odsustva
- Lista članova, rotacija R4 i Desert Storm prikazuju trenutna i buduća odsustva. Dnevne oznake vozova ne menjaju zaduženja.
- Ažurirani Premium poster, direktan prikaz slika i prilagodljive tabele. Pristup članova zahteva aktivaciju na serveru.

## v2.1.8 — VS učinak
- Oznake i grafikon prikazuju obuhvaćene dane. Isti simboli su grupisani, a dugme za izvore je čitljivije.

## v2.1.7 — VS istorija
- Potpuna odsustva i smanjena aktivnost prikazuju se po nedeljama bez promene rezultata.

## v2.1.6 — Unapređenje i optimizacija OCR-a — VS i donacije
- Grupni uvoz na mobilnom: trenutna binarna kopija, rezervno dekodiranje i arhiviranje preko lokalnog HTTP-a. Dijagnostika je podrazumevano skrivena. Bez SQL izmena.
- Prepoznavanje rangova i rezultata, OCR memorija, kontekstualna validacija, JSON dijagnostika, keširanje i tačan percentil, adaptivna paralelizacija sa sekvencijalnim režimom na mobilnim uređajima. Krune samo za VIP rangove. Bez SQL izmena.
- Nezavisna čitanja paralelno na odgovarajućim uređajima bez dodatnih radnika. Sekvencijalni režim na mobilnim uređajima ili uz ograničene resurse, odnosno preko ?ocr=sequential. Dodata dijagnostika konkurentnosti; pravila prepoznavanja i SQL nepromenjeni.
- Tačno izračunavanje percentila na kopiji vrednosti luminanse uz očuvanje redosleda piksela. Keš, prepoznavanje, validacija i SQL bez promena.
- Dodatna potvrda donacija pomoću podudarnih očitavanja, broja cifara i pouzdanih granica; potvrda rangova između referenci na istom snimku. Nezabeleženi završni rangovi razlikuju se od grešaka. Prepoznavanje, performanse i SQL bez promena.
- Dodatna potvrda rezultata na osnovu tri podudarna očitavanja, od kojih dva imaju dovoljnu pozitivnu pouzdanost, potvrđenog broja cifara, pouzdanog ranga i identiteta i doslednih granica. Preostala upozorenja se zadržavaju. Prepoznavanje, performanse i SQL bez promena.
- Lokalni JSON izvoz OCR redova, dokaza, alternativa, upozorenja, ručnih ispravki i performansi. Prepoznavanje nepromenjeno. Bez SQL izmena.
- Lokalni izveštaj o trajanju faza, Tesseract pozivima i paralelnim slanjima, uz kopiranje i JSON izvoz. Prepoznavanje i provera bez promena. Bez SQL izmena.
- Zajedničke granice rezultata za oporavak i proveru, potvrda ranga pomoću pouzdanih susednih redova i usaglašenih očitavanja. Uverljive nejasnoće pokreću ciljano ponovno očitavanje; odbačena očitavanja ostaju u dijagnostici. Dijagnostika rangova u VS. Bez SQL izmena.
- Zajednička procena dokaza za rangove, identitete i rezultate VS i donacija. Potvrđeni rezultati mogu biti unapred izabrani u pouzdanim granicama; neusklađene alternative ostaju u dijagnostici. Sačuvana povezivanja se zadržavaju. Bez SQL izmena.
- Sačuvana povezivanja se ponovo koriste bez praga sličnosti, nakon tačnih imena i aliasa. Nedostajući ciljevi i dvosmislena povezivanja ostaju blokirani. Bez SQL izmena.
- Tačna podudaranja imaju prednost; nesigurna zahtevaju proveru, a duplikati se ne dodeljuju proizvoljno. Dodata je dijagnostika identiteta. Bez SQL izmena.
- Pojednostavljena OCR konsolidacija: izdvajanje sumnjivih rezultata, korišćenje podudarnih očitavanja i provera duplikata. Bez SQL izmena.
- Dijagnostika rezultata dostupna je za donacije i VS. Nakon objedinjavanja moguće je ciljano ponovno očitavanje; ispravke zahtevaju ručnu proveru. Bez SQL izmena.
- Nedosledni rezultati između dva pouzdana susedna ranga pokreću ponovno očitavanje. Ispravke zahtevaju podudarna očitavanja i ručnu proveru. Bez SQL izmena.
- Rekonstrukcija rangova koristi i sirova očitavanja i potvrđene sekvence. Konflikti između očitavanja procenjuju se pomoću pouzdanih susednih rezultata. Alternative i prazna mesta se čuvaju. Bez SQL izmena.
- Očitani rangovi se zadržavaju bez ponovnog numerisanja prema bodovima. Dovoljno potvrđene sekvence omogućavaju ispravku pojedinačnih grešaka i očuvanje praznina. Dvosmisleni rezultati zahtevaju proveru. Bez SQL izmena.

## v2.1.1 — Povratak na uobičajenu navigaciju
- Režim samostalne stranice dostupan je samo administratorima u Administracija > Rešavanje problema. Dugme za povratak obnavlja trajnu navigaciju u trenutnom modulu, uključujući već samostalne sesije. Nema izmena SQL-a ni poslovne logike.

## v2.1.0 — Trajni identiteti članova, navigacija i CSS osnova
- Vozovi, R4/R5 rotacija i zvanične Desert Storm dodele koriste ID članova uz očuvanje istorijskih imena. Meni i traka ostaju pri promeni modula; samostalne stranice su i dalje dostupne. Zajednički stilovi su usklađeni. Potrebne su migracije 19–22 i DS; provera u produkciji još predstoji.
- Zvanične DS rasporede moguće je povezati sa ID-jevima članova putem postojećeg čuvanja nakon provere revizije i sačuvanih imena. Navigacija učitava prethodne module u izolovanom okviru istog porekla; meni i traka ostaju na mestu, uz mogućnost povratka na samostalnu stranicu.
- Izvlačenja, izuzeća, statistika i istorija vozova, kao i rotacija R4/R5, koriste ID članova. Istorijski nadimci ostaju sačuvani, a ručni izbori imaju prednost pri redovnom generisanju.

## Jedinstveni portal zajednice
- v2.0.9 : Članovi prijavljuju, menjaju i otkazuju odsustvo ili smanjenu aktivnost bez odobrenja. R4/R5 mogu to uraditi u ime člana i pregledati nedeljni ili mesečni plan sa pretragom i istorijom. Oba datuma su uključena prema vremenu servera, uz upozorenje na preklapanje, evidenciju prijavioca i poslednjeg urednika, čuvanje otkaza i bezbedan pristup. Potrebna migracija 18. Bez automatskih promena vozova, DS-a ili ciljeva.
- v2.0.8 : Korejski je dodat kao jedanaesti jezik javnog, članskog i administratorskog interfejsa, izvoza slika, podešavanja i lokalnog testa obaveštenja i obe istorije izdanja. Sačuvani su prethodnih deset jezika i prikaz arapskog zdesna nalevo. Potrebno je još proveriti push obaveštenja na korejskom koja šalje server.
- v2.0.7 : Moj učinak više ne učitava niti prikazuje istoriju vozova, koja ostaje dostupna u odeljku Moji vozovi i administraciji. Moj lični profil grupiše zahteve za promenu nadimka i rođendana u odeljak koji zahteva odobrenje R4/R5, odvojen od bezbednosti naloga. Obrasci, odobrenja i dozvole ostaju nepromenjeni. Upravljanje članovima: prilagodljiva kolona Poslednja aktivnost sa sortiranjem, filtriranjem po datumu, indikatorom prisutnosti i automatskim osvežavanjem. Samo jedna vremenska oznaka po nalogu, ažurirana najviše jednom u dva minuta tokom stvarnog korišćenja; bez istorije aktivnosti. Potrebna je migracija 17.
- v2.0.6 : Moja T1 prikazuje pet motivacionih kategorija, anonimnu grupnu raspodelu bez pojedinačnog rangiranja, sopstvenu kategoriju i učešće. Računaju se samo snage aktivnih članova ažurirane pre manje od 21 dana. Podešavanja (R4/R5): četiri praga u milionima, početno 10 / 20 / 35 / 50 M, izmenjiva bez kvota, uz proveru, istoriju i zaštitu od istovremenih izmena. Lični napredak za 30 dana koristi poslednje dostupno merenje na taj datum, ako postoji. Migracija 16: pristup putem zaštićenih funkcija; pojedinačne snage drugih članova ostaju privatne. DS i dalje koristi stvarnu snagu.
- v2.0.5 : Članovi unose sopstvenu snagu T1; ovlašćeni R4/R5 upravljaju snagom svih aktivnih članova. Istorija sa datumima i upozorenje od 21. dana. Predodela za Desert Storm prema rangu i strategiji V1, izmenjiv pregled P1/P2 bez zaključavanja ili automatskog preuzimanja prethodnog plana, brojači popunjenosti i potvrda pre čuvanja. T1 filteri po statusu, brojači i sortiranje po nadimku, snazi ili datumu. Sat sa prebacivanjem između serverskog i lokalnog vremena, uz čuvanje izbora u pregledaču; termini upozorenja i događaja prate režim ST/LT, uz preračun prema datumu i oznaku promene dana. Datumi kalendara, sačuvani podaci i zakazivanje obaveštenja ostaju u serverskom vremenu. Gornja traka se prelama bez preklapanja, a sastav DS se prilagođava dostupnoj širini bez horizontalnog pomeranja. Polje T1 koristi format 31.86 sa vidljivom oznakom M i jasnim primerom. Kompaktno polje sadrži oznaku M desno od vrednosti. Mobilno zaglavlje zadržava meni i sat u istom redu; komande Desert Storm su centrirane i poravnate. Prostor za članove sadrži Moj učinak (Igrač, Savez, Istorija VS, Istorija donacija), Moji vozovi (lična istorija i buduće dodele označene kao promenljive i izuzete iz zbirova) i beleške o izdanjima premeštene iz administracije. Poznato ograničenje: gornja traka i dalje može zauzimati tri reda pri nekim srednjim širinama; objedinjavanje CSS-a ostaje za kasniju verziju. Lični profil je premešten u prostor za članove; prazan odeljak podešavanja je uklonjen.
- v2.0.4 : Nalozi se uređuju u profilu člana uz poslednju prijavu i alias za prijavu/OCR. Unapređenje u R4/R5 ostaje izričito; smanjenje ranga čuva nalog ako nema ručnih ograničenja. Nezavisni administratori mogu se ručno povezati. Kompaktna lista članova sa izborom kolona koji se pamti na uređaju i bočnim panelom sa tri kartice (informacije, nalog sajta i vozovi). Filteri i sortiranje ostaju dostupni; dozvole su nepromenjene. Kompaktniji spisak članova na računaru i telefonu, prirodno pomeranje stranice, filteri stanja naloga i sortiranje na telefonu. Nepoznati rangovi su označeni bez promene podataka ili prava.
- v2.0.3 : Istorija učinka i rangiranje članova prilagođavaju se uskim ekranima; rotacija R4 i obrasci za prijavu su poboljšani. Poruke razlikuju neispravne podatke, ograničenja pokušaja i tehničke greške bez otkrivanja da li nalog postoji.
- v2.0.2 : Administratori mogu pregledati i sortirati poslednju uspešnu prijavu članova i administratora. Razlikuju se nenapravljeni nalozi, nalozi bez prijave i nedostupni podaci; boje označavaju koliko je vremena prošlo.
- v2.0.1 : Zahtevi za promenu nadimka i rođendana prikazuju se na vrhu upravljanja članovima; panel se automatski otvara kada ima zahteva na čekanju. U prostoru za članove praćenje VS i donacija preimenovano je u Istorija VS i Istorija donacija. U administraciji se odeljci sada zovu Upravljanje rasporedom, Upravljanje članovima i Nalozi sajta.
- v2.0.0 : Zajednička navigacija za posetioce, članove i administratore prema dozvolama; lični profil, sopstveni učinak kao podrazumevani izbor, datumi dan/mesec i odobravanje rođendana od strane drugog R4/R5. Privremena lozinka podesiva na serveru.

## v1.59.0
- Jasnije referentne nedelje, ujednačen format brojeva i evidencija ispravki ciljeva.

## Administrativne rute
- v1.58.1 Otvaranje administracije: Netlify.
- v1.57.57 : Administrativne stranice su grupisane pod /admin/. Prethodne adrese preusmerene na odgovarajuće strane.

## Istorijski prevod i proseci vozova
- v1.57.56 : ispravljeni prevodi starih unosa iz istorije. Ručno sortiranje se računa do nedelje i minimum vremena članstva od nedelju dana.

## Objavi naslove bilješki
- v1.57.55 : Ispravio naslov istorije na češkom i arapskom jeziku.

## Sortiranje u ručnom beraču vozova
- v1.57.54 Za oba voza, vozač i VIP meniji sortirani po sedmičnim prosecima za svaku ulogu, zatim po nadimku. Članovi bez valjanog datuma pridruživanja pojavljuju se posle članova sa kalkulabilnim prosekom. I brojači i automatski zadatak su sačuvani.

## Bilješke višejezičnog izdanja
- v1.57.53 Oba kompletna istorije prate odabrani jezik, sa desno-na-levo šou za arapski i francuski fallback ako je prevod nedostupan.

## Uprava voza
- Prototipi od 23. decembra: upravljanje članom i vozom, mesečni pregled, ručno biranje, isključivanje za R4 i prethodne dve nedelje; korigovano R4 Rotacija.
- Taktički V2426: objava na biračkom jeziku, automatsko čuvanje rasporeda, spomeni na rođendan.
- Taktički V30 36: dva voza dnevno, rukovanje borbom za rođendan, rang nedelja i upozorenje.
- v1.56.4Posvećeni ručno birač.
- v1.57.2127: objava od tri koloma, boje po danu, stil premiuma i mesto rođendana.
- v1.57.3140: poreklo po slotu, istorijski brojači, statistike po trajanju članstva, rođendani isključeni iz proračuna, 25% fer, odvojeni brojači i kontekstno sortiranje.
- v1.57.4147: inicijal J+14 brava zamenjena S-2, savijajući blokovi, automatske postavke i poravnanje.
- v1.58.5 Zeleni provereni markeri standardne generacije, i sve tri linije legende su poravnate.
- v1.58.4 Crveni obrise i uzvik naglasiti puni raspored regeneracije.
- v1.58.3 : ručni zadatak čina R1–R3 član plaća R4 Legenda objašnjava koji zadatak svaka generacija drži ili zamenjuje.
- v1.58.2 Standardna generacija čuva ručne zadatke voza. “Regenerišite sve” zamenjuje uobičajene ručne zadatke posle potvrde.
- v1.57.63 : izvlačenje ispunjava što više mogućih mesta. Rođendani odlažu R4 slot za rotaciju i rođendani za prestupni dan primećuju se 28. februara u nezrelim godinama.

## Menadžment članstva
- v1.58.6 : Pogled na predstavu okuplja profile svakog člana, poklone i VS Rangeri i istorija treniranja.
- v1.58.3 Na listi članova su aktivni filteri i broj rezultata.
- Prototipi od 2. decembra: filteri, odvojeni formulari za dodavanje, potvrda brisanja i migracija članova/vlakova.
- Taktički V48: spremite red za izmene članova.
- v1.53.23: poništiti brisanje i prilagođavanje rasporeda.
- v1.55.7 Preimenuj rukovanje.
- v1.57.28«30: detalji mobilne telefonije, brojači po ulozi, čuvanje indikatora i pojednostavljena pretraga.

## Rankovi i OCR
- v1.59.0 : Uporedite učinak igrača i saveza, pratite ciljeve po nedeljama i pregledajte dokaze u zasebnoj OCR arhivi. Tabela članova ima odvojene prikaze za donacije i VS, a sajt je dostupan i na srpskom jeziku.
- v1.58.7 Hvata se za vreme skeniranja i prikače se kada se redigiranje potvrdi. VS Praćenje može da preuzme nedeljno izvore.
- v1.58.6 : Original OCR Snimači su arhivirani privatno i mogu se otvoriti iz Performance.
- Taktički V3941: uvoz ekrana, prepoznavanje redova, čin i rezultat, detekcija neizvesnosti.
- Taktički V4446: konsolidacija po činu, čišćenje rangova i provera nedoslednosti.
- v1.56: odvojeno VS i davanje i istorijsko praćenje.
- v1.56.711: detekcija ličnog screenshota, nadimak poklapanje i čitanje izveštaja.
- v1.57.0–4: OCR Memorija, grupno čitanje rezultata, dijagnostika i rezultat poklapanja.
- v1.57.711: medijan, cilj i naglašavanje rezultata, istorija.
- v1.57.1218: rekonstrukcija blokova donacija, konsolidacija nalaza, čitanje činova i oporavak nesigurnih činova.
- v1.57.20: dalja podešavanja čitanja.

## Desert Storm
- Prototipi od 3. decembra: dve faze, cilj, podeljena pričuva i mobilni odred, zadržani su zadaci i izvoz slike.
- Arhive od 4. decembra: višejezični javni alat, deljenje uređivačkih kopija, birač tima, upotrebljivost i mobilni izvoz; zvanična integracija i kolapsni sastav.
- Taktička V32: legenda, beleške, sastav zasnovan na tabeli, podešavanje podešavanja i prevod izvoza.
- v1.53: fazne etikete.
- v1.55–55.6: brzi zadatak, položajni kodovi, statusna legenda, zumiranje i nomenklatura.
- v1.56.56: prevođenje borbenih lista i pozicija.

## Događaji i obavijesti
- Arhive od 2. decembra: višebojni događaji, đavolska uzbuna, izbor obaveštenja i ST sat; pravo vreme i kompaktne varijante sata.
- Arhiva od 4. decembra: grupna uzbuna i ispravljena dugmad.
- v1.49: kalendar, potvrđeni događaji, sat i moduli za guranje prisutni.

## Administracija i bezbednost
- v1.57.58 : Zaključavanje pored dugmeta Tema otvara administraciju koristeći postojeću sesiju i dozvolu.
- Arhiva od 2-4 Decembra: imenovani račun, uklanjanje jedinstvenog koda, upravljanje ručnim administratorom, jednako pravo i zaštita administracijskog računa.
- v1.51–53.3: istorija aktivnosti, obnova, indikatori promene i obnove.
- v1.57.4142: zaštita od voza na strani, SQL zaštita odvojeno.
- v1.57.44: integralne beleške zakrpe; v1.57.4851: istorija karaktera i konsolidovana vremenska linija bez preklapanja.

## Sučelje i jezici
- Arhiva od 2-4 Decembra: zajednički jezik na devet jezika, jedinstvena mobilna navigacija, harmonizovane teme i ikone.
- Taktički V2729: bočni meni, kontrole jezika i teme, prikaz verzije.
- v1.4950: navigacijski i mobilni menu, pozadinski i modalni menadžment.
- v1.57.36: lokalizovane teme i statistike.
- v1.57.4347: preklopivi blokovi i poravnavanje postavki i grafikona.

## Simulatore i alate
- Arhiva od 4. decembra: Obnovila simulatorovu UR/SSR zvezdanu legendu.
- v1.49: simulator, prsni kalkulator, tajni zadaci i serverski imenik; njihov početni datum stvaranja nije utvrđen.

## Infrastruktura
- v1.58.0 Ovo oslobađanje spaja R4 Rotacija i optimizacija voza, sigurna. Desert Storm Deljenje i otpuštanje čekova.
- v1.57.64 : Desert Storm deljenje koristi osigurane funkcije i održava valjane linkove radeći. Prijavljivanje može koristiti Turnstile jednom Supabase Aut je podešen.
- v1.57.62 Popravljen je administrativni sat, ispunjene sučelje koje nedostaje i zategnute čekove za otpuštanje. Ako se redosledi ne učitaju, raspored se vraća u prošli učitani tjedan. Izvlači se koriste samo prethodne liste.
- v1.57.61 : proračunavanja rasporeda u voznom modulu, dokumentacije, provere i provere proizvodne kutije.
- v1.57.60 Premium pozadina ima odanu fasciklu za buduće stilove najavljivanja.
- v1.57.59 Stajlstipovi su grupisani pod stilom/. Neiskorišćene slike i samostalan demo saopstenja voza su uklonjeni.
- v1.57.58 Skripte grupisane modulom. Netlify nastavlja da preusmerava bivše administracijske URL-ove.
- Arhiva migracije članova/obuka od 2. decembra: migraciona skripta za PROD.
- v1.49: baza podataka, autentifikacija, moduli za manifeste i servisne radnike prisutni.
- Arhiva potvrđuje kodove, ne datume raspoređivanja ili uspešne migracije.
