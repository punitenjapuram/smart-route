# 🚦 RoadSafe AI — Frontend (React + Mapbox)

## GitHub Copilot Prompt
> Copy this into Copilot Chat to scaffold the entire frontend:

```
You are building the frontend of an AI-based Road Accident Blackspot Prediction System using React.js, Tailwind CSS, Mapbox GL JS, and React Router DOM.

The app has TWO portals:
1. USER PORTAL (/) — Public heatmap, route risk checker, "Close Call" report form
2. ADMIN PORTAL (/admin) — Government dashboard, report management, analytics charts

Tech Stack:
- React.js (Vite)
- Tailwind CSS
- react-map-gl (Mapbox GL JS wrapper)
- React Router DOM v6
- Axios (API calls to Node.js backend at http://localhost:5000)
- Recharts (bar/line charts for analytics)
- React Hot Toast (notifications)
- Supabase JS Client (for auth)

Requirements:
1. Pages: Home.jsx, UserMap.jsx, ReportForm.jsx, AdminDashboard.jsx, AdminReports.jsx, AdminAnalytics.jsx, Login.jsx
2. Components: Navbar.jsx, HeatmapLayer.jsx, RiskScoreCard.jsx, ReportModal.jsx, AlertBanner.jsx, StatusBadge.jsx, ChartPanel.jsx, FilterSidebar.jsx
3. The heatmap should merge two data sources — historical accidents (weight 1.0) and user close-call reports (weight 0.3) — and display them as a color-coded Mapbox heatmap layer
4. Clicking a red hotspot zone opens a ZoneDetailModal showing: risk score (0-100), top 3 risk factors from ML API, and preventive suggestions
5. User can click anywhere on map to open ReportForm and submit a Close Call with: issueType (Near Miss / Pothole / Poor Lighting / Blind Turn), description, and auto-captured lat/lng
6. Admin can see all reports in a table and change status: Pending → Under Review → Resolved
7. When admin marks a report "Resolved", the marker on user map turns green
8. FilterSidebar lets user filter heatmap by: time of day (slider), weather condition (dropdown), severity level
9. AlertBanner shows at top when ML API returns a zone with risk_score > 75

Generate all files with full code. Use functional components with hooks. Keep Tailwind styling dark-themed (slate-900 background).
```

---

## 📁 File Structure

```
client/
├── public/
│   └── index.html
│
├── src/
│   ├── main.jsx                      # Entry point
│   ├── App.jsx                       # Routes setup
│   ├── index.css                     # Tailwind base
│   │
│   ├── pages/
│   │   ├── Home.jsx                  # Landing page with hero + map preview
│   │   ├── UserMap.jsx               # Main public heatmap page
│   │   ├── ReportForm.jsx            # Standalone report submission page
│   │   ├── Login.jsx                 # Supabase auth login (shared for both portals)
│   │   ├── AdminDashboard.jsx        # Admin home — stats cards + map overview
│   │   ├── AdminReports.jsx          # Table of all user-submitted close calls
│   │   └── AdminAnalytics.jsx        # Charts — trends, categories, zones
│   │
│   ├── components/
│   │   ├── Navbar.jsx                # Top nav — switches between User / Admin view
│   │   ├── HeatmapLayer.jsx          # Mapbox heatmap layer component
│   │   ├── RiskScoreCard.jsx         # Displays zone risk score 0-100 with color
│   │   ├── ReportModal.jsx           # Popup form when user clicks map to report
│   │   ├── ZoneDetailModal.jsx       # Popup when user clicks a red zone
│   │   ├── AlertBanner.jsx           # Top banner for high-risk zone alerts
│   │   ├── StatusBadge.jsx           # Pending / Under Review / Resolved badge
│   │   ├── ChartPanel.jsx            # Recharts bar/line chart wrapper
│   │   ├── FilterSidebar.jsx         # Time, weather, severity filters
│   │   └── ProtectedRoute.jsx        # Blocks /admin if not authenticated
│   │
│   ├── hooks/
│   │   ├── useMapData.js             # Fetches merged heatmap data from backend
│   │   ├── useRiskScore.js           # Calls ML API for zone risk prediction
│   │   └── useAuth.js                # Supabase session management
│   │
│   ├── api/
│   │   └── axiosClient.js            # Axios instance with base URL + interceptors
│   │
│   ├── store/
│   │   └── mapStore.js               # Zustand — selected zone, filters, alerts state
│   │
│   └── utils/
│       ├── riskColor.js              # Maps risk score 0-100 to color (green→red)
│       └── formatDate.js             # Date formatting helpers
│
├── .env                              # VITE_MAPBOX_TOKEN, VITE_SUPABASE_URL, etc.
├── vite.config.js
├── tailwind.config.js
└── package.json
```

---

## ⚙️ Environment Variables (`.env`)

```env
VITE_MAPBOX_TOKEN=your_mapbox_public_token
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_BACKEND_URL=http://localhost:5000
VITE_ML_API_URL=http://localhost:8000
```

---

## 📦 Dependencies

```json
{
  "dependencies": {
    "react": "^18.x",
    "react-dom": "^18.x",
    "react-router-dom": "^6.x",
    "react-map-gl": "^7.x",
    "mapbox-gl": "^3.x",
    "axios": "^1.x",
    "recharts": "^2.x",
    "zustand": "^4.x",
    "react-hot-toast": "^2.x",
    "@supabase/supabase-js": "^2.x"
  },
  "devDependencies": {
    "vite": "^5.x",
    "tailwindcss": "^3.x",
    "autoprefixer": "^10.x"
  }
}
```

---

## 🗺️ Page Flow

```
/ (Home)
  └── "View Live Map" → /map

/map (UserMap)
  ├── Heatmap (accidents + close calls merged)
  ├── FilterSidebar (time / weather / severity)
  ├── Click red zone → ZoneDetailModal (risk score + suggestions)
  ├── Click any road → ReportModal (submit close call)
  └── AlertBanner (if risk > 75)

/login
  └── Supabase login → redirects to /admin

/admin (AdminDashboard) [Protected]
  ├── Stats cards (total accidents, open reports, resolved, high-risk zones)
  └── Mini heatmap overview

/admin/reports [Protected]
  └── Table: all close calls, filter by status, update status buttons

/admin/analytics [Protected]
  └── Charts: accidents by month, by category, by zone
```

---

## 🔌 Key API Calls

| Action | Method | Endpoint |
|---|---|---|
| Get heatmap data | GET | `/api/map-data` |
| Submit close call | POST | `/api/reports` |
| Get all reports (admin) | GET | `/api/reports` |
| Update report status | PATCH | `/api/reports/:id` |
| Get risk score for zone | POST | `ML_API/predict` |
| Get analytics data | GET | `/api/analytics` |

---

## 🚀 Setup & Run

```bash
cd client
npm install
cp .env.example .env   # Fill in your tokens
npm run dev            # Runs on http://localhost:5173
```

---

## 🎨 UI Theme

Dark slate background (`slate-900`), accent colors: red (`#EF4444`) for high risk, yellow (`#F59E0B`) for medium, green (`#22C55E`) for safe/resolved. Mapbox dark style: `mapbox://styles/mapbox/dark-v11`.
