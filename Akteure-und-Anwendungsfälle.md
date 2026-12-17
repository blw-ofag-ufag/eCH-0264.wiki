> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

## Akteure

| Akteur | Rolle im Kontrollwesen | Hauptinteresse an Kontrolldaten |
|:--|:--|:--|
| Bewirtschafterinnen und Bewirtschafter | Kontrollierte Personen, Datenproduzentinnen und Datenproduzenten | Weniger und besser koordinierte Kontrollen, Transparenz über die geltenden Anforderungen |
| BLW, BLV, BAFU | Herausgeber öffentlich-rechtlicher Kontrollpunkte, Oberaufsicht, Betrieb von Acontrol | Vergleichbare, vollständige und plausible Kontrolldaten |
| Kantonale Vollzugsbehörden und Kontrollkoordinationsstellen | Auftraggeber und Verwerter öffentlich-rechtlicher Kontrollen | Einheitliche Datenlieferungen, automatisierte Mängelmeldungen |
| Kontrollstellen (zum Beispiel bio.inspecta, Agrosolution, KUT, KOL) | Durchführung öffentlich-rechtlicher und privatrechtlicher Kontrollen | Ein nationales Schema statt vieler kantonaler Lösungen, Zugriff auf Basisinformationen |
| Label-Organisationen (zum Beispiel Bio Suisse, IP-Suisse, Mutterkuh Schweiz, QM Schweizer Fleisch) | Herausgeber privatrechtlicher Kontrollpunkte, Datenbezüger | Öffentlich-rechtliche Ergebnisse wiederverwenden und eigene Kontrollen reduzieren |
| agridata.ch | Datenübertragungsdienst | Klar beschriebene Datenprodukte, rechtlich abgestützte Einwilligungen |

## Anwendungsfälle

Die Anwendungsfälle dienen dazu, die Geschäftsobjekte für das Datenmodell zu ermitteln. Sie werden nicht in den Standard aufgenommen. Nicht alle genannten Geschäftsobjekte werden im Datenmodell verwendet.

| ID | Anwendungsfall | Akteure | Benötigte Geschäftsobjekte | Quelle |
|:--|:--|:--|:--|:--|
| UC-01 | Eine Label-Organisation bezieht mit Einwilligung der Bewirtschafterin oder des Bewirtschafters öffentlich-rechtliche Kontrolldaten, um auf eigene Kontrollen zu verzichten oder sie zu vereinfachen (zum Beispiel beef control für Mutterkuh Schweiz, IP-Suisse). | Label-Organisation, BLW, Bewirtschafter/in | Kontrolle, Kontrollumfang, Kontrollergebnis, Mangel, Programmteilnahme | Entwurf, Mutterkuh Schweiz, IP-Suisse |
| UC-02 | Eine Label-Organisation will wissen, ob ein öffentlich-rechtliches Programm (ÖLN, BTS, RAUS, GMF) erfüllt ist; ein Programm kann auch mit einzelnen Mängeln erfüllt sein (der ÖLN gilt zum Beispiel erst ab 110 Sanktionspunkten als nicht erfüllt). | Label-Organisation | Programmteilnahme mit Programmerfüllung, Zertifikat, Sanktion | Entwurf, erweitert (Mutterkuh Schweiz) |
| UC-03 | Eine Kontrollstelle meldet meldepflichtige Mängel strukturiert an die zuständigen Akteure (Landwirtschaftsamt, Kantonschemiker, Gewässerschutz) statt per E-Mail. Die Empfänger filtern die für sie relevanten Resultate. | Kontrollstelle, Kantone, Kantonschemiker, Gewässerschutz | Mangel, Massnahme, Organisation, Kontrollpunkt mit zu informierenden Akteuren | Entwurf, erweitert (Bio.Inspecta) |
| UC-04 | Eine Organisation prüft, welche ihrer Kontrollpunkte durch Kontrollpunkte einer anderen Herausgeberin bereits abgedeckt sind (zum Beispiel QM Schweizer Fleisch und Tierschutz, Demeter und Bio Suisse). | Label-Organisationen, Bund | Kontrollpunkt, Anforderung, Entsprechung von Kontrollpunkten | Entwurf, QM-SF |
| UC-05 | Kontrollergebnisse werden bei einem Bewirtschafterwechsel der verantwortlichen Person zugeordnet, damit Nachfolgerinnen und Nachfolger nicht mit Mängeln konfrontiert werden. | Kantone, Label-Organisationen | Kontrolle, Bewirtschafter/in | Entwurf, KIP |
| UC-06 | Kontrollergebnisse eines Betriebs mit Produktionsstätten in mehreren Kantonen werden der richtigen Produktionsstätte zugeordnet. | Kantone, Kontrollstellen | Betrieb, Produktionsstätte, Tierhaltung | Entwurf, KIP |
| UC-07 | Das BLW plausibilisiert die jährlich gelieferten Kontrolldaten und erkennt, welche Kontrollpunkte tatsächlich kontrolliert wurden. | BLW, Kantone | Kontrollumfang, Kontrollergebnis | Entwurf |
| UC-08 | Kontrollergebnisse werden durch Fotos, Dokumente oder Satellitenbilder belegt und automatisiert oder aufgrund von Selbstdeklarationen erzeugt. | Kontrollstellen, Kantone, BLV | Nachweis, Erhebungsmethode | Entwurf |
| UC-09 | Bewirtschafterinnen und Bewirtschafter und Kontrollstellen sehen, welche Kontrollpunkte für einen Betrieb gelten. | Bewirtschafter/in, Kontrollstellen | Kontrollpunkt, Programmteilnahme | Entwurf |
| UC-10 | Kantonale Landwirtschafts- und Veterinärämter koordinieren ihre öffentlich-rechtlichen Kontrollen, damit ein Betrieb nicht mehrmals pro Jahr von verschiedenen Kontrollpersonen kontrolliert wird. | Kantone (Landwirtschaftsämter, Veterinärämter), Kontrollstellen | Kontrolle, Kontrollumfang, Betrieb | IP-Suisse |
| UC-11 | Eine Label-Organisation bezieht Mängel, Tierzahlen und -kategorien sowie Tierwohlprogramme ohne Rückfrage beim Produzenten (setzt einen rechtlich erlaubten Austausch voraus). | Label-Organisation, Bewirtschafter/in | Mangel, Tierhaltung, Programmteilnahme | QM-SF |
| UC-12 | Eine Label-Organisation bezieht die Ergebnisse kontrollierter Nährstoffbilanzen für die wenigen Betriebe, die sie benötigt, heute per Post oder E-Mail. | Label-Organisation, Kantone | Kontrolle, Kontrollergebnis, Nachweis | Mutterkuh Schweiz |
| UC-13 | Eine Kontrollstelle führt öffentlich-rechtliche und privatrechtliche Kontrollpunkte in einer Kontrolle durch. Die Kantone erhalten nur die öffentlich-rechtlichen Resultate. | Kontrollstelle, Kantone, Label-Organisation | Kontrollpunkt, Kontrolle, Kontrollergebnis | Bio.Inspecta |
| UC-14 | Auf demselben Kontrollpunkt entstehen mehrere Sanktionsarten (zum Beispiel nach Bio-Verordnung und nach Bio Suisse), die getrennt ausgewiesen werden. | Kontrollstellen, Kantone, Label-Organisationen | Kontrollpunkt, Mangel, Sanktion | Bio.Inspecta |
| UC-15 | Kontrollorganisationen beziehen privatrechtliche Kontrolldaten, die Kantone speichern, zentral, standardisiert und tagesaktuell (agridata.ch) statt einzeln bei jedem Kanton. | Kontrollorganisationen, Kantone, BLW | Kontrolle, Kontrollergebnis, Mangel | Bio.Inspecta |
| UC-16 | Alle Kontrollresultate eines Betriebs aus allen Kontrollen sind an einer Stelle verfügbar. | Kantone, Kontrollstellen, Label-Organisationen | Betrieb, Kontrolle, Kontrollergebnis | Bio.Inspecta |
| UC-17 | Bei Feststellungen ausserhalb des Kontrollauftrags (zum Beispiel ungepflegte Klauen) ist erkennbar, ob die Kontrollperson dafür qualifiziert ist. So lässt sich beurteilen, ob eine Folgekontrolle (zum Beispiel durch Veterinärinnen und Veterinäre) nötig ist. | Kontrollstellen, Kantone | Kontrollperson mit Qualifikation, Kontrollergebnis | Bio.Inspecta |
| UC-18 | Kontrollorganisationen planen Kontrollen anhand aktueller Anmeldedaten für die Direktzahlungsprogramme. | Kontrollorganisationen, Kantone, BLW | Programmteilnahme, Kontrollpunkt, Kontrollumfang | Bio.Inspecta |
| UC-19 | Private Kontrollorganisationen melden Mängel zu Anforderungen der Direktzahlungsprogramme an Acontrol oder die Kantone, damit Kürzungen geprüft werden können (offen, ob und wie das heute geschieht). | Label-Organisationen, Kontrollstellen, Kantone | Mangel, Kontrollpunkt, Massnahme | Kanton VS |
| UC-20 | Acontrol setzt Kontrollpunkte von Programmen, für die ein Betrieb nicht angemeldet ist, anhand der AGIS-Anmeldedaten beim Import automatisch auf «nicht zutreffend». | BLW, Kantone | Kontrollpunkt, Programmteilnahme, Kontrollergebnis | Kanton VS |
| UC-21 | Kontrolldaten fliessen direkt von Kanton zu Kanton, zum Beispiel damit ein Tierhalteverbot nicht umgangen werden kann, indem die betroffene Person in einen anderen Kanton umzieht. | Kantone (Veterinärämter) | Massnahme, Person, Kontrolle | Issue [#26](https://github.com/blw-ofag-ufag/eCH-0264/issues/26) |

## Bekannte Lücken

Rückmeldungen zum Entwurf 1.0.0-2, die auf dieser Seite noch umzusetzen sind:

- [ ] Akteure: Veterinärdienste führen auch Kontrollen durch.
- [ ] Akteure: agridata.ch ist ein Dienst des BLW und kein eigener Akteur.
- [ ] Akteure: Ob Transparenz über die geltenden Anforderungen für Bewirtschaftende ein Ziel dieses Standards ist, ist umstritten.
- [ ] Anwendungsfälle: Begründungen weglassen, sie schränken den Anwendungsfall unnötig ein (UC-01, UC-10).
- [ ] UC-01, UC-02, UC-11 und UC-12 überschneiden sich (Bezug öffentlich-rechtlicher Kontrolldaten mit Einwilligung über agridata.ch); zusammenführen oder abgrenzen.
- [ ] UC-03 präzisieren: Alle offensichtlichen Mängel sind meldepflichtig (Art. 7 Abs. 4 VKKL); was genau wird an wen gemeldet? Das Filtern durch die Empfänger ist ein eigener Anwendungsfall.
- [ ] UC-05: Über agridata.ch sollte bereits sichergestellt sein, dass Labels keine Daten der Vorgänger erhalten.
- [ ] UC-07: Das BLW kann nicht erkennen, ob alle durchgeführten Kontrollen in Acontrol erfasst wurden.
- [ ] UC-08 aufteilen: Belege (Fotos, Dokumente) und automatisierte Kontrollergebnisse sind verschiedene Anwendungsfälle; jede Kontrolle von Aufzeichnungen beruht auf Selbstdeklaration.
- [ ] UC-09: Umstritten, ob die Übersicht über die geltenden Anforderungen Teil des Kontrollwesens ist.
- [ ] UC-14, UC-15 und UC-19 verständlicher formulieren.
- [ ] Programmteilnahme und Anmeldungen sind Anmeldedaten aus AGIS, keine Kontrolldaten; das Datenmodell verweist höchstens darauf.
- [ ] Massnahmen und Sanktionen werden nicht an Label-Organisationen weitergegeben (siehe Issue [#22](https://github.com/blw-ofag-ufag/eCH-0264/issues/22)).
