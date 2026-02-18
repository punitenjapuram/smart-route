# 🚦 RoadSafe AI — Master Project README

> AI-Based Road Accident Blackspot Prediction System | Hackathon Project

---

## 🏗️ System Overview

```
┌─────────────────┐     HTTP      ┌─────────────────┐     Axios     ┌─────────────────┐
│                 │ ◄──────────── │                 │ ─────────────► │                 │
│  React Frontend │               │  Node.js Backend│               │  Python ML API  │
│  (Port 5173)    │ ──────────────►│  (Port 5000)    │ ◄─────────────│  (Port 8000)    │
│                 │               │                 │               │                 │
└─────────────────┘               └────────┬────────┘               └─────────────────┘
                                           │
                                           │ Supabase JS
                                           ▼
                                  ┌─────────────────┐
                                  │    Supabase      │
                                  │  (PostgreSQL)    │
                                  └─────────────────┘
```

---

## 📁 Root Structure

```
roadsafe-ai/
├── client/          → React Frontend     (see FRONTEND_README.md)
├── server/          → Node.js Backend    (see BACKEND_README.md)
├── ml/              → Python ML Engine   (see ML_README.md)
├── FRONTEND_README.md
├── BACKEND_README.md
├── ML_README.md
└── README.md        ← You are here
```

---

## 🚀 Run All Services

```bash
# Terminal 1 — ML Engine
cd ml && uvicorn main:app --port 8000 --reload

# Terminal 2 — Backend
cd server && npm run dev

# Terminal 3 — Frontend
cd client && npm run dev
```

Visit: `http://localhost:5173`

---

## 👥 Two Portals

| Feature | User (Public) | Admin (Government) |
|---|---|---|
| Heatmap | ✅ View | ✅ View + Analyze |
| Close Call Report | ✅ Submit | ✅ Review + Update |
| Risk Score | ✅ Per zone | ✅ All zones |
| Analytics Charts | ❌ | ✅ Full dashboard |
| Predictive Alerts | ✅ View | ✅ Configure |
| Seed Data | ❌ | ✅ Upload CSV |

---

## 🔑 Supabase Setup

1. Create project at supabase.com
2. Run the SQL from `BACKEND_README.md` to create tables
3. Enable Email auth in Authentication settings
4. Create an admin user → set `user_metadata: { "role": "admin" }`
5. Copy `URL` and `anon key` to `client/.env`
6. Copy `URL` and `service_role key` to `server/.env`

---

## 📊 Dataset

Use **Kaggle UK Road Safety Data** (free, clean, rich):
- Download: `kaggle datasets download -d tsiaras/uk-road-safety-accidents-and-vehicles`
- Place CSV in `ml/data/raw/accidents.csv` and `server/data/sample_accidents.csv`
- Filter to one city (e.g., London) for a dense, impressive demo map
