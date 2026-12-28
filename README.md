# CodeAlpha Data Analytics Internship Projects

Welcome! This repository contains the projects I completed during my **Data Analytics Internship at [CodeAlpha](https://www.codealpha.tech)**. Each project lives in its own folder with its own notebook, data files, charts and README.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## Projects

| # | Project | Internship task | Dataset | Status |
|---|---|---|---|---|
| 1 | [Air Quality in India](./Air_Quality_India_EDA) | Exploratory Data Analysis | Air Quality Data in India (Kaggle) | Completed |
| 2 | [Olist Delivery Analysis](./Olist_Data_Visualization) | Data Visualization | Brazilian E-Commerce by Olist (Kaggle) | Completed |
| 3 | Sentiment Analysis | Sentiment Analysis | To be added | Coming soon |

---

## Project 1: Air Quality in India (Exploratory Data Analysis)

**Question:** What drives air pollution in Indian cities, where and when is it worst, and did the 2020 lockdown make a difference?

**Dataset:** [Air Quality Data in India (2015-2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india), file `city_day.csv` (29,531 rows, 26 cities, Jan 2015 to Jul 2020).
Only `city_day.csv` was used because every question in the project is at the city and day level. The station and hourly files could be a future extension.

**What I did**
- Audited missing values and city-wise coverage
- Cleaned the data and recorded every step in a cleaning log (29,531 rows reduced to 24,850)
- Created season, month and weekday features
- Analysed city rankings, Delhi's trend, seasonal patterns, pollutant correlations and the COVID-19 lockdown period
- Tested Delhi's winter vs monsoon difference with a Mann-Whitney U test

**Key findings**
- Ahmedabad had the highest average AQI (452) and Aizawl the lowest (35)
- Delhi's average AQI fell from about 297 in 2015 to about 182 in 2020 (data up to July 2020)
- Winter (221) and post-monsoon (216) had the highest AQI, and monsoon the lowest (116)
- PM10 (0.80), CO (0.68) and PM2.5 (0.66) had the strongest correlation with AQI
- AQI was lower in 19 of 20 cities during Mar-Jun 2020 than in 2019 (median change -29.4%)
- Delhi's winter AQI is significantly higher than monsoon (median 340 vs 142, p < 0.001)

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

| ![City AQI](https://github.com/Mannat-Arora7/CodeAlpha_Internship_Projects/blob/main/Air%20Quality%20in%20India/images/04_city_average_aqi.png) | ![City and month heatmap](https://github.com/Mannat-Arora7/CodeAlpha_Internship_Projects/blob/main/Air%20Quality%20in%20India/images/08_city_month_heatmap.png) |
|---|---|

[Open the project folder](./Air_Quality_India_EDA)

---

## Project 2: Olist Delivery Analysis (Data Visualization)

**Question:** Do late deliveries lead to bad reviews, and which states have the biggest delivery problem?

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). 8 of the 9 tables were used (99,441 orders). The geolocation file was not needed because the analysis is at state level.

**What I did**
- Loaded and checked 8 tables, then cleaned them
- Grouped order items and payments to one row per order before joining, so nothing was counted twice
- Joined everything into one table with one row per order (96,470 delivered orders)
- Created delivery days, delay days, a late flag and delay buckets
- Built charts in Matplotlib and Seaborn

**Key findings**
- 6.8% of delivered orders arrived late; the average delivery took 12.5 days
- Late orders average 2.27 stars, compared with 4.29 for on-time orders
- 62.4% of late orders got a 1-2 star review, versus 9.3% of on-time orders
- Alagoas (21.4%), Maranhão (17.4%) and Sergipe (15.2%) have the highest late-delivery rates
- Orders from a seller in the same state arrive in 7.88 days on average, against 15.09 days from a different state

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

| ![On time vs late](https://github.com/Mannat-Arora7/CodeAlpha_Internship_Projects/blob/main/Olist%20Delivery%20Analysis/images/02_orders_and_late_rate.png) | ![Late rate by state](https://github.com/Mannat-Arora7/CodeAlpha_Internship_Projects/blob/main/Olist%20Delivery%20Analysis/images/06_late_rate_by_state.png) |
|---|---|

[Open the project folder](./Olist_Data_Visualization)

---

## Project 3: Sentiment Analysis

Coming soon. This project will analyse customer reviews to classify them as positive, negative or neutral.

---

## Repository structure

```
CodeAlpha_Internship_Projects/
│
├── README.md
│
├── Air_Quality_India_EDA/
│   ├── Air_Quality_in_India_Python_Project.ipynb
│   ├── city_day.csv
│   ├── cleaning_log.csv
│   ├── images/
│   └── README.md
│
├── Olist_Data_Visualization/
│   ├── Olist_Delivery_Analysis.ipynb
│   ├── olist_clean_orders.csv
│   ├── cleaning_log.csv
│   ├── images/
│   └── README.md
│
└── Sentiment_Analysis/        (coming soon)
```

---

## How to run any project

1. Clone the repository:
   ```bash
   git clone https://github.com/Mannat-Arora7/CodeAlpha_Internship_Projects.git
   cd CodeAlpha_Internship_Projects
   ```
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. Open the project folder and read its README for the dataset download steps. The raw Olist files are large, so download them from Kaggle and keep them in the same folder as the notebook.
4. Open the notebook in Jupyter Notebook or Google Colab and run all cells.

---

## Skills demonstrated

- Data cleaning and data quality auditing
- Joining multiple tables without duplicating rows
- Feature engineering
- Exploratory data analysis
- Data visualization with Matplotlib and Seaborn
- Hypothesis testing
- Writing clear findings from data

---

## About me

**Mannat Arora**
Data Analytics Intern at CodeAlpha

- GitHub: [Mannat-Arora7](https://github.com/Mannat-Arora7)
- LinkedIn: [add your LinkedIn profile link]

---

*These projects were completed as part of the CodeAlpha Data Analytics Internship.*
