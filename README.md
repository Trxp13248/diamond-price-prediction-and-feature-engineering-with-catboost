# Diamond Price Prediction and Feature Engineering with CatBoost

This notebook predicts diamond prices from carat, cut, color, clarity, and physical dimensions. It combines each predicted price with three calculated attributes in a submission CSV.

## Data and workflow

- `train.csv` contains 37,758 diamonds with observed prices. `test.csv` contains 16,182 diamonds without prices.
- The notebook compares a median-price baseline with two CatBoost models on the same 80/20 split. One uses CatBoost's native categorical handling. The other one-hot encodes categorical features and standardizes numeric features.
- The submission model trains on the full labelled dataset using the encoded and scaled approach. The notebook also calculates weight category, the depth-to-table ratio, and a volume proxy (`x × y × z`) directly from the measurements.

## Validation results

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Median-price baseline | 2,810.903 | 4,269.087 | -0.140 |
| CatBoost with native categorical features | 273.656 | 530.399 | 0.982 |
| CatBoost with one-hot encoding and scaling | 279.673 | 533.835 | 0.982 |

Native CatBoost had the lowest error on this split, with about 90% lower MAE than the baseline. The submission keeps the encoded and scaled approach from the original experiment. These results describe a single held-out validation split.

## Run the notebook

Open [`diamond_price_prediction.ipynb`](diamond_price_prediction.ipynb) in Jupyter or Colab. Keep `train.csv` and `test.csv` in the notebook's working directory. In Colab, upload both CSVs and `requirements.txt` to the runtime file pane, then run `%pip install -r requirements.txt` in a setup cell. From a local environment, install the dependencies with:

```bash
python -m pip install -r requirements.txt
```

Run the notebook from top to bottom. It writes `submission.csv` with `datapointID`, `subtaskID`, and `answer`. Each test diamond contributes four rows in the following order.

| Subtask ID | Answer |
| --- | --- |
| 1 | Weight category. Light is below 0.5 carats, Medium is at least 0.5 and below 1.5, and Heavy is at least 1.5. |
| 2 | Depth divided by table |
| 3 | Volume proxy, `x × y × z` |
| 4 | Predicted price |
