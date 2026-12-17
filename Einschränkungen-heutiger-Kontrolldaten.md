> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

## Einschränkungen der heutigen Kontrolldaten

Die Wiederverwendbarkeit öffentlich-rechtlicher Kontrolldaten entspricht nicht den Bedürfnissen der Akteure.
Das liegt teils an der Form der Daten, die ihre Interpretation erschwert, teils am Umfang der erhobenen Daten.
Während die Form der bereits erhobenen Daten durch einheitliche Begriffe und ein künftiges Datenmodell verbessert werden kann, lässt sich die Datenerhebung selbst nur mit grossem Aufwand erweitern.

**Fehlende einheitliche Definitionen.**
Datenbezügerinnen und Datenbezüger haben Schwierigkeiten, Kontrolldaten zu interpretieren, weil die Begriffe in den Kontrollpunkten nicht einheitlich definiert sind.
Semantische Interoperabilität setzt voraus, dass alle Akteure Begriffsdefinitionen aus demselben Glossar verwenden ([Fachglossar](https://blw-ofag-ufag.github.io/eCH-0264/#sec-glossary)).

**Begrenzter Informationsgehalt der Kontrollergebnisse.**
In Acontrol können nur die Ergebnisse «Mangel», «nicht zutreffend» (NZ) und «nicht kontrolliert» (NK) erfasst werden; fehlt ein Ergebnis, gilt der Kontrollpunkt als «ohne Mangel».
Bei Grundkontrollen müssen zudem nur die Fokuskontrollpunkte geprüft werden, und nicht geprüfte übrige Kontrollpunkte müssen nicht als «nicht kontrolliert» gekennzeichnet werden.
Das senkt den Erfassungsaufwand, führt aber dazu, dass nicht erkennbar ist, welche Kontrollpunkte tatsächlich kontrolliert wurden. 
In der Applikation eControls im Kanton Wallis wird für jeden Kontrollpunkt ein explizites Ergebnis («in Ordnung», «Mangel», «nicht kontrolliert» oder «nicht zutreffend») verlangtund setzen bei Fokuskontrollen nicht gezielt geprüfte Kontrollpunkte automatisch auf «nicht kontrolliert». Es gibt noch Fehlerquellen und teilweise werden Kontrollpunkte von Programmen, für die ein Betrieb nicht angemeldet ist, mit «in Ordnung» statt «nicht zutreffend» erfasst. Das betrifft insbesondere die Tierwohlprogramme: Die Tierbestandsdaten für die Berechnung der Direktzahlungen liegen ein Jahr zurück, und die Anmeldungen für Direktzahlungsprogramme werden nicht immer geprüft.

> **Das Chüngeli-Problem**
> 
> Acontrol kennt die Kontrollrubriken nur als Ganzes.
> Planen Kantone Kontrollen mit einzelnen Kontrollpunkten und liefern nur diese, ergänzt Acontrol die übrigen Kontrollpunkte der Rubrik automatisch mit dem Ergebnis «ohne Mangel».
> So entstehen Ergebnisse zu Kontrollpunkten, die gar nicht kontrolliert wurden, zum Beispiel zur Haltung von Straussen auf Betrieben, die nur Hühner halten.

**Sammel-Kontrollpunkte.**
Manche Kontrollpunkte fassen viele Anforderungen zusammen, zum Beispiel «BFF-Auflagen eingehalten».
Label-Organisationen können dann nicht beurteilen, ob ihre spezifischen Anforderungen geprüft wurden.

**Identifikation der Kontrollobjekte.**
Kontrollergebnisse beziehen sich je nach Bereich auf den Betrieb, die Produktionsstätte oder die Tierhaltung.
Label-Organisationen identifizieren ihre Mitglieder teilweise nur über die TVD-Nummer, agridata.ch dagegen über UID und BUR-Nummer; nicht bei jeder Tierhaltung ist eine TVD-Nummer hinterlegt.

**Limitierte historische Daten und Aktualität.**
Über agridata.ch sind höchstens die Kontrollen der letzten vier Kalenderjahre verfügbar, der Kontrollrhythmus beträgt aber bis zu acht Jahre.
Vor 2020 sind die Daten lückenhaft.
Zudem stehen Ergebnisse oft erst nach der Plausibilisierung im Folgejahr zur Verfügung – für die Planung privatrechtlicher Kontrollen häufig zu spät.

**Fehlende Angaben.**
Fehlende Angaben in den heute verfügbaren Kontrolldaten umfassen Massnahmen und Sanktionen, die Qualifikation der Kontrollperson, die Erhebungsmethode und Nachweise wie Fotos. 
Auf einem Kontrollpunkt können zudem verschiedene Massnahmen und Sanktionen zutreffen, insbesondere wenn der Kontrollpunkt gleichzeitig im Rahmen mehrerer Aufträge kontrolliert wurde (z.B. Bio-Verordnung und Bio-Suisse).
Die Qualifikation der Kontrollperson ist nötig, um bei Feststellungen ausserhalb des Auftrags zu beurteilen, ob eine Folgekontrolle ausgelöst werden muss.

## Bekannte Lücken

Rückmeldungen zum Entwurf 1.0.0-2, die auf dieser Seite noch umzusetzen sind:

- [ ] Fehlende einheitliche Definitionen: ein konkretes Beispiel ergänzen.
- [ ] In Acontrol wird «ohne Mangel» nur auf Stufe Kontrollrubrik erfasst. Für Auswertungen auf Stufe Kontrollpunkt fehlt der Nenner (wie oft wurde ein Kontrollpunkt tatsächlich kontrolliert).
- [ ] Die Regel zu den Fokuskontrollpunkten gilt nicht für veterinärrechtliche Kontrollen.
- [ ] Wird ein Kontrollpunkt, der kein Fokuskontrollpunkt ist, automatisch auf «nicht kontrolliert» gesetzt, kann ein dort festgestellter Mangel nicht erfasst werden.
- [ ] Bei den Kontrollpunkten der Labels dürften Sammel-Kontrollpunkte noch häufiger sein (siehe auch Issue [#44](https://github.com/blw-ofag-ufag/eCH-0264/issues/44)).
- [ ] Identifikation der Kontrollobjekte: Die drei Probleme getrennt darstellen (Erfassung auf dem Kopfbetrieb oder am Standort; unterschiedliche Identifikatoren, die bei korrekter Organisation 1:1:1 zusammenhängen; TVD-Nummer nur für bestimmte Tierhaltungen).
- [ ] Aktualität: Die meisten Daten stehen vor der Plausibilisierung zur Verfügung; die Plausibilisierung dient der Qualitätssicherung und ist nicht die Ursache von Verzögerungen.
- [ ] Massnahmen und Sanktionen werden nicht nach aussen gegeben (siehe Issue [#22](https://github.com/blw-ofag-ufag/eCH-0264/issues/22)).
- [ ] Qualifikation der Kontrollperson: Für welche Bereiche ist sie nötig (siehe Issue [#51](https://github.com/blw-ofag-ufag/eCH-0264/issues/51))?
