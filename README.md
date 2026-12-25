# 📰 Smart News Intelligence System

> 🤖 Predicting the topic of a news headline with Machine Learning

## 🎯 Overview
News outlets publish thousands of articles every day, and sorting them by hand is slow. This project reads a headline and its source, then predicts one of **10 topics**.

🏛️ Politics & Government · 💼 Business & Economy · ⚽ Sports · 💻 Technology & Science · 🎬 Entertainment & Culture · 👥 Society & Lifestyle · ⚖️ Crime & Law · 🌍 Environment & Climate · 🏥 Health & Medicine · 🎓 Education

## 📊 Dataset
| Detail | Value |
|---|---|
| 🗞️ Headlines | 48,322 (48,321 after cleaning) |
| 📅 Period | 1 October to 13 November 2025 |
| 🧾 Columns | `title`, `topic`, `genre`, `source`, `date` |
| ⚠️ Balance | Imbalanced: Politics 20.6%, Education 1% |

## ⚙️ Workflow
1. 🧹 **Cleaning:** headline text and source names
2. 🔍 **EDA:** univariate, bivariate and multivariate analysis
3. ✂️ **Split:** stratified 80% training, 20% testing
4. 🧠 **Features:** word TF-IDF, character TF-IDF and one-hot encoded source
5. 🏋️ **Training:** four algorithms compared
6. 📈 **Evaluation:** accuracy, precision, recall and F1-score

## 🏆 Results
| Model | Features | Accuracy | Macro F1 |
|---|---|---|---|
| 🌲 Random Forest | Words (20k) | 68.31% | 0.576 |
| 🧮 Naive Bayes | Words + Chars + Source | 78.74% | 0.699 |
| 📉 Logistic Regression | Words + Chars + Source | 79.91% | 0.736 |
| 🥇 **Linear SVM (C = 0.5)** | **Words + Chars + Source** | **80.95%** | **0.752** |

## 💡 Key Insights
- 🏈 Sports rises from 16% of weekday articles to about 30% on weekends
- 🗂️ Many outlets specialise: USA Today is 81% Sports
- ✅ Sports is the easiest topic (F1 0.92)
- 🤔 Society & Lifestyle is the hardest (F1 0.56)

## 🛠️ Tech Stack
🐍 Python · 🐼 Pandas · 🔢 NumPy · 📊 Matplotlib · 🎨 Seaborn · 🤖 Scikit-learn · ☁️ Google Colab

## 📁 Project Structure
```
smart-news-intelligence-system/
├── Smart_News_Intelligence_System.ipynb
├── news_data.csv
└── README.md
```

## 🚀 How to Run
```bash
git clone https://github.com/Dhruvv125/smart-news-intelligence-system
cd smart-news-intelligence-system
pip install -r requirements.txt
jupyter notebook Smart_News_Intelligence_System.ipynb
```

