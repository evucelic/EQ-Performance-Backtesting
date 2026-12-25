# EQ-Performance-Backtesting

Can you tell how much a stock will earn next year from how it moved in the past? We tried two textbook models on US stocks and checked them against what really happened. University project, Projekt R at FER, winter 2024/25.

## The models

CAPM looks at how much a stock moves with the market. That's its beta: with a beta of 2, the stock moves about 2% when the market moves 1%. More beta means more risk, so investors should be paid more for holding it:

$$\mu_i = \beta_i \mu_m$$

The equilibrium model goes the other way around. We know how much of each stock investors hold (its share of the market), so we assume that's the best portfolio for them and work out which returns they must be expecting:

$$\mu = \lambda \Sigma w$$

Here $w$ are the market shares, $\Sigma$ is how the stocks move together and $\lambda$ is how much investors dislike risk. Black-Litterman starts from these returns.

On paper both give the same answer. In practice they need a slightly different market index, so we ran both.

## The test

For every year from 1983 to 2013 we take the 500 largest US stocks as the market, give the models the previous five years and predict each stock separately. That's over 15,000 predictions per model.

Both models say stocks with a higher beta earn more. To check that, we split the stocks into ten groups by beta every year:

![Return by beta, CAPM on the left and the equilibrium model on the right](figures/beta_groups.png)

The dashed line is what the model predicts, the dots are what the groups really earned. Low beta stocks earned much more than they should have, and the highest group beat the lowest in only 14 of 31 years.

| Out-of-sample R² | CAPM | Equilibrium |
|---|---|---|
| compared to each stock's own 5-year average | 0.15 | 0.09 |
| compared to giving every stock the market return | -0.02 | -0.01 |

Above zero means the model is better than the simple guess. Both beat the first one, but giving every stock the same return works slightly better than using its beta.

## What's here

- `us_stocks.ipynb`: everything above
- `asset_classes.ipynb`: the equilibrium model on stocks, bonds, gold and real estate, 2012 to 2023. Only four assets and a few years, so there isn't much to conclude from it

## Running it

```
pip install -r requirements.txt
```

Python 3.10. `asset_classes.ipynb` downloads everything it needs. For `us_stocks.ipynb` put `characteristics_data_feb2017.csv` (750 MB) into `data/`, it's the dataset from [Freyberger, Neuhierl and Weber](https://www.nber.org/papers/w23227).
