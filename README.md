# World_Cup_2026_Predictions
<<<<<<< HEAD
# 🌍 FIFA World Cup 2026 Match Prediction – End-to-End ML Project

This repository contains a complete machine learning pipeline to predict the results of the 2026 FIFA World Cup – from the group stage all the way to the final. The project uses historical match data (2018 & 2022 World Cups) to train regression and classification models, then applies them to generate score predictions for every knockout match.

## 🎯 Objective

Predict the **exact score** (e.g., 2‑1) and the **winner** of every 2026 World Cup match using only pre‑tournament information:
- FIFA ranking (April 2026)
- Recent form (last 2 years)
- Goals scored/conceded in the last 12 months
- Squad market value
- Home advantage (hosts get a boost)
- Head‑to‑head history
- Continent strength
- Last World Cup participation gap
- Whether the team has ever won the World Cup

---

## 🧠 Methodology

### 1. Data Collection
- Historical group‑stage matches from 2018 and 2022 (96 rows).
- Historical knockout matches from the same editions (32 rows).
- Official FIFA rankings published in April of each tournament year.

### 2. Feature Engineering
We created **polynomial and interaction features** to capture non‑linear relationships:
- `rank_diff`, `rank_diff_sq`, `rank_diff_cube`
- Differences in form, market value, goals, World Cup gap
- Interactions with home advantage (`rank_home`, `form_home`)
- Average goals per month (`avg_goals_A`, `avg_goals_B`)

### 3. Modelling
Two approaches were tested:
- **Poisson Regression** (two independent models for `score_A` and `score_B`) – natural for count data.
- **Random Forest Regressor** with `MultiOutputRegressor` – captures complex interactions.

After GridSearchCV, the **Random Forest** model was selected for its better MAE on the validation set.

### 4. Handling Knockout Stages
- The model was trained on the 32 historical knockout matches.
- For the 2026 tournament, predictions were made round by round (round of 16 → quarter‑finals → semi‑finals → final).
- In case of a predicted draw, the winner is decided by the better FIFA ranking (standard tie‑breaker used in many sports analytics).
=======
# 🌍 FIFA World Cup 2026 Match Prediction – End-to-End ML Project  
>>>>>>> 145f08440a2ac2d119d8a06805ca7999c6918142
