# DataAnalyst_Aug.24
 qualification DA

---

> **Herkunft und Abgrenzung dieses Forks.** Dieser Block wurde beim Forken ergänzt und ist nicht Teil des Original-Repositories.

Dies ist ein **Fork** von [`puLsar-Dev42/DataAnalyst_Aug.24`](https://github.com/puLsar-Dev42/DataAnalyst_Aug.24) (letzter Push im Original: 2025-07-20), erstellt am 2026-12-09.

**Das Original ist eine vierköpfige IHK-Gruppenarbeit** (Data Analyst, Kurs August 2024) zur Mitgliederabwanderung im fiktiven Fitnessstudio FlexAppeal. Das Repository gehört **Michael Matthiesen** (`puLsar-Dev42`); **alle 57 Commits** stammen von ihm. Dieser Fork belegt keine Autorschaft an diesem Code.

**Die Gruppe** — laut Foliensatz, Folie 1 und 16: Bernardo, Birol, Dorian, Michael.

### Was dieser Fork nicht behauptet

- keine Autorschaft an den 57 Commits des Originals
- keine Alleinautorschaft an Analyse, Pipeline oder Dashboard
- keine prozentuale Aufteilung der Arbeit — dafür existiert kein Artefakt

### Was sich belegen lässt

| Gegenstand | Beleg |
|---|---|
| Mitwirkung an der Abschlusspräsentation | `docProps/core.xml` des Foliensatzes: `cp:lastModifiedBy = Bernardo Pingarron`, zuletzt geändert 2025-06-02 |
| Nennung als Vortragender | Foliensatz Folie 1 und 16: „Vorstellung von: Bernardo, Birol, Dorian, Michael" |
| KNIME-Workflow, auf lokalem Rechner gebaut | Workflow-Metadaten `created_by = 4.7.8.v202312111527`, erstellt 2025-05-31, zuletzt bearbeitet 2025-06-01; 41 Knoten, identischer Knotenbestand wie die Datei im Original |

Die Autorschaft am KNIME-Workflow ist damit **nicht über die Commit-Historie bewiesen**, sondern über die Herkunft des Artefakts. Diese Einschränkung steht hier absichtlich offen.

### Kennzahlen — aus den Dateien des Originals, nicht neu berechnet

- Datensatz: **4.000 Mitgliedsdatensätze**, 14 Variablen, keine fehlenden Werte
- Einheit der Analyse: **eine Zeile = ein Mitgliedsdatensatz in einer Momentaufnahme** (keine Nutzer-Zeitreihe)
- Baseline (Mehrheitsklasse „niemand kündigt"): **26,525 %** Fehlerquote
- Vier Verfahren: Random Forest 18,05 %, Gradient Boosted Tree 9,925 %, kNN 8,425 %, **Logistische Regression 7,125 %** (σ 1,036) — bestes Verfahren
- Das sind ≈ 92,9 % Trefferquote, im Foliensatz zu „93 %" gerundet

### Bekannter Defekt des Workflows

Der Knoten `Column Filter (#200)` behält nur die vier Kennzahlspalten und verwirft die Spalte `Model`, die unmittelbar zuvor von fünf `Constant Value Column`-Knoten gesetzt wird. Die Ergebnisdatei `ModellbewertungenFlexAppeal.csv` enthält deshalb keine Modellspalte; die Zuordnung Modell → Fehlerquote ergibt sich allein aus der Zeilenreihenfolge (RF, GBT, KNN, LR, Baseline_UNI). Der Defekt ist im Original unverändert vorhanden und wurde hier nicht korrigiert.
