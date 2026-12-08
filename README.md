# Werkverzeichnis-Vorlage

Prototyp für die Daten eines musikalischen Werkverzeichnisses. Das Modell folgt
[MerMEId MeLODy](https://music-metadata-tools.github.io/MerMEId-Website/latest/), die
Daten liegen aber als JSON-LD vor, damit eine Website sie direkt lesen kann. Sie
entstand aus dem Lasso-Werkverzeichnis (Branch `lasso`).

**Stand:** Prototyp. Die Website samt Verwaltung liegt in
[gfbm-werkverzeichnisse-frontend](https://github.com/gfbm-werkverzeichnisse/gfbm-werkverzeichnisse-frontend) und wird für jedes Verzeichnis aus
demselben Code gebaut.

## Aufbau

| Ordner | Inhalt |
| --- | --- |
| `data/` | Die Daten eines Verzeichnisses, hier leer |
| `examples/` | Erfundener Beispieldatensatz mit allen wichtigen Fällen |
| `schema/` | JSON-LD-Kontext und JSON-Schema |
| `scripts/` | Prüfung und Export nach MeLODy |
| `docs/` | [Datenmodell](docs/modell.md) und [Entscheidungen](docs/entscheidungen.md) |

## Ein neues Verzeichnis beginnen

Jedes Werkverzeichnis bekommt ein eigenes Daten-Repo. Die Website kommt nicht als Kopie
dazu: Sie wird aus dem gemeinsamen Code im Frontend-Repo mit den Daten dieses Repos gebaut.

1. **Repo anlegen.** Auf GitHub bei diesem Repo „Use this template“ → „Create a new
   repository“, etwa `lebeau-werkverzeichnis`. Als Owner die Organisation `gfbm-werkverzeichnisse`
   wählen, sonst klappt die Anmeldung mit GitHub nicht. Die Sichtbarkeitseinstellung muss auf "public" stehen.
2. **Website einschalten.** Im neuen Repo Settings → Pages → Source: „GitHub Actions“.
   Danach Actions → „Daten prüfen und veröffentlichen“ → „Run workflow“. Die Seite
   erscheint unter `https://gfbm-werkverzeichnisse.github.io/<repo>/`. Dieser Prozess kann einige Minuten dauern.
   Ein Token wie `FRONTEND_DEPLOY_TOKEN` in der Vorlage ist dafür nicht nötig.
3. **Zugang einrichten.** Die GitHub App für die Anmeldung muss auf dem neuen Repo installiert sein.
   Steht sie in der Organisation auf „All repositories“, ist das schon so. Sonst Organisation →
   Settings → GitHub Apps → „Configure“ → das Repo hinzufügen. Dann der Redaktion Schreibrechte
   geben (Settings → Collaborators and teams), denn nur wer schreiben darf, kommt in die Verwaltung.
4. **Einrichten.** `https://gfbm-werkverzeichnisse.github.io/<repo>/admin` öffnen und „Mit GitHub
   anmelden“. Dann
   in den Schritten Vorlage, Bausteine und Felder das Werkverzeichnis nach den eigenen Wünschen konfigurieren und anschließend "abschließen". Die Auswahl liegt danach als
   `data/baukasten.json` im Repo und gilt für alle, die das Verzeichnis bearbeiten. Nach erfolgreichem Speichern öffnet sich die Bearbeitungsansicht.
5. **Erfassen und veröffentlichen.** Werke, Quellen usw. in der Verwaltung anlegen,
   speichern (Zweig `redaktion/<login>`), veröffentlichen (Pull Request) und nach grüner
   Prüfung zusammenführen. Jeder Push auf `main` baut die Seite neu.


Die automatische Prüfung holt Schema und Skripte immer aktuell aus dieser Vorlage
(`.github/workflows/pruefung.yml`), nicht aus der Kopie im jeweiligen Repo. Eine Änderung
am Datenmodell gilt damit sofort für alle Verzeichnisse. Neue optionale Felder sind
unkritisch. Wer ein Feld umbenennt, entfernt oder strenger fasst, muss zuerst die Daten
aller Verzeichnisse anpassen, sonst wird deren Prüfung rot.


## Export nach MeLODy

```bash
python scripts/export_melody.py --data data --out ZIELORDNER
```

Schreibt eine Turtle-Datei je Datensatz in der Ordnerstruktur von MeLODy. Der
Zielordner muss leer sein. Eigene Felder wie die Stücknummer im Druck werden dabei
zu Text, siehe [Datenmodell](docs/modell.md). Für den Editor braucht das Repository
zusätzlich `configuration/config.json` mit `datasetBaseUrl` und einen Ordner
`indexes/`, den der Editor füllt.

## Lizenz

Siehe `LICENSE`. Für ein neues Verzeichnis sind Daten- und Codelizenz neu festzulegen.
