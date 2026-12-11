# Foundations of Data Engineering and Analytics

Kursarbeit (Übungsblätter + Gruppenprojekt) für die LV *Foundations of Data
Engineering and Analytics*, Universität Innsbruck, WS 2026.
Bearbeitung: **Luca Jenewein**.

## Projektstruktur

```text
Foundations_of_Data_Engineering_and_Analytics/
├── 01/                       # Sheet 1 – Datasets
│   ├── sheet01.ipynb         # Lösung (Ex 1–3)
│   ├── sheet01.html          # Export für OLAT (interaktive Plotly-Grafiken)
│   ├── sheet01.pdf           # Angabe
│   └── data/
│       └── radverkehrszaehlungen_wien.csv   # Datensatz (lokal, offline-reproduzierbar)
├── 02/                       # Sheet 2 – Data Preparation & Data Quality
│   ├── sheet02.ipynb         # Lösung
│   ├── sheet02.html          # Export für OLAT
│   ├── sheet02.pdf           # Angabe
│   └── data/spotify_modified.json   # Datensatz (aus OLAT)
├── 03/                       # Sheet 3 – Web Crawling & Univariate EDA
│   ├── sheet03.ipynb         # Übungsversion: Ex 2 mit Aufgabe/Tipp, Lösung auskommentiert
│   ├── sheet03_abgabe.ipynb  # fertige Lösung (Abgabe)
│   ├── sheet03_abgabe.html   # Export für OLAT
│   ├── sheet03.pdf           # Angabe
│   ├── crawler.py            # Playwright-Crawler für DevHire Europe
│   └── data/                 # Rohdaten (jobs_raw.jsonl) + bereinigt (jobs_2026.csv, job_technologies.csv)
├── 04/                       # Sheet 4 – Multivariate EDA & Dataset Comparison
│   ├── sheet04.ipynb         # Übungsversion: Aufgabe/Tipp, Lösung auskommentiert
│   ├── sheet04_abgabe.ipynb  # fertige Lösung (Abgabe)
│   ├── sheet04_abgabe.html   # Export für OLAT
│   ├── sheet04.pdf           # Angabe
│   └── data/                 # kanonische Daten + Datasheet (OLAT), Crawl aus Sheet 3
├── 05/                       # Sheet 5 – Text Representation (N-Gramme, TF-IDF, Suche)
│   ├── sheet05.ipynb         # Übungsversion: Aufgabe/Tipp, Lösung auskommentiert
│   ├── sheet05_abgabe.ipynb  # fertige Lösung (Abgabe)
│   ├── sheet05_abgabe.html   # Export für OLAT
│   ├── sheet05.pdf           # Angabe
│   └── data/20news-bydate_py3.pkz   # 20 Newsgroups (Cache von scikit-learn, läuft offline)
├── 06/                       # Sheet 6 – Feature Engineering, Dimensionality Reduction, Clustering
│   ├── sheet06.ipynb         # Übungsversion: Aufgabe/Tipp, Lösung auskommentiert
│   ├── sheet06_abgabe.ipynb  # fertige Lösung (Abgabe)
│   ├── sheet06_abgabe.html   # Export für OLAT
│   ├── sheet06_simpel.ipynb  # einfache Fassung: gleiche Ergebnisse, so wenig Code und Text wie möglich
│   ├── sheet06_simpel.html   # Export der einfachen Fassung
│   ├── sheet06.pdf           # Angabe
│   └── data/                 # spotify_tracks.csv (Hugging Face) + Fashion-MNIST (OpenML-Cache), läuft offline
├── 07/                       # Sheet 7 – Regression (lineare/polynomiale Regression, Huber)
│   ├── sheet07.ipynb         # Lösung (Abgabe)
│   ├── sheet07.html          # Export für OLAT
│   ├── sheet07.pdf           # Angabe
│   └── data/                 # ccpp.csv (UCI, Datensatz 294) + robust_regression.csv (OLAT)
├── 08/                       # Sheet 8 – Classification (LogReg, kNN, Bäume, Ensembles, Text)
│   ├── sheet08.ipynb         # Lösung (Abgabe)
│   ├── sheet08.html          # Export für OLAT
│   ├── sheet08.pdf           # Angabe
│   └── data/                 # spotify_tracks.csv (wie Sheet 6) + 20 Newsgroups (wie Sheet 5);
│                             # heart_attack_prediction_dataset.csv liegt dabei, wird aber nicht verwendet
├── VO-Folien/                # Vorlesungsfolien (DEA-NN-<Thema>.pdf)
├── pyproject.toml            # Abhängigkeiten
├── uv.lock                   # exakte, gepinnte Paketversionen
├── .python-version           # Python-Version des Projekts
└── guidelines.pdf            # Kurs-Organisation & Bewertung
```

## Umgebung einrichten & starten

Die Umgebung wird mit **[uv](https://docs.astral.sh/uv/)** verwaltet. `uv.lock`
fixiert die exakten Paketversionen, sodass jeder Klon dieselbe Umgebung erhält
(Reproduzierbarkeit – siehe Sheet 1, Exercise 1).

```bash
# 1. uv installieren (falls noch nicht vorhanden)
#    Windows (PowerShell):
#    irm https://astral.sh/uv/install.ps1 | iex
#    macOS/Linux:
#    curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Umgebung aus uv.lock reproduzieren
uv sync

# 3. JupyterLab starten
uv run jupyter lab
```

Danach `01/sheet01.ipynb` öffnen und **Kernel → Restart Kernel and Run All Cells**
ausführen. Läuft von oben nach unten ohne manuelle Eingriffe durch.

### Notebook exportieren (für die OLAT-Abgabe)

```bash
uv run jupyter nbconvert --to html 01/sheet01.ipynb   # interaktive Grafiken bleiben erhalten
uv run jupyter nbconvert --to pdf  01/sheet01.ipynb   # statische PDF-Variante
```

## Versionen

| Komponente | Version |
|------------|---------|
| Python     | 3.13.5  |
| uv         | 0.12.23 |
| pandas     | 3.0.6   |
| plotly     | 7.1.0   |
| jupyterlab | 4.6.4   |
| ipywidgets | 8.1.9   |
| scipy      | 1.18.1  |
| playwright | 1.64.1  |
| scikit-learn | 1.9.1 |
| nltk       | 3.10.4  |
| statsmodels | 0.15.0 |
| sentence-transformers | 6.3.0 |
| matplotlib | 3.11.2  |

Für den Crawler aus Sheet 3 braucht Playwright zusätzlich einen Browser:
`uv run playwright install chromium`. Das Notebook selbst läuft auch ohne,
weil die gecrawlten Daten in `03/data/` liegen.

Sheet 8 (Exercise 3) lädt beim ersten Lauf das Modell `all-MiniLM-L6-v2` von
Hugging Face (rund 90 MB, Internet nötig). Danach liegt es im lokalen Cache.
Das Berechnen der Embeddings dauert rund zwei bis drei Minuten.

(Verbindlich sind die in `uv.lock` gepinnten Versionen; `pyproject.toml` listet
die direkten Abhängigkeiten.)

## Neues Paket hinzufügen

```bash
uv add <paketname>     # installiert + aktualisiert pyproject.toml und uv.lock
```

## Abgabe-Checkliste (pro Sheet)

- [ ] Notebook läuft via *Restart & Run All* fehlerfrei durch
- [ ] `.ipynb` **und** `.html`/`.pdf` nach OLAT hochgeladen
- [ ] Gelöste Aufgaben in OLAT angehakt
- [ ] Deadline: Dienstag 23:59 (Tag vor dem Tutorium)
