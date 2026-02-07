# Bulldozer Price Prediction

Predicting auction sale prices of bulldozers using machine learning (Python, scikit-learn).

---

## Contents

- **Data:** Historical bulldozer sales and equipment specs (Kaggle Blue Book for Bulldozers).
- **Pipeline:** Time-series handling, cleaning and preprocessing with scikit-learn pipelines, EDA, feature engineering.
- **Models:** Regression models with hyperparameter tuning (RandomizedSearchCV).
- **Evaluation:** MAE and R².
- **Output:** Best model saved with joblib for reuse.

---

## Requirements

- Python 3.x
- pandas, numpy, matplotlib, scikit-learn, joblib, pyarrow (or fastparquet)

```bash
pip install pandas numpy matplotlib scikit-learn joblib pyarrow
```

---

## Quick start

1. **Clone**
   ```bash
   git clone https://github.com/srashmii/bulldozer-price-prediction.git
   cd bulldozer-price-prediction
   ```

2. **Data**  
   Place or extract the Kaggle Blue Book for Bulldozers data in the `data/` folder as expected by the notebook.

3. **Run**  
   Open `Bulldozer Sales Project.ipynb` in Jupyter and run all cells.

---

## Files

| Item | Description |
|------|-------------|
| `Bulldozer Sales Project.ipynb` | Main notebook: EDA, preprocessing, modeling, evaluation |
| `data/` | Dataset and data dictionary |
| `missingValues.png` | Missing-values visualization |

---

## License

MIT. See `LICENSE`.
