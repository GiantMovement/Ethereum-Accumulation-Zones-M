# Ethereum Accumulation Zones
### Machine Learning & Regression Analysis

**Grupprojekt – Nackademin**

## Om projektet

Syftet med projektet är att undersöka om regressionsbaserade prisband kan identifiera historiska ackumulationszoner för Ethereum (ETH) och om köp inom dessa zoner har varit förknippade med bättre långsiktig avkastning.

Projektet omfattar:
- Datainsamling och Exploratory Data Analysis (EDA)
- Modellutveckling med Quantile Regression
- Backtesting och modellutvärdering
- Visualisering i Streamlit

## Projektets filer

- **Huvudnotebook:** `notebooks/ethereum_accumulation_zones_final.ipynb`
- **Streamlit-app:** `final_streamlit_app/app.py`
- **Dataset:** `data/processed/crypto_dataset.csv`
- **Appens beroenden:** `final_streamlit_app/requirements.txt`

## Streamlit – Live Demo

**[Öppna vår Streamlit-app](https://ethereum-accumulation-zones.streamlit.app/)**

Appen visualiserar historiska prisdata, regressionsband, marknadsindikatorer och resultat från modellutvärderingen.

## Metod och resultat

Vi använder Non-Crossing Shared Curvature Quantile Regression för att skapa tre nedre prisband: Q1, Q10 och Q25.

Området mellan Q1 och Q25 används som en historisk ackumulationszon.

Historisk backtesting visade intressanta samband mellan köp inom zonen och efterföljande avkastning. Modellen hade däremot svårt att generalisera till ny data under sluttestet 2025–2026.

Modellen ska därför betraktas som ett experimentellt analysverktyg snarare än en tillförlitlig handelssignal.

## Kör projektet lokalt

Installera Streamlit-appens beroenden från projektets huvudmapp:

`python -m pip install -r final_streamlit_app/requirements.txt`

Starta appen:

`python -m streamlit run final_streamlit_app/app.py`

Huvudnotebooken kan öppnas i Jupyter Notebook eller JupyterLab. Den använder projektets bearbetade data och beskriver modellutveckling, backtesting och utvärdering.

## Datakälla

Coin Metrics Community API – historiska dagliga prisuppgifter för Ethereum och Bitcoin (2015–2026).
