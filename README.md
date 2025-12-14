# Sentiment Analysis auf Kundenrezensionen  
Projektarbeit – Angewandtes Machine Learning (WS2025)

## Überblick
In dieser Projektarbeit wird ein Machine-Learning-System zur automatischen
Sentiment-Analyse von Kundenrezensionen entwickelt. Ziel ist es, textbasierte
Bewertungen hinsichtlich ihrer Stimmung (Sentiment) zu klassifizieren.

Die Arbeit umfasst die vollständige Machine-Learning-Pipeline, beginnend bei
der Datenanalyse und -vorverarbeitung über die Modellierung und das Training
bis hin zur Evaluation und kritischen Diskussion der Ergebnisse.

---

## Zielsetzung
Ziel des Projekts ist die Entwicklung eines überwacht gelernten
Klassifikationssystems, das das Sentiment von Kundenrezensionen zuverlässig
vorhersagt. Dabei werden verschiedene Machine-Learning-Modelle verglichen und
hinsichtlich ihrer Leistungsfähigkeit bewertet.

---

## Projektstruktur

sentiment-analysis-aml/
│
├── data/
│ └── raw/ # Rohdaten (optional, nicht zwingend im Repo)
│
├── notebooks/
│ └── sentiment_analysis.ipynb # Haupt-Notebook mit Dokumentation & Code
│
├── requirements.txt # Abhängigkeiten
├── README.md # Projektbeschreibung & Anleitung
└── .gitignore

---

## Datensatz
Der verwendete Datensatz besteht aus öffentlich verfügbaren
Kundenrezensionen, die jeweils mit einem Sentiment-Label versehen sind
(z. B. positiv, neutral, negativ).

- Quelle: öffentlich zugänglicher Benchmark-Datensatz (z. B. Kaggle)
- Lizenz: frei für Forschungs- und Lehrzwecke
- Keine personenbezogenen oder sensiblen Daten

Der konkrete Datensatz sowie dessen Eigenschaften werden ausführlich im
Jupyter Notebook dokumentiert.

---

## Verwendete Methoden

### Datenvorverarbeitung
- Entfernung fehlender Werte
- Textbereinigung (Lowercase, Entfernen von Sonderzeichen)
- Tokenisierung
- Stopword-Entfernung
- TF-IDF-Feature-Extraktion (Uni- und Bigrams)

### Modelle
- Multinomial Naive Bayes (Baseline)
- Logistic Regression
- Support Vector Machine (SVM)

### Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Fehleranalyse

---

## Reproduzierbarkeit

Alle Schritte der Datenverarbeitung, Modellierung und Evaluation sind im
Notebook vollständig dokumentiert und reproduzierbar.

Zur Reproduktion der Ergebnisse sind lediglich die in `requirements.txt`
aufgeführten Abhängigkeiten zu installieren.

---

## Installation & Ausführung

### 1. Repository klonen
```bash

git clone https://github.com/LoMansour/sentiment-analysis-aml.git
cd sentiment-analysis-aml

2. Virtuelle Umgebung (optional, empfohlen)
python3 -m venv venv
source venv/bin/activate

3. Abhängigkeiten installieren
pip install -r requirements.txt

4. Jupyter Notebook starten
jupyter notebook

5. Notebook öffnen
notebooks/sentiment_analysis.ipynb

Ergebnisse

Die Ergebnisse zeigen, dass klassische Machine-Learning-Modelle in Kombination
mit TF-IDF-Features gut geeignet sind, um das Sentiment von Kundenrezensionen
zu klassifizieren. Unterschiede in der Modellleistung sowie typische
Fehlklassifikationen werden im Notebook detailliert analysiert.

Hinweise

Diese Projektarbeit wurde im Rahmen des Moduls
„Angewandtes Machine Learning“ (WS2025) erstellt.

Die erzielte Modellperformance ist abhängig von der Qualität und Struktur der
Daten. Eine nicht perfekte Genauigkeit stellt kein Scheitern dar, sondern wird
im Sinne einer wissenschaftlichen Analyse kritisch reflektiert.

Autor

Name: Lobna Mansour
Matrikelnummer: 131252073
Studiengang: Technical Management

