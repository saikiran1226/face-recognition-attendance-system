# Face Recognition Attendance System

A real-time attendance system that recognizes people from a live webcam feed and logs their check-ins automatically. It is built with **Streamlit**, **InsightFace** and **Redis**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.31-red)
![InsightFace](https://img.shields.io/badge/InsightFace-0.7.3-green)
![Redis](https://img.shields.io/badge/Redis-Cloud-darkred)

---

## Project Overview

Taking attendance by hand is slow and easy to fake. This app replaces it with face recognition:

1. **Register**: a person stands in front of the webcam. The app captures several samples of their face, turns each one into a 512-number face signature (an *embedding*), and stores the average signature in Redis under their name and role.
2. **Recognize**: during live monitoring, every face detected in the video is compared against the registered signatures using **cosine similarity**. A match above the threshold is labelled with the person's name. Anything else is marked *Unknown*.
3. **Report**: recognized people are logged to Redis with a timestamp every 10 seconds. The report page turns these logs into a daily **in-time, out-time and duration** table.

## Key Features

- 🎥 **Real-time recognition** in the browser through WebRTC (`streamlit-webrtc`)
- 📝 **Self-service registration** that captures several face samples and averages them into one stored signature
- ⚡ **Fast matching** with cosine similarity on 512-dimensional InsightFace embeddings
- 🟩🟥 **Visual feedback**: green boxes for known people, red for unknown
- ☁️ **Redis-backed storage** of signatures and attendance logs (works with Redis Cloud or a local Redis)
- 📊 **Attendance reports** with daily in/out times and time spent on site
- 🔐 **No credentials in code**: connection settings come from environment variables

## Tech Stack

| Layer | Technology |
|---|---|
| UI / web app | Streamlit (multi-page), streamlit-webrtc, PyAV |
| Face detection & embeddings | InsightFace `buffalo_sc` (SCRFD detector + MobileFaceNet), ONNX Runtime |
| Matching | scikit-learn (cosine similarity), NumPy, pandas |
| Image processing | OpenCV |
| Storage | Redis (hash for face signatures, list for logs) |

## How It Works

```
Webcam (WebRTC) ──► InsightFace detector ──► 512-d embedding
                                                  │
                         Redis  academy:register ─┤ cosine similarity (thresh 0.5)
                                                  ▼
                                         Name / Role or "Unknown"
                                                  │ every 10 s
                                                  ▼
                         Redis  attendance:logs ──► Report page (in/out/duration)
```

## Project Structure

```
.
├── Home.py                         # Landing page: loads models and connects to Redis
├── face_rec.py                     # Core logic: Redis client, InsightFace, matching, logging, registration
├── pages/
│   ├── 1_Real_Time_Prediction.py   # Live webcam recognition and attendance logging
│   ├── 2_Registration_Form.py      # Register a new person (name, role, face samples)
│   └── 3_Report.py                 # Registered people, raw logs and attendance report
├── requirements.txt
├── main.sh                         # Convenience launcher
├── .env.example                    # Template for Redis connection settings
└── .gitignore
```

## Local Setup & Run

**Prerequisites:** Python 3.10+, a webcam, and a Redis instance (a free [Redis Cloud](https://redis.io/cloud/) database or a local Redis).

```bash
# 1. Clone
git clone https://github.com/<your-username>/face-recognition-attendance-system.git
cd face-recognition-attendance-system

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure Redis
cp .env.example .env            # Windows: copy .env.example .env
# then edit .env with your REDIS_HOST, REDIS_PORT and REDIS_PASSWORD

# 5. Run
streamlit run Home.py
```

On first launch, InsightFace downloads the `buffalo_sc` model into `insightface_model/models/` automatically.

> **Note:** browsers only allow webcam access on `localhost` or over HTTPS.

## Screenshots / Demo

| Home | Registration | Real-Time Recognition | Report |
|---|---|---|---|
| _screenshot coming soon_ | _screenshot coming soon_ | _screenshot coming soon_ | _screenshot coming soon_ |

<!-- Add images to a docs/ folder and reference them, e.g. ![Registration](docs/registration.png) -->

## Future Improvements

- Anti-spoofing (liveness detection) to reject photos held up to the camera
- Configurable similarity threshold and logging interval from the UI
- Export reports to CSV or Excel
- Docker image for one-command deployment

## Author

Built as a university final project.
