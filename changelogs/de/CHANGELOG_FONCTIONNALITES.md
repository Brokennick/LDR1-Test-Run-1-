# LDR1 — Funktionsverlauf

Aktuelle Version: 2.1.17. Die Bereiche fassen erkannte Änderungen zusammen; sie gewährleisten keine lückenlose Zuordnung zu jeder Unterversion. Benannte Prototypen werden anhand ihrer Titel und ihres Kontexts beschrieben; nummerierte Meilensteine stützen sich auf hinzugefügte Codesymbole und vorhandene Notizen. Kein PROD-Test und kein Bereitstellungsdatum bestätigt.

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

## Einheitliches Community-Portal
- v2.0.9 : Mitglieder melden, bearbeiten und stornieren Abwesenheiten oder reduzierte Aktivität ohne Genehmigung. R4/R5 können dies auch für Mitglieder tun und einen Wochen- oder Monatsplan mit Suche und Verlauf einsehen. Einschließlich Anfangs- und Enddatum in Serverzeit, Überschneidungswarnung, Erfassung des Meldenden und der letzten Bearbeitung, gespeicherte Stornierungen und gesicherter Zugriff. Migration 18 erforderlich. Keine automatischen Änderungen an Zügen, DS oder Zielen.
- v2.0.8 : Koreanisch ist die elfte Sprache für öffentliche Seiten, Mitglieder- und Verwaltungsbereiche, Bildexporte, Benachrichtigungseinstellungen und lokale Tests sowie beide Änderungsverläufe. Die bisherigen zehn Sprachen und die arabische Rechts-nach-links-Darstellung bleiben erhalten. Koreanische serverseitige Push-Nachrichten müssen noch überprüft werden.
- v2.0.7 : Meine Leistung lädt und zeigt den Zugverlauf nicht mehr an; er bleibt unter Meine Züge und in der Verwaltung verfügbar. Mein persönliches Profil fasst Anträge zur Änderung von Spielernamen und Geburtstag in einem Bereich mit R4/R5-Genehmigung zusammen, getrennt von der Kontosicherheit. Formulare, Genehmigungen und Berechtigungen bleiben unverändert. Mitgliederverwaltung: anpassbare Spalte Letzte Aktivität mit Sortierung, Datumsfilter, Anwesenheitsanzeige und automatischer Aktualisierung. Pro Konto wird nur ein Zeitstempel gespeichert und bei tatsächlicher Nutzung höchstens alle zwei Minuten aktualisiert; kein Aktivitätsverlauf. Migration 17 erforderlich.
- v2.0.6 : Meine T1 zeigt fünf motivierende Kategorien, eine anonyme Gruppenverteilung ohne Einzelrangliste, die eigene Kategorie und die Beteiligung. Es zählen nur aktive Mitglieder mit vor weniger als 21 Tagen aktualisierter Stärke. Einstellungen (R4/R5): vier Grenzwerte in Millionen, zunächst 10 / 20 / 35 / 50 M, ohne Quoten anpassbar, mit Prüfung, Verlauf und Schutz vor gleichzeitigen Änderungen. Der persönliche 30-Tage-Fortschritt nutzt, falls vorhanden, die letzte verfügbare Messung zu diesem Zeitpunkt. Migration 16: Zugriff über geschützte Funktionen; individuelle Stärken anderer Mitglieder bleiben privat. DS nutzt weiterhin die tatsächliche Stärke.
- v2.0.5 : Mitglieder erfassen ihre eigene T1-Stärke; berechtigte R4/R5 verwalten die Stärke aller aktiven Mitglieder. Datierter Verlauf und Warnung ab 21 Tagen. Desert-Storm-Vorzuweisung nach Rang gemäß Strategie V1, bearbeitbare P1/P2-Vorschau ohne Sperren oder automatische Übernahme des alten Plans, Besetzungszähler und Bestätigung vor dem Speichern. T1-Statusfilter, Zähler und Sortierung nach Nickname, Stärke oder Datum. Umschaltbare Uhr für Server- und Ortszeit mit im Browser gespeicherter Einstellung; Alarmzeiten und Ereigniszeiten folgen ST/LT mit datumsbezogener Umrechnung und Anzeige des Tageswechsels. Kalenderdaten, gespeicherte Daten und Benachrichtigungsplanung bleiben in Serverzeit. Die Kopfleiste bricht ohne Überlappungen um; die DS-Teamaufstellung passt sich ohne horizontales Scrollen an die verfügbare Breite an. Die T1-Eingabe verwendet das Format 31.86 mit sichtbarem M und einem eindeutigen Beispiel. Das kompakte Eingabefeld enthält das M rechts neben dem Wert. In der mobilen Kopfzeile stehen Menü und Uhr in derselben Zeile; die Desert-Storm-Steuerung ist zentriert und ausgerichtet. Der Mitgliederbereich bietet Meine Leistung (Spieler, Allianz, VS-Verlauf, Spendenverlauf), Meine Züge (persönlicher Verlauf und als veränderbar gekennzeichnete, nicht mitgezählte zukünftige Zuweisungen) und die aus der Administration verschobenen Versionshinweise. Bekannte Einschränkung: Bei manchen mittleren Breiten kann die Kopfleiste noch drei Zeilen belegen; die CSS-Konsolidierung folgt in einer späteren Version. Das persönliche Profil befindet sich nun im Mitgliederbereich; der leere Einstellungsbereich entfällt.
- v2.0.4 : Konten werden im Mitgliedsprofil mit letzter Anmeldung und Anmelde-/OCR-Alias verwaltet. Die Beförderung zu R4/R5 bleibt ausdrücklich; bei Herabstufung bleibt das Konto ohne manuelle Einschränkungen erhalten. Unabhängige Administratoren können manuell verknüpft werden. Kompakte Mitgliederliste mit pro Gerät gespeicherter Spaltenauswahl und Seitenpanel mit drei Registerkarten (Informationen, Webkonto und Züge). Filter und Sortierung bleiben verfügbar; Berechtigungen bleiben unverändert. Kompaktere Mitgliederliste auf Desktop und Mobilgeräten, natürliches Scrollen, Kontostatusfilter und mobile Sortierung. Unbekannte Ränge werden ohne Änderung von Daten oder Rechten gekennzeichnet.
- v2.0.3 : Leistungsverläufe und Mitglieder-Ranglisten passen sich schmalen Bildschirmen an; R4-Rotation und Anmeldeformulare wurden angepasst. Anmeldemeldungen unterscheiden falsche Zugangsdaten, Versuchslimits und technische Fehler, ohne die Existenz eines Kontos offenzulegen.
- v2.0.2 : Administratoren können die letzte erfolgreiche Anmeldung von Mitglieds- und Administratorkonten anzeigen und sortieren. Nicht erstellte Konten, fehlende Anmeldungen und nicht verfügbare Daten werden unterschieden; Farben zeigen das Alter.
- v2.0.1 : Namens- und Geburtstagsanträge stehen oben in der Mitgliederverwaltung; bei offenen Anträgen wird der Bereich automatisch geöffnet. Im Mitgliederbereich heißen die VS- und Spendenstatistiken jetzt VS-Verlauf und Spendenverlauf. In der Administration heißen die Bereiche jetzt Planungsverwaltung, Mitgliederverwaltung und Website-Konten.
- v2.0.0 : Gemeinsame Navigation für Besucher, Mitglieder und Administratoren entsprechend den Berechtigungen; persönliches Profil, eigene Leistung als Standardauswahl, Tag/Monat und Geburtstagsfreigabe durch einen anderen R4/R5. Serverseitig konfigurierbares temporäres Passwort.

## v1.59.0
- Klarere Bezugswochen, einheitliche Zahlenformate und ein Protokoll für Zielkorrekturen.

## Adressen der Verwaltung
- v1.58.1 : Eine Weiterleitungsschleife beim Öffnen der Verwaltung auf Netlify wurde behoben.
- v1.57.57 : Die Verwaltungsseiten sind unter /admin/ zusammengefasst. Frühere Adressen leiten auf die entsprechenden Seiten weiter.

## Historische Übersetzungen und Zugdurchschnitte
- v1.57.56 : Die Übersetzungen älterer Einträge wurden korrigiert. Die manuelle Sortierung berücksichtigt Zähler bis Sonntag und eine Mindestmitgliedsdauer von einer Woche.

## Titel der Versionshinweise
- v1.57.55 : Der Titel des Verlaufs nach Funktionen wurde auf Tschechisch und Arabisch korrigiert.

## Sortierung der manuellen Zugauswahl
- v1.57.54 : Für beide Züge sortieren die Menüs für Zugführer und VIP nach den wöchentlichen Durchschnittswerten je Rolle und dann nach Spielernamen. Mitglieder ohne gültiges Eintrittsdatum folgen den Mitgliedern mit berechenbaren Werten. Beide Zähler und die automatische Zuteilung bleiben erhalten.

## Mehrsprachige Versionshinweise
- v1.57.53 : Beide vollständigen Verläufe folgen der gewählten Sprache. Arabisch wird von rechts nach links angezeigt. Fehlt eine Übersetzung, erscheint die französische Fassung.

## Zugverwaltung
- Prototypen vom 2.–3. Dezember: Mitglieder- und Zugverwaltung, Monatsansicht, manuelle Auswahl, Ausschluss von R4 und der zwei vorherigen Wochen; Korrektur der R4-Rotation.
- Tactical V24–26: Ankündigung in wählbarer Sprache, automatische Planspeicherung, Geburtstagshinweise.
- Tactical V30–36: zwei Züge pro Tag, Behandlung von Geburtstagskonflikten, Ranglistenwoche und Auslosungswarnungen.
- v1.56.4: eigener manueller Selektor.
- v1.57.21–27: Ankündigung mit drei Spalten, Tagesfarben, Premium-Stil und Positionierung von Geburtstagen.
- v1.57.31–40: Herkunft pro Platz, historische Zähler, Statistiken nach Mitgliedschaftsdauer, Geburtstage außerhalb der Berechnung, 25 % Fairness, getrennte Zähler und kontextabhängige Sortierung.
- v1.57.41–47: ursprüngliche J+14-Sperre durch S-2 ersetzt, einklappbare Blöcke, automatische Einstellungen und Ausrichtung.
- v1.58.5 : Ein grünes Häkchen kennzeichnet die Standardgenerierung. Alle drei Zeilen der Legende sind ausgerichtet.
- v1.58.4 : Ein roter Rahmen und ein Ausrufezeichen kennzeichnen die vollständige Neuberechnung des Zugplans.
- v1.58.3 : Wird ein Mitglied mit Rang R1 bis R3 manuell eingetragen, verschiebt sich der R4-Turnus. Die Legende erklärt die beiden Schaltflächen.
- v1.58.2 : Bei der normalen Generierung bleiben manuelle Zugzuweisungen erhalten. „Alles neu generieren“ ersetzt nach einer Bestätigung reguläre manuelle Zuweisungen.
- v1.57.63 : Die Auslosung besetzt möglichst viele zulässige Plätze. Geburtstage verschieben den R4-Rotationsplatz. In Nichtschaltjahren werden Geburtstage vom 29. Februar am 28. gefeiert.

## Mitgliederverwaltung
- v1.58.6 : Die Leistungsansicht zeigt das Mitgliederprofil, Spenden- und VS-Ranglisten sowie den Zugverlauf.
- v1.58.3 : Die Mitgliederliste zeigt die aktiven Filter und die Anzahl der Ergebnisse an.
- Prototypen vom 2. Dezember: Filter, separates Hinzufügen-Formular, Löschbestätigung und Mitglieder-/Zugmigration.
- Tactical V48: Speicherwarteschlange für Mitgliederänderungen.
- v1.53.2–3: Löschung rückgängig machen und Layout anpassen.
- v1.55.7 (Variante): Behandlung von Umbenennungen.
- v1.57.28–30: mobile Details, Rollenzähler, Speicheranzeige und vereinfachte Suche.

## Ranglisten und OCR
- v1.59.0 : Vergleiche Spieler- und Allianzleistungen, verfolge datierte Ziele und finde Belege im eigenen OCR-Archiv. Die Allianztabelle wurde vereinfacht und Serbisch in lateinischer Schrift ist verfügbar.
- v1.58.7 : Bilder werden während des Scans hochgeladen und bei der Bestätigung zugeordnet. Spenden- und VS-Ansichten laden die Quellen der Woche herunter.
- v1.58.6 : Die Originalbilder werden privat archiviert und sind in der Leistungsansicht abrufbar.
- Tactical V39–41: Screenshot-Import, Zeilenerkennung, Prüfung von Rängen und Punktzahlen, Erkennung von Unsicherheiten.
- Tactical V44–46: Zusammenführung nach Rang, Löschen von Ranglisten und Prüfung von Inkonsistenzen.
- v1.56: getrennte VS- und Spendenseiten mit Verlaufsverfolgung.
- v1.56.7–11: Erkennung persönlicher Screenshots, Namensabgleich und Lesebericht.
- v1.57.0–4: OCR-Speicher, Lesen gruppierter Punktzahlen, Diagnose und Punkteabgleich.
- v1.57.7–11: Median, Ziele und Hervorhebung von Ergebnissen, Verlauf.
- v1.57.12–18: Rekonstruktion von Spendenblöcken, Zusammenführung von Beobachtungen, Ranglesung und Wiederherstellung unsicherer Ränge.
- v1.57.20: weitere Anpassungen der Lesung.

## Desert Storm
- Prototypen vom 3. Dezember: zwei Phasen, Ziele, gemeinsame Reserve und mobile Einheit, Beibehaltung von Zuweisungen und Bildexport.
- Archive vom 4. Dezember: mehrsprachiges öffentliches Werkzeug, Teilen bearbeitbarer Kopien, Teamauswahl, Bedienbarkeit und mobiler Export; offizielle Integration und einklappbare Aufstellung.
- Tactical V3–22: Legende, Notizen, tabellarische Aufstellung, Bildausschnittsanpassungen und Exportübersetzungen.
- v1.53: Phasenbezeichnungen.
- v1.55–55.6: Schnellzuweisung, Positionscodes, Statuslegende, Zoom und Nomenklatur.
- v1.56.5–6: Anzeige von Kampflisten und Positionscodes.

## Ereignisse und Benachrichtigungen
- Archive vom 2. Dezember: mehrfarbige Ereignisse, teuflische Warnungen, Benachrichtigungsauswahl und ST-Uhr; Echtzeit- und kompakte Uhrvarianten.
- Archive vom 4. Dezember: Warnungen gruppiert und Schaltflächen korrigiert.
- v1.49: Module für Kalender, bestätigte Ereignisse, Uhr und Push vorhanden.

## Administration und Sicherheit
- v1.57.58 : Ein Schloss neben der Design-Schaltfläche öffnet die Verwaltung mit der bestehenden Sitzung und den vorhandenen Berechtigungen.
- Archive vom 2.–4. Dezember: personalisierte Konten, Abschaffung des einheitlichen Codes, manuelle Administratorverwaltung, gleiche Rechte und Schutz des Kontos adminldr1.
- v1.51–53.3: Aktivitätsverlauf, Wiederherstellung, Anzeige der Änderungen und Wiederherstellungskennzeichnung.
- v1.57.41–42: Schutz des Zugverlaufs auf Oberflächenebene; SQL-Schutz separat bereitgestellt.
- v1.57.44: integrierte Versionshinweise; v1.57.48–51: Funktionsverlauf und konsolidierte Chronologie ohne Überschneidungen.

## Oberfläche und Sprachen
- Archive vom 2.–4. Dezember: gemeinsame Sprache in neun Sprachen, einheitliche mobile Navigation, harmonisierte Themen und Symbole.
- Tactical V27–29: Seitenmenü, Sprach- und Themensteuerung, Versionsanzeige.
- v1.49–50: Navigation und mobiles Menü, Hintergrund- und Dialogverwaltung.
- v1.57.36: Lokalisierung von Themen und Statistiken.
- v1.57.43–47: einklappbare Blöcke und Ausrichtung von Einstellungen und Diagrammen.

## Simulatoren und Werkzeuge
- Archiv vom 4. Dezember: UR/SSR-Sternlegende des Simulators wiederhergestellt.
- v1.49: Simulator, Truhenrechner, Geheimaufgaben und Serververzeichnis vorhanden; ihr ursprüngliches Erstellungsdatum ist nicht bekannt.

## Infrastruktur
- v1.58.0 : Diese Version bündelt die R4-Rotation, die optimierte Zugauslosung, die geschützte Desert-Storm-Freigabe und die Veröffentlichungsprüfungen. Turnstile bleibt deaktiviert.
- v1.57.64 : Desert Storm nutzt geschützte Freigabefunktionen, gültige Links bleiben nutzbar. Die Anmeldung kann Turnstile nach der Einrichtung in Supabase Auth verwenden.
- v1.57.62 : Die Verwaltungsuhr wurde korrigiert, fehlende Beschriftungen wurden ergänzt und Veröffentlichungsprüfungen verschärft. Wenn die Ranglisten nicht geladen werden können, kehrt der Zugplan zur zuletzt geladenen Woche zurück. Für die Auslosung zählen nur die Ranglisten der Vorwoche.
- v1.57.61 : Gemeinsame Berechnung des Kalendertags im Zugmodul, Dokumentation, Prüfungen und verifizierte Produktionspakete.
- v1.57.60 : Der Premium-Hintergrund liegt in einem eigenen Ordner, damit weitere Ankündigungsstile ergänzt werden können.
- v1.57.59 : Stylesheets wurden unter /styles/ zusammengefasst. Ungenutzte Bilder und die eigenständige Demo der Zugankündigung wurden entfernt.
- v1.57.58 : Skripte nach Modul gruppiert. Netlify leitet frühere Verwaltungsadressen weiterhin um.
- Mitglieder-/Zugmigrationsarchiv vom 2. Dezember: Migrationsskripte für PROD.
- v1.49: Datenbank-, Authentifizierungs-, Manifest- und Service-Worker-Module vorhanden.
- Die Archive belegen Codezustände, nicht Bereitstellungsdaten oder erfolgreiche Migrationen.
