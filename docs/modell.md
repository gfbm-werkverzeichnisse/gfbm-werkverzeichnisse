# Datenmodell

Das Modell folgt [MerMEId MeLODy](https://music-metadata-tools.github.io/MerMEId-Website/latest/):
dieselben Entitäten und über `schema/context.jsonld` dieselben Begriffe. Geprüft
gegen die SHACL-Regeln des Editors im Stand `085785b` vom 9.12.2026 (Version 0.9),
das Vokabular `melod-terms.ttl` und die Ontologie `lod.academy/melod/vocab/ontology`.
Wo Ontologie und Regeln sich widersprechen, gelten die Regeln, denn nach ihnen nimmt der
Editor Daten an. Die Daten sind aber JSON-LD, das eine
Website direkt lesen kann.

## Entitäten

| Datei | Typ | Inhalt |
| --- | --- | --- |
| `catalog.json` | `Catalogue` | Name des Verzeichnisses, Komponist*in, Kürzel, Info-Text |
| `works.json` | `Work` | Das abstrakte Werk |
| `expressions.json` | `Expression` | Eine Gestalt des Werks, etwa eine Besetzung |
| `manifestations.json` | `Manifestation` | Ein Druck oder eine Handschrift |
| `items.json` | `Item` | Ein Exemplar mit Bibliothek und Signatur |
| `persons.json` | `Person` | Komponist*innen, Textdichter*innen, Herausgeber*innen |
| `institutions.json` | `Institution` | Bibliotheken, Verlage |
| `places.json` | `Place` | Orte |
| `instrumentations.json` | `Instrumentation` | Besetzungen |
| `bibliography.json` | `Bibliography` | Literatur, Ausgaben und ihre Bände |

Jede Datei hat die Form `{ "@context": …, "entries": [ … ] }`. Einen Einblick in
alle Felder gibt `examples/`, die Regeln stehen in
`schema/catalogue.schema.json`.

## Regeln

**IDs.** Eine ID besteht aus Präfix und frei gewähltem Namen, etwa `works:90`. Sie
wird einmal vergeben und nie neu verwendet. In RDF wird daraus `urn:uuid:works/90`,
die Form, die der Editor aus dem Dateipfad bildet.

**Beziehungen stehen in einer Richtung.** Ein Teil verweist mit `partOfWork` auf sein
Gesamtwerk, ein Werk mit `realisedIn` auf seine Expressions, ein Exemplar mit
`exemplifies` auf die Quelle. Die Gegenrichtung ist ableitbar und wird nicht gepflegt.

**Ein Werk hat eine Expression,** denn eine Quelle verweist auf die Expression, nicht
auf das Werk. Weicht ein Stück in einer Quelle ab, etwa in der Stimmenzahl, steht das
dort in `contents` (`voices`). Die Besetzung an der Expression gilt nur, wenn sie
eindeutig ist. Siehe `docs/entscheidungen.md`, Abschnitt 5.

**Begriffe aus MeLODy-Listen** stehen als `terms:…`, etwa `terms:Lyricist` oder
`terms:Print`. Die vollständigen Listen führt das MeLODy-Vokabular. Für das Land
eines Orts erwartet es einen GeoNames-Link.

**Stücke ohne Werk.** Ein Stück in `contents` ohne `embodies` ist keinem Werk zugeordnet,
etwa bei einer offenen Zuschreibung. Es braucht dann `titleInSource`.

**Daten** (`dateCreated`, `birthDate`, `deathDate`, `dating`) haben die Form von
MeLODy: genau eine maschinenlesbare Form, dazu `description` als Text. Den Text bildet
der Baukasten aus dem Datum, etwa „12. März 1560“; ältere, von Hand eingegebene Texte
bleiben stehen, bis jemand das Datum ändert.

| Form | Bedeutung | In MeLODy |
| --- | --- | --- |
| `date` | ein Tag, etwa `1560-03-12` | `melod:ExactDate` mit `melod:isodate` |
| `year` | ein Jahr, vierstellig, etwa `1560` | `melod:ExactDate` mit `melod:year` |
| `notBefore`, optional `notAfter` | irgendwann in dieser Spanne, etwa ein Monat oder „vor 1585“ | `melod:Date` |
| `startDate`, optional `endDate` | eine Dauer | `melod:Date` |

Ein Jahr steht als `year`, nicht als erfundener 1. Januar. `notAfter` braucht immer
`notBefore`, so verlangen es die Regeln des Editors, obwohl die Ontologie es nicht
verlangt; „vor 1585“ braucht also einen frühesten Zeitpunkt. Dazu optional `certainty`:
`terms:HighCertainty`, `terms:MediumCertainty`, `terms:LowCertainty` oder
`terms:UnknownCertainty`. Erscheinungsangaben (`publication`) folgen dagegen
`schema:PublicationEvent`: Text in `label`, dazu `startDate` und `endDate`, ohne
Sicherheit.

**Mensurzeichen** (`meterSymbol`) sind `common` (C) oder `cut` (durchgestrichenes C),
andere Werte nimmt der Editor nicht an.

**Titel tragen ihre Sprache als Schlüssel,** etwa `{ "it": "Fiera stella" }`, ohne
Text oder bekannte Sprache `{ "@none": "Sonate" }`. Der Baukasten bietet alle Kürzel an,
die MeLODy für Titel von Werk und Fassung zulässt (`sh:languageIn`, 148 Sprachen), dazu
„keine Angabe“.

**`notes[].html`** ist HTML, `&` und `<` sind also als Entität zu schreiben.

## Eigene Erweiterungen

Diese Felder kennt MeLODy nicht. Sie stehen im Namensraum `wv:`, dessen Adresse
`https://example.org/werkverzeichnis/ns#` noch ein Platzhalter ist.

| Feld | Zweck | Beim Export nach MeLODy |
| --- | --- | --- |
| `contents` an der Manifestation | Welches Stück wo in der Quelle steht (`position`, `part`), mit Titel, Stimmen und Bemerkung dieser Quelle | `lrmoo:R4_embodies` und eine Textzeile in `melod:hasContents` |
| `citations` an Werk und Expression | Verweis auf den Band samt Nummer, Seite und Abschnitt | `schema:citation` und eine Anmerkung „Fundstelle“ |
| `genres` am Werk | Gattung als freier Text, das MeLODy-Vokabular kennt etwa keine Motette | Anmerkung „Gattung“ |
| `textSources` an Werk und Expression | Herkunft des vertonten Texts, etwa eine Bibelstelle | Anmerkung „Textprovenienz“ |
| `sourceType`, `partbooks`, `literature` an der Manifestation | Art der Quelle, vorhandene Stimmbücher, Literatur als Text | je eine Anmerkung |
| `dating` an der Manifestation | Datierung einer Handschrift als Datum wie oben (ältere Daten als Text) | Ereignis „Entstehung“ an ihrem Exemplar: `melod:hasHistoricEvent` mit `melod:hasEventDate`, im Editor „Historie“. Eine Handschrift erscheint nicht, `schema:publication` passt also nicht. Ohne genau ein Exemplar oder als blosser Text eine Anmerkung |
| `publisherName` | Verlag als Text, `schema:publishedBy` erlaubt nur Personen | Text im Label der Veröffentlichung |
| `composer`, `catalogueAbbreviation` am Katalog | Angaben zum Verzeichnis | entfallen |

Die Stelle im Druck und die Fundstelle gehen beim Export also als Struktur verloren,
als Text bleiben sie erhalten. Im JSON-LD selbst sind sie vollwertig.

## Bekannte Grenzen des Editors

- **Titel ohne Sprache.** Das Formular schreibt sie als `"…"^^rdf:langString`, was kein
  gültiges Turtle ist. Solche Werke und Expressions nicht im Editor speichern. Der
  Export meldet sie.
- **Anmerkungen an der Manifestation** bestehen die Shape-Prüfung nie, weil
  `melod:Contents` versehentlich `sh:targetClass melod:Annotation` trägt.
- **Indizes und `datasetBaseUrl`** müssen vorhanden sein. Ohne Indizes verschwinden
  Verknüpfungen aus der Formularausgabe, ohne `datasetBaseUrl` lädt das Formular leer.
- **Automatische Rückführung.** Der Export ist einseitig. Änderungen im Editor kommen
  nicht zurück in das JSON-LD.
