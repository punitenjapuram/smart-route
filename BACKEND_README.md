# 🚦 RoadSafe AI — Backend (Node.js + Express + Supabase)

## GitHub Copilot Prompt
> Copy this into Copilot Chat to scaffold the entire backend:

```
You are building the backend of an AI-based Road Accident Blackspot Prediction System using Node.js, Express.js, and Supabase (PostgreSQL).

The backend serves two portals:
1. USER PORTAL — submit close call reports, fetch heatmap data
2. ADMIN PORTAL — manage reports, view analytics, update statuses

Tech Stack:
- Node.js + Express.js
- Supabase JS Client (@supabase/supabase-js) for database
- JWT Auth via Supabase Auth (middleware to protect admin routes)
- csv-parser (for seeding Kaggle data into Supabase)
- axios (to call Python ML API at http://localhost:8000)
- cors, dotenv, helmet, morgan

Supabase Tables:
1. accidents: id, latitude, longitude, severity (1-5), weather, road_type, timestamp
2. reports: id, user_id, latitude, longitude, issue_type (Near Miss/Pothole/Poor Lighting/Blind Turn), description, status (Pending/Under Review/Resolved), created_at
3. zones: id, name, lat_center, lng_center, risk_score, last_updated

API Routes needed:
- GET /api/map-data — returns merged GeoJSON of accidents + reports for heatmap (accidents weight 1.0, reports weight 0.3)
- POST /api/reports — authenticated user submits a close call report
- GET /api/reports — admin only, returns all reports with user info
- PATCH /api/reports/:id — admin only, updates report status
- GET /api/analytics — returns: accidents by month, by issue type, top 5 high-risk zones
- POST /api/seed — seeds Kaggle CSV data into accidents table (admin only)
- GET /api/predict/:zoneId — calls Python ML service and returns risk_score + factors

Middleware:
- authMiddleware.js — verifies Supabase JWT token, attaches user to req
- adminMiddleware.js — checks if user has admin role in Supabase user_metadata
- errorHandler.js — global error handler
- rateLimiter.js — express-rate-limit on /api/reports POST

Generate all files with full working code. Use async/await. Include proper error handling and HTTP status codes.
```

---

## 📁 File Structure

```
server/
│
├── index.js                          # Entry point — Express app setup
│
├── config/
│   └── supabase.js                   # Supabase client initialization
│
├── routes/
│   ├── mapRoutes.js                  # GET /api/map-data
│   ├── reportRoutes.js               # POST/GET/PATCH /api/reports
│   ├── analyticsRoutes.js            # GET /api/analytics
│   ├── predictionRoutes.js           # GET /api/predict/:zoneId
│   └── seedRoutes.js                 # POST /api/seed (CSV → Supabase)
│
├── controllers/
│   ├── mapController.js              # Merges accidents + reports into GeoJSON
│   ├── reportController.js           # CRUD for user close call reports
│   ├── analyticsController.js        # Aggregation queries for charts
│   ├── predictionController.js       # Calls Python ML API, caches result
│   └── seedController.js             # Parses CSV and bulk inserts to Supabase
│
├── middleware/
│   ├── authMiddleware.js             # Verifies Supabase JWT from Authorization header
│   ├── adminMiddleware.js            # Checks user_metadata.role === 'admin'
│   ├── errorHandler.js               # Global error handler (catches all async errors)
│   └── rateLimiter.js                # Rate limit: 10 reports/hour per IP
│
├── services/
│   ├── mlService.js                  # Axios calls to Python FastAPI ML engine
│   └── notificationService.js        # (Optional) Send alerts when risk > 75
│
├── utils/
│   ├── geoJson.js                    # Converts DB rows → GeoJSON FeatureCollection
│   └── weightCalculator.js           # Applies weight to accidents vs reports
│
├── scripts/
│   └── seedData.js                   # Standalone script: node scripts/seedData.js
│
├── data/
│   └── sample_accidents.csv          # Kaggle dataset (filtered to one city)
│
├── .env
├── .env.example
└── package.json
```

---

## 🗄️ Supabase Table Schemas (SQL)

```sql
-- Accidents table (seeded from Kaggle CSV)
CREATE TABLE accidents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  latitude FLOAT NOT NULL,
  longitude FLOAT NOT NULL,
  severity INT CHECK (severity BETWEEN 1 AND 5),
  weather VARCHAR(50),
  road_type VARCHAR(50),
  hour_of_day INT,
  day_of_week INT,
  timestamp TIMESTAMPTZ DEFAULT NOW()
);

-- User close call reports
CREATE TABLE reports (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  latitude FLOAT NOT NULL,
  longitude FLOAT NOT NULL,
  issue_type VARCHAR(50) CHECK (
    issue_type IN ('Near Miss','Pothole','Poor Lighting','Blind Turn','Other')
  ),
  description TEXT,
  status VARCHAR(20) DEFAULT 'Pending' CHECK (
    status IN ('Pending','Under Review','Resolved')
  ),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Predicted risk zones
CREATE TABLE zones (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name VARCHAR(100),
  lat_center FLOAT,
  lng_center FLOAT,
  risk_score FLOAT,
  top_factors JSONB,
  last_updated TIMESTAMPTZ DEFAULT NOW()
);

-- Enable PostGIS for geo queries (optional but powerful)
CREATE EXTENSION IF NOT EXISTS postgis;
```

---

## ⚙️ Environment Variables (`.env`)

```env
PORT=5000
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
ML_API_URL=http://localhost:8000
CLIENT_URL=http://localhost:5173
```

---

## 📦 Dependencies

```json
{
  "dependencies": {
    "express": "^4.x",
    "@supabase/supabase-js": "^2.x",
    "axios": "^1.x",
    "cors": "^2.x",
    "dotenv": "^16.x",
    "helmet": "^7.x",
    "morgan": "^1.x",
    "csv-parser": "^3.x",
    "express-rate-limit": "^7.x"
  }
}
```

---

## 🔌 API Reference

### Public Routes (No Auth)

| Method | Route | Description |
|---|---|---|
| GET | `/api/map-data` | Merged GeoJSON — accidents + reports for heatmap |
| GET | `/api/analytics` | Aggregated stats for charts |

### User Routes (Supabase Auth Required)

| Method | Route | Description |
|---|---|---|
| POST | `/api/reports` | Submit a new close call report |
| GET | `/api/reports/mine` | Get current user's own reports |

### Admin Routes (Admin Role Required)

| Method | Route | Description |
|---|---|---|
| GET | `/api/reports` | All reports with user info |
| PATCH | `/api/reports/:id` | Update report status |
| POST | `/api/seed` | Seed CSV data into accidents table |
| GET | `/api/predict/:zoneId` | Get ML risk prediction for a zone |

---

## 🔄 Map Data Merge Logic (`mapController.js`)

```
1. Fetch all accidents from Supabase
2. Fetch all reports from Supabase (status != Resolved)
3. Convert each to GeoJSON Feature with:
   - accidents: { weight: severity * 1.0 }
   - reports: { weight: 0.3, status, issueType }
4. Return FeatureCollection — frontend feeds this to Mapbox heatmap
```

---

## 🚀 Setup & Run

```bash
cd server
npm install
cp .env.example .env      # Fill in Supabase keys

# Optional: Seed Kaggle data
node scripts/seedData.js

# Start server
npm run dev               # Uses nodemon — runs on http://localhost:5000
```

---

## 🔐 Auth Flow

1. User logs in via Supabase Auth on the frontend
2. Frontend stores JWT token from Supabase session
3. All protected requests include: `Authorization: Bearer <token>`
4. `authMiddleware.js` calls `supabase.auth.getUser(token)` to verify
5. Admin routes additionally check `user.user_metadata.role === 'admin'`
6. To make a user admin: set via Supabase dashboard → Users → Edit metadata
