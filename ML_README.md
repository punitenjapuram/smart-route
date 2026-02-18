# 🚦 RoadSafe AI — ML Engine (Python + FastAPI)

## GitHub Copilot Prompt
> Copy this into Copilot Chat to scaffold the entire ML service:

```
You are building the ML microservice for an AI-based Road Accident Blackspot Prediction System using Python, FastAPI, and scikit-learn/XGBoost.

This service is called by the Node.js backend at http://localhost:8000.

Tech Stack:
- Python 3.11+
- FastAPI
- scikit-learn + XGBoost (prediction model)
- pandas + numpy (data processing)
- SHAP (explainability — why is a zone high risk?)
- joblib (model serialization)
- DBSCAN from sklearn (blackspot clustering)
- OpenWeatherMap API (live weather enrichment)
- uvicorn (ASGI server)

What this service does:
1. Trains an XGBoost model on accident data
2. Uses DBSCAN to cluster accident coordinates into named "blackspot zones"
3. Exposes a /predict endpoint: receives zone features → returns risk_score (0-100) + top 3 contributing factors (SHAP)
4. Exposes a /cluster endpoint: receives raw accident coordinates → returns cluster zones with center lat/lng
5. Exposes a /enrich endpoint: receives lat/lng → fetches live weather from OpenWeatherMap → returns enriched risk prediction
6. Exposes a /batch-predict endpoint: receives array of zones → returns risk scores for all (for admin dashboard refresh)

Input features for prediction:
- hour_of_day (0-23)
- day_of_week (0-6)
- month (1-12)
- is_weekend (0/1)
- weather_condition (encoded: clear=0, rain=1, fog=2, snow=3)
- temperature (celsius)
- road_type (encoded: highway=0, urban=1, rural=2)
- speed_limit (integer)
- num_past_accidents (in 500m radius, last 12 months)
- has_junction (0/1)
- has_streetlight (0/1)

Output:
- risk_score: float 0-100
- risk_label: "Low" | "Medium" | "High" | "Critical"
- top_factors: list of top 3 SHAP feature names and their contribution %
- confidence: model prediction confidence

Generate all files with full working code. Include model training script, the FastAPI app, and a sample test script.
```

---

## 📁 File Structure

```
ml/
│
├── main.py                           # FastAPI app entry point
│
├── api/
│   └── routes.py                     # All FastAPI route definitions
│
├── models/
│   ├── train.py                      # Model training script (run once)
│   ├── predict.py                    # Prediction logic using loaded model
│   ├── cluster.py                    # DBSCAN clustering for blackspot zones
│   └── saved/
│       ├── xgb_model.pkl             # Trained XGBoost model (joblib)
│       └── label_encoder.pkl         # Encoded categorical columns
│
├── features/
│   ├── engineer.py                   # Feature creation from raw input
│   └── schema.py                     # Pydantic input/output schemas
│
├── services/
│   ├── weather.py                    # OpenWeatherMap API integration
│   └── shap_explainer.py             # SHAP values → human-readable factors
│
├── data/
│   ├── raw/
│   │   └── accidents.csv             # Kaggle dataset
│   └── processed/
│       └── features.csv              # Cleaned + engineered features
│
├── notebooks/
│   ├── 01_EDA.ipynb                  # Exploratory Data Analysis
│   ├── 02_Feature_Engineering.ipynb  # Feature creation experiments
│   ├── 03_Model_Training.ipynb       # Model training + evaluation
│   └── 04_Clustering.ipynb           # DBSCAN blackspot visualization
│
├── tests/
│   └── test_predict.py               # Quick sanity test for /predict endpoint
│
├── .env
├── requirements.txt
└── Dockerfile                        # Optional: containerize ML service
```

---

## ⚙️ Environment Variables (`.env`)

```env
OPENWEATHER_API_KEY=your_openweathermap_api_key
MODEL_PATH=models/saved/xgb_model.pkl
PORT=8000
```

---

## 📦 Requirements (`requirements.txt`)

```
fastapi==0.110.0
uvicorn==0.29.0
pandas==2.2.0
numpy==1.26.0
scikit-learn==1.4.0
xgboost==2.0.3
shap==0.45.0
joblib==1.3.2
requests==2.31.0
python-dotenv==1.0.0
pydantic==2.6.0
```

---

## 🔌 API Endpoints

### `POST /predict`
Predict risk score for a single zone.

**Request:**
```json
{
  "hour_of_day": 22,
  "day_of_week": 5,
  "month": 11,
  "is_weekend": 1,
  "weather_condition": 1,
  "temperature": 12.5,
  "road_type": 1,
  "speed_limit": 60,
  "num_past_accidents": 14,
  "has_junction": 1,
  "has_streetlight": 0
}
```

**Response:**
```json
{
  "risk_score": 87.4,
  "risk_label": "Critical",
  "top_factors": [
    { "feature": "num_past_accidents", "contribution": 42 },
    { "feature": "has_streetlight", "contribution": 28 },
    { "feature": "weather_condition", "contribution": 18 }
  ],
  "confidence": 0.91
}
```

---

### `POST /cluster`
Cluster raw accident coordinates into blackspot zones.

**Request:**
```json
{
  "accidents": [
    { "latitude": 19.076, "longitude": 72.877 },
    ...
  ],
  "eps_km": 0.3,
  "min_samples": 5
}
```

**Response:**
```json
{
  "zones": [
    {
      "zone_id": 1,
      "lat_center": 19.082,
      "lng_center": 72.881,
      "accident_count": 23,
      "radius_km": 0.3
    }
  ]
}
```

---

### `POST /enrich`
Get weather-enriched risk prediction for a lat/lng.

**Request:**
```json
{ "latitude": 19.076, "longitude": 72.877, "hour_of_day": 23 }
```

**Response:**
```json
{
  "risk_score": 91.2,
  "risk_label": "Critical",
  "weather_used": { "condition": "rain", "temperature": 24.1, "visibility": 3.2 },
  "top_factors": [...]
}
```

---

### `POST /batch-predict`
Predict risk for multiple zones at once.

**Request:**
```json
{
  "zones": [
    { "zone_id": "z1", "features": { ... } },
    { "zone_id": "z2", "features": { ... } }
  ]
}
```

**Response:**
```json
{
  "results": [
    { "zone_id": "z1", "risk_score": 87.4, "risk_label": "Critical" },
    { "zone_id": "z2", "risk_score": 34.1, "risk_label": "Low" }
  ]
}
```

---

## 🤖 Model Details

**Algorithm:** XGBoost Classifier → probability calibrated to 0–100 score

**Training Data:** Kaggle UK Road Safety / US Accidents dataset (filter one city for demo)

**Evaluation Metrics shown in Notebook 03:**
- Precision, Recall, F1 Score
- Confusion Matrix
- ROC-AUC Curve
- Feature Importance chart

**SHAP Explainability:** Each prediction comes with SHAP values showing *why* the model assigned that score — essential for the demo to show "This zone is 87/100 risk because: 42% past accidents, 28% no streetlights, 18% rain."

---

## 🔄 How to Train the Model

```bash
cd ml
pip install -r requirements.txt

# Place your Kaggle CSV in data/raw/accidents.csv
python models/train.py   # Trains model, saves to models/saved/xgb_model.pkl
```

## 🚀 Run the ML Service

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
# Runs on http://localhost:8000
# Interactive docs at http://localhost:8000/docs
```

---

## 🧪 Quick Test

```bash
python tests/test_predict.py
# Should print: risk_score=87.4, risk_label=Critical
```

---

## 📊 DBSCAN Clustering Logic

DBSCAN automatically finds accident clusters without needing to specify the number of zones. Parameters for hackathon demo:
- `eps = 0.3km` — accidents within 300m are in the same zone
- `min_samples = 5` — at least 5 accidents to form a zone

This means the system will discover blackspots from raw data automatically — no manual zone drawing needed.
