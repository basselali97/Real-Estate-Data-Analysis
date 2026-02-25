# 🏢 Berlin Real Estate: Data Pipeline & Interactive Dashboard

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Data-Pandas-150458.svg?logo=pandas&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/Web_Scraping-BeautifulSoup-green.svg)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B.svg?logo=streamlit&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoSpatial-GeoPandas-119280.svg)

## 📌 Projektübersicht
Dieses Projekt ist eine vollständige End-to-End Analytics-Pipeline zur Überwachung des Berliner Mietmarktes. Das Ziel war es, unstrukturierte Inseratsdaten (Web Scraping) in strukturierte KPIs zu übersetzen und dem Asset Management über ein interaktives Web-Dashboard zur Verfügung zu stellen. 

Ein besonderer Fokus lag auf der **räumlichen Analyse (Geo-Spatial)** der Mieteinnahmen und der Identifikation von Preisgefällen in den Berliner Bezirken.

## 🛠️ Architektur & Methodik (ETL-Prozess)
Das Projekt besteht aus drei Kernphasen:

1. **Data Extraction (Web Scraping):** * `scraping-full.ipynb`: Automatisierte Extraktion hunderter Immobilieninserate (Miete, Zimmer, Fläche, Adresse) mithilfe von `BeautifulSoup` und `Requests`.
2. **Data Transformation & Cleaning:** * `cleaning-full.ipynb`: Komplexe Bereinigung der Rohdaten mit `Pandas`. Extrahierung der Berliner Bezirke aus Rohtexten, Behandlung von Missing Values (NaN) und Encoding von Ausstattungsmerkmalen (z.B. Einbauküche, Balkon, Aufzug).
3. **Data Visualization & Dashboarding:** * `streamlit-app.py`: Entwicklung eines interaktiven Dashboards mit dem Python-Framework `Streamlit`. 
   * **Geo-Analyse:** Nutzung von `GeoPandas` und Shapefiles (`bezirksgrenzen.shp`), um durchschnittliche, minimale und maximale Mieten sowie Baujahre pro Bezirk interaktiv auf einer Karte darzustellen.

## 📊 Analysierte Business KPIs
* **Durchschnittliche Mietpreisentwicklung:** Analyse der Kaltmieten aggregiert nach Berliner Bezirken.
* **Marktangebot & Ausstattungsmerkmale:** Korrelation von Mietpreisen mit Merkmalen wie Sanierungsstand und Gebäudealter.
* **Geospatiale Trends:** Identifikation von Hochpreis-Lagen und Investment-Potenzialen.

## 🚀 Fazit & Business Value
Dieses Projekt demonstriert, wie moderne Datenarchitekturen manuelle Marktanalysen automatisieren können. Die hier programmierte Logik des Datenmodells lässt sich nahtlos auf gängige BI-Tools wie **Microsoft Power BI** oder **Excel** übertragen, um Management-Reporting-Prozesse effizient zu skalieren.
