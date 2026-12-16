# LDR1 — Cronologia modificărilor

Versiunea actuală: 2.1.17. Intervalele desemnează cicluri funcționale, nu o singură publicare. Datele implementărilor nu sunt stabilite. Etapele vechi reiau analiza funcțională anterioară, ale cărei elemente se bazează încă parțial pe titlurile prototipurilor.

## v2.1.17 — Selectoare de fonturi
- Meniuri suprapuse compacte cu căutare și previzualizare.

## v2.1.16 — Bibliotecă de fonturi
- Treizeci de fonturi WOFF2 locale, căutare, previzualizare, cursiv și spațiere.

## v2.1.15 — Ghiduri magnetice
- Textele echivalente ale celor două trenuri se aliniază pe linia de bază cu un ghid cyan.

## v2.1.14 — Stiluri de afiș
- Text Premium mai clar, fonturi locale, stiluri pe element și ghiduri magnetice.

## v2.1.13 — Modele partajate
- Bibliotecă R4/R5 cu revizii, fundaluri private și modelul Premium original protejat.

## v2.1.12 — Modele de afișe
- Meniul de generare oferă o previzualizare mai mare. Modelele Premium păstrează vizibilitatea și textele personalizate.

## v2.1.11 — Afișe de tren
- Alege un fundal Premium și mută textele. PNG-ul păstrează dimensiunile originale.

## v2.1.10 — Calendar
- Un simbol pe jucător și zi oferă acces la toate declarațiile.

## v2.1.9 — Absențe
- Lista membrilor, rotația R4 și Desert Storm arată absențele curente și viitoare. Alertele zilnice din trenuri nu schimbă repartizările.
- Afiș Premium actualizat, vizualizare directă și tabele adaptive. Accesul membrilor necesită activare pe server.

## v2.1.8 — Performanță VS
- Insignele și graficul indică zilele afectate. Simbolurile repetate sunt grupate, iar butonul surselor este lizibil.

## v2.1.7 — Istoric VS
- Absențele complete și activitatea redusă sunt marcate săptămânal, fără a modifica punctajele.

## v2.1.6 — Refacerea și optimizarea OCR — VS și donații
- Import multiplu mobil: copie binară imediată, decodare alternativă și arhivare compatibilă cu HTTP local. Diagnosticare ascunsă implicit. Fără modificări SQL.
- Recunoașterea pozițiilor și scorurilor, memoria OCR, validare contextuală, diagnostic JSON, cache și percentilă exactă, paralelizare adaptivă cu mod secvențial pe mobil. Coroane doar pentru pozițiile VIP. Fără modificări SQL.
- Citiri independente în paralel pe dispozitive compatibile, fără workeri suplimentari. Mod secvențial pe mobil sau cu resurse limitate, ori prin ?ocr=sequential. Diagnostic de concurență adăugat; regulile de recunoaștere și SQL rămân neschimbate.
- Calcul exact al percentilei pe o copie a luminanțelor, păstrând ordinea pixelilor. Cache-ul, recunoașterea, validarea și SQL rămân neschimbate.
- Confirmare suplimentară a donațiilor prin citiri concordante, număr de cifre și limite fiabile; confirmarea pozițiilor încadrate în aceeași captură. Pozițiile finale neobservate sunt diferențiate de erori. Recunoașterea, performanța și SQL rămân neschimbate.
- Confirmare suplimentară a scorurilor prin trei citiri concordante, două cu încredere pozitivă suficientă, număr de cifre confirmat, rang și identitate fiabile și limite coerente. Avertismentele rămase sunt păstrate. Recunoașterea, performanța și SQL rămân neschimbate.
- Export JSON local al rândurilor OCR, dovezilor, alternativelor, avertismentelor, corecțiilor manuale și performanței. Recunoaștere neschimbată. Fără modificări SQL.
- Raport local al duratelor etapelor, apelurilor Tesseract și încărcărilor paralele, cu copiere și export JSON. Recunoașterea și validarea rămân neschimbate. Fără modificări SQL.
- Limite comune de scor pentru recuperare și validare, confirmarea rangurilor prin rânduri vecine fiabile și citiri concordante. Ambiguitățile credibile declanșează o recitire țintită; citirile respinse rămân în diagnostic. Diagnostic de rang în VS. Fără modificări SQL.
- Evaluare comună a dovezilor pentru poziții, identități și scoruri VS și donații. Scorurile confirmate pot fi preselectate în limite fiabile; alternativele incompatibile rămân în diagnosticare. Asocierile salvate sunt păstrate. Fără modificări SQL.
- Asocierile salvate sunt reutilizate fără prag de similaritate, după numele exacte și aliasuri. Țintele absente și asocierile ambigue rămân blocate. Fără modificări SQL.
- Potrivirile exacte au prioritate; cele incerte necesită verificare, iar duplicatele nu sunt realocate arbitrar. Au fost adăugate diagnostice de identitate. Fără modificări SQL.
- Consolidare OCR simplificată: izolarea scorurilor suspecte, reutilizarea citirilor concordante și verificarea identităților duplicate. Fără modificări SQL.
- Diagnosticarea scorurilor este disponibilă pentru Donații și VS. După consolidare se poate declanșa o recitire țintită; corecțiile necesită verificare manuală. Fără modificări SQL.
- Scorurile incoerente între două poziții vecine fiabile declanșează o recitire. Corecțiile necesită citiri concordante și verificare manuală. Fără modificări SQL.
- Reconstrucția pozițiilor folosește și citirile brute și secvențele confirmate. Conflictele dintre observații sunt evaluate folosind scorurile vecine fiabile. Alternativele și pozițiile goale sunt păstrate. Fără modificări SQL.
- Pozițiile observate sunt păstrate fără renumerotare după scor. Secvențele suficient confirmate permit corectarea erorilor izolate și păstrarea golurilor. Scorurile ambigue necesită verificare. Fără modificări SQL.

## v2.1.1 — Revenire la navigarea normală
- Modul pagină separată este disponibil în Administrare > Depanare, doar pentru administratori. Un buton de revenire restabilește navigarea persistentă în modulul curent, inclusiv în sesiunile deja independente. Fără modificări SQL sau ale logicii de business.

## v2.1.0 — Identități permanente, navigare persistentă și bază CSS
- Trenurile, rotația R4/R5 și alocările oficiale Desert Storm folosesc ID-urile membrilor, păstrând denumirile istorice. Meniul și bara rămân la schimbarea modulului; paginile independente rămân disponibile. Stilurile comune sunt armonizate. Sunt necesare migrările 19–22 și DS; validarea în producție rămâne de efectuat.
- Alocările oficiale DS pot fi asociate cu ID-urile membrilor prin operația de salvare existentă, după verificarea reviziei și a numelor stocate. Navigarea încarcă modulele vechi într-un cadru izolat de aceeași origine; meniul și bara rămân pe loc, cu posibilitatea de a reveni la pagina independentă.
- Tragerile la sorți, excluderile, statisticile și istoricul trenurilor, precum și rotația R4/R5, folosesc ID-urile membrilor. Pseudonimele istorice sunt păstrate, iar selecțiile manuale au prioritate la generarea normală.

## v2.0.9 — Gestionarea absențelor
- Membrii declară, modifică și anulează absențe sau activitate redusă fără aprobare. R4/R5 pot acționa și în numele unui membru și consulta un calendar săptămânal sau lunar cu căutare și istoric. Date incluzive în ora serverului, avertizare la suprapunere, autor și ultim editor înregistrate, anulări păstrate și acces securizat. Necesită migrarea 18. Fără modificări automate ale trenurilor, DS sau obiectivelor.

## v2.0.8 — Limba coreeană
- Coreeana devine a unsprezecea limbă pentru interfețele publice, ale membrilor și de administrare, exporturile de imagini, setările și testele locale ale notificărilor și ambele istorice de versiuni. Se păstrează cele zece limbi existente și afișarea RTL pentru arabă. Notificările push trimise de server în coreeană rămân de verificat.

## v2.0.7 — Profilul și performanțele membrilor
- Performanța mea nu mai încarcă și nu mai afișează istoricul trenurilor, disponibil în continuare în Trenurile mele și în Administrare. Profilul meu personal grupează cererile de modificare a pseudonimului și a datei de naștere într-o secțiune care necesită aprobarea R4/R5, separată de securitatea contului. Formularele, aprobările și permisiunile rămân neschimbate.
- Administrarea membrilor: coloana Ultima activitate personalizabilă, cu sortare, filtrare după dată, indicator de prezență și actualizare automată. O singură dată pe cont, actualizată cel mult o dată la două minute în timpul utilizării reale; fără istoric de activitate. Necesită migrarea 17.

## v2.0.6 — Categorii de putere T1
- T1 mea afișează cinci categorii motivante, distribuția colectivă anonimă fără clasament individual, categoria proprie și participarea. Sunt luate în calcul doar puterile membrilor activi actualizate cu mai puțin de 21 de zile în urmă. Setări (R4/R5): patru praguri în milioane, inițial 10 / 20 / 35 / 50 M, modificabile fără cote, cu validare, istoric și protecție împotriva modificărilor simultane. Progresul personal pe 30 de zile folosește ultima măsurătoare disponibilă la acea dată, dacă există. Migrarea 16: acces prin funcții securizate; puterile individuale ale celorlalți membri rămân private. DS folosește în continuare puterea reală.

## v2.0.5 — Putere T1 și prealocare DS
- Membrii își introduc propria putere T1; R4/R5 autorizați gestionează puterile tuturor membrilor activi. Istoric datat și avertisment după 21 de zile. Prealocare Desert Storm după rang conform strategiei V1, previzualizare editabilă P1/P2 fără blocări sau reutilizarea automată a planului anterior, contoare de ocupare și confirmare înainte de salvare. Filtre T1 după stare, contoare și sortare după pseudonim, putere sau dată. Câmpul T1 folosește formatul 31.86, cu sufixul M vizibil și un exemplu clar. Câmpul compact integrează M în dreapta valorii.
- Ceas comutabil între ora serverului și ora locală, cu preferința salvată în browser; orele alertelor și evenimentelor urmează modul ST/LT, cu conversie în funcție de dată și indicarea schimbării zilei. Datele calendarului, datele salvate și programarea notificărilor rămân la ora serverului. Bara superioară se rearanjează fără suprapuneri, iar componența DS se adaptează lățimii disponibile fără derulare orizontală.
- Antetul mobil păstrează meniul și ceasul pe același rând; comenzile Desert Storm sunt centrate și aliniate. Zona membrilor include Performanța mea (Jucător, Alianță, Istoric VS, Istoric donații), Trenurile mele (istoric personal și atribuiri viitoare marcate ca modificabile, excluse din totaluri) și Notele de versiune mutate din Administrare.
- Limitare cunoscută: bara superioară poate ocupa încă trei rânduri la anumite lățimi intermediare; consolidarea CSS rămâne pentru o versiune ulterioară.
- Profilul personal a fost mutat în zona membrilor; secțiunea de configurare goală a fost eliminată.

## v2.0.4 — Gestionare unificată a membrilor și conturilor
- Conturile sunt gestionate din fișa membrului, cu ultima autentificare și alias de conectare/OCR. Promovarea R4/R5 rămâne explicită; retrogradarea păstrează contul în lipsa restricțiilor manuale. Administratorii independenți pot fi asociați manual.
- Listă compactă de membri, cu preferințe de coloane salvate pe dispozitiv și fișă laterală cu trei file (informații, cont web și trenuri). Filtrele și sortarea rămân disponibile; permisiunile nu se modifică.
- Listă de membri mai compactă pe PC și mobil, derulare naturală a paginii, filtre după starea contului și sortare pe mobil. Gradele necunoscute sunt semnalate fără modificarea datelor sau a permisiunilor.

## v2.0.3 — Aspect adaptabil și autentificare
- Istoricul performanțelor și clasamentele membrilor se adaptează ecranelor înguste; rotația R4 și formularele de conectare au fost ajustate. Mesajele disting datele incorecte, limitele de încercări și erorile tehnice fără a dezvălui existența unui cont.

## v2.0.2 — Ultima autentificare a conturilor
- Administratorii pot consulta și sorta ultima autentificare reușită a conturilor membrilor și administratorilor. Conturile necreate, cele fără autentificare și datele indisponibile sunt diferențiate; culorile indică vechimea.

## v2.0.1 — Cereri de modificare prioritare
- Cererile de schimbare a pseudonimului și a datei de naștere apar în partea de sus a gestionării membrilor; panoul se deschide automat dacă există cereri în așteptare. În zona membrilor, monitorizarea VS și a donațiilor este redenumită Istoric VS și Istoric donații. În administrare, secțiunile se numesc acum Gestionarea programului, Gestionarea membrilor și Conturile site-ului.

## v2.0.0 — Portal comunitar unificat
- Navigare comună pentru vizitatori, membri și administratori în funcție de drepturi; profil personal, performanța proprie selectată implicit, date zi/lună și aprobarea aniversărilor de către alt R4/R5. Parolă temporară configurabilă pe server.

## v1.59.0 — Analiza performanței
- Săptămâni de referință mai clare, formatare numerică uniformă și jurnalul corectărilor obiectivelor.
- Compară performanța jucătorilor și a alianței, urmărește obiectivele datate și găsește dovezile în arhiva OCR. Tabelul alianței este mai compact, iar sârba cu alfabet latin este disponibilă.

## v1.58.7 — Arhive pentru importurile OCR
- Capturile se încarcă în timpul scanării și sunt asociate la confirmare. Secțiunile Donații și VS pot descărca sursele săptămânii.

## v1.58.6 — Performanța jucătorului
- Fișa de performanță reunește profilul membrului, clasamentele de Donații și VS și istoricul trenurilor.
- Capturile OCR originale sunt arhivate privat și pot fi consultate în fișa de performanță.

## v1.58.5 — Legenda trenului
- O bifă verde marchează generarea standard, iar cele trei rânduri din legendă sunt aliniate.

## v1.58.4 — Generarea planului de tren
- Un contur roșu și un semn de exclamare marchează regenerarea completă a planului de tren.

## v1.58.3 — Amânarea rotației R4
- Atribuirea manuală unui membru de rang R1–R3 amână rândul R4. Legenda precizează ce păstrează sau înlocuiește fiecare buton.
- Lista membrilor afișează filtrele active și numărul rezultatelor.

## v1.58.2 — Atribuiri manuale pentru tren
- Generarea standard păstrează atribuirile manuale pentru tren. Opțiunea „Regenerează tot” înlocuiește atribuirile manuale obișnuite după confirmare.

## v1.58.1 — Acces la administrare
- A fost remediată bucla de redirecționare la deschiderea administrării pe Netlify.

## v1.58.0 — Consolidare și mentenanță pe termen lung
- Această versiune reunește rotația R4, tragerea la sorți optimizată pentru tren, partajarea securizată Desert Storm și verificările de publicare. Turnstile rămâne dezactivat.

## v1.57.64 — Securitate înainte de publicare
- Partajarea Desert Storm folosește funcții securizate și păstrează linkurile valide. Conectarea poate folosi Turnstile după configurarea Supabase Auth.

## v1.57.63 — Regulile trenului și verificările de publicare
- Tragerea la sorți ocupă cât mai multe locuri eligibile. Aniversările amână locul din rotația R4, iar cele din 29 februarie se sărbătoresc pe 28 în anii nebisecți.

## v1.57.62 — Ultimele corecții tehnice
- A fost reparat ceasul din administrare, au fost completate etichetele lipsă și consolidate verificările de publicare.
- Dacă încărcarea clasamentelor eșuează, programul revine la ultima săptămână încărcată. Tragerile folosesc doar clasamentele din săptămâna precedentă.

## v1.57.61 — Consolidare tehnică
- Calcul comun al datei în modulul de trenuri, documentație, verificări și împachetare PROD verificată.

## v1.57.60 — Imaginea Premium a trenului
- Fundalul Premium are un dosar dedicat pentru a facilita adăugarea altor stiluri de anunț.

## v1.57.59 — Organizarea foilor de stil
- Foile de stil sunt grupate în /styles/. Au fost eliminate imaginile neutilizate și pagina separată de demonstrație a anunțului trenului.

## v1.57.58 — Acces la administrare de pe site-ul public
- Un lacăt lângă butonul Temă deschide zona de administrare folosind sesiunea și permisiunile existente.
- Scripturile sunt grupate pe module. Netlify păstrează redirecționările vechilor adrese de administrare.

## v1.57.57 — Adresele paginilor de administrare
- Paginile de administrare sunt grupate sub /admin/. Adresele anterioare redirecționează către paginile corespunzătoare.

## v1.57.56 — Traduceri istorice și medii pentru trenuri
- Au fost corectate traducerile intrărilor vechi. Sortarea manuală folosește totalurile până duminică și o vechime minimă de o săptămână.

## v1.57.55 — Titlurile notelor de versiune
- A fost corectat titlul istoricului pe funcționalități în cehă și arabă.

## v1.57.54 — Sortarea listelor de selecție manuală pentru trenuri
- Pentru ambele trenuri, meniurile Conductor și VIP sortează după mediile săptămânale pe rol și apoi după pseudonim. Membrii fără dată de aderare validă apar după cei cu medii calculabile. Se păstrează ambele contoare și atribuirea automată.

## v1.57.53 — Note de versiune multilingve
- Ambele istorice complete folosesc limba selectată, cu afișare de la dreapta la stânga pentru arabă și revenire la franceză dacă lipsește o traducere.

## v1.57.48 → v1.57.52 — Extinderea notelor de versiune
- Extinderea istoricului la arhivele vechi, apoi organizarea pe funcționalități.
- Cronologia consolidată deschisă implicit; vizualizarea pe funcționalități disponibilă în al doilea rând.
- Corectarea suprapunerilor: fiecare versiune aparține unui singur bloc cronologic.
- Titluri simplificate: se afișează numai ultima versiune a ciclului, cu intervalul detaliat la deschidere.

## v1.57.45 → v1.57.47 — Setările și ergonomia trenurilor
- Gruparea rotației R4 și a echității într-un bloc pliabil, închis implicit.
- Salvarea automată a valorilor valide; eliminarea butoanelor Salvare.
- Două coloane pe PC, una pe mobil; starea memorată local.
- Alinierea câmpurilor, titlurilor și graficelor; media generală în rezumatul comun.

## v1.57.44 — Introducerea notelor de versiune
- Crearea paginii Configurare > Note de versiune și integrarea jurnalului de modificări în site.

## v1.57.41 → v1.57.43 — Protecția și consultarea trenurilor
- Blocarea săptămânilor S-2 și anterioare; săptămânile precedentă, curentă și viitoare rămân editabile. Termenul inițial J+14 (ziua +14) este înlocuit cu această regulă săptămânală.
- Lacăte și dezactivarea modificărilor și generărilor vizate; protecție SQL opțională distribuită separat.
- Atribuirea săptămânală și vizualizarea lunară pliabile independent, cu memorare locală.

## v1.57.37 → v1.57.40 — Echitate și selectarea beneficiarilor
- Aniversările excluse din contoarele și restricțiile obișnuite; corectarea conflictelor și avertismentelor.
- Tragerea la sorți R2/R3 din weekend: implicit 75% aleatoriu și 25% echitate, în funcție de deficitul de trenuri pe lună de vechime; ponderare configurabilă.
- Contoare distincte pentru Conductor și VIP, sortare contextuală după rol în grupurile de prioritate, apoi alfabetică.

## v1.57.31 → v1.57.36 — Istoricul și statisticile trenurilor
- Originea individuală a atribuirilor (manuală, automată sau necunoscută), înregistrată în slot_origins.
- Foștii membri excluși din selectorul manual; membrii inactivi rămân disponibili manual.
- Contoare limitate la sfârșitul săptămânii curente, fără săptămâni viitoare.
- Statistici pliabile după luna aderării și vechime, filtre de statut și rol; inițializare mai fiabilă.
- Traducerea statisticilor și a selectorului de teme în toate cele nouă limbi.

## v1.57.28 → v1.57.30 — Ergonomia gestionării membrilor
- Detalii pe mobil, contoare Conductor, VIP și total.
- Indicator de salvare lângă pseudonim și căutare simplificată.

## v1.57.23 → v1.57.27 — Afiș Premium
- Introducerea stilului ilustrat Premium, a selectorului de stil și a paginii demonstrative.
- Fundal ilustrat unic în format portret 1024 × 1536; optimizarea calendarului și a textelor.
- Ajustarea ferestrei de generare și a mențiunilor aniversare lângă ziua corespunzătoare.

## v1.57.21 → v1.57.22 — Anunțul celor două trenuri zilnice
- Calendar cu trei coloane: zi, trenul 1 și trenul 2; Conductor și VIP suprapuse pe verticală.
- Culori pe zile: roz luni/marți, cyan miercuri, roșu joi/vineri, galben sâmbătă/duminică.

## v1.57.12 → v1.57.20 — Îmbunătățirea fiabilității OCR pentru clasamente
- Reconstruirea blocurilor de donații, consolidarea observațiilor, verificarea conflictelor de poziție și recuperarea pozițiilor incerte.
- Ajustări ale citirii punctajelor și diagnosticelor; detaliile v1.57.19 nu au fost izolate.

## v1.57.7 → v1.57.11 — Monitorizarea clasamentelor
- Mediană, obiective și evidențierea rezultatelor; prezentarea istoricului.

## v1.57.0 → v1.57.6 — Memorie și diagnostic OCR
- Memorie de recunoaștere, citirea punctajelor grupate, diagnostic și corelarea punctajelor.

## v1.56 → v1.56.11 — Monitorizare VS/Donații și OCR
- Pagini de monitorizare separate, selecție manuală, îmbunătățirea recunoașterii pseudonimelor și capturilor.
- Liste de luptă Desert Storm și coduri de poziție.

## v1.55 → v1.55.7 — Harta Desert Storm
- Atribuire rapidă, coduri de poziție, legendă, zoom și nomenclatură; gestionarea redenumirii membrilor într-o variantă.

## v1.51 → v1.54 — Istoric și ergonomie
- Istoricul activității, restaurare, prezentarea diferențelor, anularea ștergerii și adaptarea interfeței membrilor.

## v1.49 → v1.50 — Navigare
- Meniu mobil și navigare comună; prima bază numerotată disponibilă.

## Tactical V24 → V48 — Trenuri, navigare și OCR
- Anunțuri multilingve, salvare automată, aniversări, tren dublu, avertismente, import OCR și revizuirea clasamentelor.

## Tactical V2 → V22 — Hartă tactică
- Evoluția legendei, notelor, componenței și exporturilor.

## Prototipuri din 2–4 decembrie 2026
- Gestionarea membrilor și trenurilor, notificări, administrare, teme și Desert Storm public, apoi oficial.
