---
title: "Untitled"
format: gfm
---

```{python}
import pandas as pd
data = pd.read_csv("/Users/andrewgraham/Downloads/nba_data.csv", encoding='latin1')
data.columns
```

## Which positions score the most points on average?

```{python}
q1 = (data.groupby("Pos")["PTS"].mean().sort_values(ascending=False).reset_index())

import matplotlib.pyplot as plt

pts_by_pos = data.groupby("Pos")["PTS"].mean().sort_values(ascending=False)

plt.figure(figsize=(8, 5))
plt.bar(pts_by_pos.index, pts_by_pos.values)
plt.xlabel("Position")
plt.ylabel("Average Points")
plt.title("Average Points Scored by Position")
plt.tight_layout()
plt.show()
```

## Graphing the average points by position, and the results were just as expected. I was able to see that the positions that touch the ball the most were scoring the most points and fullfilling their role. 

## Do older players (Age ≥ 30) play more minutes than younger players?

```{python}
older = data[data["Age"] >= 30]["MP"].mean()
younger = data[data["Age"] < 30]["MP"].mean()

import statsmodels.formula.api as smf

df_reg = data[["Age", "MP"]].dropna()
model = smf.ols("MP ~ Age", data=df_reg).fit()
print(model.summary())

import statsmodels.formula.api as smf

df_reg = data[["Age", "MP"]].dropna()

model = smf.ols("MP ~ Age", data=df_reg).fit()

intercept = model.params["Intercept"]
slope = model.params["Age"]

plt.figure(figsize=(8, 5))
plt.scatter(df_reg["Age"], df_reg["MP"])

x_vals = df_reg["Age"]
y_vals = intercept + slope * x_vals
plt.plot(x_vals, y_vals)

plt.xlabel("Age")
plt.ylabel("Minutes Played")
plt.title("Relationship Between Age and Minutes Played")
plt.tight_layout()
plt.show()
```

## Younger players tend to play slightly more minutes than older players, according to the regression analysis and scatter plot. The negative slope indicates that as age increases, minutes played tends to decrease.

## Which players are the most efficient shooters based on effective field-goal percentage (eFG%)?

```{python}
data["eFG_calc"] = (data["FG"] + 0.5 * data["X3P"]) / data["FGA"]
data_shooters = data[data["FGA"] > 100].copy()
data_shooters = data_shooters.sort_values(by="eFG_calc", ascending=False)
q3 = data_shooters[["Player", "Tm", "Pos", "FGA", "FG", "X3P", "eFG_calc"]]
```

## The most efficient shooters based on effective field-goal percentage (eFG%) are highlighted in the resulting DataFrame 'q3'. Players with a high eFG% are typically those who excel in shooting, particularly from beyond the three-point line. As well as shots from an extremely close range. The mid range shot is not valued as much and this is showing in the change of effective field goal percentage. 