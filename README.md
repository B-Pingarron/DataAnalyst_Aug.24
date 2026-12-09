# DataAnalyst_Aug.24
 qualification DA

---

> **Herkunft und Abgrenzung dieses Forks.** Dieser Block wurde beim Forken ergänzt und ist nicht Teil des Original-Repositories.

Dies ist ein **Fork** von [`puLsar-Dev42/DataAnalyst_Aug.24`](https://github.com/puLsar-Dev42/DataAnalyst_Aug.24) (letzter Push im Original: 2025-07-20), erstellt am 2026-12-09.

**Das Original ist eine vierköpfige IHK-Gruppenarbeit** (Data Analyst, Kurs August 2024) zur Mitgliederabwanderung im fiktiven Fitnessstudio FlexAppeal. Das Repository gehört **Michael Matthiesen** (`puLsar-Dev42`); **alle 57 Commits dieses Repositories** stammen von ihm. Die Gruppenarbeit liegt verteilt über zwei Repositories zweier Kommilitonen.

**Die Gruppe** — laut Foliensatz, Folie 1 und 16: Bernardo, Birol, Dorian, Michael.

### Wo die eigene Arbeit liegt

Nicht hier, sondern in [`Ameroras/IHK_Pruefung`](https://github.com/Ameroras/IHK_Pruefung) (Dorian Ratzmer), dort als **24 Commits unter `Stringsdaemon <pingarron.cardenas.bernardo@gmail.com>`**:

| Bereich | Beleg im Commit-Verlauf |
|---|---|
| Power BI Dashboard | `53232e1` legt `IHK-Prüfung_Bernardo.pbix` an, `2780c77` die Farbpaletten, `91e6c4f` die letzten Korrekturen |
| Präsentationsfoliensatz | `8e62a6c` legt `Power Point/FlexAppeal_churnanalyse_Gruppe1.pptx` an, `dfa70e9` arbeitet weiter daran |
| KNIME-Workflow, veröffentlicht | `dc67ba2` am 2025-06-01 um 19:15 — drei Minuten nach der letzten lokalen Speicherung um 19:12:45 |
| Projektdokumentation | `cc3751b` legt `FlexAppeal_Datenanalyse_Dokumentation.docx` an |

### Was dieser Fork nicht behauptet

- keine Autorschaft an den 57 Commits dieses Original-Repositories
- keine Alleinautorschaft am KNIME-Modell, an der Pipeline oder am Bericht
- keine prozentuale Aufteilung der Arbeit — dafür existiert kein Artefakt

### Kennzahlen — aus den Dateien des Originals, nicht neu berechnet

- Datensatz: **4.000 Mitgliedsdatensätze**, 14 Variablen, keine fehlenden Werte
- Einheit der Analyse: **eine Zeile = ein Mitgliedsdatensatz in einer Momentaufnahme** (keine Nutzer-Zeitreihe)
- Baseline (Mehrheitsklasse „niemand kündigt"): **26,525 %** Fehlerquote
- Vier Verfahren: Random Forest 18,05 %, Gradient Boosted Tree 9,925 %, kNN 8,425 %, **Logistische Regression 7,125 %** (σ 1,036) — bestes Verfahren
- Das sind ≈ 92,9 % Trefferquote, im Foliensatz zu „93 %" gerundet

### Bekannter Defekt des Workflows

Der Knoten `Column Filter (#200)` behält nur die vier Kennzahlspalten und verwirft die Spalte `Model`, die unmittelbar zuvor von fünf `Constant Value Column`-Knoten gesetzt wird. Die Ergebnisdatei `ModellbewertungenFlexAppeal.csv` enthält deshalb keine Modellspalte; die Zuordnung Modell → Fehlerquote ergibt sich allein aus der Zeilenreihenfolge (RF, GBT, KNN, LR, Baseline_UNI). Der Defekt ist im Original unverändert vorhanden und wurde hier nicht korrigiert.
