# 🏠 California House Price Prediction API

A Machine Learning REST API built with **FastAPI** that predicts California house prices using a trained **Random Forest Regressor** model.

---

## 🚀 Features

- Predict California house prices
- FastAPI REST API
- Input validation using Pydantic
- Pre-trained Random Forest model
- Interactive Swagger UI
- Health check endpoint

---

## 📂 Project Structure

```
House_Prediction_FastAPI/
│
├── main.py                 # FastAPI application
├── train.py                # Model training script
├── house_model.joblib      # Trained ML model
├── house_features.joblib   # Feature names
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
└── venv/                   # Virtual environment (not uploaded to GitHub)
```

---

## 🛠 Technologies Used

- Python 3.12
- FastAPI
- Scikit-learn
- Pandas
- Joblib
- Uvicorn
- Pydantic

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/House_Prediction_FastAPI.git

cd House_Prediction_FastAPI
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Environment

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the API

```bash
uvicorn main:app --reload
```

or

```bash
python -m uvicorn main:app --reload
```

Server runs at

```
http://127.0.0.1:8000
```

---

## 📖 API Documentation

Swagger UI

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

## 📌 API Endpoints

### Home

```
GET /
```

Returns API status.

---

### Health Check

```
GET /health
```

Returns

- API Status
- Model Name
- Features Used

---

### Predict House Price

```
POST /predict
```

### Sample Request

```json
{
  "MedInc": 8.3252,
  "HouseAge": 41,
  "AveRooms": 6.984,
  "AveBedrms": 1.023,
  "Population": 322,
  "AveOccup": 2.555,
  "Latitude": 37.88,
  "Longitude": -122.23
}
```

### Sample Response

```json
{
  "predicted_price": "$452,000",
  "predicted_price_short": "$4.52 hundred thousands",
  "confidence_range": "$413,000 to $491,000"
}
```

---

## 📊 Model Information

Algorithm

```
Random Forest Regressor
```

Dataset

```
California Housing Dataset
```

Target Variable

```
Median House Value
```

---

## 📥 Install Required Libraries

Generate requirements file

```bash
pip freeze > requirements.txt
```

Install libraries

```bash
pip install -r requirements.txt
```

---

## 👨‍💻 Author

**Rohit Koushal**

Aspiring Machine Learning Engineer | Data Scientist | FastAPI Developer

---

## ⭐ Future Improvements

- Docker Support
- Cloud Deployment
- Model Versioning
- Logging
- Authentication
- CI/CD Pipeline
- Unit Testing