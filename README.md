# CivicAI: AI-Assisted Citizen Grievance System

CivicAI is a full-stack smart-governance web application that turns unstructured citizen grievance submissions—geo-tagged photos, hazard severity, and descriptions—into verified, prioritized, and department-routed municipal work tickets.

---

## Key Features

### 1. Citizen Portal (Mobile Simulator + Live Telemetry)
- **Multi-Modal Submission:** Supports custom photo uploads as well as sample civic issue presets.
- **3-Stage Real ML Pipeline (`POST /classify`):**
  1. **YOLOv8** (`Harisanth/Pothole-Finetuned-YOLOv8`) detects potholes (`confidence >= 0.60`), with Gemini cross-verification to prevent misclassifying open manholes, drains, or sewage.
  2. **CLIP** (`openai/clip-vit-base-patch32`) runs zero-shot matching across **15 urban grievance categories** plus a non-grievance prompt (`confidence >= 0.60`).
  3. **Gemini Flash** (`gemini-3.1-flash-lite`) acts as the fallback classifier and spam filter, rejecting non-civic images with an explanation.
- **Geolocation & Reverse Geocoding:** Uses browser GPS (`navigator.geolocation`), OpenStreetMap Nominatim reverse geocoding, or custom pins dropped directly on the Admin map.
- **Graceful Fallback:** If the local ML server is offline or unreachable, the frontend falls back to keyword-based simulated classification so reporting still works.
- **Real-Time Telemetry Stream:** Displays live step-by-step ingestion, inference, scoring, routing, and persistence logs.

### 2. Tickets (Admin Command Center)
- **Live Grievance Map:** Interactive Leaflet.js dark-mode map (`CartoDB Dark Matter`) with color-coded markers (Red = Critical `>80`, Orange = Medium `>50`, Blue = Low, Green = Resolved).
- **Analytics Dashboard:** Chart.js visualizations for department distribution and priority bands.
- **Filterable Work Queue:** Filter tickets by priority or department and inspect full details.

### 3. AI Sandbox (Model Validation & Stress Testing)
- **Environmental Controllers:** Simulates how weather/lighting (`Clear Day`, `Heavy Rain`, `Night Setting`, `Dense Fog`), camera quality (`Blurry/Occluded`, `480p`, `HD 1080p`), and occlusion affect confidence, pipeline latency, and urgency modifiers.
- **Confusion Matrix:** Displays benchmark evaluation metrics across core categories (`N = 1,200` samples, `94.6%` overall accuracy).

### 4. System Design & Academic Foundations
- Visualizes the 4-phase architecture (**Ingestion → Classification & NLP → Prioritization Engine → Routing & Dispatch**) alongside foundational references (*Learning OpenCV 4*, *Designing Data-Intensive Applications*, *Elements of Adaptive Testing*, *Multimedia Learning*).

### 5. Admin Portal
- Dedicated resolution workspace to **Inspect** uploaded evidence, **Dispatch Service Team**, or **Mark as Resolved**, syncing status changes in real time with **Supabase** (`tickets` table + `grievance-images` storage bucket).

---

## Urgency Scoring & Auto-Routing

Urgency is computed on a `15–98` scale:

```text
Urgency = clamp(Base + (S_user * 8) + E_modifier + NLP_boost, 15, 98)
```

- **`Base`:** Category-specific risk score (e.g., Open Manhole = `85`, Sewage Overflow = `80`, Waterlogging = `70`, Fallen Tree = `65`, Water Leakage / Encroachment = `60`, Blocked Drain = `55`, Pothole / Illegal Dumping = `50`, Stray Animal = `45`, Streetlight = `40`, Road Crack / Garbage Bin = `35`, Trash Pile / Damaged Footpath = `30`).
- **`S_user`:** Citizen hazard severity slider (`1` to `5`).
- **`E_modifier`:** Environmental boost from Sandbox conditions (`+12` Heavy Rain for water/road hazards, `+16` Night Setting for visibility/road hazards, `+10` Dense Fog).
- **`NLP_boost`:** `+8` when high-priority safety keywords (`danger`, `accident`, `hospital`, `school`, `risk`) appear in the citizen description.

Validated tickets are routed automatically to one of 7 municipal authorities:
`Department of Public Works` · `Sanitation Board` · `Water Supply & Sewage Board` · `Electricity Board` · `Forestry Department` · `Animal Control Board` · `Traffic Management / Police`

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), Leaflet.js, Chart.js, Supabase JS v2
- **Web Server (`port 3000`):** Node.js, Express.js
- **ML Classification Server (`port 8000`):** Python, FastAPI, Uvicorn, PyTorch, Ultralytics YOLOv8, Hugging Face Transformers (CLIP), Google GenAI SDK
- **Database & Storage:** Supabase (PostgreSQL + Storage + Realtime)

---

## Local Setup & Run

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [Python 3.10–3.12](https://www.python.org/)
- A Gemini API key for fallback validation

### 1. Start the Web Frontend (`http://localhost:3000`)
```bash
cd backend
npm install
npm run dev
```

### 2. Start the ML Classification Server (`http://localhost:8000`)
```bash
cd backend
python -m venv .venv

# Windows:
.\.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

Create `backend/.env`:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Run FastAPI:
```bash
python -m uvicorn classify_server:app --host 0.0.0.0 --port 8000
```

Verify the ML backend at `http://localhost:8000/health`, then open `http://localhost:3000` in your browser.
