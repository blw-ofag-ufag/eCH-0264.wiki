> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

Öffentlich-rechtliche Kontrolldaten lassen sich heute nur eingeschränkt wiederverwenden.
Teils sind die erhobenen Daten schwer zu interpretieren, teils fehlen Angaben, die Datenbezügerinnen und Datenbezüger brauchen.

## Uneinheitlicher Begriff der Kontrolle

Acontrol identifiziert eine Kontrolle über ihr Datum, ihren Inhalt (eine oder mehrere Kontrollrubriken) und ihr Objekt (Betrieb und Person) (Weisungen Acontrol, zu Ziff. 1).
Was als eine Kontrolle erfasst wird, hängt aber vom Kanton ab.
Die Westschweizer Kantone (Acorda) sprechen von einem «Kontrollbesuch», der aus mehreren «Kontrollen» besteht, je eine pro kontrolliertem Bereich, zum Beispiel ÖLN und RAUS.
Andere Kantone erfassen dieselbe Begehung als eine Kontrolle mit mehreren Rubriken.
Deshalb lassen sich Kontrollen und kontrollierte Kontrollbereiche heute kaum richtig zählen und zwischen Kantonen nicht vergleichen.
Einheitlich definierte Begriffe ([Fachglossar](https://blw-ofag-ufag.github.io/eCH-0264/#sec-glossary)) sind die Voraussetzung dafür, dass alle Akteure Kontrolldaten gleich interpretieren.

## Interpretierbarkeit der Kontrollergebnisse

Acontrol kennt die Ergebnisse «Mangel» (M), «nicht kontrolliert» (NK) und «nicht zutreffend» (NZ), aber kein positives Ergebnis.
Kontrollpunkte, Punktegruppen oder Rubriken ohne Ergebnis interpretiert Acontrol als «keine Mängel festgestellt» (Weisungen Acontrol, zu Ziff. 2).
Ein fehlendes Ergebnis kann deshalb heissen, dass ein Kontrollpunkt ohne Mangel kontrolliert wurde, oder dass er gar nicht kontrolliert wurde.
Liefert ein Kanton nur einzelne Kontrollpunkte einer Rubrik, gelten zum Beispiel auch die Kontrollpunkte zur Haltung von Straussen als ohne Mangel, selbst auf Betrieben, die nur Hühner halten (in der Arbeitsgruppe «Chüngeli-Problem» genannt).

Bei Grundkontrollen im ÖLN und in den Direktzahlungsprogrammen prüft die Kontrollperson nur die Fokuskontrollpunkte des Kontrollauftrags; zu den übrigen Kontrollpunkten der Rubrik wird nichts erfasst, auch kein NK (Weisungen VKKL, zu Art. 2 Abs. 1; Weisungen Acontrol, Tabelle 6).
Für veterinärrechtliche Kontrollen gilt diese Regel nicht.
Sie spart Erfassungsaufwand, macht aber unkenntlich, welche Kontrollpunkte kontrolliert wurden.
Für Auswertungen fehlt damit der Nenner: Man weiss, wie oft bei einem Kontrollpunkt ein Mangel festgestellt wurde, aber nicht, wie oft er kontrolliert wurde.

Kantonale Anwendungen gehen damit unterschiedlich um.
eControls im Kanton Wallis verlangt für jeden Kontrollpunkt ein Ergebnis, auch «in Ordnung», und setzt bei Grundkontrollen die Kontrollpunkte ausserhalb der Fokuskontrollpunkte automatisch auf NK.
Ein offensichtlicher Mangel bei einem dieser Kontrollpunkte lässt sich so nicht erfassen.
Die Kontrollperson muss ihn aber auch ausserhalb ihres Kontrollauftrags dokumentieren und der zuständigen Vollzugsbehörde melden (Art. 7 Abs. 4 VKKL und Weisungen dazu, Art. 15 MNKPV), und in Acontrol ist dafür ein M zu erfassen (Weisungen Acontrol, zu Ziff. 2).
Fehler entstehen auch, wenn Kontrollpunkte von Programmen, für die ein Betrieb nicht angemeldet ist, mit «in Ordnung» statt NZ erfasst werden.
Das betrifft vor allem die Tierwohlprogramme: Die Tierbestände für die Direktzahlungen stammen aus dem Vorjahr, und die Anmeldungen werden nicht immer geprüft.

Schliesslich fassen viele Kontrollpunkte mehrere Anforderungen zusammen, zum Beispiel «BFF-Auflagen eingehalten», das unter anderem das Abführen des Schnittguts und das Verbot von Mulchen und Steinbrechern umfasst.
Ein Mangel sagt dann nicht, welche Anforderung nicht erfüllt ist, und Label-Organisationen können nicht beurteilen, ob ihre Anforderungen geprüft wurden.
In den Daten des Projekts ([#45](https://github.com/blw-ofag-ufag/eCH-0264/pull/45), Stand Dezember 2026) prüfen 570 von 872 Acontrol-Kontrollpunkten mehr als eine Anforderung, bei IP-SUISSE 189 von 421 und bei Bio Suisse 87 von 176 (jeweils nur Kontrollpunkte mit verknüpften Anforderungen).
Die Anteile hängen davon ab, wie fein die Anforderungen im Projekt erfasst sind, und sind nur ein Anhaltspunkt.

## Identifikation der Kontrollobjekte

Drei Probleme erschweren es, Kontrollergebnisse dem richtigen Kontrollobjekt zuzuordnen:

1. **Ort der Erfassung.** Die Ergebnisse sind auf der Betriebseinheit zu erfassen, auf der die Kontrolle stattfand, zum Beispiel auf der Produktionsstätte (Weisungen Acontrol, zu Ziff. 1.1). In der Praxis werden sie teilweise auf dem Kopfbetrieb erfasst.
2. **Verschiedene Identifikatoren.** Acontrol akzeptiert die kantonale Betriebsnummer, die AGIS-Nummer, die TVD-Nummer, die BUR-Nummer oder die UID. Diese Nummern bezeichnen nicht dasselbe: Die UID identifiziert die rechtliche Einheit (Art. 3 UIDG), die BUR-Nummer die örtliche Einheit, die TVD-Nummer die Tierhaltung. Label-Organisationen identifizieren ihre Mitglieder teilweise über die TVD-Nummer, agridata.ch über UID und BUR-Nummer. Sind die Betriebe nicht korrekt erfasst, lassen sich die Nummern nicht eindeutig einander zuordnen.
3. **TVD-Nummer nur für Tierhaltungen.** Jede Tierhaltung hat eine TVD-Nummer (Art. 15 IdTVD-V), Betriebe ohne Tiere haben keine. Seit der Erneuerung der TVD im Oktober 2026 entspricht jede TVD-Nummer einer BUR-Nummer; längerfristig soll die BUR-Nummer die TVD-Nummer ersetzen ([FAQ TVD](https://tvd-bdta.ch/support/bur-nummer/)).

## Zeitraum und Aktualität

Über agridata.ch sind höchstens die Kontrollen des laufenden und der drei vorangehenden Kalenderjahre verfügbar, obwohl der Kontrollrhythmus bis zu acht Jahre beträgt (Art. 3 VKKL); vor 2020 sind die Daten lückenhaft.
Die Kantone erfassen die Ergebnisse innerhalb eines Monats nach der Kontrolle, bei wesentlichen oder schwerwiegenden Mängeln in der Lebensmittelsicherheit, der Tiergesundheit und im Tierschutz innerhalb von fünf Arbeitstagen, und vervollständigen die Daten eines Jahres bis am 31. Januar des Folgejahres (Art. 8 ISLV).
Die meisten Ergebnisse sind deshalb schon vor der Plausibilisierung durch das BLW verfügbar.

## Fehlende Angaben

- **Massnahmen und Sanktionen** sind in Acontrol enthalten, dürfen aber Dritten nicht zugänglich gemacht werden (Art. 27 Abs. 5 und 9 ISLV; Issue [#22](https://github.com/blw-ofag-ufag/eCH-0264/issues/22)). Wird ein Kontrollpunkt in mehreren Aufträgen kontrolliert, zum Beispiel nach Bio-Verordnung und nach Bio Suisse, können verschiedene Massnahmen zutreffen.
- **Die Qualifikation der Kontrollperson** fehlt. Sie zeigt bei Feststellungen ausserhalb des Kontrollauftrags, ob eine Folgekontrolle nötig ist (Issue [#51](https://github.com/blw-ofag-ufag/eCH-0264/issues/51)).
- **Die Kontrollmethode** fehlt: ob ein Ergebnis vor Ort, durch eine Verwaltungskontrolle oder durch eine Laboranalyse entstanden ist.
- **Nachweise** wie Fotos oder Dokumente fehlen.

## Quellen

- Weisungen und Erläuterungen zum Informationssystem für Kontrolldaten (Acontrol), Stand 1. Januar 2026
- Weisungen und Erläuterungen zur VKKL, Stand 1. Januar 2026
- [Verordnung über die Koordination der Kontrollen auf Landwirtschaftsbetrieben (VKKL), Art. 3 und 7](https://www.fedlex.admin.ch/eli/cc/2018/673/de)
- [Verordnung über den mehrjährigen nationalen Kontrollplan für die Lebensmittelkette und die Gebrauchsgegenstände (MNKPV), Art. 15](https://www.fedlex.admin.ch/eli/cc/2020/459/de#art_15)
- [Verordnung über Informationssysteme im Bereich der Landwirtschaft (ISLV), Art. 8 und 27](https://www.fedlex.admin.ch/eli/cc/2013/733/de)
- [Verordnung über die Identitas AG und die Tierverkehrsdatenbank (IdTVD-V), Art. 15](https://www.fedlex.admin.ch/eli/cc/2021/751/de#art_15)
- [Bundesgesetz über die Unternehmens-Identifikationsnummer (UIDG), Art. 3](https://www.fedlex.admin.ch/eli/cc/2010/705/de#art_3)
- [TVD: Was ist die BUR-Nummer und warum wird sie angezeigt?](https://tvd-bdta.ch/support/bur-nummer/)
- Rückmeldungen der Arbeitsgruppe zum Entwurf 1.0.0-2 und Sitzungen der Arbeitsgruppe 2026
