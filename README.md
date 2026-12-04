
# Crop Yield Prediction with ANN

## About the Project

This project uses an Artificial Neural Network (ANN) to predict crop yield using past farming and weather data.

It helps predict crop production, identify the risk of low yield, and group crops based on their productivity levels.

The model is trained using previous years' data, while the latest year is kept separate to check how well it performs on new data.

## Features

- Predicts crop yield using ANN.
- Identifies possible low-yield risks.
- Classifies crops into different productivity levels.
- Uses historical farming and weather data.
- Tests model performance on the latest year's data.

## Technologies Used

- Python
- Artificial Neural Network (ANN)
- TensorFlow
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Structure

```text
Crop-Yield-Prediction/
│
├── Agricultural_Intelligence_ANN.csv
├── Pratyush_Kumar_Pandey__Crop_Yield_ANN.ipynb
├── README.md
└── venv/
```

## Installation and Setup

### 1. Install Python

Make sure Python 3.10 or later is installed.

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate it:

**For macOS/Linux:**
```bash
source venv/bin/activate
```

**For Windows:**
```bash
venv\Scripts\activate
```

### 3. Install Required Libraries

```bash
pip install jupyter pandas numpy matplotlib scikit-learn tensorflow joblib
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `Pratyush_Kumar_Pandey__Crop_Yield_ANN.ipynb` and click **Run All**.

Make sure the CSV dataset is available in the same folder as the notebook.

## Model Results

The models were tested using data from the latest year.

| Model | Results |
|---|---|
| Yield Prediction | MAE: 0.57 t/ha |
| Yield Prediction | RMSE: 0.72 t/ha |
| Yield Prediction | R²: 0.80 |
| Low-Yield Risk | F1: 0.68 |
| Low-Yield Risk | ROC-AUC: 0.88 |
| Productivity Level | Accuracy: 63.43% |
| Productivity Level | Weighted F1: 0.63 |

## Conclusion

This project shows how artificial neural networks can be used to predict crop yield and identify possible low-yield risks.

It also helps understand different crop productivity levels using historical farming and weather data.

The results represent the model's performance on the available dataset. Predictions are estimates and do not guarantee actual crop yields or replace expert farming advice.

## Author

**Pratyush Kumar Pandey**
