# fifa_wc_2026


# ⚽ FIFA World Cup 2026 Winner Prediction using Machine Learning

## 📌 Project Overview

This project predicts the **probability of winning the FIFA World Cup 2026** by analyzing the historical performance of national football teams in previous FIFA World Cups.

The model uses historical tournament statistics such as team performance, goal statistics, titles won, win rate, and host advantage to estimate which qualified teams have the highest probability of becoming the 2026 FIFA World Cup Champion.

The project demonstrates the complete Data Science workflow including:

- Data Collection
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Model Building
- Model Evaluation
- 2026 World Cup Winner Prediction

---

# 🎯 Objective

To predict the winning probability of qualified FIFA World Cup 2026 teams based on their historical World Cup performances using Machine Learning.

---

# 📂 Dataset

The project uses three CSV datasets.

## 1. wc_all_matches.csv

Contains historical FIFA World Cup match information.

Features include:

- Team 1
- Team 2
- Match Scores
- Stage
- Venue
- Winner
- Goal Difference
- Match Date

Used for:

- Team Statistics
- Win Rate
- Goals Scored
- Goals Conceded
- Goal Difference

---

## 2. wc_all_editions.csv

Contains every FIFA World Cup edition.

Features include:

- Year
- Champion
- Runner-up
- Third Place
- Host Country
- Total Goals
- Matches
- Attendance
- Top Scorer
- Goals per Match

Used for:

- Historical Titles
- Host Advantage
- Tournament Trends

---

## 3. wc_2026_teams.csv

Contains all qualified teams for FIFA World Cup 2026.

Features include:

- Team Name
- Group
- FIFA Rank
- Confederation
- Coach
- Best World Cup Result
- Debut Year

Used for:

- Predicting 2026 Winning Probability

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- VS Code
- Jupyter Notebook

---

# 📊 Project Workflow

```
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Machine Learning
        │
        ▼
Model Evaluation
        │
        ▼
2026 Winner Prediction
```

---

# 🧹 Data Preprocessing

Performed the following preprocessing steps:

- Removed duplicate records
- Checked missing values
- Filled missing values where necessary
- Converted columns into appropriate data types
- Created team-level statistics from match-level data
- Calculated historical features for every team

---

# 📈 Exploratory Data Analysis

Several analyses were performed to understand historical FIFA World Cup trends.

## Goals Analysis

- Total Goals by Tournament
- Goals Per Match
- Highest Scoring World Cups

---

## Attendance Analysis

- Attendance Trends
- Most Attended World Cups

---

## Champions Analysis

- Most Successful Nations
- Historical Winners

---

## Top Scorers Analysis

- Top Scorers by Tournament
- Highest Goal Scorers

---

## Confederation Performance

Compared performance of:

- UEFA
- CONMEBOL
- AFC
- CAF
- CONCACAF

Visualizations:

- Pie Chart
- Bar Chart

---

## Host Nation Analysis

Studied:

- Host performance
- Host advantage
- Host winning history

---

## Goal Difference Analysis

Compared

- Goal Difference
- Winning Success

Using:

- Correlation Heatmap

---

# ⚙ Feature Engineering

Historical team statistics were created from match data.

Final Machine Learning features:

- Matches Played
- Wins
- Goals Scored
- Goals Conceded
- Goal Difference
- Win Rate
- Historical Titles
- Host Status

Target Variable:

```
Winner

1 = Historical World Cup Champion

0 = Otherwise
```

---

# 🤖 Machine Learning

## Model Used

Random Forest Classifier

Reason:

- Handles tabular data well
- Captures non-linear relationships
- Requires minimal preprocessing
- Provides Feature Importance

---

# 📊 Train-Test Split

- Training Data : 80%
- Testing Data : 20%

```python
test_size = 0.2
random_state = 42
```

---

# 📈 Model Evaluation

Evaluation Metrics:

- Accuracy
- Classification Report
- Confusion Matrix
- Feature Importance

---

# 📊 Feature Importance

The model identifies which historical factors contribute the most to predicting successful teams.

Examples:

- Win Rate
- Goal Difference
- Historical Titles
- Goals Scored
- Matches Played
- Host Status

---

# 🔍 Key Insights

Some important insights obtained during the analysis:

### 🏆 Brazil is the most successful nation historically.

---

### 🌍 UEFA and CONMEBOL dominate FIFA World Cup history.

Most champions belong to these two confederations.

---

### ⚽ Teams with higher Goal Difference generally perform better.

Positive Goal Difference strongly correlates with tournament success.

---

### 📈 Higher Win Rate increases the probability of becoming World Champion.

---

### 🥅 Historically successful teams continue to perform consistently.

Teams with multiple titles usually remain strong contenders.

---

### 🏟 Host nations often perform better than average.

Home advantage improves tournament performance.

---

### ⚽ Goal Difference is a stronger indicator than simply total goals scored.

---

### 📊 Historical performance provides useful information for predicting future tournaments.

---

# 🏆 2026 Prediction

The trained Random Forest model predicts the winning probability of every qualified team in FIFA World Cup 2026.

Output:

| Team | Winning Probability |
|------|----------------------|
| Team A | 0.84 |
| Team B | 0.81 |
| Team C | 0.76 |

The teams are ranked according to their predicted probability.

---

# 📁 Project Structure

```
FIFA-World-Cup-2026-Winner-Prediction/
│
├── data/
│   ├── wc_all_matches.csv
│   ├── wc_all_editions.csv
│   └── wc_2026_teams.csv
│
├── notebooks/
│   └── FIFA_WC_2026_Prediction.ipynb
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 Future Improvements

Possible enhancements:

- Add FIFA World Ranking
- Use FIFA/Elo Ratings
- Include recent international match performance
- Add World Cup qualification statistics
- Player-level statistics
- Expected Goals (xG)
- Monte Carlo Tournament Simulation
- XGBoost and LightGBM models
- Hyperparameter Tuning using GridSearchCV

---

# 📚 Learning Outcomes

Through this project I learned:

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Exploratory Data Analysis
- Machine Learning Classification
- Random Forest
- Model Evaluation
- Feature Importance Analysis
- Sports Analytics
- End-to-End Data Science Workflow

---

# ⭐ If you found this project useful, don't forget to star the repository!
