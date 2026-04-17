# Product Demand Forecasting (LightGBM)

Forecast monthly sales for **119 FMCG products** over a 12-month horizon using **LightGBM** with engineered time-series features.

## Objective

Predict monthly unit sales (`y`) and minimise **WMAPE** (Weighted Mean Absolute Percentage Error):

$$\text{WMAPE} = \frac{\sum |y - \hat{y}|}{\sum y} \times 100\%$$

## Dataset

| File | Description |
|------|-------------|
| `Data/X_train.csv` | Training features (European CSV: `;` separator, `,` decimal) |
| `Data/Y_train.csv` | Training target values |
| `Data/X_test.csv` | Test features |
| `Data/Y_test.csv` | Test target values |

- **119 unique products**, identified by `key`
- Features include pricing, promotions, and other commercial drivers

## Tech Stack

- Python 3.x
- LightGBM
- Pandas, NumPy
- Matplotlib, Seaborn

## Getting Started

```bash
# Clone the repo
git clone https://github.com/kunal1997slathia/Product-Demand-Forecasting-LightGBM.git
cd Product-Demand-Forecasting-LightGBM

# Create virtual environment & install dependencies
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install pandas numpy matplotlib seaborn lightgbm jupyter

# Run the notebook
jupyter notebook demand_forecasting.ipynb
```

## Project Structure

```
├── demand_forecasting.ipynb          # Main analysis & modelling notebook
├── Demand_Forecasting_Report.pdf     # Final report
├── problem statement.pdf             # Problem statement document
├── Data/
│   ├── X_train.csv
│   ├── Y_train.csv
│   ├── X_test.csv
│   └── Y_test.csv
└── .gitignore
```

## Author

**Kunal Slathia**  
[GitHub](https://github.com/kunal1997slathia) · [LinkedIn](https://www.linkedin.com/in/kunal-slathia-1997-data-science)
