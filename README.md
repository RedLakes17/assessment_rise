# Marketing Mix Modeling for Weekly Sales

How does the relationship between advertising and sales vary across channels and over time? For Rise’s Data Science assessment, I built an interpretable Marketing Mix Model (MMM) using 209 weeks of sales data and impressions from 13 media channels.

I chose linear regression to make the channel estimates easy to interpret. The model accounts for seasonality, holidays, price markdowns, store count, and macroeconomic conditions.

## Key findings

- **Timing varied by channel.** Traditional video had the lowest validation error when I used same-week impressions. For digital video, a three-week lag worked best. This difference suggests testing whether the two channels need different measurement windows.
- **Ridge regression generalized better.** The two models fit the training data about equally well, but Ridge outperformed ordinary least squares (OLS) on the final 42 weeks.

| Model | Training R² | Test R² |
| --- | ---: | ---: |
| Ordinary least squares | 0.77 | −0.54 |
| Ridge regression | 0.76 | 0.32 |

The lag estimates describe associations. Before drawing conclusions about when ads influence purchases, I would check whether the patterns hold across multiple validation periods and test them in a controlled experiment.

## Modeling approach

1. Split the data chronologically into training (60%), validation (20%), and test (20%) periods.
2. Test 100 combinations per channel, varying the lag (0–4 weeks), geometric adstock (how much past exposure carries over), and an optional logarithmic transformation to capture diminishing returns.
3. Select the combination with the lowest validation RMSE for each channel, then fit all 13 transformed channels together with the control variables.
4. Evaluate the OLS model on the test period and compare it with an exploratory Ridge regression.

## Running the notebook

The notebook uses Python 3.11 and loads the [weekly dataset](https://github.com/sibylhe/mmm_stan/blob/main/data.csv) directly from GitHub. An internet connection is required for the first cell.

```bash
python -m pip install jupyter pandas numpy matplotlib scipy statsmodels scikit-learn
python -m jupyter notebook
```

Open the assessment notebook and run the cells in order.
