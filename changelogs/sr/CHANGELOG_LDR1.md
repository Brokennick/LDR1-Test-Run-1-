# LDR1 — Hronologija izmena

Trenutna verzija: 2.1.17. Udaljenosti se odnose na funkcionalne cikluse, a ne na niti jedno izdanje. Datumi postavljanja nisu utvrđeni. Starije prekretnice izvlače se na prethodnoj funkcionalnoj analizi, od kojih su neki elementi i dalje zasnovani na prototipovskim naslovima.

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

## v2.0.9 — Upravljanje odsustvima
- Članovi prijavljuju, menjaju i otkazuju odsustvo ili smanjenu aktivnost bez odobrenja. R4/R5 mogu to uraditi u ime člana i pregledati nedeljni ili mesečni plan sa pretragom i istorijom. Oba datuma su uključena prema vremenu servera, uz upozorenje na preklapanje, evidenciju prijavioca i poslednjeg urednika, čuvanje otkaza i bezbedan pristup. Potrebna migracija 18. Bez automatskih promena vozova, DS-a ili ciljeva.

## v2.0.8 — Korejski jezik
- Korejski je dodat kao jedanaesti jezik javnog, članskog i administratorskog interfejsa, izvoza slika, podešavanja i lokalnog testa obaveštenja i obe istorije izdanja. Sačuvani su prethodnih deset jezika i prikaz arapskog zdesna nalevo. Potrebno je još proveriti push obaveštenja na korejskom koja šalje server.

## v2.0.7 — Profil i učinak članova
- Moj učinak više ne učitava niti prikazuje istoriju vozova, koja ostaje dostupna u odeljku Moji vozovi i administraciji. Moj lični profil grupiše zahteve za promenu nadimka i rođendana u odeljak koji zahteva odobrenje R4/R5, odvojen od bezbednosti naloga. Obrasci, odobrenja i dozvole ostaju nepromenjeni.
- Upravljanje članovima: prilagodljiva kolona Poslednja aktivnost sa sortiranjem, filtriranjem po datumu, indikatorom prisutnosti i automatskim osvežavanjem. Samo jedna vremenska oznaka po nalogu, ažurirana najviše jednom u dva minuta tokom stvarnog korišćenja; bez istorije aktivnosti. Potrebna je migracija 17.

## v2.0.6 — Kategorije snage T1
- Moja T1 prikazuje pet motivacionih kategorija, anonimnu grupnu raspodelu bez pojedinačnog rangiranja, sopstvenu kategoriju i učešće. Računaju se samo snage aktivnih članova ažurirane pre manje od 21 dana. Podešavanja (R4/R5): četiri praga u milionima, početno 10 / 20 / 35 / 50 M, izmenjiva bez kvota, uz proveru, istoriju i zaštitu od istovremenih izmena. Lični napredak za 30 dana koristi poslednje dostupno merenje na taj datum, ako postoji. Migracija 16: pristup putem zaštićenih funkcija; pojedinačne snage drugih članova ostaju privatne. DS i dalje koristi stvarnu snagu.

## v2.0.5 — Snaga T1 i predodela DS
- Članovi unose sopstvenu snagu T1; ovlašćeni R4/R5 upravljaju snagom svih aktivnih članova. Istorija sa datumima i upozorenje od 21. dana. Predodela za Desert Storm prema rangu i strategiji V1, izmenjiv pregled P1/P2 bez zaključavanja ili automatskog preuzimanja prethodnog plana, brojači popunjenosti i potvrda pre čuvanja. T1 filteri po statusu, brojači i sortiranje po nadimku, snazi ili datumu. Polje T1 koristi format 31.86 sa vidljivom oznakom M i jasnim primerom. Kompaktno polje sadrži oznaku M desno od vrednosti.
- Sat sa prebacivanjem između serverskog i lokalnog vremena, uz čuvanje izbora u pregledaču; termini upozorenja i događaja prate režim ST/LT, uz preračun prema datumu i oznaku promene dana. Datumi kalendara, sačuvani podaci i zakazivanje obaveštenja ostaju u serverskom vremenu. Gornja traka se prelama bez preklapanja, a sastav DS se prilagođava dostupnoj širini bez horizontalnog pomeranja.
- Mobilno zaglavlje zadržava meni i sat u istom redu; komande Desert Storm su centrirane i poravnate. Prostor za članove sadrži Moj učinak (Igrač, Savez, Istorija VS, Istorija donacija), Moji vozovi (lična istorija i buduće dodele označene kao promenljive i izuzete iz zbirova) i beleške o izdanjima premeštene iz administracije.
- Poznato ograničenje: gornja traka i dalje može zauzimati tri reda pri nekim srednjim širinama; objedinjavanje CSS-a ostaje za kasniju verziju.
- Lični profil je premešten u prostor za članove; prazan odeljak podešavanja je uklonjen.

## v2.0.4 — Objedinjeno upravljanje članovima i nalozima
- Nalozi se uređuju u profilu člana uz poslednju prijavu i alias za prijavu/OCR. Unapređenje u R4/R5 ostaje izričito; smanjenje ranga čuva nalog ako nema ručnih ograničenja. Nezavisni administratori mogu se ručno povezati.
- Kompaktna lista članova sa izborom kolona koji se pamti na uređaju i bočnim panelom sa tri kartice (informacije, nalog sajta i vozovi). Filteri i sortiranje ostaju dostupni; dozvole su nepromenjene.
- Kompaktniji spisak članova na računaru i telefonu, prirodno pomeranje stranice, filteri stanja naloga i sortiranje na telefonu. Nepoznati rangovi su označeni bez promene podataka ili prava.

## v2.0.3 — Prilagodljiv prikaz i prijava
- Istorija učinka i rangiranje članova prilagođavaju se uskim ekranima; rotacija R4 i obrasci za prijavu su poboljšani. Poruke razlikuju neispravne podatke, ograničenja pokušaja i tehničke greške bez otkrivanja da li nalog postoji.

## v2.0.2 — Poslednja prijava na naloge
- Administratori mogu pregledati i sortirati poslednju uspešnu prijavu članova i administratora. Razlikuju se nenapravljeni nalozi, nalozi bez prijave i nedostupni podaci; boje označavaju koliko je vremena prošlo.

## v2.0.1 — Prioritetni zahtevi za promenu
- Zahtevi za promenu nadimka i rođendana prikazuju se na vrhu upravljanja članovima; panel se automatski otvara kada ima zahteva na čekanju. U prostoru za članove praćenje VS i donacija preimenovano je u Istorija VS i Istorija donacija. U administraciji se odeljci sada zovu Upravljanje rasporedom, Upravljanje članovima i Nalozi sajta.

## v2.0.0 — Jedinstveni portal zajednice
- Zajednička navigacija za posetioce, članove i administratore prema dozvolama; lični profil, sopstveni učinak kao podrazumevani izbor, datumi dan/mesec i odobravanje rođendana od strane drugog R4/R5. Privremena lozinka podesiva na serveru.

## v1.59.0 — Analiza učinka
- Jasnije referentne nedelje, ujednačen format brojeva i evidencija ispravki ciljeva.
- Uporedite učinak igrača i saveza, pratite ciljeve po nedeljama i pregledajte dokaze u zasebnoj OCR arhivi. Tabela članova ima odvojene prikaze za donacije i VS, a sajt je dostupan i na srpskom jeziku.

## v1.58.7 — OCR uvoz arhiva
- Snimanje se učitava tokom skeniranja i prikačilo se kada je redosled potvrđen. VS Praćenje može da preuzme nedeljno izvore.

## v1.58.6 - Igrački nastup
- Pogled na predstavu okuplja profile svakog člana, poklone i VS Rangeri i istorija treniranja.
- Original OCR Snimači su arhivirani privatno i mogu se otvoriti iz Performance.

## v1.58.5 - Legenda voza.
- Zeleni provereni markeri standardne generacije, i sve tri linije legende su poravnate.

## v1.58.4 - Generacija vozova.
- Crveni obrise i znak uzvika naglašavaju regeneraciju punog rasporeda.

## v1.58.3 — R4 odgoda rotacija
- Ručni zadatak čina R1–R3 član plaća R4 Legenda objašnjava koji zadatak svaka generacija drži ili zamenjuje.
- Lista članova pokazuje aktivne filtere i broj rezultata.

## v1.58.2 - Ručni zadatak voza
- Standardna generacija čuva ručne zadatke voza. “Regenerišite sve” zamenjuje uobičajene ručne zadatke posle potvrde.

## v1.58.1 Pristup administraciji
- Popravljena preusmerena petlja pri otvaranju administracije Netlify.

## v1.58.0 — Konsolidacija i dugoročno održavanje
- Ovo oslobađanje spaja R4 Rotacija i optimizacija voza, sigurna. Desert Storm Deljenje i otpuštanje čekova.

## v1.57.64 - Obezbeđenje pre puštanja.
- Desert Storm deljenje koristi osigurane funkcije i održava valjane linkove radeći. Prijavljivanje može koristiti Turnstile jednom Supabase Aut je podešen.

## v1.57.63 - Voz je zakon i čekove za puštanje.
- Izvlačenje ispunjava što više mogućih mesta. Rođendani odlažu R4 slot za rotaciju i rođendani za prestupni dan primećuju se 28. februara u nezrelim godinama.

## v1.57.62 - Konačne tehničke popravke
- Popravio sam administracijski sat, popunio sam nedostajuće etikete i zategao čekove za oslobađanje.
- Ako se redosledi ne učitavaju, raspored se vraća u prethodnu nedelju. Izvlači se samo na rancu od prethodne nedelje.

## v1.57.61 - Tehnička konsolidacija
- Izračunavanje rasporeda u modulu voza, dokumentacija, provera i provera proizvodne opreme.

## v1.57.60 - Premium vlaka umetnina
- Premium pozadina ima odan imenik za buduće stilove najavljivanja.

## v1.57.59 — Organizacija za stilske preglede
- Stajlstipovi su grupisani pod stilom/. Neiskorišćene slike i samostalan demo saopstenja voza su uklonjeni.

## v1.57.58 — Administrativna prečica na javnom mestu
- Zaključavanje pored dugmeta Tema otvara administraciju koristeći postojeću sesiju i dozvolu.
- Skripte grupisane modulom. Netlify nastavlja da preusmerava bivše administracijske URL-ove.

## v1.57.57 - Administrativne rute
- Administrativne stranice su grupisane pod /admin/. Prethodne adrese preusmerene na odgovarajuće strane.

## v1.57.56 - Istorijski prevod i proseci vozova
- Ispravljeni prevodi starih unosa iz istorije. Ručno sortiranje se računa do nedelje i minimum vremena članstva od nedelju dana.

## v1.57.55 — Objavite naslove bilješki
- Ispravio naslov istorije na češkom i arapskom jeziku.

## v1.57.54 - Sortiranje u ručnom berača vozova
- Za oba voza, vozača i VIP meniji sortirani po sedmičnim prosecima za svaku ulogu, zatim po nadimku. Članovi bez valjanog datuma pridruživanja pojavljuju se posle članova sa kalkulabilnim prosekom. I brojači i automatski zadatak su sačuvani.

## v1.57.53 — Bilješke višejezičnog izdanja
- Oba kompletna istorije prate odabrani jezik, sa desno-na-levo šou za arapski i francuski fallback ako je prevod nedostupan.

## v1.57.48 → v1.57.52 - Proširenje zakrpe nota
- Proširiti istoriju na starije arhive, a onda je organizovati po obeležju.
- Konsolidirana vremenska linija je podrazum ijevano otvorena; prikaz mogućnosti dostupan kao drugi.
- Rešeno preklapanja: svaka verzija pripada jednom hronološkom bloku.
- Pojednostavljeni naslovi: samo je posljednja verzija ciklusa prikazana, s detaljnim opsegom vidljivim pri proširenju.

## v1.57.45 → v1.57.47 - Postavke voza i upotrebljivost
- Grupirano R4 Rotacija i poštenje u rasklopivi blok, zatvoren po defaultu.
- Automatsko čuvanje ispravne vrijednosti; ukloni Sačuvaj dugmad.
- Dve kolone na radnoj površini, jedna na mobilnom, a država je uskladištena lokalno.
- Poravnanana polja, naslovi i grafikoni; ukupni prosečan u zajedničkom rezimeu.

## v1.57.44 - Uvod u zakrpe zabeleške
- Napravila je stranicu za podešavanje > Patch notes i integrisala dnevnik promene na sajt.

## v1.57.41 → v1.57.43 - Zaštita voza i gledanje
- Zaključani nedeljama S-2 i ranim; prethodne, sadašnje i buduće nedelje ostaju uređivane. Ovo nedeljno pravilo zamenjuje početni J+14 (dan +14).
- Zaključaj ikone i onemogućavaj zahvaćene uređivanje i generisanje; opcionalna SQL zaštita odvojeno raspoređena.
- Nedeljni zadatak i mesečni pregled nezavisno se spajaju, sa stalnošću lokalne države.

## v1.57.37 → v1.57.40 — Izbor fernessa i korisnika
- Rođendani isključeni iz normalnih brojača i ograničenja; korigirani sukobi i upozorenja.
- Vikend R2/R3 ždrijeb: 75% nasumičnosti i 25% pravednosti, po pravilu, na osnovu deficita voza mesec dana članstva; podesive težine.
- Odvojeni vozač i VIP Brojači, kontekstno osetljivi sortiranje po ulozi unutar prioritetnih grupa, zatim abecedni red.

## v1.57.31 → v1.57.36 - Istorija vozova i statistika
- Individualno poreklo zadataka (obično, automatsko ili nepoznato), čuvano u slot_originama.
- Bivši članovi isključeni iz ručnog berača; neaktivni članovi ostaju ručno na raspolaganju.
- Brojači ograničeni na kraj tekuće nedelje, isključujući buduće nedelje.
- Sabirajuće statistike pridruživanjem meseca i članstva, filtera statusa i uloga; pouzdanije inicijalizovanje.
- Prevedena statistika i birač tema na svih devet jezika.

## v1.57.28 → v1.57.30 - Upotrebljivost za upravljanje članstvom
- Mobilni, vozaču, VIP i totalni brojači.
- Sačuvaj pokazatelj pored nadimka i pojednostavi pretragu.

## v1.57.23 → v1.57.27 — Premium poster
- Uveden je ilustrovani Premium stil, stil berača i demo stranica.
- Jednostruka ilustrirana pozadina u 1024 × 1536 portret formatu; optimizirani kalendar i tekst.
- Prilagodio dijalog generacija i rođendansko pominjanje u blizini relevantnog dana.

## v1.57.21 → v1.57.22 - Najava dvaju vozova dnevno
- Trostruki kalendar: dan, voz 1 i voz 2; vozač i VIP -Slagao.
- Boje danju: roze ponedeljak/utorak, cijanska sreda, crveni četvrtak/petak, žuta subota/nedelja.

## v1.57.12 → v1.57.20 - Unapređen red OCR pouzdanost
- Rekonstruisani blokovi donacija, konsolidovana otkrića, provereni sukobi činova i povratili nesigurne redove.
- Prilagođeno čitanje rezultata i dijagnostiku; detalj v1.57.19 Nije izolovan.

## v1.57.7 → v1.57.11 - Praćenje činova
- Medijan, cilj i istaknuti rezultati; istorijski šou.

## v1.57.0 → v1.57.6 — OCR memorijske i dijagnostičke
- Prepoznavanje memorije, ocene iz grupe za čitanje, dijagnostika i rezultat.

## v1.56 → v1.56.11 — VS/ Praćenje donacija i OCR
- Odvojene stranice za praćenje, ručno odabiranje, poboljšani nadimak i prepoznavanje screenshota.
- Desert Storm Borbene liste i kodovi za poziciju.

## v1.55 → v1.55.7 — Desert Storm mapa
- Brz zadatak, pozicione šifre, legendu, zum i nomenklaturu; rukovanje članom u jednoj varijanti.

## v1.51 → v1.54 — Istorija i upotrebljivost
- Istorija aktivnosti, obnova, prikaz razlika, brisanje i prilagođavanje međusklopa članova.

## v1.49 → v1.50 Navigacija
- Mobilni meni i zajednička navigacija; prva dostupna baza.

## Taktički V24 > V48 — Vozovi, navigacija i OCR
- Višejezične najave, automatsko spašavanje, rođendani, dvostruki vozovi, upozorenja, OCR Pregled uvoza i rangiranja.

## Taktička V2 > V22 — taktička mapa
- Evolucija legende, beleške, kompozicija i izvoz.

## Prototipi od 2.4. decembar 2026.
- Član i rukovodstvo vozovima, obaveštenja, administracija, teme i javnost, a zatim i zvanični Desert Storm.
