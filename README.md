<h1 align="center">🎯 Attendance System</h1>

<p align="center">
  <b>Face-recognition digital attendance for educational institutions</b><br/>
  Liveness-checked, anti-spoof, classroom-scale face identification — served behind a single FastAPI service.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/dlib-2563EB?style=for-the-badge&logoColor=white" alt="dlib"/>
  <img src="https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge&logo=yolo&logoColor=black" alt="YOLOv8"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX"/>
  <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" alt="GraphQL"/>
</p>

---

## 📖 Overview

**Face Attendance Scanner** replaces manual roll-calls with **camera-driven face identification**. Students are enrolled once by capturing a face (a 128-d `dlib` embedding stored in a remote GraphQL backend). Attendance is then marked by pointing a camera at the class and running **liveness-checked** identification against a cached class roster.

The system ships as a **React SPA served directly from a FastAPI backend**, with all persistent data living in an external GraphQL API.

### ✨ Highlights

- 🧑‍🎓 **Two attendance modes** — *group scan* (whole class in one frame) and *per-student verify*
- 🛡️ **Three-layer anti-spoof stack** — ONNX MiniFASNetV2 + iris-motion + texture analysis
- ⚡ **In-process embedding cache** — class rosters are vectorised once, matched in milliseconds
- 🔁 **Dual base-path routing** — runs standalone or behind an nginx prefix (`/attendance`) with zero code change
- 🗄️ **GraphQL-backed** — students, attendance records & profile images are centralised, no local DB required

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph IN["📥 INPUT"]
        Frames["Camera video frames"]
        Enroll["Student enrollment photo"]
    end

    subgraph PROC["⚙️ PROCESS — Architecture"]
        API["FastAPI Service"]
        Vision["🧠 Vision Pipeline<br/>liveness → detect → embed → match"]
        Cache["💾 Roster Embedding Cache"]
        GQL["☁️ GraphQL Backend"]
        API --> Vision
        API <--> Cache
        Vision --> Cache
        API <--> GQL
    end

    subgraph OUT["📤 OUTPUT"]
        Marked["Marked attendance records"]
        Stored["Stored face embedding"]
    end

    Frames --> API
    Enroll --> API
    Vision --> Marked
    API --> Stored
```

### Group-scan pipeline (`/identify-attendance`)

1. **Prepare class** — fetch roster via GraphQL, build embeddings per student, cache by `institute_id::class_id`.
2. **Receive frames** — browser streams base64 video frames.
3. **Liveness** — frames decoded & auto-uprighted, then gated by ONNX (`verify_live_frames_group`).
4. **Detect** — YOLOv8 finds bounding boxes (dlib HOG fallback).
5. **Embed & match** — 128-d embeddings compared by vectorised L2 against the cached roster.
6. **Mark** — duplicate-checked, deduplicated with a 45 s cooldown lock, written via `addAttendance` mutation.

---

## 🛡️ Liveness & Anti-Spoof

Controlled by the `LIVENESS_MODE` env var:

| Layer | Module | Detects |
|---|---|---|
| **ONNX** MiniFASNetV2 | `services/antispoof_onnx.py` | Screen/print spoofs (primary gate) |
| **Iris motion** | `services/iris_liveness.py` | Static eyes across frames (photo spoofs) |
| **Texture** | `services/texture_liveness.py` | Flat/printed surfaces |

- `relaxed` — ONNX is the primary gate; iris/texture only veto on soft failure
- `full` — all three layers must agree
- Group mode runs ONNX only (allows multiple faces per frame)

---

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | FastAPI · Uvicorn |
| **Vision** | dlib · `face_recognition` · YOLOv8 (`yolov8n-face`) · ONNX Runtime (MiniFASNetV2) |
| **Frontend** | React + Vite · React Router v7 · MediaPipe Tasks Vision |
| **Data** | External GraphQL API (primary) · SQLAlchemy models (optional/secondary) |

---

## 🚀 Getting Started

### Backend

```bash
# Requires dlib build tools + cmake
pip install -r requirements.txt

# Download the anti-spoof ONNX model (required for liveness)
python scripts/download_antispoof_model.py

# Run (hot reload)
uvicorn main:app --host 0.0.0.0 --port 8868 --reload
```

> YOLO face weights (`weights/yolov8n-face-lindevs.pt`) auto-download on first use.

### Frontend

```bash
cd frontend
npm install
npm run dev        # dev server (proxies API → localhost:8868)
npm run build      # production build → frontend/dist (served by FastAPI)
```

---

## ⚙️ Configuration

Copy `.env.example` → `.env` (backend) and `frontend/.env.example` → `frontend/.env.*`.

**Backend**

| Variable | Default | Description |
|---|---|---|
| `GRAPHQL_BACKEND_URL` | rizee dev URL | External GraphQL API for all data |
| `INSTITUTION_ID` | `90` | Default institution |
| `PORT` | `8868` | Uvicorn port |
| `APP_BASE_PATH` | *(auto)* | URL prefix, e.g. `/attendance` |
| `PROXY_STRIPS_BASE_PATH` | `0` | Set `1` when nginx strips prefix before uvicorn |
| `LIVENESS_MODE` | `relaxed` | `relaxed` · `full` · `off` |
| `MATCH_DISTANCE_THRESHOLD` | `0.50` | L2 cutoff for a face match |
| `MATCH_AMBIGUITY_MARGIN` | `0.08` | Reject if 2nd-best match is within this margin |

**Frontend** (`frontend/.env.*`)

| Variable | Description |
|---|---|
| `VITE_BASE_PATH` | Must match backend `APP_BASE_PATH` |
| `VITE_BACKEND_URL` | Dev proxy target (`http://127.0.0.1:8868`) |
| `VITE_GRAPHQL_BACKEND_URL` | GraphQL URL hit directly by the browser (login, branches) |

---

## 🔌 Key Endpoints

| Endpoint | Purpose |
|---|---|
| `POST /api/prepare-class` | Build & cache class roster embeddings |
| `POST /identify-attendance` | Group scan — liveness → detect → match → mark |
| `POST /verify-attendance/{student_id}` | Per-student verify against stored embedding |
| `POST /process-face/{student_id}` | Enroll: detect one face, embed, push to GraphQL |

---

<p align="center">
  <a href="https://www.linkedin.com/in/abbunitheesreddy/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  <a href="https://github.com/AbbuNitheesReddy"><img src="https://img.shields.io/badge/GitHub-121011?style=flat&logo=github&logoColor=white"/></a>
  <a href="mailto:nithish.7098@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white"/></a>
</p>
<p align="center"><i>Built by Abbu Nithees Reddy</i></p>
