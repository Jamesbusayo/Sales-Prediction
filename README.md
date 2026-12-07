# SN-bootcamp Sales Prediction Using Machine Learning project
Tool: Jupyter Notebook

# Weekly Store Sales Prediction

Predicting weekly store sales from store characteristics and economic indicators, using linear regression. Built in April 2022.

## Data

Retail store sales data in three files: `train.csv` (weekly sales by store and department), `features.csv` (temperature, fuel price, promotional markdowns, CPI, unemployment, holiday flag) and `stores.csv` (store type and size). Weekly sales were summed across departments to give one value per store per week, covering February 2010 onwards.

[Source: add the dataset link here]

## Approach

1. **Merging.** Joined sales, features and store information on store and date.
2. **Exploratory analysis.** Looked at store types, sales by type, the sales distribution and holiday weeks.
3. **Cleaning.** Dropped the five markdown columns, which were mostly missing.
4. **Encoding.** Converted the holiday flag to 0/1 and one-hot encoded store type (A, B, C).
5. **Model.** Fitted a linear regression on temperature, fuel price, CPI, unemployment, store size, holiday and store type, using a 70/30 train/test split.

## Results

| Metric | Test set |
|---|---|
| R² | 0.67 |
| RMSE | about 329,500 |

The model explains about two thirds of the variation in weekly sales. Store size and type do most of the work.

## Limitations

- The data is a time series, but the split was random. That lets the model learn from later weeks to predict earlier ones, so the test results are likely optimistic. A time-based split would be the proper test.
- There's a single linear model, with no seasonality, lagged sales or store effects.
- The split has no fixed random seed, so results vary slightly between runs.
- `LinearRegression(normalize=True)` was removed in scikit-learn 1.2. Run the notebook with an older version, as pinned below.

## Run it

```bash
pip install pandas numpy matplotlib seaborn scipy "scikit-learn<1.2" jupyter
jupyter notebook Sales_Prediction_.ipynb
```

Place `train.csv`, `features.csv` and `stores.csv` in the same folder as the notebook.
