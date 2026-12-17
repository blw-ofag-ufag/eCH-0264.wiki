> Diese Seite sammelt Kontext aus der Arbeitsgruppe «Landwirtschaftliche Kontrolldaten». Sie ist **nicht Teil des Standards** eCH-0264 und wird laufend ergänzt. Korrekturen und Ergänzungen bitte als [Issue](https://github.com/blw-ofag-ufag/eCH-0264/issues) melden.

## Landwirtschaftliche Kontrollen

Betriebe, die Direktzahlungen beziehen, müssen den ökologischen Leistungsnachweis (ÖLN) erfüllen und können sich zusätzlich für freiwillige Direktzahlungsprogramme anmelden.
Darüber hinaus können sich Betriebe bei privaten Label-Organisationen für Produktionsweisen zertifizieren lassen, die über die öffentlich-rechtlichen Anforderungen hinausgehen, zum Beispiel für die integrierte Produktion (IP-Suisse) oder die biologisch-dynamische Landwirtschaft (Demeter). Anforderungen an die biologische Landwirtschaft werden sowohl öffentlich-rechtlich (Bio-Verordnung) als auch privatrechtlich vorgegeben (Bio Suisse).

Die Einhaltung der gesetzlichen Anforderungen, des ÖLN und der Direktzahlungsprogramme wird im Rahmen von Grundkontrollen und risikobasierten Kontrollen überprüft.
Ganzjahresbetriebe müssen innerhalb von acht Jahren mindestens zweimal vor Ort kontrolliert werden, Sömmerungsbetriebe mindestens einmal; für weitere Direktzahlungsbereiche gilt in der Regel eine Mindesthäufigkeit von einmal in acht Jahren.
Zusätzlich werden risikobasierte Kontrollen durchgeführt, etwa bei Mängeln in früheren Kontrollen, bei begründetem Verdacht, bei wesentlichen betrieblichen Änderungen oder in jährlich festgelegten Bereichen mit höherem Risiko.
Zentraler Bestandteil der Grundkontrollen ist ein Betriebsrundgang; hinzu kommen die Prüfung von Aufzeichnungen und Dokumenten sowie Gespräche mit den Bewirtschafterinnen und Bewirtschaftern.
Werden Mängel festgestellt, können je nach Art und Schwere die Direktzahlungen gekürzt werden.

## Datenflüsse von Kontrolldaten

Die Daten öffentlich-rechtlicher Kontrollen fliessen im System Acontrol zusammen, das vom Bundesamt für Landwirtschaft (BLW) und vom Bundesamt für Lebensmittelsicherheit und Veterinärwesen (BLV) gemeinsam genutzt wird. Die Datenflüsse unterscheiden sich je nach Kanton:

- Kontrollpersonen erfassen die Resultate bei der Kontrolle auf dem Betrieb mit einer Tablet-Applikation, zum Beispiel ACmobile oder eControls. Je nach Kanton gehen die Daten zuerst in das kantonale Agrarinformationssystem (KAIS) und von dort an Acontrol. Sie können auch direkt von der Applikation an Acontrol gehen. Teilweise fehlen Schnittstellen, zum Beispiel im Wallis: eControls generiert für einen Teil der Kontrolldaten eine für Acontrol passende XML-Datei auf. Der Kanton lädt die Daten dann manuell herunter und importiert sie in Acontrol. Das kantonale System im Wallis speichert keine Kontrolldaten, nur die Beträge von Kürzungen. Der Kanton bezieht die Resultate für die Prüfung und die Bearbeitung von Mängeln aus Acontrol.
- Kontrollstellen im Auftrag der Kantone übermitteln ihre Resultate an die Kantone. Mängel sind meldepflichtig. Ein Teil dieser Angaben geht per E-Mail an bis zu 18 Kantone, weil das Acontrol-Schema nicht alle nötigen Felder enthält. Auch Kantonschemiker und Gewässerschutzstellen ohne KAIS-Zugriff, zum Beispiel im Tessin, erhalten meldepflichtige Daten per E-Mail.
- Bio-Kontrollstellen führen jährlich Kontrollen im privatrechtlichen und alle vier jahre im öffentlich-rechtlichen Auftrag durch. Die Kantone erhalten nur die öffentlich-rechtlichen und die meldepflichtigen Resultate. Einige Kontrollstellen, zum Beispiel Bio Test Agro, senden auch privatrechtliche Resultate an die Kantone. Im Wallis erfassen Bio-Kontrollstellen ihre Resultate direkt in Acontrol. Der Kanton wertet alle diese Resultate aus und bearbeitet so auch Mängel, die ausserhalb der kantonal beauftragten Kontrollen festgestellt wurden.
- Datenbezügerinnen und Datenbezüger können seit September 2026 Acontrol-Daten mit Einverständnis der Bewirtschafterinnen und Bewirtschafter über agridata.ch (früher «Meine Agrardatenfreigabe», MAF) beziehen.

Privatrechtliche Kontrolldaten werden nicht an Acontrol übermittelt. Einige Kantone speichern sie trotzdem. Kontrollorganisationen müssen sie deshalb bei jedem Kanton einzeln abholen. Auch kantonale Kontrollpunkte der Landwirtschaftsämter, zum Beispiel zu Vernetzungs- und Landschaftsqualitätsprojekten, gehen nicht an Acontrol. Die Veterinärämter erfassen ihre Kontrollpunkte direkt in Acontrol.

## Hierarchie und Entstehung von Kontrollpunkten

Öffentlich-rechtliche Kontrollpunkte sind hierarchisch gegliedert:

- Kontrollbereich (zum Beispiel Lebensmittelsicherheit)
    - Kontrollrubrik (zum Beispiel Tierarzneimittel)
        - Punktegruppe (optional, zum Beispiel Schweinehaltung)
            - Kontrollpunkt (zum Beispiel «Aufbewahrungs- und Lagerungsvorschriften eingehalten»)

Das BLW legt die Kontrollrubriken und Kontrollpunkte des Direktzahlungssystems fest, das BLV jene zu Tierschutz, Tiergesundheit und Lebensmittelsicherheit.
Zusätzlich führt das BLW seit 2020 eine Kontrollrubrik «Gewässerschutz» für das Bundesamt für Umwelt (BAFU).
Die Rubriken und Punkte werden jeweils im Herbst mit Gültigkeit ab dem 1. Januar des Folgejahres veröffentlicht. Kontrollpunkte können nicht zu Rubriken hinzugefügt, oder entfernt werden.
Kantonale Veterinärämter erstellen zusätzliche kantonsspezifische Kontrollrubriken direkt in Acontrol; die kantonsspezifischen Kontrollrubriken der Landwirtschaftsämter werden nicht an Acontrol übermittelt.
Label-Organisationen erstellen ihre Kontrollpunkte selbständig und passen Richtlinien und Ausnahmeregelungen bei Bedarf unterjährig an.
Führt eine Kontrollstelle öffentlich-rechtliche und privatrechtliche Kontrollen gemeinsam durch, zum Beispiel bei Bio-Kontrollen, erhält sie die öffentlich-rechtlichen Kontrollpunkte vom Kanton und die privatrechtlichen von der Label-Organisation, zum Beispiel von Bio Suisse.
Sie führt dann eine Kontrolle mit allen Kontrollpunkten durch.
Bei der Kontrollplanung werden die Kontrollpunkte zusammengestellt und die möglichen Ergebnisse, Massnahmen und Sanktionen definiert.

Damit bestehen vier Quellen von Kontrollpunkten: der Bund (BLW, BLV, BAFU), die kantonalen Veterinärämter, die kantonalen Landwirtschaftsämter und die Label-Organisationen.
Die Anzahl der Kontrollpunkte je Programm ist sehr unterschiedlich: Der Beitrag für den Verzicht auf Pflanzenschutzmittel im Ackerbau umfasst einen Kontrollpunkt, RAUS für Milchkühe rund zehn.
Insgesamt gibt es in der Schweiz mehrere tausend öffentlich-rechtliche und privatrechtliche Kontrollpunkte; die Webanwendung Agricheck macht sie für Bewirtschaftende zugänglich.

## Kontrolldaten heute

Daten aus öffentlich-rechtlichen Kontrollen sind für alle Betriebe, deren Bewirtschafterinnen und Bewirtschafter der Weitergabe zustimmen, über agridata.ch verfügbar.
Pro Kontrollbereich wird ein Datenprodukt angeboten; alle Datenprodukte haben dieselben Merkmale.
Sie umfassen Kontrollen aus dem laufenden und den drei vorangehenden Kalenderjahren beziehungsweise seit dem letzten Bewirtschafterwechsel.
Die tiefste Ebene ist der Kontrollpunkt mit dem Kontrollergebnis und gegebenenfalls der Mangelbeschreibung; Massnahmen sind nicht enthalten.

> **Hinweis**
> 
> Kontrolldaten enthalten keine Stammdaten von Betrieben und Personen, sondern nur Identifikatoren, die als Fremdschlüssel auf die Stammdaten im Agrarpolitischen Informationssystem (AGIS) verweisen.
> Dieser Grundsatz soll im künftigen Datenmodell ([Datenmodell](https://blw-ofag-ufag.github.io/eCH-0264/#sec-data-model)) beibehalten werden.

## Ergänzungen aus den Sitzungen der Arbeitsgruppe

**Acontrol: Transaktions- und Referenzdaten.**
Das XML-Schema (XSD) von Acontrol beschreibt die Transaktionsdaten, also die Kontrollresultate (Rubriken, Inspektion mit Datum, Betriebsstandort und Grund, Punktegruppen, Punkte, Resultat mit Mängeln, Massnahmen und Sanktionen).
Die jährlich vom BLW kuratierte Masterliste enthält die Referenzdaten.
Die Masterliste 2027 (gültig ab 1. Januar 2027) umfasst 141 Rubriken, rund 300 Gruppen, knapp 3000 Kontrollpunkte, rund 1500 vordefinierte Mängel und etwa 900 Sanktionsvorschläge; Fokuskontrollpunkte sind markiert.
Acontrol kennt zudem einen Kontrolltyp, der mehrere Rubriken zusammenfasst (zum Beispiel Tiergesundheit und Tierschutz); in der Landwirtschaft wird er nicht genutzt.

**Datenfluss im Kanton Wallis.**
Der Kanton lädt die Daten aus eControls in der Regel einmal pro Woche herunter und in Acontrol hoch, bei vielen Ergebnissen oder schwerwiegenden Mängeln häufiger.
Bei besonderen Vorkommnissen informieren die Kontrollorganisationen per E-Mail.

**Rein kantonale Kontrolldaten.**
Kontrollen kantonaler Programme, die der Bund mitfinanziert (Vernetzung, Landschaftsqualität, künftig Beiträge für regionale Biodiversität und Landschaftsqualität), gelangen nicht in Acontrol; die Daten bleiben bei den Kantonen.
Auch Selbstkontrollen, zum Beispiel von BFF der Qualitätsstufe II per App, könnten künftig national interessant werden.

**Privatrechtliche Kontrolldaten.**
Im Bio-Bereich wird rund ein Viertel der Kontrollen im Auftrag des kantonalen Vollzugs durchgeführt; kantonsspezifische Resultate, die in Acontrol nicht modelliert sind, gehen heute per E-Mail an die Kantone.
Für Label-Ergebnisse in Acontrol bräuchte es eine rechtliche Grundlage.
Für die Kantone sind vor allem Mängel bei öffentlich-rechtlichen Anforderungen relevant, zum Beispiel beim Tierwohl, nicht labelspezifische Zusatzanforderungen.
Auch bei Labels gibt es unangemeldete Kontrollen, zum Beispiel bei IP-Suisse mindestens ein Viertel der Tierkontrollen.
Label-Inhaber geben neben den Richtlinien Kontrollhandbücher heraus, die beschreiben, wie die Kontrollpunkte zu prüfen sind.

**Kontrollplanung.**
Die geplanten Kontrollen legen die Kantone Ende des Vorjahres fest.
Zwischen Planung und Durchführung können sich Betriebe ändern, zum Beispiel durch den Wechsel in eine Betriebsgemeinschaft.
Kontrollkampagnen gibt es heute schon, zum Beispiel flächendeckende Kontrollen der Bodenbedeckung im Kanton Waadt; erfasst werden dabei nur Betriebe mit Mangel.

**Identifikation von Betrieben.**
Die kantonalen Betriebs- und Personennummern sollen durch BUR-Nummer und UID abgelöst werden.
Ab 1. Januar 2027 schafft die ISLV die Grundlage dafür, um 2030 soll dies auf Gesetzesstufe verankert werden.
Heute haben Betriebe, Betriebsgemeinschaften, Sömmerungsbetriebe, Tierhaltungen und Produktionsstätten teils unterschiedliche BUR-Nummern, und die Betriebsleitung kann wechseln.
Die örtliche Einheit ist die in der Verordnung definierte Einheit mit BUR-Nummer und entspricht in der Landwirtschaft der kantonalen Betriebsnummer.

**Ergebnisorientierte Direktzahlungen (AP30+).**
Projekte zur Fernerkundung (zum Beispiel Bodenbedeckung, Erkennung von Bäumen) sollen Direktzahlungen direkt an Indikatoren knüpfen, sodass keine Kontrolle vor Ort mehr nötig ist.
Kontrollresultate wären dann zum Beispiel ein Prozentsatz der Bodenbedeckung statt «erfüllt / nicht erfüllt».
Rechtlich braucht es weiterhin einen ermittelten Wert, zu dem der Betrieb Stellung nehmen kann (rechtliches Gehör).

## Bekannte Lücken

Rückmeldungen zum Entwurf 1.0.0-2, die auf dieser Seite noch umzusetzen sind:

- [ ] Veterinärrechtliche und privatrechtliche Kontrollen ergänzen: Sie fehlen weitgehend, auch bei den Datenflüssen (am besten je Vollzugsbereich ein Abschnitt).
- [ ] Bio: Neben der Bio-Verordnung gibt es die Verordnung des WBF über die biologische Landwirtschaft (SR 910.181). Bio-Kontrollen sind in Acontrol, weil es den Bio-Beitrag gibt (Art. 66 DZV).
- [ ] Mindesthäufigkeit «für weitere Direktzahlungsbereiche» klären (ausser Sömmerung?).
- [ ] Kürzungen sind Vollzugsmassnahmen der Kantone, nicht Teil der Kontrolle; Kontrollstellen machen teilweise Kürzungsvorschläge.
- [ ] Westschweizer Kantone (Acorda) und einige Veterinärdienste haben ähnliche Datenflüsse wie das Wallis.
- [ ] Kontrollbereich Lebensmittelsicherheit: Das BLV ist für die Hygiene bei der tierischen, das BLW für die Hygiene bei der pflanzlichen Produktion zuständig.
- [ ] Werden Kontrollpunkte einer Rubrik ergänzt oder entfernt, braucht es eine neue Rubrikversion.
- [ ] Kontrollplanung, Durchführung und Massnahmen als Ablauf separat beschreiben; die kantonalen Kontrollkoordinationsstellen planen und beauftragen die Kontrollstellen.
- [ ] Entstehung der Kontrollpunkte von Label-Organisationen genauer erklären.
- [ ] Anzahl öffentlich-rechtlicher und privatrechtlicher Kontrollpunkte getrennt angeben; Beispiele nicht nur aus den Direktzahlungen.
- [ ] «Kontrolldaten heute»: Titel und Text passen nicht zusammen, es geht um die Datenweitergabe über agridata.ch.

## Quellen

- Direktzahlungsverordnung (DZV; SR 910.13)
- Bio-Verordnung (BIOV; SR 910.18)
- Verordnung über die Koordination der Kontrollen auf Landwirtschaftsbetrieben (VKKL; SR 910.15)
- Anwendung Acontrol
- Agricheck – Kontrollpunkte der Schweizer Landwirtschaft
- IP-Suisse
- Bio Suisse
- Demeter
