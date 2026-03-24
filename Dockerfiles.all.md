# ─────────────────────────────────────────────────
#  Orchestrator Dockerfile (Python/FastAPI)
# ─────────────────────────────────────────────────
FROM python:3.11-slim AS orchestrator

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src ./src
EXPOSE 8000
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]

# ─────────────────────────────────────────────────
# requirements.txt for orchestrator
# fastapi==0.109.0
# uvicorn[standard]==0.27.0
# httpx==0.26.0
# redis[hiredis]==5.0.1
# pydantic==2.5.3
# pydantic-settings==2.1.0
# asyncpg==0.29.0


# ─────────────────────────────────────────────────
#  Audio Agent Dockerfile
# ─────────────────────────────────────────────────
FROM python:3.11-slim AS audio-agent

WORKDIR /app

# FFmpeg is essential
RUN apt-get update && \
    apt-get install -y --no-install-recommends ffmpeg curl && \
    rm -rf /var/lib/apt/lists/*

COPY agents/audio/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY agents/audio/src ./src
EXPOSE 8001
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8001"]

# ─────────────────────────────────────────────────
# agents/audio/requirements.txt
# fastapi==0.109.0
# uvicorn[standard]==0.27.0
# redis[hiredis]==5.0.1
# minio==7.2.3
# faster-whisper==0.10.0
# pydantic==2.5.3
# pydantic-settings==2.1.0


# ─────────────────────────────────────────────────
#  Scene Agent Dockerfile
# ─────────────────────────────────────────────────
FROM python:3.11-slim AS scene-agent

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*

COPY agents/scene/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY agents/scene/src ./src
EXPOSE 8002
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8002"]

# ─────────────────────────────────────────────────
# agents/scene/requirements.txt
# fastapi, uvicorn, redis, minio, scenedetect[opencv-headless]
# pydantic, pydantic-settings


# ─────────────────────────────────────────────────
#  Video Engine Dockerfile (FFmpeg + Python)
# ─────────────────────────────────────────────────
FROM python:3.11-slim AS video-engine

WORKDIR /app
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    ffmpeg \
    libavcodec-extra \
    && rm -rf /var/lib/apt/lists/*

COPY video-engine/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY video-engine/src ./src
EXPOSE 8010
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8010", "--workers", "1"]


# ─────────────────────────────────────────────────
#  Frontend Dockerfile (Next.js)
# ─────────────────────────────────────────────────
FROM node:20-alpine AS frontend-base
WORKDIR /app

FROM frontend-base AS frontend-deps
COPY frontend/package*.json ./
RUN npm ci

FROM frontend-deps AS frontend-build
COPY frontend/ .
RUN npm run build

FROM frontend-base AS development
COPY --from=frontend-deps /app/node_modules ./node_modules
COPY frontend/ .
EXPOSE 3000
CMD ["npm", "run", "dev"]

FROM frontend-base AS production
ENV NODE_ENV=production
COPY --from=frontend-build /app/.next/standalone ./
COPY --from=frontend-build /app/.next/static ./.next/static
COPY --from=frontend-build /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
