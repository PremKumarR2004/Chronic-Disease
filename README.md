# ChronicCare XAI — Recommendation System For Chronic Disease Management Using Explainable AI (XAI) & PostgreSQL

A full-stack clinical AI platform designed for personalized chronic disease prediction, explainable AI (SHAP + LIME) diagnostics, and AI-driven clinical care plans with PostgreSQL relational persistence.

---

## 🏗️ Architecture & Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React.js (Vite) + Lucide Icons + CSS | Patient, Doctor & Admin Portals |
| **Backend API** | Python 3 + Flask REST API | API routing & orchestration |
| **Relational Database** | **PostgreSQL 16** (via SQLAlchemy & psycopg2) | Users, Patients, Predictions, XAI attributions & Care plans |
| **Containerization** | Docker & Docker Compose | Multi-container PostgreSQL + Flask + React orchestration |
| **Machine Learning** | Scikit-learn + XGBoost | Disease-risk prediction (Random Forest, XGBoost, DT, LR) |
| **Explainable AI (XAI)** | SHAP + LIME | Feature attribution & local decision boundaries |
| **Clinical LLM** | Gemini Pro / OpenAI API | Plain-English patient & doctor translations |
| **Recommendation Engine** | Python Rule-Based & Biomarker Engine | Diet, Exercise, Medication & Lifestyle Rx |

---

## 🗄️ PostgreSQL Database Schema

The database (`chronic_disease_xai`) contains the following relational tables:
1. `users`: Stores login accounts, passwords, and RBAC roles (`admin`, `doctor`, `patient`).
2. `patients`: Stores patient profiles linked to doctor assignments and medical conditions.
3. `health_biomarkers`: Historical biometric records (HbA1c, glucose, BP, BMI, cholesterol, activity).
4. `predictions`: Consensus scores and individual probabilities from 4 ML models.
5. `xai_explanations`: Exact SHAP JSON vectors and LIME local rule attributions.
6. `recommendations`: Actionable care items categorized by Diet, Exercise, Medication, and Sleep.
7. `audit_logs`: Telemetry and HIPAA-compliant access audit records.

---

## 🚀 Running the Project

### Option A: Complete Docker Compose Setup (Recommended)
Launch PostgreSQL, the Flask backend, and the React frontend in one command:
```bash
docker-compose up --build
```
- **React Frontend**: `http://localhost:5173`
- **Flask Backend API**: `http://localhost:5000`
- **PostgreSQL Database**: `localhost:5432`

---

### Option B: Local Setup

#### 1. Start PostgreSQL
Run PostgreSQL locally (or via Docker):
```bash
docker run -d --name chroniccare_postgres -p 5432:5432 -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=chronic_disease_xai postgres:16-alpine
```

#### 2. Run Backend (Flask + SQLAlchemy)
```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
python app.py
```

#### 3. Run Frontend (React.js)
```bash
# In the project root (c:\Users\Hp\Pictures\Prem07)
npm install
npm run dev
```
Open **[http://localhost:5173](http://localhost:5173)** in your browser.
