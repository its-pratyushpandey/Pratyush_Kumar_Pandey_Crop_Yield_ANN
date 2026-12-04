# Crop Yield Prediction with ANN

This is my crop prediction project, built with artificial neural networks (ANNs). It uses past farm and weather data to predict crop yield, flag low-yield risk, and group results into productivity levels. The notebook keeps the latest year aside to test how well the models work on newer data.

## Run the project

1. Install Python 3.10 or later.
2. From this folder, create and activate a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install jupyter pandas numpy matplotlib scikit-learn tensorflow joblib
   ```

4. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook
   ```

   Open `Pratyush_Kumar_Pandey__Crop_Yield_ANN.ipynb` and choose **Run All**. Keep `Agricultural_Intelligence_ANN.csv` in this folder.

## Results

Final test results on the latest year:

| Model | Result |
|---|---|
| Yield prediction | MAE: 0.57 t/ha · RMSE: 0.72 t/ha · R²: 0.80 |
| Low-yield risk | F1: 0.68 · ROC-AUC: 0.88 |
| Productivity level | Accuracy: 63.43% · Weighted F1: 0.63 |

These results show how the models performed on this dataset; predictions are not a guarantee of future yields or farming advice.
