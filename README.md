# 🩺 Thyroid Disease Classification Engine 🚀

An end-to-end Machine Learning solution designed to classify multi-class thyroid disorders using clinical profiles and laboratory metrics. 

## 📊 Performance & Highlights
- **Architecture:** XGBoost Multi-Class Classifier.
- **Handling Imbalance:** SMOTE Over-sampling.
- **Data Engineering:** Medical target mapping, median/mode imputation, standard scaling.
- **🎯 Test Accuracy:** **98.16%**.
- **Deployment:** Interactive local GUI built with **Gradio** (Soft Theme).

## 📂 Project Structure
- `pattern (1).ipynb`: Fully documented Jupyter Notebook covering EDA, pipeline design, training, and evaluation.
- `thyroid_xgboost_model.pkl`: Serialized production-ready model weights generated using `joblib`.


## 🛠️ How to run

```bash
pip install -r requirements.txt
jupyter notebook "pattern (1).ipynb"
# run the notebook end to end: EDA, pipeline, training, evaluation
```
