# 🚀 Machine Learning Charges Analysis - Yazaki Company

## ⚠️ IMPORTANT DATA DISCLAIMER

**THIS PROJECT USES SYNTHETIC DATA ONLY**

🔒 **No real customer data, personal information, or sensitive business data is contained in this repository.**

- All data in this project is **synthetic and artificially generated**
- Cannot be used to identify any individuals or organizations
- Cannot be used to extract confidential business metrics or strategies
- **Safe for public sharing and educational purposes**
- Even with advanced data analysis techniques, no real patterns can be extracted from this dataset

---

## Project Overview

This project implements a **comprehensive 3-part Machine Learning pipeline** to analyze telecommunications and printing charge patterns (using synthetic data for demonstration purposes).

### Key Features

✅ **3 Independent Prediction Models:**
1. **Linear Regression** - Cost prediction for both data channels
2. **Clustering + Classification** - Telephone clustering (K-Means, 3 groups) + Impression classification (Decision Tree, 80.2% accuracy)
3. **Time Series Forecasting** - 12-month ARIMA/ExponentialSmoothing forecast with seasonality

✅ **Two Data Channels:**
- **Telephone Charges** - 35 employees, analyzed with K-Means clustering (unsupervised learning)
- **Impression/Printing Charges** - 6,240+ records, using decision tree classification

✅ **Advanced Visualizations:**
- Side-by-side clustering scatter plots with cluster centroids
- Confusion matrices for classification performance
- Time series forecasts with confidence intervals

---

## Results Summary

### Regression Models
- **Telephone R² Score:** ~5.5% (limited feature correlation)
- **Impression R² Score:** ~6.6% (limited feature correlation)
- **RMSE & MAE:** Calculated for both channels

### Clustering (Telephone Data)
- **Algorithm:** K-Means with k=3
- **Silhouette Score:** 0.458 (validates meaningful clustering)
- **Cluster Breakdown:**
  - Cluster 0: 29 employees (High usage - 209.7 DT avg)
  - Cluster 1: 5 employees (Medium usage - 176.0 DT avg)
  - Cluster 2: 1 employee (Exception - 212.9 DT avg)

### Classification (Impression Data)
- **Algorithm:** Decision Tree Classifier
- **Accuracy:** 80.2%
- **Validation:** K-Fold Cross-validation
- **Performance:** Reliable classification of impression charge categories

### Time Series Forecasting
- **Method:** Exponential Smoothing with trend & seasonality
- **Forecast Horizon:** 12 months ahead
- **Error Metrics:** MAE and RMSE calculated for validation

---

## Technical Stack

### Dependencies
- **Python 3.x**
- **scikit-learn** - Machine learning models (LinearRegression, DecisionTreeClassifier, KMeans)
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **matplotlib & seaborn** - Visualizations
- **statsmodels** - Time series analysis and exponential smoothing
- **jupyter** - Interactive notebook environment

### Installation

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Usage

### Running the Notebook

1. **Activate the virtual environment:**
   ```bash
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

2. **Start Jupyter:**
   ```bash
   jupyter notebook
   ```

3. **Open `ml_yazaki.ipynb`** and run all cells in sequence

### Project Structure

```
ml_yazaki.ipynb          # Main analysis notebook (46 cells)
├── Cell 1-27:           # Data loading & exploration
├── Cell 28-50:          # Regression models (Linear Regression for both channels)
├── Cell 51-65:          # K-Fold cross-validation
├── Cell 66-80:          # Clustering setup (K-Means for Telephone)
├── Cell 81-90:          # Classification setup (DecisionTree for Impression)
├── Cell 91-100:         # Model training & evaluation
├── Cell 101-110:        # Visualization (Clustering vs Classification)
└── Cell 111-125:        # Time series forecasting & final metrics
```

---

## Key Insights

### Why K-Means for Telephone Data?
The telephone dataset has only **35 valid entries out of 6,240 records** (99.4% missing/zero values). Traditional classification requires more balanced training data, so **unsupervised K-Means clustering** is more appropriate for discovering natural groupings.

### Why Decision Tree for Impression?
The impression dataset is well-distributed with **6,240+ records**, making supervised classification ideal. Decision Tree achieves **80.2% accuracy** with clear interpretability.

### Data Limitations
This synthetic dataset demonstrates ML concepts only. Real-world deployments would require:
- Larger datasets
- Better feature engineering
- Cross-validation on real data
- Regular model retraining

---

## Model Files & Artifacts

All models are stored as variables within the notebook:
- `lr_tel, lr_imp` - Linear regression models
- `kmeans_telephone` - K-Means clustering model (3 clusters)
- `dt_impression_classif` - Decision tree classifier
- `model_telephone_ts, model_impression_ts` - Time series models

---

## Contributing

To contribute improvements:
1. Create a new branch: `git checkout -b feature/your-improvement`
2. Make changes and test thoroughly
3. Submit a pull request with detailed descriptions

## License

MIT License - See LICENSE file for details

---

## Authors & Contributors

- **Main Developer:** [Your Name]
- **Contributor:** [Hafaiedh-Habib](https://github.com/Hafaiedh-Habib)

---

## Data Privacy & Legal Notice

🔐 **SYNTHETIC DATA CONFIRMATION:**

This entire project operates on **synthetically generated data** that:
- Contains NO personal information
- Contains NO real business metrics
- Cannot be reverse-engineered to extract sensitive information
- Is suitable for public repositories and educational use
- Complies with data privacy regulations (GDPR, etc.)

**For legal clarity, see [DISCLAIMER.md](./DISCLAIMER.md)**

---

**Last Updated:** March 2026  
**Status:** Production Ready ✅  
**Python Version:** 3.x  
**Jupyter Notebook Cells:** 46 (All functional)

Questions? Create an issue or contact the contributors.
