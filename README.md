# Spotify Premium Subscription Intention — Predictive Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview

This project analyses Spotify user behaviour survey data to predict whether a user intends to **upgrade** their subscription, **continue** their current plan, or **decline** (cancel/not subscribe). The goal is to give Spotify's growth and retention teams a data-driven tool to target the right users with the right offer at the right time.

## Business Problem

Spotify operates a freemium model where revenue growth depends on converting free users to premium. Key questions this project answers:

- Which users are most likely to upgrade to premium?
- Who is at risk of cancelling their subscription?
- What behavioural and demographic signals predict subscription intention?

## Dataset

**Source:** [Spotify User Behaviour Survey — Kaggle](https://www.kaggle.com/datasets/coulsonlll/spotify-user-behavior-survey-data)  
**Type:** Public survey dataset  
**Features include:** Age, gender, listening device, favourite genre, listening frequency, podcast habits, current subscription plan, and premium willingness

## Methodology

```
Raw Survey Data
      │
      ▼
Data Cleaning          ← Missing value imputation, outlier capping (IQR)
      │
      ▼
Feature Engineering    ← Ordinal encoding, one-hot encoding, rare category grouping
      │
      ▼
Exploratory Analysis   ← Class distribution, age, device, genre, correlation heatmap
      │
      ▼
Modelling              ← Logistic Regression, Random Forest, Gradient Boosting
      │
      ▼
Business Recommendations
```

## Key Findings

- **Listening frequency** is the strongest predictor of upgrade intention — daily listeners are significantly more likely to upgrade
- **Device type** is associated with subscription behaviour — mobile-first users and desktop users show different intention profiles
- **Current subscription tier** and preferred plan interact to define the Upgrade segment clearly

## Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Logistic Regression | See notebook | See notebook |
| Random Forest | See notebook | See notebook |
| Gradient Boosting | See notebook | See notebook |

## Business Recommendations

1. **Target "Upgrade" users** with personalised in-app prompts — daily free-tier listeners are highest-value targets
2. **Deploy early churn detection** for "Decline" profile users — trigger retention offers before cancellation
3. **Segment campaigns by device** — mobile and desktop users respond to different value propositions

## Project Structure

```
├── Spotify_Subscription_Analysis.ipynb   ← Main analysis notebook
├── figures/                              ← All charts and visualisations
│   ├── fig1_class_distribution.png
│   ├── fig2_age_by_intention.png
│   ├── fig3_device_vs_intention.png
│   ├── fig4_genre_vs_intention.png
│   ├── fig5_correlation_heatmap.png
│   ├── fig6_model_comparison.png
│   ├── fig7_confusion_matrix.png
│   └── fig8_feature_importance.png
├── data/                                 ← Clean datasets and model outputs
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   ├── y_test.csv
│   ├── outlier_caps.json
│   └── model_results.csv
└── README.md
```

## Tools & Libraries

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| pandas | Data manipulation |
| numpy | Numerical operations |
| scikit-learn | Machine learning models |
| matplotlib | Visualisations |
| seaborn | Statistical charts |

## How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/spotify-subscription-analysis.git
cd spotify-subscription-analysis

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn kagglehub

# Open the notebook
jupyter notebook Spotify_Subscription_Analysis.ipynb
```

> **Note:** A Kaggle account and API key are required to auto-download the dataset. Alternatively, download manually from the [Kaggle link](https://www.kaggle.com/datasets/coulsonlll/spotify-user-behavior-survey-data) and place the CSV in the project folder.

## Acknowledgements

This project was developed collaboratively as part of coursework at the University of Technology Sydney (Master of Business Analytics). Data preparation, EDA, and modelling were completed by Sabina [Last Name]. Dataset sourced from Kaggle (public licence).

---

*Connect with me on [LinkedIn](https://linkedin.com/in/YOUR_PROFILE)*
