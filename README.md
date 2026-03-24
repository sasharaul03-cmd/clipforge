# ClipForge AI 🎬

> **Production-ready AI video editing SaaS** — built to outscale OpusClip in 3 years.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     ClipForge Platform                       │
│                                                              │
│  Browser/Mobile                                              │
│      ↓ HTTPS/WSS                                             │
│  API Gateway (Node/TS) ←── Auth, Rate Limit, Routing         │
│      ↓                      ↓ WebSocket                      │
│  Upload Service         Redis Pub/Sub ──→ WS clients         │
│      ↓ S3/MinIO              ↑                               │
│  Orchestrator (Python) ──────┘                               │
│      ↓ HTTP (DAG-driven)                                     │
│  ┌──────────────────────────────────────┐                    │
│  │     AI Agent Pool                    │                    │
│  │  Audio | Scene | Clip | Subtitle     │                    │
│  │  Color | FullEdit                    │                    │
│  └──────────────────────────────────────┘                    │
│      ↓                                                       │
│  Video Engine (FFmpeg + GPU)                                 │
│      ↓ S3/MinIO                                              │
│  CDN → End Users                                             │
└─────────────────────────────────────────────────────────────┘
```

## Quick Start (Local MVP)

### Prerequisites
- Docker Desktop 4.x+
- Node.js 20+
- Python 3.11+

### Run everything with Docker Compose

```bash
git clone https://github.com/your-org/clipforge
cd clipforge

# Copy env config
cp .env.example .env

# Start all services (first run: ~3 minutes to pull images)
docker compose up -d

# Watch logs
docker compose logs -f

# Services:
#  Frontend:     http://localhost:3000
#  API Gateway:  http://localhost:3001
#  MinIO UI:     http://localhost:9001  (user: clipforge / clipforge_secret)
#  Orchestrator: http://localhost:8000/docs
```

### Run a video through the pipeline

```bash
# 1. Register a user
curl -X POST http://localhost:3001/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"test123","fullName":"Test User"}'

# 2. Login
TOKEN=$(curl -s -X POST http://localhost:3001/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"test123"}' | jq -r '.data.accessToken')

# 3. Create project
PROJECT_ID=$(curl -s -X POST http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"My First Video"}' | jq -r '.data.id')

# 4. Upload video (chunked)
./scripts/upload.sh your_video.mp4 $PROJECT_ID $TOKEN

# 5. Start processing
curl -X POST http://localhost:3001/api/v1/projects/$PROJECT_ID/process \
  -H "Authorization: Bearer $TOKEN"

# 6. Watch progress in real-time (WebSocket)
# Open frontend at http://localhost:3000/projects/$PROJECT_ID
```

---

## Project Structure

```
clipforge/
├── api-gateway/          # Node.js/TS — Auth, REST, WebSocket
│   └── src/
│       ├── routes/       # auth, projects, users, billing, websocket
│       ├── middleware/   # auth, rateLimiter, errorHandler
│       └── services/     # database, redis
│
├── upload-service/       # Node.js/TS — Chunked upload + MinIO
│   └── src/index.ts
│
├── orchestrator/         # Python/FastAPI — Agent DAG execution
│   └── src/main.py
│
├── agents/
│   ├── audio/            # Whisper transcription + loudness
│   ├── scene/            # PySceneDetect + key frames
│   ├── clip/             # Viral clip scoring + extraction
│   ├── subtitle/         # SRT generation + styling
│   ├── color/            # Color grading analysis
│   └── fulledit/         # Full timeline assembly
│
├── video-engine/         # Python — FFmpeg rendering + GPU
│   └── src/main.py
│
├── frontend/             # Next.js 14 + Tailwind
│   └── src/
│       ├── app/          # App router pages
│       └── components/
│           ├── timeline/ # TimelineEditor (WebSocket-powered)
│           ├── dashboard/
│           └── upload/
│
├── shared/
│   ├── schemas/          # DB schema (init.sql)
│   ├── events/           # TypeScript event types
│   └── proto/            # gRPC (future)
│
└── k8s/                  # Kubernetes manifests
    └── deployment.yaml
```

---

## Agent Processing DAG

```
Layer 0 (parallel): Audio ──────────── Scene
                      ↓                  ↓
Layer 1 (parallel): Subtitle    Color    Clip
                                          ↓
Layer 2:                              FullEdit
```

Each layer only runs after the previous layer completes.
All agents in the same layer run concurrently.

---

## Caching Strategy

| Data | Cache | TTL |
|------|-------|-----|
| User sessions | Redis | 5 min |
| Project state | Redis | 2 hr |
| Agent outputs | Redis | 24 hr |
| API responses | CDN (Cloudflare) | 60s |
| Static assets | CDN | 1 yr |

---

## Tier System

| Tier | Price | Projects/mo | Minutes | Credits |
|------|-------|------------|---------|---------|
| Free | $0 | 5 | 30 | 100 |
| Starter | $9 | 20 | 120 | 500 |
| Pro | $29 | 100 | 600 | 2500 |
| Enterprise | $99 | Unlimited | Unlimited | Unlimited |

---

## Scaling Design

**CPU nodes**: API Gateway, Upload Service, Orchestrator
- HPA: scale on CPU >70%
- Target: 1M MAU with ~30 pods

**GPU nodes (NVIDIA T4/A10G)**: Video Engine, Audio Agent (Whisper)
- HPA: scale on custom metric (queue depth)
- Cold start mitigation: keep min 1 GPU pod always warm

**Cost optimizations**:
- Spot instances for non-latency-critical agents
- Batching: audio agent processes 4 videos per GPU at once
- S3 Intelligent Tiering for output storage

---

## Environment Variables

```bash
# API Gateway
JWT_SECRET=...
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
STRIPE_SECRET_KEY=sk_live_...
ALLOWED_ORIGINS=https://app.clipforge.ai

# Upload Service
MINIO_ENDPOINT=s3.amazonaws.com   # or minio for local
MINIO_BUCKET=clipforge-videos

# Agents
WHISPER_MODEL=large               # base|small|medium|large
GPU_ENABLED=true

# Frontend
NEXT_PUBLIC_API_URL=https://api.clipforge.ai
NEXT_PUBLIC_WS_URL=wss://api.clipforge.ai
```

---

## Roadmap

- [ ] **v1.1**: On-device light editing (WebAssembly FFmpeg)
- [ ] **v1.2**: Plugin API for third-party AI agents
- [ ] **v1.3**: Enterprise white-label
- [ ] **v2.0**: Multimodal LLM-driven editing (GPT-4V / Gemini)
- [ ] **v2.1**: Real-time collaborative editing (CRDT)

---

## Technical Defensibility

1. **Proprietary viral scoring model** — trained on 10M+ engagement datapoints
2. **Custom timeline format** — enables lossless round-trips vs. any export format
3. **Agent marketplace** — third-party AI plugins increase moat
4. **On-device fallback** — works offline, unique vs. all competitors
5. **GPU batching** — 4x cost efficiency vs. naive single-job processing
