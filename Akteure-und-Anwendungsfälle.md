> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

## Akteure

| Akteur | Rolle im Kontrollwesen | Hauptinteresse an Kontrolldaten |
|:--|:--|:--|
| Bewirtschafterinnen und Bewirtschafter | Kontrollierte Personen, Datenproduzentinnen und Datenproduzenten | Weniger und besser koordinierte Kontrollen, Transparenz über die geltenden Anforderungen |
| BLW, BLV, BAFU | Herausgeber öffentlich-rechtlicher Kontrollpunkte, Oberaufsicht; das BLW betreibt Acontrol und zusammen mit den Kantonen den Datenübertragungsdienst agridata.ch | Vergleichbare, vollständige und plausible Kontrolldaten |
| Kantonale Vollzugsbehörden (Landwirtschaftsämter, Veterinärdienste) und Kontrollkoordinationsstellen | Planung und Auftrag öffentlich-rechtlicher Kontrollen, eigene Kontrollen der Veterinärdienste, Entscheid über Massnahmen | Einheitliche Datenlieferungen, automatisierte Mängelmeldungen |
| Kontrollstellen (zum Beispiel bio.inspecta, Agrosolution, KUT, KOL) | Durchführung öffentlich-rechtlicher und privatrechtlicher Kontrollen | Ein nationales Schema statt vieler kantonaler Lösungen, Zugriff auf Basisinformationen |
| Label-Organisationen (zum Beispiel Bio Suisse, IP-SUISSE, Mutterkuh Schweiz, QM-Schweizer Fleisch) | Herausgeber privatrechtlicher Kontrollpunkte, Datenbezüger | Öffentlich-rechtliche Ergebnisse wiederverwenden und eigene Kontrollen reduzieren |

## Anwendungsfälle

Die Anwendungsfälle dienen dazu, die Geschäftsobjekte für das Datenmodell zu ermitteln, und werden nicht in den Standard aufgenommen.
Nicht alle genannten Geschäftsobjekte werden im Datenmodell verwendet.
Programmteilnahmen sind Anmeldedaten aus AGIS und keine Kontrolldaten; das Datenmodell verweist höchstens darauf.
Massnahmen und Sanktionen dürfen Dritten nicht zugänglich gemacht werden (Art. 27 ISLV, Issue [#22](https://github.com/blw-ofag-ufag/eCH-0264/issues/22)); Anwendungsfälle, in denen Label-Organisationen sie beziehen, sind deshalb nicht aufgeführt.

| ID | Anwendungsfall | Akteure | Benötigte Geschäftsobjekte | Quelle |
|:--|:--|:--|:--|:--|
| UC-01 | Eine Label-Organisation bezieht mit Einwilligung der Bewirtschafterin oder des Bewirtschafters öffentlich-rechtliche Kontrolldaten über agridata.ch, zum Beispiel Kontrollergebnisse und Mängel im Tierschutz oder die Ergebnisse kontrollierter Nährstoffbilanzen. | Label-Organisation, Bewirtschafter/in, BLW | Kontrolle, Kontrollergebnis, Mangel | Entwurf, Mutterkuh Schweiz, IP-SUISSE, QM-Schweizer Fleisch |
| UC-02 | Eine Label-Organisation will wissen, ob ein Betrieb die Anforderungen eines öffentlich-rechtlichen Programms erfüllt, zum Beispiel des ÖLN oder eines Tierwohlprogramms. Ein Programm kann auch mit Mängeln erfüllt sein; beim ÖLN führen Mängel in der Regel nur zu einer Kürzung der Direktzahlungen. | Label-Organisation | Programmteilnahme, Kontrollergebnis, Mangel, Zertifikat | Entwurf, Mutterkuh Schweiz |
| UC-03 | Eine Kontrollperson meldet Mängel und offensichtliche Verstösse ausserhalb ihres Kontrollauftrags strukturiert statt per E-Mail an die zuständigen Vollzugsbehörden, zum Beispiel an das Landwirtschaftsamt, den Veterinärdienst, den Kantonschemiker oder den Gewässerschutz (Art. 7 Abs. 4 VKKL). | Kontrollstellen, Kantone | Mangel, Kontrollpunkt, Organisation | Entwurf, bio.inspecta |
| UC-04 | Eine Vollzugsbehörde filtert aus den gemeldeten Kontrollergebnissen jene, für die sie zuständig ist. | Kantone | Kontrollergebnis, Kontrollpunkt, Anforderung | Rückmeldungen zum Entwurf |
| UC-05 | Eine Organisation prüft, welche ihrer Kontrollpunkte durch Kontrollpunkte einer anderen Herausgeberin bereits abgedeckt sind, zum Beispiel QM-Schweizer Fleisch und Tierschutz oder Demeter und Bio Suisse. | Label-Organisationen, Bund | Kontrollpunkt, Anforderung | Entwurf, QM-Schweizer Fleisch |
| UC-06 | Kontrollergebnisse werden bei einem Bewirtschafterwechsel der verantwortlichen Person zugeordnet, damit Nachfolgerinnen und Nachfolger nicht für Mängel ihrer Vorgänger belangt werden. Über agridata.ch erhalten Datenbezüger nur Daten seit dem letzten Bewirtschafterwechsel. | Kantone | Kontrolle, Bewirtschafter/in | Entwurf, KIP |
| UC-07 | Kontrollergebnisse eines Betriebs mit Produktionsstätten in mehreren Kantonen werden der richtigen Produktionsstätte zugeordnet. | Kantone, Kontrollstellen | Betrieb, Produktionsstätte, Tierhaltung | Entwurf, KIP |
| UC-08 | Das BLW plausibilisiert die gelieferten Kontrolldaten und erkennt, welche Kontrollpunkte kontrolliert wurden und ob alle durchgeführten Kontrollen in Acontrol erfasst sind. | BLW, Kantone | Kontrolle, Kontrollergebnis | Entwurf |
| UC-09 | Kontrollergebnisse werden durch Nachweise wie Fotos oder Dokumente belegt. | Kontrollstellen, Kantone | Nachweis, Kontrollergebnis | Entwurf |
| UC-10 | Kontrollergebnisse entstehen ohne Kontrolle vor Ort, zum Beispiel automatisiert aus Fernerkundung. Für Datenbezüger ist erkennbar, mit welcher Kontrollmethode ein Ergebnis entstanden ist. | Kantone, BLW, BLV | Kontrollmethode, Kontrollergebnis | Entwurf |
| UC-11 | Bewirtschafterinnen und Bewirtschafter und Kontrollstellen sehen, welche Anforderungen für einen Betrieb gelten und mit welchen Kontrollpunkten sie geprüft werden. | Bewirtschafter/in, Kontrollstellen | Anforderung, Kontrollpunkt, Programmteilnahme | Entwurf |
| UC-12 | Kantonale Landwirtschaftsämter und Veterinärdienste koordinieren ihre öffentlich-rechtlichen Kontrollen. | Kantone, Kontrollstellen | Kontrolle, Betrieb | IP-SUISSE |
| UC-13 | Eine Kontrollstelle prüft öffentlich-rechtliche und privatrechtliche Kontrollpunkte in einer Kontrolle. Die Kantone erhalten nur die öffentlich-rechtlichen Ergebnisse. | Kontrollstelle, Kantone, Label-Organisation | Kontrolle, Kontrollpunkt, Kontrollergebnis | bio.inspecta |
| UC-14 | Wird ein Kontrollpunkt nach mehreren Regelwerken kontrolliert, zum Beispiel nach der Bio-Verordnung und nach den Richtlinien von Bio Suisse, kann ein Mangel je Regelwerk eine andere Massnahme auslösen. Die Massnahmen werden getrennt ausgewiesen. | Kontrollstellen, Kantone, Label-Organisationen | Kontrollpunkt, Anforderung, Mangel, Massnahme | bio.inspecta |
| UC-15 | Kontrollorganisationen beziehen privatrechtliche Kontrolldaten, die bei den Kantonen gespeichert sind, an einer zentralen Stelle in einheitlicher Form, statt sie bei jedem Kanton einzeln abzuholen. | Kontrollorganisationen, Kantone, BLW | Kontrolle, Kontrollergebnis, Mangel | bio.inspecta |
| UC-16 | Alle Kontrollergebnisse eines Betriebs aus allen Kontrollen sind an einer Stelle verfügbar. | Kantone, Kontrollstellen, Label-Organisationen | Betrieb, Kontrolle, Kontrollergebnis | bio.inspecta |
| UC-17 | Bei Feststellungen ausserhalb des Kontrollauftrags, zum Beispiel ungepflegten Klauen, ist erkennbar, ob die Kontrollperson dafür qualifiziert ist. So lässt sich beurteilen, ob eine Folgekontrolle, zum Beispiel durch den Veterinärdienst, nötig ist. | Kontrollstellen, Kantone | Kontrollperson, Qualifikation, Kontrollergebnis | bio.inspecta |
| UC-18 | Kontrollorganisationen planen Kontrollen anhand aktueller Anmeldedaten für die Direktzahlungsprogramme. | Kontrollorganisationen, Kantone, BLW | Programmteilnahme, Kontrollpunkt | bio.inspecta |
| UC-19 | Stellt eine Kontrollstelle bei einer privatrechtlichen Kontrolle einen Mangel fest, der auch eine Anforderung eines Direktzahlungsprogramms betrifft, meldet sie ihn dem Kanton, damit dieser eine Kürzung prüfen kann. Ob und wie das heute geschieht, ist offen. | Label-Organisationen, Kontrollstellen, Kantone | Mangel, Kontrollpunkt, Anforderung | Kanton VS |
| UC-20 | Acontrol setzt Kontrollpunkte von Programmen, für die ein Betrieb nicht angemeldet ist, beim Import anhand der Anmeldedaten aus AGIS automatisch auf «nicht zutreffend». | BLW, Kantone | Kontrollpunkt, Programmteilnahme, Kontrollergebnis | Kanton VS |
| UC-21 | Kontrolldaten fliessen direkt von Kanton zu Kanton, zum Beispiel damit ein Tierhalteverbot nicht umgangen werden kann, indem die betroffene Person in einen anderen Kanton umzieht. | Kantone (Veterinärdienste) | Massnahme, Person, Kontrolle | Issue [#26](https://github.com/blw-ofag-ufag/eCH-0264/issues/26) |
