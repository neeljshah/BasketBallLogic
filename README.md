# 🏀 Project CourtVision: The Autonomous NBA Intelligence Engine
> **A fully automated AI-driven ecosystem transforming raw tracking data and game footage into proprietary, predictive basketball metrics.**

![Python](https://img.shields.io/badge/Language-Python_3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Computer Vision](https://img.shields.io/badge/AI-Computer_Vision-red?style=for-the-badge&logo=opencv)
![LLM](https://img.shields.io/badge/NLP-GenAI_/_RAG-00A67E?style=for-the-badge&logo=openai)
![Status](https://img.shields.io/badge/Status-Work_In_Progress-orange?style=for-the-badge)

---

## 🏗️ Project Vision
Most NBA analytics are **descriptive** (what happened). CourtVision is built to be **predictive** (what will happen). This system is a self-correcting intelligence engine that pulls raw data, watches game footage via Computer Vision, and engineers proprietary metrics like **Fatigue-Adjusted Performance** and **Real Shot Quality**.

The end goal: A fully autonomous system that rivals million-dollar NBA front-office tools, updating overnight to provide a complete analytical picture every morning.

---

## 🛠️ The System Architecture (The "Triple-Threat" AI)

### 1. The Pattern Finder (Predictive ML) 🧠
*   **Goal:** Train models on high-volume historical and tracking data to predict game outcomes and point-spread movements.
*   **Status:** `[||||------] 40% Complete`
*   **Tech:** XGBoost, LSTMs for time-series momentum, and Bayesian Optimization.

### 2. The Digital Eye (Computer Vision) 👁️
*   **Goal:** Extract player positioning, velocity, and spacing metrics directly from broadcast footage where raw tracking data is unavailable.
*   **Status:** `[|||-------] 30% Complete`
*   **Tech:** OpenCV, MediaPipe for pose estimation, and YOLOv8 for object detection.

### 3. The Analyst Voice (Generative AI Layer) 💬
*   **Goal:** A natural language interface (RAG) that allows users to query the database in plain English (e.g., *"Show me Curry's efficiency drop-off in the 4th quarter when guarded by a 6'5" wing"*).
*   **Status:** `[|||||-----] 50% Complete`
*   **Tech:** LangChain, OpenAI GPT-4o, Vector Databases (ChromaDB).

---

## 📊 Proprietary Metrics Under Construction
We aren't just using Box Scores. We are engineering the "Secret Sauce":
*   **Real Shot Quality (RSQ):** Modeling expected value based on defender proximity, shooter fatigue, and spatial history.
*   **True Defensive Impact (TDI):** Measuring the "Gravity" a defender exerts on offensive flow, even without recording a stat.
*   **Fatigue-Adjusted Performance (FAP):** Quantifying the decay of shooting mechanics based on distance traveled and speed-burst frequency.
*   **Momentum Response:** A volatility index measuring a team's statistical resilience during opposing scoring runs.

---

## 🚀 6-Week Development Roadmap

- [x] **Week 1-2: Data Ingestion Engine** (Automated NBA API scraping & SQL pipeline setup).
- [ ] **Week 3: Feature Engineering** (Developing the first 3 proprietary formulas).
- [ ] **Week 4: The CV Layer** (Refining player detection and spatial mapping from footage).
- [ ] **Week 5: The Predictive Engine** (Training initial models on 5 seasons of tracking data).
- [ ] **Week 6: The AI Agent & UI** (Integrating the NLP layer and automated dashboard generation).

---

## 🛠️ Tech Stack
*   **Backend:** Python (FastAPI), PostgreSQL (BigQuery for scaling).
*   **Machine Learning:** Scikit-Learn, PyTorch, XGBoost.
*   **Computer Vision:** OpenCV, Ultralytics (YOLO).
*   **AI Orchestration:** LangChain, OpenAI API.
*   **Automation:** GitHub Actions / Airflow for overnight data refreshes.

---

## 📈 Executive Dashboard Goals
Every morning, Project CourtVision generates:
1.  **Automated Pre-Game Breakdowns:** Matchup advantages and "Alpha" bets.
2.  **Trend Line Analysis:** Identifying which players are "over-performing" their underlying metrics.
3.  **Radar Charts:** Comparative archetype mapping (e.g., How "Player X" is evolving into "Player Y").

---

## 📂 Repository Structure
```text
├── Ingestion/
│   └── nba_api_crawler.py      # Automated daily data pull
├── Engineering/
│   └── metrics_factory.py      # Proprietary formula logic
├── Computer_Vision/
│   └── player_tracker.py       # YOLOv8 implementation
├── Intelligence/
│   ├── predictor_model.py      # XGBoost game predictor
│   └── chat_agent.py           # LangChain RAG assistant
└── Dashboards/                 # Auto-generated visualization templates
