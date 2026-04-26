# 🎥 Smart NVR

An AI-powered Network Video Recorder that streams RTSP cameras, runs YOLO/CLIP object detection on captured frames, and serves a live dashboard — all containerized and ready to run with a single command.

---

## Architecture Overview

```
Browser (any IP — LAN, Tailscale, localhost)
  │
  └── :80 / :8080   →  Frontend (React + Vite, served by nginx)
                           │
                           ├── /api/*        → Backend (FastAPI, port 8000)
                           ├── /captures/*   → Backend (static frame images)
                           └── /hls/*        → mediamtx (HLS streams)

Cameras (RTSP)
  └── :8554 / :8555  →  mediamtx (cameras push RTSP here)

Backend (internal Docker network only)
  └── mysql:3306     →  MySQL (detections, camera config, events)
  └── mediamtx:9997  →  mediamtx API (backend registers camera paths)
```

> **Key design:** the frontend uses relative URLs and nginx proxies all requests internally. No IP address is baked into the JS bundle — the dashboard works on any network without rebuilding.

| Service    | Image / Build               | Role                                              |
|------------|-----------------------------|---------------------------------------------------|
| `mysql`    | `mysql:8.0`                 | Stores detections, camera records, events         |
| `backend`  | `./backend/Dockerfile`      | FastAPI — AI inference, capture loop, REST API    |
| `frontend` | `./frontend/Dockerfile`     | React SPA built with Vite, served by nginx        |
| `mediamtx` | `bluenviron/mediamtx:1.9.3` | RTSP ingestion → HLS relay for browsers           |

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) ≥ 24
- [Docker Compose](https://docs.docker.com/compose/) ≥ 2.20 (included with Docker Desktop)

---

## Project Structure

```
project-root/
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   ├── captures/          ← auto-created; persisted via volume
│   ├── models/            ← persisted YOLO model files
│   ├── hf_cache/          ← persisted Hugging Face model cache
│   └── yolo_config/       ← persisted Ultralytics settings
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf         ← proxies /api, /captures, /hls to backend/mediamtx
│   └── src/
├── mediamtx.yml           ← mediamtx configuration (no auth required)
├── init.sql               ← auto-runs on first MySQL start
├── docker-compose.yml
└── .env                   ← create this before running (see below)
```

---

## Quick Start

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <project-root>
```

### 2. Create your `.env` file

```dotenv
# ── MySQL ─────────────────────────────────────────────────────────────────────
MYSQL_ROOT_PASSWORD=change_this_password
MYSQL_DATABASE=cctv_ai
MYSQL_USER=nvruser
MYSQL_PASSWORD=change_this_password

# ── Backend ───────────────────────────────────────────────────────────────────
CAPTURE_INTERVAL_SECONDS=5
MODEL_PRESET=clip

# ── Timezone ──────────────────────────────────────────────────────────────────
TZ=Asia/Jakarta
```

> **`HOST_IP` is no longer required.** The frontend uses relative URLs and nginx handles all proxying internally — it works on any IP automatically.

### 3. Build and start

```bash
docker compose build
docker compose up -d
```

### 4. Open the dashboard

```
http://localhost        # from the same machine
http://<your-LAN-IP>    # from other devices on the same network
http://<tailscale-IP>   # from anywhere via Tailscale
```

No rebuild needed when your IP changes.

---

## Service Ports (Default)

| Port   | Service       | Description                                  |
|--------|---------------|----------------------------------------------|
| `80`   | Frontend      | Web dashboard (React SPA via nginx)          |
| `8000` | Backend API   | FastAPI REST endpoints + AI inference        |
| `8554` | mediamtx RTSP | Camera input — push RTSP streams here        |
| `8888` | mediamtx HLS  | HLS stream output (proxied via nginx /hls/)  |
| `9997` | mediamtx API  | Internal — backend registers camera paths    |
| `3306` | MySQL         | Optional: expose for tools like DBeaver      |

---

## Configuration

### `MODEL_PRESET`

| Value  | Description                                              |
|--------|----------------------------------------------------------|
| `clip` | OpenCLIP ViT-L-14 — semantic image search (default)      |

Change by editing `MODEL_PRESET` in `.env` and restarting the backend:

```bash
docker compose restart backend
```

### `CAPTURE_INTERVAL_SECONDS`

How often (in seconds) the backend captures a frame from each camera for AI analysis. Default is `5`. Can also be configured per-camera through the UI.

### `TZ`

Timezone for backend and MySQL. Set to your local timezone (e.g. `Asia/Jakarta` for WIB UTC+7) to ensure timestamps are stored and displayed in local time.

### Adding Cameras

Cameras are managed through the UI. Navigate to **Camera Management** to add RTSP URLs, configure AI features, and start/stop streams.

---

## AI Features

Each camera can independently enable/disable these features via **AI Settings**:

| Feature          | Description                                              |
|-----------------|-----------------------------------------------------------|
| AI Search        | Saves frames + CLIP embeddings for semantic search       |
| Object Counting  | YOLO-based line crossing detection (in/out counting)     |
| Crowd Detection  | People density monitoring with configurable thresholds   |

---

## Persistent Data

| Path (host)              | Container path             | Contents                          |
|--------------------------|----------------------------|-----------------------------------|
| `mysql_data` (volume)    | `/var/lib/mysql`           | All database data                 |
| `./backend/captures`     | `/app/captures`            | Captured JPEG frames              |
| `./backend/models`       | `/app/models`              | YOLO `.pt` model files            |
| `./backend/hf_cache`     | `/root/.cache/huggingface` | OpenCLIP model cache              |
| `./backend/yolo_config`  | `/app/yolo_config`         | Ultralytics settings              |

All data survives `docker compose down`. Only `docker compose down -v` deletes volumes.

---

## Useful Commands

```bash
# Start all services
docker compose up -d

# View live logs
docker compose logs -f

# View backend logs only
docker compose logs -f backend

# Restart backend after .env change (no rebuild needed)
docker compose restart backend

# Rebuild after code changes
docker compose build backend
docker compose up -d --force-recreate backend

# Stop (data preserved)
docker compose down

# Full reset — deletes all DB data and volumes ⚠️
docker compose down -v
```

## Troubleshooting

**Backend fails to start / can't reach MySQL**

```bash
docker compose ps
docker compose logs mysql
```

MySQL runs a health check — backend waits until MySQL is ready.

**Cameras not streaming / HLS 404**

Go to Camera Management and click **Start** on each camera. The backend registers the camera path with mediamtx which creates the HLS stream.

**Timestamps showing wrong time (UTC instead of local)**

Add `TZ: Asia/Jakarta` (or your timezone) to both `backend` and `mysql` in `docker-compose.yml`, then restart:
```bash
docker compose up -d --force-recreate backend mysql
```

**YOLO model downloads on every restart**

Ensure `./backend/models` directory exists and the volume mount is in `docker-compose.yml`:
```yaml
volumes:
  - ./backend/models:/app/models
```

**Database schema is missing / `init.sql` didn't run**

`init.sql` only runs when the `mysql_data` volume is empty:
```bash
docker compose down -v   # ⚠️ deletes all DB data
docker compose up -d
```

**Port conflicts**

Edit port mappings in `docker-compose.yml` (left side only — right side is internal):
```yaml
ports:
  - "8080:80"   # access at :8080 instead of :80
```

---

## Tech Stack

| Layer      | Technology                                    |
|------------|-----------------------------------------------|
| Frontend   | React 18, Vite 7, Tailwind CSS 4, nginx 1.27  |
| Backend    | Python 3.12 (3.8 on Jetson), FastAPI, Uvicorn |
| AI Search  | OpenCLIP ViT-L-14 (768-dim embeddings)        |
| Detection  | Ultralytics YOLO8n                            |
| Streaming  | mediamtx 1.9.3 (RTSP → HLS)                   |
| Database   | MySQL 8.0                                     |
| Runtime    | Docker, Docker Compose v2                     |
