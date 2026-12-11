# Disposition: Projektauftrag Nr. 2 Altersvorsorge

**Gruppe:** CHARLIE (Hassan Alayan, Fatlind Useini, Kay Jezek, Cédric Caviezel)
**Repository:** prwr-pa2-charlie
**Stand:** 12. November 2026 (Kontextquellen BWO ergänzt am 26. November 2026, Terminplan angepasst am 3. Dezember 2026)

## 1. Ausgangslage und Problemstellung

In der Schweiz sind 12,3 Prozent der AHV-Altersrentnerinnen und -rentner,
also rund jede achte Person, auf Ergänzungsleistungen (EL) angewiesen. Die
Ausgaben für die EL betrugen 2025 6,2 Milliarden Franken. Die EL zeigen,
wo die Rente nicht für die minimalen Lebenskosten ausreicht. Die EL-Quote
unterscheidet sich dabei stark zwischen den Kantonen.

Offen ist, woran diese Unterschiede liegen. Zwei naheliegende Erklärungen
sind die Wohnkosten (Mietpreise) und die Rentenhöhe. Erklären die
Wohnkosten die Unterschiede besser als die Rentenhöhe, spricht das für
regional angepasste Massnahmen (z. B. bei den Mietzinsmaxima der EL)
statt einer pauschalen Rentenerhöhung.

Dass die Wohnkosten eine wichtige Rolle spielen, zeigen auch Arbeiten des
Bundesamts für Wohnungswesen (BWO): Gemäss einer Studie im Auftrag des
BWO entfiel 2018 bei EL-Beziehenden, die zu Hause und nicht im Heim
wohnen, schätzungsweise rund ein Drittel (33,9 Prozent) der EL-Ausgaben
auf die Miete. Je städtischer die Gemeinde, desto höher war dieser
Anteil. Laut dem Wohnungsmarkt-Monitor des BWO ist die Lage 2024 vor
allem für den unteren Mittelstand und einkommensschwache Haushalte
angespannt.

## 2. Zielsetzung und Fragestellung

**Ziel:** Mit amtlichen Daten prüfen, ob die kantonalen Unterschiede der
EL-Quote eher mit den Mietpreisen oder mit der durchschnittlichen
AHV-Altersrente zusammenhängen.

**Fragestellung:** Erklären die durchschnittlichen Mietpreise die
Unterschiede der EL-Quote zwischen den Kantonen besser als die
durchschnittliche AHV-Altersrente?

Teilfragen:
1. Besteht ein Zusammenhang zwischen Mietpreis und EL-Quote?
2. Besteht ein Zusammenhang zwischen durchschnittlicher AHV-Altersrente
   und EL-Quote?
3. Welcher der beiden Zusammenhänge ist stärker?

## 3. Hypothese

Kantone mit höheren durchschnittlichen Mietpreisen weisen eine höhere
EL-Quote bei AHV-Altersrentnerinnen und -rentnern auf, und dieser
Zusammenhang ist stärker als derjenige mit der durchschnittlichen
AHV-Altersrente im Kanton.

## 4. Abgrenzung

Bewusst nicht untersucht werden:

- **Kausalität:** Wir prüfen statistische Zusammenhänge, keine
  Ursache-Wirkungs-Beziehungen.
- **Andere Einflussfaktoren:** Lohnniveau, Vermögen, Krankheits- und
  Pflegekosten, Krankenkassenprämien, Stadt/Land-Unterschiede und die
  kantonale EL-Praxis fliessen nicht als Variablen ein. Sie werden nur
  in der Diskussion der Grenzen erwähnt.
- **Andere Leistungen:** IV-Renten und EL zur IV. Betrachtet wird nur die
  EL zur Altersversicherung.
- **Feinere Ebenen:** Gemeinden und Bezirke. Die Analyse erfolgt auf
  Kantonsebene (26 Kantone).
- **Personengruppen:** Aufschlüsselungen nach Staatsangehörigkeit und
  Geschlecht. Verwendet werden die Gesamtwerte.
- **Prognosen und Reformvorschläge:** Wir beurteilen die Hypothese,
  entwickeln aber keine Prognosen oder Reformmodelle.
- **Zeitliche Entwicklung:** Hauptanalyse für ein Referenzjahr
  (voraussichtlich 2024). Die Entwicklung 2010 bis 2024 ist nur optional,
  falls die Zeit reicht.

## 5. Vorgehen und Methode

### 5.1 Daten

| Nr. | Datensatz | Verwendete Grösse |
|---|---|---|
| D1 | BSV/BFS: EL-Quoten nach Beobachtungseinheit, EL-Stelle, Staatsangehörigkeit, Geschlecht und Jahr, 2008–2025 | «Quote EL zur AV» (Altersversicherung) pro Kanton |
| D2 | BFS: Durchschnittlicher Mietpreis in Franken nach Zimmerzahl und Kanton, 2000, 2003, 2010–2024 (Strukturerhebung) | Durchschnittlicher Mietpreis über alle Wohnungsgrössen |
| D3 | BSV/BFS: Anzahl AHV-Renten, Rentensumme und Mittelwert nach Rententyp, Kanton, Staatsangehörigkeit und Geschlecht, 2001–2025 | Renten-Mittelwert für den Rententyp «Altersrente» |

Alle drei Datensätze stammen aus amtlichen Quellen (BFS, BSV).

### 5.2 Aufbereitungsschritte (alles im Jupyter Notebook, kommentiert)

1. Datensätze als CSV/XLSX herunterladen und mit Pandas einlesen.
2. Auf das gemeinsame Referenzjahr (voraussichtlich 2024) filtern.
3. Auf die benötigten Zeilen und Spalten reduzieren (Gesamtwerte, ohne
   Aufteilung nach Staatsangehörigkeit und Geschlecht).
4. Kantonsbezeichnungen vereinheitlichen (Namen oder Kürzel, Schreibweise).
5. Die drei Datensätze über den Kanton zu einer Tabelle mit 26 Zeilen
   zusammenführen (`merge`).
6. Fehlende Werte und Ausreisser prüfen und dokumentieren.

### 5.3 Visualisierungen

Alle mit Titel, Achsenbeschriftung inklusive Einheiten und Quellenangabe.

1. Streudiagramm Mietpreis vs. EL-Quote mit Regressionsgerade
2. Streudiagramm durchschnittliche AHV-Altersrente vs. EL-Quote mit
   Regressionsgerade
3. Balkendiagramm der EL-Quote nach Kanton
4. Optional: Entwicklung 2010–2024

### 5.4 Auswertung

Pearson-Korrelationskoeffizient für beide Zusammenhänge berechnen. Beim
Mietpreis wird ein positiver, bei der Rente ein negativer Zusammenhang
erwartet. Verglichen werden die **Beträge** der beiden Koeffizienten.
Die Hypothese gilt als bestätigt, wenn der Zusammenhang mit der Miete
positiv und betragsmässig stärker ist als der mit der Rente. Ist der
Unterschied sehr klein oder sind die Zusammenhänge nicht aussagekräftig,
lautet das Fazit «mit den vorliegenden Daten nicht entscheidbar».

### 5.5 Technik und Versionierung

- Python mit Pandas, NumPy, Matplotlib (bei Bedarf SciPy), Jupyter Notebook
- Arbeit auf `dev`, Teilaufgaben in Unterbranches (z. B. `dev-datenimport`,
  `dev-aufbereitung`, `dev-visualisierung`, `dev-auswertung`)
- Jeder Unterbranch kommt per Pull Request nach `dev`. Ein anderes
  Gruppenmitglied prüft und genehmigt (Approve), erst dann wird gemergt.
- Pair Programming wird mit `Co-authored-by:` in der Commit-Message
  festgehalten.
- Schlussabgabe: Pull Request `dev` → `main` (nicht mergen), Tag `abgabe`.

## 6. Provisorische Gliederung des Notebooks

1. Titel, Gruppe, Hypothese
2. Einleitung und Fragestellung
3. Datenquellen und Import (D1, D2, D3)
4. Datenaufbereitung und Zusammenführung
5. Explorative Analyse (Überblick, Verteilung der EL-Quote nach Kanton)
6. Zusammenhang Mietpreis und EL-Quote
7. Zusammenhang durchschnittliche AHV-Altersrente und EL-Quote
8. Vergleich der beiden Zusammenhänge
9. Optional: Entwicklung 2010–2024
10. Fazit: Hypothese bestätigt, widerlegt oder nicht entscheidbar
11. Grenzen der Analyse
12. Quellenverzeichnis

## 7. Zeitplan mit Verantwortlichkeiten

### 7.1 Arbeitszeiten

Wir arbeiten jeweils donnerstags in den Lektionen von 13:25 bis 15:05
Uhr. Sollte gegen Ende noch einiges offen sein, arbeiten wir zusätzlich
an den Wochenenden.

### 7.2 Arbeitspakete

| AP | Arbeitspaket | Verantwortlich | Review durch |
|---|---|---|---|
| AP1 | Repo, Branches, Datenimport (`dev-datenimport`) | Cédric | Kay |
| AP2 | Aufbereitung und Merge (`dev-aufbereitung`) | Fatlind | Hassan |
| AP3 | Visualisierungen (`dev-visualisierung`) | Kay | Hassan |
| AP4 | Auswertung und Korrelationen (`dev-auswertung`) | Hassan | Fatlind |
| AP5 | Fazit und Grenzen der Analyse | Kay und Cédric | Fatlind |
| AP6 | Quellenverzeichnis, Notebook-Endkontrolle, PR `dev` → `main`, Tag `abgabe` | Hassan | Fatlind |
| AP7 | Präsentation (10 Min.), alle präsentieren einen Teil | alle | – |

### 7.3 Terminplan

| Datum | Was | Wer |
|---|---|---|
| Do 12.11. | Disposition abgeben (Tag `disposition`), Repo und Collaborators eingerichtet | alle |
| Do 20.11. | AP1 Datenimport, PR nach `dev` zur Review | Cédric (alle laden die Daten und prüfen die Struktur) |
| Do 26.11. | AP2 Aufbereitung und Merge, PR nach `dev` | Fatlind |
| Do 3.12. | AP3 Visualisierung und AP4 Auswertung parallel | Kay, Hassan |
| Sa/So 5./6.12. | Reserve: offene Punkte, AP5 Fazit und Grenzen | Kay, Cédric |
| Mo 7.12.–Mi 9.12. | AP6 Endkontrolle, Quellen, PR `dev` → `main` (nicht mergen), Tag `abgabe` | Hassan, Fatlind |
| **Do 10.12.** | **Abgabe bis 23:59 Uhr** (Puffer-Lektion für letzte Korrekturen) | alle |
| Sa/So 12./13.12. | Präsentation vorbereiten und proben | alle |
| 14.–18.12. | Präsentation (genauer Termin gemäss Stundenplan) | alle |

Reviews werden innerhalb einer Woche nach Erstellung des Pull Requests
erledigt, damit die nachfolgenden Arbeitspakete nicht blockiert werden.

## 8. Quellenverzeichnis

1. Bundesamt für Sozialversicherungen BSV / Bundesamt für Statistik BFS:
   *EL-Quoten nach Beobachtungseinheit, EL-Stelle, Staatsangehörigkeit,
   Geschlecht und Jahr, 2008–2025.*
   https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1305020000_104/px-x-1305020000_104/px-x-1305020000_104.px
   (abgerufen am 12.11.2026)
2. Bundesamt für Statistik BFS: *Durchschnittlicher Mietpreis in Franken
   nach Zimmerzahl und Kanton, 2000, 2003, 2010–2024 (Strukturerhebung).*
   https://statistik.admin.ch/de/asset/36398431
   (abgerufen am 12.11.2026)
3. Bundesamt für Sozialversicherungen BSV / Bundesamt für Statistik BFS:
   *Anzahl AHV-Renten, Rentensumme und Mittelwert nach Rententyp, Kanton,
   Staatsangehörigkeit und Geschlecht, 2001–2025.*
   https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1305000000_102/px-x-1305000000_102/px-x-1305000000_102.px
   (abgerufen am 12.11.2026)
4. Bundesamt für Sozialversicherungen BSV: *Statistik der
   Ergänzungsleistungen zur AHV und IV 2025* (Kontext).
   https://www.bsv.admin.ch/de/statistik-el
   (abgerufen am 12.11.2026)
5. Ecoplan im Auftrag des Bundesamts für Wohnungswesen BWO:
   *Bedarfsabhängige Sozialleistungen: Ausgaben im Bereich Wohnen.
   Zusammenfassung der statistischen Analyse.* BWO, Grenchen, Dezember
   2020 (Kontext).
   https://www.bwo.admin.ch/dam/it/sd-web/VQyEx3on5nrn/Sozialleistungen_und_Wohnen_Zsfg_DE.pdf
   (abgerufen am 26.11.2026)
6. Bundesamt für Wohnungswesen BWO: *Monitor Wohnungsmarkt: Die Lage
   auf dem Wohnungsmarkt 2024/4* (Kontext).
   https://wohnmonitor.admin.ch/pdf/de/M2024_4.pdf
   (abgerufen am 26.11.2026)
7. Sachs, Sybille, und Andrea Hauser: *Das ABC der betriebswirtschaftlichen
   Forschung: Anleitung zum wissenschaftlichen Arbeiten.* Versus, 2002
   (Vorlage für den Aufbau dieser Disposition).
