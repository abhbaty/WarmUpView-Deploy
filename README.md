# WarmUpView.ai — Setup & Run Guide

## Overview
WarmUpView.ai is an AI-powered mock interview platform that provides real-time
feedback on verbal performance, facial expressions, body language, and technical
coding skills.

---

## Prerequisites

| Requirement       | Version     |
|-------------------|-------------|
| Python            | 3.11.x      |
| pip               | latest      |
| Git               | any         |
| FFmpeg            | latest      |

> **FFmpeg** must be installed and available in your system PATH.
> Download from: https://ffmpeg.org/download.html

---

## Installation

### 1. Clone / Extract the project
```bash
# If using git:
git clone <your-repo-url>
cd WarmUpView
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install backend dependencies
```bash
cd backend
pip install -r requirements.txt
```

---

## Configuration

Copy `.env.example` to `.env` inside the `backend/` folder and fill in your API keys:

```bash
cp .env.example backend/.env
```

Edit `backend/.env`:
```env
# --- Required API Keys ---
GROQ_API_KEY=your_groq_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
DEEPGRAM_API_KEY=your_deepgram_api_key_here
ELEVENLABS_API_KEY=your_elevenlabs_api_key_here
SIMLI_API_KEY=your_simli_api_key_here

# --- JWT Security ---
SECRET_KEY=your_random_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# --- Optional: multiple Gemini keys for failover ---
GEMINI_API_KEY_2=
GEMINI_API_KEY_3=
```

---

## Running the Application

### 1. Start the Backend Server
```bash
cd backend
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at: `http://localhost:8000`

### 2. Serve the Frontend
Open a second terminal and run:
```bash
cd frontend
python -m http.server 5500
```

Then open your browser and navigate to: `http://localhost:5500`

---

## Project Structure

```
WarmUpView/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI entry point
│   │   ├── models.py        # SQLAlchemy ORM models
│   │   ├── database.py      # Async DB engine (SQLite/aiosqlite)
│   │   ├── config.py        # Settings and environment loader
│   │   ├── auth/            # JWT authentication routes
│   │   ├── warmup/          # Warm-up interview module
│   │   ├── real_interview/  # Real interview + coding module
│   │   ├── analysis/        # FER, tone, ATS analysis workers
│   │   ├── services/        # TTS, STT, LLM service wrappers
│   │   └── admin/           # Admin panel routes
│   └── requirements.txt
│
├── frontend/
│   ├── index.html           # Landing page
│   ├── auth/                # Login & signup pages
│   ├── warmup/              # Warm-up interview UI
│   ├── real_interview/      # Real interview + coding UI
│   ├── cv_analysis/         # CV & ATS dashboard
│   ├── css/                 # Global stylesheets
│   └── js/                  # Shared JavaScript modules
│
└── Model/
    ├── exp2b_best.keras      # Production FER model (TensorFlow/Keras)
    └── production_config.json
```

---

## First-Time Database Setup
The database is created automatically on first run. No manual migration is needed.

---

## Technology Stack

| Layer          | Technology                          |
|----------------|-------------------------------------|
| Backend        | FastAPI + Uvicorn (Python 3.11)     |
| Database       | SQLite + SQLAlchemy (async)         |
| ML Model       | TensorFlow / Keras (Custom CNN)     |
| Face Analysis  | MediaPipe                           |
| Audio Analysis | Librosa + Deepgram STT              |
| LLM (fast)     | Groq API (Llama-3.3-70b)           |
| LLM (quality)  | Google Gemini 2.5 Flash             |
| TTS            | ElevenLabs                          |
| Avatar         | Simli API                           |
| Frontend       | Vanilla HTML5 / CSS3 / JavaScript   |

---

## Notes
- The `Model/` directory contains only the production Keras model (`exp2b_best.keras`).
- The ONNX models were used during the experimental research phase only and are not required to run the application.
- Make sure your machine has at least **4 GB of RAM** for stable inference.
