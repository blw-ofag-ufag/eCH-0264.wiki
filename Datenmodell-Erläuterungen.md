> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

Das [Kapitel Datenmodell im Standard](https://blw-ofag-ufag.github.io/eCH-0264/#sec-data-model) zeigt das konzeptionelle Datenmodell und nennt die Absicht hinter den Klassen.
Diese Seite erläutert die Klassen ausführlicher und hält den Stand der Diskussion fest.
Quelle des Diagramms: [`docs/de/assets/puml/conceptual_model.puml`](https://github.com/blw-ofag-ufag/eCH-0264/blob/main/docs/de/assets/puml/conceptual_model.puml) (eingeführt mit PR [#31](https://github.com/blw-ofag-ufag/eCH-0264/issues/31)).

## Grundprinzipien

Das Datenmodell beruht auf vier Prinzipien:

1. **Trennung von Referenz- und Transaktionsdaten.** Referenzdaten beschreiben, *was* kontrolliert wird: Rechtsgrundlagen, Anforderungen und Kontrollpunkte. Sie ändern sich selten und gelten für viele Kontrollen. Transaktionsdaten beschreiben, *was bei einer Kontrolle festgestellt wurde*: die Kontrolle selbst, ihre Befunde, Mängel und Massnahmen.
2. **Verweise statt Stammdaten.** Wie die heutigen Kontrolldaten ([Kontrolldaten heute](Kontext-Landwirtschaftliche-Kontrolldaten#kontrolldaten-heute)) enthält das Datenmodell keine Stammdaten von Betrieben, Personen und Organisationen. Es verweist über Identifikatoren auf die Stammdaten der zuständigen Systeme.
3. **Rückverfolgbarkeit bis zur Rechtsgrundlage.** Jeder Kontrollpunkt prüft eine Anforderung, und jede Anforderung ist aus einer Textstelle eines Dokuments abgeleitet. So lässt sich zu jedem Befund nachvollziehen, auf welcher Rechtsgrundlage oder Richtlinie er beruht.
4. **Befunde statt nur Mängel.** Eine Kontrolle hält für jeden geprüften Kontrollpunkt einen Befund fest, nicht nur für die festgestellten Mängel. Ein Mangel ist ein spezieller Fall eines Befunds. Damit wird sichtbar, welche Kontrollpunkte kontrolliert wurden und welche nicht.

## Klassen

### Referenzdaten

Die Referenzdaten bilden die Kette von der Rechtsgrundlage bis zum Kontrollpunkt ab:

- **Dokument.** Ein Dokument ist eine Rechtsgrundlage oder Richtlinie, zum Beispiel eine Verordnung oder die Richtlinien einer Label-Organisation. Es wird von einer Organisation herausgegeben, hat einen Namen und einen Identifikator und gilt in einem bestimmten Zeitraum. Ein Dokument kann andere Dokumente zitieren.
- **Textstelle.** Eine Textstelle ist ein Teil eines Dokuments, zum Beispiel ein Artikel oder ein Absatz, und enthält dessen Wortlaut. Textstellen können ineinander verschachtelt sein.
- **Anforderung.** Eine Anforderung ist aus einer Textstelle abgeleitet und beschreibt, was ein Betrieb erfüllen muss. Sie gilt für ein Programm.
- **Programm.** Ein Programm ist zum Beispiel ein Direktzahlungsprogramm oder ein Label-Programm, für das ein Betrieb Anforderungen erfüllen muss.
- **Kontrollpunkt.** Ein Kontrollpunkt prüft eine Anforderung. Er hat einen Identifikator, einen Namen und eine Beschreibung.
- **Kontrollpunktekatalog.** Ein Kontrollpunktekatalog fasst Kontrollpunkte zusammen und wird von einer Organisation verantwortet, zum Beispiel vom BLW für ein bestimmtes Jahr. Kataloge können weitere Kataloge umfassen und bilden so die Gliederung der Kontrollpunkte ab ([Hierarchie der Kontrollpunkte](Kontext-Landwirtschaftliche-Kontrolldaten#hierarchie-und-entstehung-von-kontrollpunkten)).

### Transaktionsdaten

Die Transaktionsdaten halten fest, was bei einer Kontrolle geschieht:

- **Kontrolle.** Eine Kontrolle betrifft eine örtliche Einheit und wird von einer Person im Auftrag einer Organisation durchgeführt. Sie hat ein Datum, eine Kontrollart, einen Status und einen Kontrollgrund.
- **Befund.** Eine Kontrolle enthält Befunde. Jeder Befund prüft einen Kontrollpunkt und hält das Ergebnis fest, bei Bedarf mit einer Bemerkung.
- **Mangel.** Ein Mangel ist ein spezieller Fall eines Befunds, bei dem eine Anforderung nicht erfüllt ist. Er wird beschrieben und führt zu einer Massnahme.
- **Massnahme.** Eine Massnahme richtet sich an eine rechtliche Einheit, zum Beispiel eine Kürzung von Direktzahlungen. Sie kann eine Nachkontrolle auslösen.
- **Qualifikation.** Eine Person besitzt Qualifikationen, die sie für bestimmte Kontrollen berechtigen.

### Externe Stammdaten

Das Datenmodell verweist auf vier Arten von Stammdaten, die in anderen Systemen geführt werden, zum Beispiel im Agrarpolitischen Informationssystem (AGIS):

- **Person**, zum Beispiel die Kontrollperson,
- **Organisation**, zum Beispiel eine Kontrollstelle oder die Herausgeberin eines Dokuments,
- **Örtliche Einheit**, zum Beispiel ein Betrieb, und
- **Rechtliche Einheit**, zu der eine örtliche Einheit gehört.

Die Begriffe folgen eCH-0261. Das Datenmodell übernimmt von diesen Objekten nur die Identifikatoren.

## Offene Fragen

| Thema | Issue |
|:--|:--|
| Was ist eine Kontrolle? (Verschachtelung, Einzel- und Sammelkontrolle, Kampagne, Event) | [#47](https://github.com/blw-ofag-ufag/eCH-0264/issues/47) |
| Kontrollgrund und Nachkontrolle, Bezug auf frühere Kontrollen | [#17](https://github.com/blw-ofag-ufag/eCH-0264/issues/17) |
| Massnahmen und Sanktionen | [#21](https://github.com/blw-ofag-ufag/eCH-0264/issues/21), [#22](https://github.com/blw-ofag-ufag/eCH-0264/issues/22) |
| Berechtigungs- und Freigabekonzept | [#48](https://github.com/blw-ofag-ufag/eCH-0264/issues/48) |
| Kontrollergebnis eines Befunds (Codeliste, Fotos, Zahlen, Bemerkung, vordefinierte Abweichungen) | [#49](https://github.com/blw-ofag-ufag/eCH-0264/issues/49) |
| Bezieht sich ein Befund auf einen Kontrollpunkt oder eine Anforderung? | [#28](https://github.com/blw-ofag-ufag/eCH-0264/issues/28) |
| Prüfanleitung zu Kontrollpunkten | [#50](https://github.com/blw-ofag-ufag/eCH-0264/issues/50) |
| Qualifikation der Kontrollperson | [#51](https://github.com/blw-ofag-ufag/eCH-0264/issues/51) |
| Geltungsbereich, übergreifende Anforderungen, Ausnahmen | [#18](https://github.com/blw-ofag-ufag/eCH-0264/issues/18), [#19](https://github.com/blw-ofag-ufag/eCH-0264/issues/19), [#20](https://github.com/blw-ofag-ufag/eCH-0264/issues/20) |
| Kontrollpunkte ohne Anforderung | [#44](https://github.com/blw-ofag-ufag/eCH-0264/issues/44) |
| Tierkategorie | [#27](https://github.com/blw-ofag-ufag/eCH-0264/issues/27) |
| Kontrollierte Einheit | [#6](https://github.com/blw-ofag-ufag/eCH-0264/issues/6) |

## Entwicklung

- **Prototyp (Herbst 2026):** Klassen Anforderung, Kontrollpunkt, Resultat und Plausibilisierung. Die Plausibilisierung hielt fest, wie ein Resultat zustande kam (Organisation, Person, Qualifikation).
- **Rückmeldungen:** Allgemeine Angaben wie Datum, Status und Ort gehören in eine übergeordnete Klasse Kontrolle, nicht zu jedem Resultat ([#16](https://github.com/blw-ofag-ufag/eCH-0264/issues/16)). Ein Kontrollpunkt kann mehrere Anforderungen prüfen und von öffentlich-rechtlichen und privatrechtlichen Herausgebern genutzt werden.
- **Vorschlag (November 2026):** Trennung von Referenz- und Transaktionsdaten, externe Stammdaten nur referenziert, Kontrollpunktekataloge beliebig tief verschachtelt.
- **Überarbeitung (Dezember 2026):** «Befund» statt «Beobachtung», verschachtelte Kontrollen ([#31](https://github.com/blw-ofag-ufag/eCH-0264/issues/31)).
