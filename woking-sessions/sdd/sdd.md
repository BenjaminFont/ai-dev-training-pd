# Aufgabe: Spec-Driven Development

Spec → Plan → Code. Wählt ein kleines Feature aus eurem Projekt.

## Setup

Das SDD-Setup besteht aus zwei Doc-Dateien, einer Project Rule und
zwei Skills aus dem `.claudesdd/`-Verzeichnis. Befehle vom
Projekt-Root ausführen:

```bash
# 1. Doc-Dateien ins Projekt kopieren
cp .claudesdd/docs/how-to-write-specs.md docs/
cp .claudesdd/docs/how-to-write-plans.md docs/

# 2. Project Rule kopieren
cp .claudesdd/rules/development-workflow.md .claude/rules/

# 3. Skills kopieren (zieht /sdd und /example-mapping mit)
cp -r .claudesdd/skills/ .claude/skills/
```

Die Project Rule `development-workflow.md` erzwingt den
Spec → Plan → Implement Workflow automatisch.

### Was enthalten ist

- **`docs/how-to-write-specs.md`** — Leitfaden für Feature-Specs (WAS und WARUM)
- **`docs/how-to-write-plans.md`** — Leitfaden für Implementierungspläne (WIE und WANN)
- **`.claude/rules/development-workflow.md`** — Project Rule: Spec vor Plan, Plan vor Code
- **Skill `/sdd`** — löst den vollständigen SDD-Workflow aus: Spec
  schreiben mit Rückfragen, kritisches Review, Plan mit
  Testing-Strategie, schrittweise Implementierung mit Freigabe,
  Abgleich Plan gegen Spec
- **Skill `/example-mapping`** — optionaler kollaborativer Einstieg auf
  dem Spec-Track: entdeckt Rules, Beispiele und offene Fragen durch
  Rückfragen statt Annahmen

## Phase 1: Spec schreiben (~10 Min)

**Optional vorab — Example Mapping (~10 Min):** Hat das Feature echte
Geschäftsregeln, startet hier kollaborativ statt mit Annahmen:

> "/example-mapping Feature: [Beschreibung]."

Der Skill fragt euch nach **Rules** (blaue Karten), **konkreten
Beispielen** (grüne Karten, `Input → erwartetes Ergebnis`) und
**offenen Fragen** (rote Karten) und schreibt
`[feature-name]-example-mapping.md`. Überspringt das, wenn das WAS
ohnehin klar ist.

> "Feature: [Beschreibung]. Code: @ServiceX @RepositoryY. Leitfaden: @docs/how-to-write-specs.md
> Stelle Rückfragen, dann schreib die Spec nach `specs/[feature-name].md`."

Falls gemappt: Story → Overview, Rules → Business Constraints. Die
grünen Karten kommen **nicht** in die Spec — die bleibt schlank.

## Phase 1.5: Spec-Review (~10 Min)

Neues Chat-Fenster — gebt die Spec als Werk eines Kollegen aus:

> "@specs/[feature-name].md — Sei kritisch: Was ist unklar, fehlt oder nicht testbar?"

Falls gemappt: die **roten Karten** (offene Fragen) sind eure
Review-Worklist — arbeitet sie ab, bevor die Spec steht.

Spec anpassen.

## Phase 2: Plan schreiben (~10 Min)

Neues Chat-Fenster:

> "Spec: @specs/[feature-name].md. Leitfaden: @docs/how-to-write-plans.md. Code: @ServiceX
> Schreib den Plan nach `specs/[feature-name]-implementation-plan.md`. Noch kein Code."

Falls gemappt: die **grünen Karten** (`Input → erwartetes Ergebnis`)
speisen die Testing-Strategie pro Schritt — hier leben die konkreten
Szenarien, nicht in der Spec. Nehmt das Mapping-File als Kontext dazu:
`@[feature-name]-example-mapping.md`.

## Phase 3: Implementieren (~15 Min)

Neues Chat-Fenster:

> "Spec: @specs/[feature-name].md. Plan: @specs/[feature-name]-implementation-plan.md
> Implementiere Schritt 1. Warte auf mein OK."

Schritt für Schritt bestätigen. Bei Abweichungen vom Plan: nachfragen.

## Reflexion

- Was wäre passiert, wenn ihr direkt mit Phase 3 gestartet hättet?
- Für welche Features lohnt sich der Workflow — für welche nicht?
- Falls ihr Example Mapping genutzt habt: Welche Regel oder welcher
  Grenzfall kam dabei ans Licht, den ihr sonst stillschweigend
  angenommen hättet?