# Smart Auction Prediction System – IPL

A machine learning system designed to predict IPL player auction valuations by analyzing historical performance data, physical attributes, and career trajectories — helping teams make smarter, data-driven bidding decisions.

---

## 📌 Problem Statement

IPL auction decisions are high-stakes and time-pressured. Teams must assess a player's future value based on past stats, fitness, and potential — often with limited time to analyze complex datasets. This project builds a **predictive engine** that surfaces player value estimates and risk factors before the auction table.

---

## 🎯 Key Objectives

- Predict a player's auction price range based on performance and profile features
- Identify undervalued players relative to their statistical output
- Assess future potential based on physical attributes, injury history, and form trends
- Improve data retrieval and query performance for large player datasets

---

## 📊 Dataset

- **Source:** Historical IPL auction and player performance data
- **Features:** Batting/bowling averages, strike rates, economy rates, age, injury history, previous auction prices, match formats, and physical attributes

---

## 🏗️ What Was Built

### ML Prediction Models
Multiple algorithms were evaluated and compared:
- **Regression models** — for continuous price prediction
- **Classification models** — for auction tier categorization (high/mid/low value)
- **Feature importance analysis** — surfacing which stats most influence valuation

### Query Performance Optimization
- Achieved a **40% improvement in query performance** through indexing strategies, optimized joins, and pipeline restructuring on the player dataset

### Player Evaluation Framework
A scoring framework that weights:
- Recent form vs. career averages
- Role versatility (batting position, bowling style)
- Injury risk and availability
- Format-specific performance (T20 vs. ODI)

---

## 🛠️ Tech Stack

- **Python** — data processing, feature engineering, model development
- **Scikit-learn / Pandas / NumPy** — ML pipeline and statistical analysis
- **SQL** — query optimization and data retrieval
- **Matplotlib / Seaborn** — EDA visualizations

---

## 🔍 Key Insights

- Strike rate in the last 2 IPL seasons is a stronger predictor of auction price than career batting average
- All-rounders consistently fetch a valuation premium of 20–35% over pure batters with similar averages
- Query optimization reduced data retrieval time from ~8s to ~4.8s on the full player dataset

---

## 📁 Repository Structure

```
├── data/               # Player and auction datasets
├── notebooks/          # EDA, feature engineering, model training
├── models/             # Trained model files
├── report/             # Project report (PDF)
└── README.md
```

---

## 📫 Contact

**Azhar Deliwala** · azhardeliwala@gmail.com · [LinkedIn](https://linkedin.com/in/azhar-deliwala)
