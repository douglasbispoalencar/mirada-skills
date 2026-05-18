---
name: claude-code-presales
description: Use this skill when the agent needs to execute code, run terminal commands, build Docker images, manage files on the VPS, or interact with the Paperclip infrastructure. Triggers include any request involving bash commands, Docker, Python scripts, file creation, git operations, or system administration on the Mirada VPS.
license: MIT
---

This skill gives the agent full access to the Mirada VPS infrastructure via Claude Code. The agent can read and write files, execute bash commands, build Docker images, manage containers, and run Python scripts — all on the production VPS at srv1641673.hstgr.cloud.

---

## 1. Infrastructure Context

**VPS:** srv1641673.hstgr.cloud (Hostinger KVM4, 4 vCPU, 16GB RAM, Ubuntu 24.04)

**Key directories:**
- `/docker/paperclip-wc4w/` — Paperclip stack (main working directory)
- `/docker/paperclip-wc4w/data/` — Paperclip data volume (mapped to /paperclip in container)
- `/docker/paperclip-wc4w/data/plugins/` — Paperclip plugins
- `/root/mirada-ai/` — Mirada platform codebase (mapped to /workspace/mirada-ai in container)
- `/root/presales/` — Presales demo working directory
  - `client_videos/` — videos from clients
  - `youtube_downloads/` — supplementary training videos
  - `datasets/` — Roboflow exports
  - `outputs/` — generated demo videos and decks

**Key files:**
- `/docker/paperclip-wc4w/.env` — environment variables (never commit)
- `/docker/paperclip-wc4w/Dockerfile` — custom image with Hermes + Gemini
- `/docker/paperclip-wc4w/docker-compose.yml` — Paperclip stack
- `/docker/paperclip-wc4w/CLAUDE.md` — project context for Claude Code

---

## 2. Docker Commands

```bash
# Rebuild and restart Paperclip with custom image
cd /docker/paperclip-wc4w
docker compose build
docker compose down && docker compose up -d

# View logs
docker logs paperclip-wc4w-paperclip-1 --tail 50

# Execute command inside container
docker exec paperclip-wc4w-paperclip-1 sh -c "your command"

# Check running containers
docker ps

# Check container version
docker exec paperclip-wc4w-paperclip-1 sh -c \
  "cat /usr/local/lib/node_modules/paperclipai/package.json | grep version | head -1"
```

---

## 3. Paperclip Plugin Installation

```bash
# Step 1 - Download plugin ZIP
curl -L https://github.com/AUTHOR/PLUGIN/releases/download/vX.Y.Z/plugin-X.Y.Z.zip \
  -o /tmp/plugin.zip
unzip /tmp/plugin.zip -d /docker/paperclip-wc4w/data/plugins/

# Step 2 - Get auth token (run inside container)
docker exec paperclip-wc4w-paperclip-1 sh -c \
  "curl -s -X POST http://localhost:3100/api/cli-auth/challenges \
  -H 'Content-Type: application/json' \
  -d '{\"requestedAccess\":\"instance_admin_required\",\"command\":\"plugin install\"}'"

# Step 3 - Approve the approvalUrl in browser, then install
docker exec paperclip-wc4w-paperclip-1 sh -c \
  "curl -s -X POST http://localhost:3100/api/plugins/install \
  -H 'Authorization: Bearer BOARD_API_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{\"packageName\":\"/paperclip/plugins/PLUGIN_DIR\",\"isLocalPath\":true}'"
```

---

## 4. Presales Demo Pipeline

### Download YouTube video
```bash
cd /root/presales/youtube_downloads
yt-dlp "https://youtube.com/watch?v=VIDEO_ID" \
  -f "bestvideo[height<=720]+bestaudio" \
  -o "%(title)s.%(ext)s"
```

### Extract frames from video
```python
import cv2
import os
from pathlib import Path

def extract_frames(video_path, output_dir, fps=2.0):
    Path(output_dir).mkdir(parents=True, exist_ok=True)
    cap = cv2.VideoCapture(video_path)
    video_fps = cap.get(cv2.CAP_PROP_FPS)
    interval = max(1, int(video_fps / fps))
    frame_count = 0
    saved = 0
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        if frame_count % interval == 0:
            cv2.imwrite(f"{output_dir}/frame_{saved:05d}.jpg", frame)
            saved += 1
        frame_count += 1
    cap.release()
    return saved

# Usage
n = extract_frames(
    "/root/presales/client_videos/client_video.mp4",
    "/root/presales/datasets/frames/",
    fps=2.0
)
print(f"Extracted {n} frames")
```

### Upload to Roboflow
```python
from roboflow import Roboflow
import glob

rf = Roboflow(api_key=os.environ["ROBOFLOW_API_KEY"])
project = rf.workspace("mirada-presales").project("demo-project")

frames = glob.glob("/root/presales/datasets/frames/*.jpg")
for frame in frames:
    project.upload(frame)
print(f"Uploaded {len(frames)} frames")
```

### Run detection on client video
```python
from ultralytics import YOLO

model = YOLO("/root/presales/outputs/best.pt")
results = model.predict(
    source="/root/presales/client_videos/client_video.mp4",
    save=True,
    conf=0.45,
    show_labels=True,
    show_conf=True,
    name="demo_output"
)
print(f"Output: runs/detect/demo_output/")
```

---

## 5. Environment Variables Reference

```bash
# View current .env (sanitized)
cat /docker/paperclip-wc4w/.env | grep -v "KEY\|SECRET\|PASSWORD"

# Add a new variable
echo "NEW_VAR=value" >> /docker/paperclip-wc4w/.env

# Key variables available:
# ANTHROPIC_API_KEY     — Claude API for executive reports
# OPENROUTER_API_KEY    — Free models for operational agents
# ROBOFLOW_API_KEY      — Dataset management + YOLO training
# DISPL_API_KEY         — DISPL visitor intelligence
# NEO4J_PASSWORD        — Hologram Graph database
# OPENWEATHER_API_KEY   — Weather context enrichment
```

---

## 6. Upgrade Paperclip

```bash
cd /docker/paperclip-wc4w

# Backup data first
cp -r data data_backup_$(date +%Y%m%d)

# Pull latest image
docker pull ghcr.io/hostinger/hvps-paperclip:latest

# Rebuild with custom Dockerfile
docker compose build

# Restart
docker compose down && docker compose up -d

# Verify new version
sleep 15
docker exec paperclip-wc4w-paperclip-1 sh -c \
  "cat /usr/local/lib/node_modules/paperclipai/package.json | grep '\"version\"' | head -1"
```

---

## 7. tmux Session Management

```bash
# Create persistent session
TERM=xterm-256color tmux new-session -s mirada

# Detach without killing (inside tmux)
# Ctrl+B then D

# Reattach from anywhere
TERM=xterm-256color tmux attach -t mirada

# List sessions
tmux ls

# Kill session
tmux kill-session -t mirada
```

---

## 8. Quality Thresholds

| mAP@0.5 | Assessment | Action |
|---|---|---|
| ≥ 0.80 | Excellent | Proceed to demo video |
| 0.65–0.80 | Good enough | Proceed with caveat |
| 0.50–0.65 | Marginal | Add 50–100 more labeled images |
| < 0.50 | Insufficient | Review class definitions |

---

## 9. Escalation Rules

- mAP < 0.50 after 150 epochs → escalate to ML Engineer
- Docker build fails → check Dockerfile USER permissions (must be root for apt-get)
- Container won't start → check logs: `docker logs paperclip-wc4w-paperclip-1 --tail 50`
- Plugin install fails → verify boardApiToken not expired (they expire in ~5 min)
- Out of disk space → `df -h /` — clean old Docker images: `docker image prune -a`
