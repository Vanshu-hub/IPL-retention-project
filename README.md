IPL Retention Prediction Project 🎯🏏

This project aims to **predict player retention in IPL 2026** using a Machine Learning model. 
Based on player performance stats and past retention data, the model suggests whether a player is likely to be retained.

---

📁 Project Files

- `IPL PROJECT FINAL.ipynb` – Main Jupyter notebook for analysis, visualization, and model building.
- `app.py` – Streamlit web app to interactively use the model.
- `rf_retention_model.pkl` – Trained Random Forest model for prediction.
- `test_data.csv` – Sample data for testing the app.
- `requirements.txt` – List of libraries to run the project.

---

📊 Features Used for Prediction
Some of the features used:
- Runs, Wickets
- Player Age, Experience
- Past Retention Status (2022, 2023,2024)
- Match Participation

---

## 🚀 How to Run the App

```bash
pip install -r requirements.txt
streamlit run app.py
