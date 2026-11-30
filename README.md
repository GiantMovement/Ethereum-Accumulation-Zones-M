# Ethereum-Accumulation-Zones-M

# Ethereum Accumulation Zones
### Machine Learning & Regression Analysis

**Grupprojekt – Nackademin**

## Projektbeskrivning

Syftet med projektet är att undersöka om regressionsbaserade prisband kan identifiera historiska ackumulationszoner för Ethereum (ETH), och om köp inom dessa zoner har varit förknippade med bättre långsiktig avkastning.

Projektet omfattar datainsamling, Exploratory Data Analysis (EDA), modellutveckling, backtesting och utvärdering på tidigare osedd data.

## Projektfiler

**Slutlig analys och Machine Learning-modell**

[Öppna huvudnotebooken](notebooks/ethereum_accumulation_zones_final.ipynb)

**Streamlit-applikation**

[Öppna appens källkod](final_streamlit_app/app.py)

[Instruktioner för Streamlit](final_streamlit_app/README.md)

**Dataset**

[crypto_dataset.csv](data/processed/crypto_dataset.csv)

## Metod

Vi använder Non-Crossing Shared Curvature Quantile Regression för att modellera tre nedre prisband för Ethereum: Q1, Q10 och Q25.

Området mellan Q1 och Q25 används som en historisk ackumulationszon.

Modellen utvärderas genom historisk backtesting, validering och ett separat out-of-sample-test.

## Resultat och begränsningar

Backtestingen visade intressanta historiska samband mellan ackumulationszoner och efterföljande avkastning.

Modellen hade däremot svårt att generalisera till nya data under sluttestet 2025–2026. Exempelvis uppgick Q25 Coverage till cirka 88 %, jämfört med den förväntade nivån på 25 %.

Resultaten visar att en modell kan beskriva historiska prisrörelser väl utan att nödvändigtvis fungera lika bra på framtida data.

Modellen ska därför betraktas som ett experimentellt analysverktyg, inte som en tillförlitlig handelssignal.

## Kör Streamlit-applikationen

Ladda ner projektet och öppna en terminal i projektets huvudmapp.

Installera appens beroenden:

`python -m pip install -r final_streamlit_app/requirements.txt`

Starta applikationen:

`python -m streamlit run final_streamlit_app/app.py`

Appen använder resultatfiler som finns i `final_streamlit_app/`.

## Kör huvudnotebooken

Öppna `notebooks/ethereum_accumulation_zones_final.ipynb` i Jupyter Notebook eller JupyterLab.

Projektets bearbetade dataset finns i `data/processed/`.

Notebooken innehåller metodbeskrivningar, kod, visualiseringar, modellutvärdering och slutsatser.

## Datakälla

Coin Metrics Community API.

Historiska dagliga prisuppgifter för Ethereum och Bitcoin, 2015–2026.
