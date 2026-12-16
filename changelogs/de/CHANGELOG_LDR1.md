# LDR1 — Chronologie der Änderungen

Aktuelle Version: 2.1.17. Die Bereiche bezeichnen Funktionszyklen und keine einzelne Veröffentlichung. Die Bereitstellungsdaten sind nicht bekannt. Ältere Meilensteine beruhen auf der früheren Funktionsanalyse, deren Angaben teilweise weiterhin auf den Titeln der Prototypen basieren.

## v2.1.17 — Schriftauswahl
- Kompakte Auswahlmenüs mit Suche und Schriftvorschau.

## v2.1.16 — Schriftbibliothek
- Dreißig lokale WOFF2-Schriften mit Suche, Vorschau, Kursiv und Zeichenabstand.

## v2.1.15 — Magnetische Hilfslinien
- Entsprechende Texte beider Züge richten sich an der Grundlinie aus, mit einer cyanfarbenen Hilfslinie.

## v2.1.14 — Posterstile
- Schärferer Premium-Text, lokale Schriften, Elementstile und magnetische Hilfslinien.

## v2.1.13 — Geteilte Vorlagen
- R4/R5-Bibliothek mit Revisionen, privaten Hintergründen und geschützter Premium-Originalvorlage.

## v2.1.12 — Postervorlagen
- Das Erstellungsmenü zeigt eine größere Vorschau. Premium-Vorlagen speichern Sichtbarkeit und eigene Texte.

## v2.1.11 — Zugposter
- Premium-Hintergrund und Textpositionen ändern. Die PNG-Datei verwendet die Originalmaße.

## v2.1.10 — Planung
- Ein Symbol pro Spieler und Tag zeigt alle zugehörigen Meldungen.

## v2.1.9 — Abwesenheiten
- Mitglieder, R4-Rotation und Desert Storm zeigen aktuelle und kommende Abwesenheiten. Tageshinweise bei Zügen ändern keine Zuweisung.
- Premium-Poster angepasst, direkter Bildzugriff und flexible Tabellen. Mitgliederzugriff erfordert die Freischaltung auf dem Server.

## v2.1.8 — VS-Leistung
- Markierungen und Diagramm zeigen betroffene Tage. Doppelte Kalendersymbole werden gruppiert und die Quellenschaltfläche bleibt lesbar.

## v2.1.7 — VS-Verlauf
- Wochenmarkierungen zeigen vollständige Abwesenheit und reduzierte Aktivität an. Die Punkte bleiben unverändert.

## v2.1.6 — Überarbeitung und Optimierung der OCR — VS und Spenden
- Mobiler Mehrfachimport: sofortige Binärkopie, Ersatzdekodierung und Archivierung über lokales HTTP. Diagnosen standardmäßig ausgeblendet. Keine SQL-Änderungen.
- Erkennung von Rängen und Punkten, OCR-Speicher, kontextbezogene Validierung, JSON-Diagnosen, Cache und exaktes Perzentil, adaptive Parallelisierung mit sequenziellem Mobilmodus. Kronen nur für VIP-Ränge. Keine SQL-Änderungen.
- Unabhängige Lesevorgänge laufen auf geeigneten Geräten parallel, ohne zusätzliche Worker. Sequenzieller Modus auf Mobilgeräten oder bei begrenzten Ressourcen, auch über ?ocr=sequential. Parallelitätsdiagnose ergänzt; Erkennungsregeln und SQL unverändert.
- Exakte Perzentilberechnung auf einer Kopie der Helligkeitswerte ohne Änderung der Pixelreihenfolge. Cache, Erkennung, Validierung und SQL unverändert.
- Zusätzliche Spendenbestätigung durch übereinstimmende Lesungen, Stellenzahl und zuverlässige Grenzen; Bestätigung eingerahmter Ränge derselben Aufnahme. Nicht erfasste Schlussränge werden von Fehlern unterschieden. Erkennung, Leistung und SQL unverändert.
- Zusätzliche Bestätigung bei drei übereinstimmenden Lesungen, davon zwei mit ausreichender positiver Konfidenz, bestätigter Stellenzahl, zuverlässigem Rang und zuverlässiger Identität sowie konsistenten Grenzen. Verbleibende Warnungen bleiben erhalten. Erkennung, Leistung und SQL unverändert.
- Lokaler JSON-Export von OCR-Zeilen, Nachweisen, Alternativen, Warnungen, manuellen Korrekturen und Leistungsmessungen. Erkennung unverändert. Keine SQL-Änderungen.
- Lokaler Zeitbericht für Phasen, Tesseract-Aufrufe und parallele Uploads, mit Kopieren und JSON-Export. Erkennung und Prüfung unverändert. Keine SQL-Änderungen.
- Gemeinsame Punktgrenzen für Wiederherstellung und Prüfung, Rangbestätigung durch verlässliche benachbarte Zeilen und Berücksichtigung übereinstimmender Lesungen. Glaubhafte Mehrdeutigkeiten lösen eine gezielte erneute Lesung aus; verworfene Lesungen bleiben in der Diagnose. Rangdiagnose auch in VS. Keine SQL-Änderungen.
- Gemeinsame Bewertung der Belege für Ränge, Identitäten und Punkte in VS und Spenden. Bestätigte Punktwerte können innerhalb verlässlicher Grenzen vorausgewählt werden; unvereinbare Alternativen bleiben in der Diagnose. Gespeicherte Zuordnungen bleiben erhalten. Keine SQL-Änderungen.
- Gespeicherte Zuordnungen werden nach exakten Namen und Aliasen ohne Ähnlichkeitsschwelle wiederverwendet. Fehlende Ziele und mehrdeutige Zuordnungen bleiben gesperrt. Keine SQL-Änderungen.
- Exakte Übereinstimmungen haben Vorrang. Unsichere Zuordnungen bleiben prüfpflichtig; Duplikate werden nicht willkürlich neu zugeordnet. Identitätsdiagnosen ergänzt. Keine SQL-Änderungen.
- Vereinfachte OCR-Konsolidierung: verdächtige Punktzahlen isolieren, übereinstimmende Lesungen nutzen und doppelte Identitäten prüfen. Keine SQL-Änderungen.
- Punktediagnosen sind für Spenden und VS verfügbar. Nach der Zusammenführung ist eine gezielte erneute Lesung möglich; Korrekturen bleiben manuell zu prüfen. Keine SQL-Änderungen.
- Unplausible Punktzahlen zwischen zwei zuverlässigen Nachbarrängen werden erneut gelesen. Korrekturen erfordern übereinstimmende Lesungen und eine manuelle Prüfung. Keine SQL-Änderungen.
- Die Rangrekonstruktion nutzt auch Rohlesungen und bestätigte Reihenfolgen. Konflikte zwischen Beobachtungen werden anhand zuverlässiger benachbarter Punktzahlen bewertet. Alternativen und Lücken bleiben erhalten. Keine SQL-Änderungen.
- Erkannte Ränge bleiben ohne Neunummerierung nach Punkten erhalten. Ausreichend bestätigte Reihenfolgen können einzelne Rangfehler korrigieren und Lücken bewahren. Mehrdeutige Punktzahlen müssen geprüft werden. Keine SQL-Änderungen.

## v2.1.1 — Zurück zur normalen Navigation
- Der Einzelseitenmodus ist unter Administration > Fehlerbehebung nur für Administratoren verfügbar. Eine Schaltfläche stellt die dauerhafte Navigation im aktuellen Modul wieder her, auch in bereits eigenständigen Sitzungen. Keine SQL- oder Fachlogikänderungen.

## v2.1.0 — Dauerhafte Mitglieds-IDs, Navigation und CSS-Grundlage
- Züge, R4/R5-Rotation und offizielle Desert-Storm-Zuordnungen verwenden Mitglieds-IDs; historische Namen bleiben erhalten. Menü und Leiste bleiben beim Modulwechsel bestehen; Einzelseiten sind weiterhin verfügbar. Gemeinsame Stile sind vereinheitlicht. Migrationen 19–22 und die DS-Migration sind erforderlich; die Produktionsabnahme steht noch aus.
- Offizielle DS-Zuordnungen können nach Prüfung der Revision und der gespeicherten Namen über die vorhandene Speicherfunktion mit Mitglieds-IDs verknüpft werden. Die Navigation lädt bestehende Module in einen isolierten Frame derselben Herkunft; Menü und Leiste bleiben erhalten, eine Einzelseite ist als Ausweichlösung verfügbar.
- Zugauslosungen, Ausschlüsse, Statistiken und Verläufe sowie die R4/R5-Rotation verwenden Mitglieds-IDs. Historische Spielernamen bleiben erhalten; manuelle Zuordnungen haben bei der normalen Generierung weiterhin Vorrang.

## v2.0.9 — Abwesenheitsverwaltung
- Mitglieder melden, bearbeiten und stornieren Abwesenheiten oder reduzierte Aktivität ohne Genehmigung. R4/R5 können dies auch für Mitglieder tun und einen Wochen- oder Monatsplan mit Suche und Verlauf einsehen. Einschließlich Anfangs- und Enddatum in Serverzeit, Überschneidungswarnung, Erfassung des Meldenden und der letzten Bearbeitung, gespeicherte Stornierungen und gesicherter Zugriff. Migration 18 erforderlich. Keine automatischen Änderungen an Zügen, DS oder Zielen.

## v2.0.8 — Koreanisch
- Koreanisch ist die elfte Sprache für öffentliche Seiten, Mitglieder- und Verwaltungsbereiche, Bildexporte, Benachrichtigungseinstellungen und lokale Tests sowie beide Änderungsverläufe. Die bisherigen zehn Sprachen und die arabische Rechts-nach-links-Darstellung bleiben erhalten. Koreanische serverseitige Push-Nachrichten müssen noch überprüft werden.

## v2.0.7 — Mitgliederprofil und Leistung
- Meine Leistung lädt und zeigt den Zugverlauf nicht mehr an; er bleibt unter Meine Züge und in der Verwaltung verfügbar. Mein persönliches Profil fasst Anträge zur Änderung von Spielernamen und Geburtstag in einem Bereich mit R4/R5-Genehmigung zusammen, getrennt von der Kontosicherheit. Formulare, Genehmigungen und Berechtigungen bleiben unverändert.
- Mitgliederverwaltung: anpassbare Spalte Letzte Aktivität mit Sortierung, Datumsfilter, Anwesenheitsanzeige und automatischer Aktualisierung. Pro Konto wird nur ein Zeitstempel gespeichert und bei tatsächlicher Nutzung höchstens alle zwei Minuten aktualisiert; kein Aktivitätsverlauf. Migration 17 erforderlich.

## v2.0.6 — T1-Stärkekategorien
- Meine T1 zeigt fünf motivierende Kategorien, eine anonyme Gruppenverteilung ohne Einzelrangliste, die eigene Kategorie und die Beteiligung. Es zählen nur aktive Mitglieder mit vor weniger als 21 Tagen aktualisierter Stärke. Einstellungen (R4/R5): vier Grenzwerte in Millionen, zunächst 10 / 20 / 35 / 50 M, ohne Quoten anpassbar, mit Prüfung, Verlauf und Schutz vor gleichzeitigen Änderungen. Der persönliche 30-Tage-Fortschritt nutzt, falls vorhanden, die letzte verfügbare Messung zu diesem Zeitpunkt. Migration 16: Zugriff über geschützte Funktionen; individuelle Stärken anderer Mitglieder bleiben privat. DS nutzt weiterhin die tatsächliche Stärke.

## v2.0.5 — T1-Stärke und DS-Vorzuweisung
- Mitglieder erfassen ihre eigene T1-Stärke; berechtigte R4/R5 verwalten die Stärke aller aktiven Mitglieder. Datierter Verlauf und Warnung ab 21 Tagen. Desert-Storm-Vorzuweisung nach Rang gemäß Strategie V1, bearbeitbare P1/P2-Vorschau ohne Sperren oder automatische Übernahme des alten Plans, Besetzungszähler und Bestätigung vor dem Speichern. T1-Statusfilter, Zähler und Sortierung nach Nickname, Stärke oder Datum. Die T1-Eingabe verwendet das Format 31.86 mit sichtbarem M und einem eindeutigen Beispiel. Das kompakte Eingabefeld enthält das M rechts neben dem Wert.
- Umschaltbare Uhr für Server- und Ortszeit mit im Browser gespeicherter Einstellung; Alarmzeiten und Ereigniszeiten folgen ST/LT mit datumsbezogener Umrechnung und Anzeige des Tageswechsels. Kalenderdaten, gespeicherte Daten und Benachrichtigungsplanung bleiben in Serverzeit. Die Kopfleiste bricht ohne Überlappungen um; die DS-Teamaufstellung passt sich ohne horizontales Scrollen an die verfügbare Breite an.
- In der mobilen Kopfzeile stehen Menü und Uhr in derselben Zeile; die Desert-Storm-Steuerung ist zentriert und ausgerichtet. Der Mitgliederbereich bietet Meine Leistung (Spieler, Allianz, VS-Verlauf, Spendenverlauf), Meine Züge (persönlicher Verlauf und als veränderbar gekennzeichnete, nicht mitgezählte zukünftige Zuweisungen) und die aus der Administration verschobenen Versionshinweise.
- Bekannte Einschränkung: Bei manchen mittleren Breiten kann die Kopfleiste noch drei Zeilen belegen; die CSS-Konsolidierung folgt in einer späteren Version.
- Das persönliche Profil befindet sich nun im Mitgliederbereich; der leere Einstellungsbereich entfällt.

## v2.0.4 — Einheitliche Mitglieder- und Kontoverwaltung
- Konten werden im Mitgliedsprofil mit letzter Anmeldung und Anmelde-/OCR-Alias verwaltet. Die Beförderung zu R4/R5 bleibt ausdrücklich; bei Herabstufung bleibt das Konto ohne manuelle Einschränkungen erhalten. Unabhängige Administratoren können manuell verknüpft werden.
- Kompakte Mitgliederliste mit pro Gerät gespeicherter Spaltenauswahl und Seitenpanel mit drei Registerkarten (Informationen, Webkonto und Züge). Filter und Sortierung bleiben verfügbar; Berechtigungen bleiben unverändert.
- Kompaktere Mitgliederliste auf Desktop und Mobilgeräten, natürliches Scrollen, Kontostatusfilter und mobile Sortierung. Unbekannte Ränge werden ohne Änderung von Daten oder Rechten gekennzeichnet.

## v2.0.3 — Responsive Darstellung und Anmeldung
- Leistungsverläufe und Mitglieder-Ranglisten passen sich schmalen Bildschirmen an; R4-Rotation und Anmeldeformulare wurden angepasst. Anmeldemeldungen unterscheiden falsche Zugangsdaten, Versuchslimits und technische Fehler, ohne die Existenz eines Kontos offenzulegen.

## v2.0.2 — Letzte Kontoanmeldung
- Administratoren können die letzte erfolgreiche Anmeldung von Mitglieds- und Administratorkonten anzeigen und sortieren. Nicht erstellte Konten, fehlende Anmeldungen und nicht verfügbare Daten werden unterschieden; Farben zeigen das Alter.

## v2.0.1 — Änderungsanträge zuerst
- Namens- und Geburtstagsanträge stehen oben in der Mitgliederverwaltung; bei offenen Anträgen wird der Bereich automatisch geöffnet. Im Mitgliederbereich heißen die VS- und Spendenstatistiken jetzt VS-Verlauf und Spendenverlauf. In der Administration heißen die Bereiche jetzt Planungsverwaltung, Mitgliederverwaltung und Website-Konten.

## v2.0.0 — Einheitliches Community-Portal
- Gemeinsame Navigation für Besucher, Mitglieder und Administratoren entsprechend den Berechtigungen; persönliches Profil, eigene Leistung als Standardauswahl, Tag/Monat und Geburtstagsfreigabe durch einen anderen R4/R5. Serverseitig konfigurierbares temporäres Passwort.

## v1.59.0 — Leistungsanalyse
- Klarere Bezugswochen, einheitliche Zahlenformate und ein Protokoll für Zielkorrekturen.
- Vergleiche Spieler- und Allianzleistungen, verfolge datierte Ziele und finde Belege im eigenen OCR-Archiv. Die Allianztabelle wurde vereinfacht und Serbisch in lateinischer Schrift ist verfügbar.

## v1.58.7 — Archive der OCR-Importe
- Bilder werden während des Scans hochgeladen und bei der Bestätigung zugeordnet. Spenden- und VS-Ansichten laden die Quellen der Woche herunter.

## v1.58.6 — Spielerleistung
- Die Leistungsansicht zeigt das Mitgliederprofil, Spenden- und VS-Ranglisten sowie den Zugverlauf.
- Die Originalbilder werden privat archiviert und sind in der Leistungsansicht abrufbar.

## v1.58.5 — Zuglegende
- Ein grünes Häkchen kennzeichnet die Standardgenerierung. Alle drei Zeilen der Legende sind ausgerichtet.

## v1.58.4 — Zugplanung
- Ein roter Rahmen und ein Ausrufezeichen kennzeichnen die vollständige Neuberechnung des Zugplans.

## v1.58.3 — Verschiebung der R4-Rotation
- Wird ein Mitglied mit Rang R1 bis R3 manuell eingetragen, verschiebt sich der R4-Turnus. Die Legende erklärt die beiden Schaltflächen.
- Die Mitgliederliste zeigt die aktiven Filter und die Anzahl der Ergebnisse an.

## v1.58.2 — Manuelle Zugzuweisungen
- Bei der normalen Generierung bleiben manuelle Zugzuweisungen erhalten. „Alles neu generieren“ ersetzt nach einer Bestätigung reguläre manuelle Zuweisungen.

## v1.58.1 — Zugriff auf die Verwaltung
- Eine Weiterleitungsschleife beim Öffnen der Verwaltung auf Netlify wurde behoben.

## v1.58.0 — Konsolidierung und langfristige Wartung
- Diese Version bündelt die R4-Rotation, die optimierte Zugauslosung, die geschützte Desert-Storm-Freigabe und die Veröffentlichungsprüfungen. Turnstile bleibt deaktiviert.

## v1.57.64 — Sicherheit vor der Veröffentlichung
- Desert Storm nutzt geschützte Freigabefunktionen, gültige Links bleiben nutzbar. Die Anmeldung kann Turnstile nach der Einrichtung in Supabase Auth verwenden.

## v1.57.63 — Zugregeln und Veröffentlichungsprüfungen
- Die Auslosung besetzt möglichst viele zulässige Plätze. Geburtstage verschieben den R4-Rotationsplatz. In Nichtschaltjahren werden Geburtstage vom 29. Februar am 28. gefeiert.

## v1.57.62 — Letzte technische Korrekturen
- Die Verwaltungsuhr wurde korrigiert, fehlende Beschriftungen wurden ergänzt und Veröffentlichungsprüfungen verschärft.
- Wenn die Ranglisten nicht geladen werden können, kehrt der Zugplan zur zuletzt geladenen Woche zurück. Für die Auslosung zählen nur die Ranglisten der Vorwoche.

## v1.57.61 — Technische Konsolidierung
- Gemeinsame Berechnung des Kalendertags im Zugmodul, Dokumentation, Prüfungen und verifizierte Produktionspakete.

## v1.57.60 — Premium-Grafik für den Zug
- Der Premium-Hintergrund liegt in einem eigenen Ordner, damit weitere Ankündigungsstile ergänzt werden können.

## v1.57.59 — Organisation der Stylesheets
- Stylesheets wurden unter /styles/ zusammengefasst. Ungenutzte Bilder und die eigenständige Demo der Zugankündigung wurden entfernt.

## v1.57.58 — Zugang zur Verwaltung auf der öffentlichen Website
- Ein Schloss neben der Design-Schaltfläche öffnet die Verwaltung mit der bestehenden Sitzung und den vorhandenen Berechtigungen.
- Skripte nach Modul gruppiert. Netlify leitet frühere Verwaltungsadressen weiterhin um.

## v1.57.57 — Adressen der Verwaltung
- Die Verwaltungsseiten sind unter /admin/ zusammengefasst. Frühere Adressen leiten auf die entsprechenden Seiten weiter.

## v1.57.56 — Historische Übersetzungen und Zugdurchschnitte
- Die Übersetzungen älterer Einträge wurden korrigiert. Die manuelle Sortierung berücksichtigt Zähler bis Sonntag und eine Mindestmitgliedsdauer von einer Woche.

## v1.57.55 — Titel der Versionshinweise
- Der Titel des Verlaufs nach Funktionen wurde auf Tschechisch und Arabisch korrigiert.

## v1.57.54 — Sortierung der manuellen Zugauswahl
- Für beide Züge sortieren die Menüs für Zugführer und VIP nach den wöchentlichen Durchschnittswerten je Rolle und dann nach Spielernamen. Mitglieder ohne gültiges Eintrittsdatum folgen den Mitgliedern mit berechenbaren Werten. Beide Zähler und die automatische Zuteilung bleiben erhalten.

## v1.57.53 — Mehrsprachige Versionshinweise
- Beide vollständigen Verläufe folgen der gewählten Sprache. Arabisch wird von rechts nach links angezeigt. Fehlt eine Übersetzung, erscheint die französische Fassung.

## v1.57.48 → v1.57.52 — Erweiterung der Versionshinweise
- Verlauf auf ältere Archive erweitert und anschließend nach Funktionen gegliedert.
- Konsolidierte Chronologie standardmäßig geöffnet; Funktionsansicht als zweite Option verfügbar.
- Überschneidungen behoben: Jede Version gehört genau einem chronologischen Block an.
- Vereinfachte Titel: Nur die letzte Version des Zyklus wird angezeigt; der detaillierte Bereich erscheint beim Aufklappen.

## v1.57.45 → v1.57.47 — Zugeinstellungen und Bedienbarkeit
- R4-Rotation und Fairness in einem einklappbaren, standardmäßig geschlossenen Block zusammengefasst.
- Gültige Werte werden automatisch gespeichert; Speichern-Schaltflächen entfernt.
- Zwei Spalten am PC, eine auf Mobilgeräten; Zustand lokal gespeichert.
- Felder, Titel und Diagramme ausgerichtet; Gesamtdurchschnitt in der gemeinsamen Übersicht.

## v1.57.44 — Einführung der Versionshinweise
- Seite Einstellungen > Versionshinweise erstellt und Änderungsprotokoll in die Website integriert.

## v1.57.41 → v1.57.43 — Schutz und Anzeige der Züge
- Wochen S-2 und früher gesperrt; vorherige, aktuelle und künftige Wochen bleiben bearbeitbar. Die ursprüngliche Frist J+14 (Tag +14) wird durch diese Wochenregel ersetzt.
- Schlosssymbole und Deaktivierung betroffener Änderungen und Generierungen; optionaler SQL-Schutz separat bereitgestellt.
- Wochenzuteilung und Monatsansicht unabhängig einklappbar, mit lokaler Speicherung des Zustands.

## v1.57.37 → v1.57.40 — Fairness und Auswahl der Begünstigten
- Geburtstage von normalen Zählern und Einschränkungen ausgenommen; Konflikte und Warnungen korrigiert.
- R2/R3-Auslosung am Wochenende: standardmäßig 75 % Zufall und 25 % Fairness anhand des Zugdefizits pro Mitgliedschaftsmonat; Gewichtung einstellbar.
- Separate Zähler für Fahrer und VIP, rollenabhängige Sortierung innerhalb der Prioritätsgruppen, danach alphabetisch.

## v1.57.31 → v1.57.36 — Zugverlauf und Zugstatistik
- Individuelle Herkunft der Zuteilungen (manuell, automatisch oder unbekannt), gespeichert in slot_origins.
- Ehemalige Mitglieder aus der manuellen Auswahl ausgeschlossen; inaktive Mitglieder bleiben manuell auswählbar.
- Zähler auf das Ende der aktuellen Woche begrenzt, ohne künftige Wochen.
- Einklappbare Statistiken nach Eintrittsmonat und Mitgliedschaftsdauer, Status- und Rollenfilter; zuverlässigere Initialisierung.
- Statistiken und Themenauswahl in alle neun Sprachen übersetzt.

## v1.57.28 → v1.57.30 — Bedienbarkeit der Mitgliederverwaltung
- Mobile Detailansicht, Fahrer-, VIP- und Gesamtzähler.
- Speicheranzeige neben dem Spielernamen und vereinfachte Suche.

## v1.57.23 → v1.57.27 — Premium-Plakat
- Illustrierten Premium-Stil, Stilauswahl und Demoseite eingeführt.
- Einheitlicher illustrierter Hintergrund im Hochformat 1024 × 1536; Kalender und Texte optimiert.
- Erstellungsdialog und Geburtstagshinweise beim jeweiligen Tag angepasst.

## v1.57.21 → v1.57.22 — Ankündigung der zwei täglichen Züge
- Kalender mit drei Spalten: Tag, Zug 1 und Zug 2; Fahrer und VIP untereinander.
- Tagesfarben: Rosa Montag/Dienstag, Cyan Mittwoch, Rot Donnerstag/Freitag, Gelb Samstag/Sonntag.

## v1.57.12 → v1.57.20 — Zuverlässigere Ranglisten-OCR
- Spendenblöcke rekonstruiert, Beobachtungen zusammengeführt, Rangkonflikte geprüft und unsichere Ränge wiederhergestellt.
- Punktelesung und Diagnosen angepasst; Details zu v1.57.19 nicht separat ermittelt.

## v1.57.7 → v1.57.11 — Ranglistenverfolgung
- Median, Ziele und hervorgehobene Ergebnisse; Verlaufsanzeige.

## v1.57.0 → v1.57.6 — OCR-Speicher und Diagnose
- Erkennungsspeicher, Lesen gruppierter Punktzahlen, Diagnose und Abgleich der Punktzahlen.

## v1.56 → v1.56.11 — VS-/Spendenverfolgung und OCR
- Separate Verfolgungsseiten, manuelle Auswahl, verbesserte Erkennung von Spielernamen und Screenshots.
- Desert-Storm-Kampflisten und Positionscodes.

## v1.55 → v1.55.7 — Desert-Storm-Karte
- Schnellzuweisung, Positionscodes, Legende, Zoom und Nomenklatur; Umbenennung von Mitgliedern in einer Variante berücksichtigt.

## v1.51 → v1.54 — Verlauf und Bedienbarkeit
- Aktivitätsverlauf, Wiederherstellung, Anzeige von Unterschieden, Rückgängigmachen von Löschungen und Anpassung der Mitgliederoberfläche.

## v1.49 → v1.50 — Navigation
- Mobiles Menü und gemeinsame Navigation; erste verfügbare nummerierte Basis.

## Tactical V24 → V48 — Züge, Navigation und OCR
- Mehrsprachige Ankündigungen, automatische Speicherung, Geburtstage, Doppelzüge, Warnungen, OCR-Import und Ranglistenprüfung.

## Tactical V2 → V22 — Taktische Karte
- Weiterentwicklung von Legende, Notizen, Aufstellung und Exporten.

## Prototypen vom 2.–4. Dezember 2026
- Mitglieder- und Zugverwaltung, Benachrichtigungen, Administration, Themen sowie öffentliches und anschließend offizielles Desert Storm.
