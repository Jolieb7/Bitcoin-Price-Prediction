# Bitcoin Price Prediction

This project intends to use various machine learning models (Linear Regression, Huber Regression, Random Forests, and LSTM) to predict Bitcoin prices over a seven-day window. Huber Regression obtained the best results, displaying that a tuned linear model can capture the volatility and complexity of a time-series dataset within the financial sector.

> **Note on Repository Ownership:** This repository is a portfolio copy of a team project originally submitted by [222josey](https://github.com/222josey/btc-forecast). I created this copy to showcase the project and document my specific contributions alongside my other work.

---

## Key Features / Highlights
* **Feature 1:** All models were able to predict Bitcoin prices over a seven-day window with an R² score of greater than or equal to 0.86.
* **Feature 2:** Huber Regression achieved the best results, with an R² score of 0.91 and a MAE (Mean Absolute Error) of ~5.5%.
* **Feature 3:** 21 engineered features were used across all models, including lagged prices, technical indicators (e.g., SMA), momentum metrics, volatility measures, and volume data.

## Tech Stack
* **Languages:** Python
* **Libraries & Tools:** Pandas, Numpy, Scikit-Learn, Matplotlib, Seaborn
* **Deliverables:** Raw data, source code, and final project report

---

## Team & My Contributions

This was a collaborative project completed for **[COSC 4368 / Fall 2025]**.

### My Contributions (`@Jolieb7`)
* **Module / Component A:** Filtered the outliers from the csv dataset.
* **Module / Component B:** Responsible for the implementation and training of the LSTM model.
* **Report & Analysis:** Wrote the Abstract and Introduction sections, along with section 5.3 under Experiments.

### Teammates
* **Teammate 1** ([@222josey](https://github.com/222josey) — Responsible for majority of the data preprocessing, implemented and trained the Linear Regression model, wrote the Exploratory Data Analysis, Preprocessing, and section 5.1 under Experiments.
* **Teammate 2** ([@alesanaya](https://github.com/username)) — Implemented and trained the Random Forest model, helped evaluate all the models, and wrote section 5.2 under Experiments, the Conclusion, and Final Test Rankings.
* **Teammate 2** ([@Basicprogrammer71](https://github.com/Basicprogrammer71)) — Collected the data from CryptoDataDownload.com, implemented and trained the Huber Regression model, wrote the Background, Data section, and Political Influence and Institutional Investment.

---

## Repository Structure
```text
├── figures/                  #Graphs related to the EDA section
│   └── figure1 [BTC Close price with 30-Day SMA and Volatility Bands]
│   └── figure2 [Monthly BTC percentage change]
│   └── figure3 [BTC 30-Day Rolling Volatility]
│   └── figure4 [Actual vs. Predicted price using Huber and Linear predictions]
│   └── figure5 [Actual vs. Predicted price using Random Forest predictions]
│   └── figure6 [Actual vs. Predicted price using LSTM predictions]
├── LICENSE                
├── README.md  
├── Report.pdf                #Final written report
├── README.tex
├── btc-forecaset.ipynb       #Full Juypter notebook code
├── btc.csv                   #Raw csv data
├── neurips_2023.sty
