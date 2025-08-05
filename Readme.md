# Insurance Premium Category Predictor (FastAPI + ML)

A full-stack machine learning project to predict **insurance premium categories** based on user health and lifestyle using:

- Scikit-learn ML model (pickled)
- FastAPI backend
- Streamlit frontend

# Features

- Predicts insurance premium category (e.g., Low, Medium, High)
- Uses BMI, income, city, smoker status, and occupation
- Real-time predictions via REST API and Streamlit UI

# Tech Stack

- **FastAPI** for backend API
- **Streamlit** for frontend UI
- **Scikit-learn** model (saved as "model.pkl")
- **Pandas**, **Pydantic**, **Requests**

#How to Run

#1. Start FastAPI server

uvicorn app:app --reload
