---
name: computer-vision-presales
description: Build rapid Computer Vision demo prototypes for prospective clients. Use this skill when the agent needs to find datasets, download videos, extract frames, fine-tune a YOLO model, and deliver a demo video with detections and an executive deck — all within 24–48 hours. Triggers include any request to prepare a CV demo, process client footage, find training data, run a YOLO fine-tune, or generate a detection video for presales purposes.
license: MIT
---

This skill guides the agent through the full presales Computer Vision demo pipeline: from a client brief and raw video footage to a fine-tuned YOLO model running on the client's own material, with a detection video and executive deck as final deliverables.

The agent receives a brief with one or more client videos plus context about what needs to be detected (defects, SKUs, people, objects). The output is a working demo in 24–48 hours.

---

## 1. Understanding the Brief

Before any technical work, extract the following from the client brief:

- **Industry vertical**: manufacturing, retail, pharma, food, logistics, etc.
- **What to detect**: specific defects, products, behaviors, or objects
- **Detection classes**: define 2–5 concrete class names before starting
  - Example (welding): `weld_good`, `weld_burn`, `weld_spatter`, `weld_incomplete`
  - Example (retail): `product_present`, `product_missing`, `misplacement`
- **Video conditions**: lighting, camera angle, distance, speed of movement
- **Demo goal**: is this for a live meeting, async video, or internal validation?

**RULE**: Never start labeling or training until the class list is confirmed. Ambiguous classes produce useless models.

---

## 2. Finding Training Data

### 2.1 Roboflow Universe (first stop)

Search for existing labeled datasets before collecting anything new.

```python
# Search Roboflow Universe via API
from roboflow import Roboflow

rf = Roboflow(api_key="ROBOFLOW_API_KEY")

# Search for relevant datasets
# Go to: https://universe.roboflow.com
# Search terms by vertical:
#   Welding:     "weld defect", "welding inspection", "weld quality"
#   Retail CPG:  "product detection", "shelf monitoring", "SKU detection"
#   Pharma:      "pill defect", "blister pack", "label inspection"
#   Food:        "food defect", "quality control food"
#   PCB:         "PCB defect", "circuit board inspection"

# Download a public dataset
project = rf.workspace("WORKSPACE").project("PROJECT_NAME")
dataset = project.version(1).download("yolov11")
```

**Evaluation criteria for public datasets:**
- Minimum 200 images for demo viability
- Visual similarity to client footage (lighting, angle, object size)
- Classes that overlap with your defined class list
- License: prefer CC BY 4.0 or Public Domain

### 2.2 YouTube as supplementary source

Use only when Roboflow Universe doesn't have enough similar material. YouTube footage is for demo purposes only — not for production models.

```bash
# Install yt-dlp
pip install yt-dlp

# Search and download relevant videos
yt-dlp "ytsearch5:wire welding defect quality inspection" -o "raw/%(title)s.%(ext)s"
yt-dlp "ytsearch5:automated welding machine close up" -o "raw/%(title)s.%(ext)s"

# Download a specific video at best quality
yt-dlp "https://youtube.com/watch?v=VIDEO_ID" -o "raw/video_%(id)s.%(ext)s"

# Download at capped resolution to save time (720p is enough for training)
yt-dlp "VIDEO_URL" -f "bestvideo[height<=720]+bestaudio" -o "raw/%(title)s.%(ext)s"
```

**Search terms by vertical:**
- Welding: `"wire welding quality control"`, `"MIG welding defect"`, `"soldadura alambre defectos"`
- Retail: `"planogram compliance camera"`, `"shelf stocking camera"`, `"store aisle surveillance"`
- Manufacturing: `"production line inspection"`, `"conveyor belt defect detection"`
- Food: `"food sorting machine camera"`, `"quality control packaging line"`

**IMPORTANT — Copyright rule**: YouTube videos carry copyright. Use only for demo prototyping. Before any commercial deployment, replace with licensed or client-owned footage.

---

## 3. Frame Extraction

Extract frames from all video sources (client footage + YouTube downloads).

```python
import cv2
import os
from pathlib import Path

def extract_frames(video_path: str, output_dir: str, fps: float = 2.0) -> int:
    """
    Extract frames from a video at a specified frame rate.

    Args:
        video_path: Path to input video file
        output_dir: Directory to save extracted frames
        fps: Frames per second to extract (2.0 default = good density without redundancy)

    Returns:
        Number of frames extracted
    """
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
            filename = f"{output_dir}/frame_{saved:05d}.jpg"
            cv2.imwrite(filename, frame, [cv2.IMWRITE_JPEG_QUALITY, 92])
            saved += 1
        frame_count += 1

    cap.release()
    print(f"Extracted {saved} frames from {video_path}")
    return saved

# Process all videos
import glob

videos = glob.glob("raw/*.mp4") + glob.glob("raw/*.avi") + glob.glob("raw/*.mov")
total_frames = 0

for video in videos:
    name = Path(video).stem
    n = extract_frames(video, f"frames/{name}", fps=2.0)
    total_frames += n

print(f"Total frames ready for labeling: {total_frames}")
```

**FPS guidelines by use case:**
- Slow processes (shelf compliance, dwell): `fps=1.0`
- Normal speed (welding, conveyor): `fps=2.0`
- Fast processes (hand interactions, picks): `fps=5.0`
- Rapid events under 1 second: `fps=10.0`

**Target frame counts for demo:**
- Minimum viable demo: 150–200 labeled frames
- Good demo quality: 400–600 labeled frames
- With augmentation (×4): 600–2,400 effective training images

---

## 4. Labeling in Roboflow

### 4.1 Upload frames to Roboflow project

```python
from roboflow import Roboflow
import glob

rf = Roboflow(api_key="ROBOFLOW_API_KEY")
project = rf.workspace("WORKSPACE_ID").project("PROJECT_NAME")

# Upload all extracted frames
frames = glob.glob("frames/**/*.jpg", recursive=True)
for frame_path in frames:
    project.upload(frame_path)

print(f"Uploaded {len(frames)} frames to Roboflow")
```

### 4.2 Labeling strategy

In the Roboflow UI (app.roboflow.com):

1. **Use SAM 2 Smart Polygon** for irregular shapes (defects, irregular products)
2. **Use Bounding Box** for rectangular objects (products on shelf, standard parts)
3. **Apply Auto-Label** with a foundation model (Grounding DINO) then review — saves 60–70% of labeling time
4. **Label client footage first**, then supplement with YouTube/public frames
5. Aim for **30–80 labeled images per class** for a viable demo

**Labeling shortcuts in Roboflow:**
- `W` = new bounding box
- `Q` = smart polygon (SAM 2)
- `Space` = next image
- `A/D` = previous/next image

### 4.3 Apply augmentations

In Roboflow → Generate → Augmentation:

```
Recommended augmentation settings for demo:
- Flip: Horizontal ✓  (if orientation-agnostic)
- Rotation: ±15°
- Brightness: -25% to +25%
- Blur: up to 2px
- Noise: up to 3%
- Mosaic: ✓ (helps with small objects)

Augmentation multiplier: 3× (triples the dataset size automatically)
```

Export format: **YOLOv11** (generates data.yaml + train/val/test splits)

---

## 5. Training the YOLO Model

### 5.1 Google Colab (recommended for demos — free GPU)

```python
# ─── Google Colab Notebook ───────────────────────────────────────────────────
# Runtime → Change runtime type → T4 GPU

# Install dependencies
!pip install ultralytics roboflow -q

# Download dataset from Roboflow
from roboflow import Roboflow
rf = Roboflow(api_key="ROBOFLOW_API_KEY")
project = rf.workspace("WORKSPACE_ID").project("PROJECT_NAME")
dataset = project.version(1).download("yolov11")

# Train YOLO11s
from ultralytics import YOLO

model = YOLO("yolo11s.pt")  # small model — fast training, good accuracy

results = model.train(
    data=f"{dataset.location}/data.yaml",
    epochs=100,
    imgsz=640,
    batch=16,
    name="demo_v1",
    patience=20,          # early stopping if no improvement
    save_period=10,       # save checkpoint every 10 epochs
    plots=True,           # generate training plots
    verbose=True
)

# Evaluate
metrics = model.val()
print(f"mAP@0.5: {metrics.box.map50:.3f}")
print(f"mAP@0.5:0.95: {metrics.box.map:.3f}")
```

### 5.2 Model selection guide

| Model | When to use | Training time (Colab T4) |
|---|---|---|
| `yolo11n.pt` | Very fast demo, low accuracy OK | ~15 min |
| `yolo11s.pt` | **Default for presales demos** | ~30–45 min |
| `yolo11m.pt` | Higher accuracy needed, more data | ~60–90 min |
| `yolo26s.pt` | Better small object detection | ~40–55 min |

### 5.3 Quality thresholds

| mAP@0.5 | Assessment | Action |
|---|---|---|
| ≥ 0.80 | Excellent — ready for demo | Proceed to video generation |
| 0.65–0.80 | Good enough for demo | Proceed with confidence caveat |
| 0.50–0.65 | Marginal | Add 50–100 more labeled images, retrain |
| < 0.50 | Insufficient | Review class definitions, check label quality |

**If mAP is below 0.65:**
1. Check for labeling inconsistencies (most common cause)
2. Increase epochs to 150
3. Try `imgsz=1280` if objects are small
4. Add more variety in lighting/angle to training set

---

## 6. Generating the Demo Video

```python
from ultralytics import YOLO
from pathlib import Path

# Load the trained model
model = YOLO("runs/detect/demo_v1/weights/best.pt")

# Run inference on the client's original video
# This generates a new MP4 with bounding boxes overlaid
results = model.predict(
    source="client_video_original.mp4",
    save=True,                    # saves annotated video
    conf=0.45,                    # confidence threshold
    iou=0.45,                     # NMS IoU threshold
    stream=True,                  # memory-efficient for long videos
    show_labels=True,
    show_conf=True,
    line_width=2,
    name="demo_output"
)

# Process stream and print summary
event_counts = {}
for r in results:
    for cls_id in r.boxes.cls.tolist():
        cls_name = model.names[int(cls_id)]
        event_counts[cls_name] = event_counts.get(cls_name, 0) + 1

print("\n=== Detection Summary ===")
for cls_name, count in event_counts.items():
    print(f"  {cls_name}: {count} detections")
print(f"\nOutput saved to: runs/detect/demo_output/")
```

**Output video location:** `runs/detect/demo_output/client_video_original.mp4`

### 6.1 Video quality tips

- Use `conf=0.45` for demos (lower = more detections shown, higher = only confident ones)
- Use `conf=0.60` for conservative demos where false positives would hurt credibility
- Add `--save-txt` to also export detection logs per frame

---

## 7. Executive Deck (3–5 slides)

The demo deck must answer three questions the prospect is thinking:

1. **Does it work on MY footage?** → Show the detection video screenshot
2. **What's the business value for MY industry?** → Quantify the problem it solves
3. **What's the next step?** → Clear commercial proposal

### Slide structure

**Slide 1 — The Problem (1 slide)**
- Title: "Lo que hoy no se puede medir"
- Visual: photo of the client's process without any detection overlay
- 2–3 bullet points quantifying the cost of the undetected problem

**Slide 2 — The Demo (1 slide)**
- Title: "Mirada detecta en tiempo real"
- Visual: screenshot of the best detection frame from the output video
- Metrics table:
  - Model: YOLO11s fine-tuned
  - mAP@0.5: [value]
  - Classes detected: [list]
  - Inference speed: [ms/frame]
  - Training data: [N] images

**Slide 3 — Business Impact (1 slide)**
- Title: "Qué significa esto en operación"
- 3 concrete KPIs this client could measure with Mirada deployed
- Reference to industry benchmark if available

**Slide 4 — How It Works (1 slide)**
- Simple diagram: Camera → Edge Node (Jetson) → Dashboard → Alert
- Emphasize: no video leaves the site, only JSON events, LFPDPPP compliant

**Slide 5 — Next Step & Pricing (1 slide)**
- Recommended tier: T2 Physical AI Fusion
- Price range: $800–1,500 USD/month per brand
- Proposed next step: "Piloto de 30 días en [location] con hardware ya disponible"
- CTA: fecha de siguiente reunión

---

## 8. Delivery Checklist

Before handing off the demo to the client:

```
[ ] Class list confirmed with client (or validated by Presales Manager)
[ ] mAP@0.5 ≥ 0.65 achieved
[ ] Detection video generated on CLIENT'S original footage (not just YouTube)
[ ] Video plays correctly end-to-end with visible bounding boxes and labels
[ ] Confidence scores visible in the video
[ ] Executive deck has the client's actual detection screenshot (not generic)
[ ] Deck slide 5 has a concrete next step with date
[ ] Model weights saved as best.pt and archived
[ ] Detection summary (class counts) documented for the deck
[ ] Any YouTube footage clearly labeled as "supplementary training data only"
```

---

## 9. File Structure for Each Demo

```
presales/
└── [client_name]_[date]/
    ├── brief.md                  ← Client brief + defined classes
    ├── raw/                      ← Original client videos + YouTube downloads
    ├── frames/                   ← Extracted frames before labeling
    ├── dataset/                  ← Roboflow export (data.yaml + images)
    ├── runs/
    │   └── detect/
    │       ├── demo_v1/          ← Training artifacts + best.pt
    │       └── demo_output/      ← Detection video output
    ├── deck/
    │   └── [client]_demo_deck.pptx
    └── README.md                 ← mAP results + delivery notes
```

---

## 10. Tools & Dependencies

```bash
# Core dependencies
pip install ultralytics roboflow supervision yt-dlp opencv-python

# For deck generation (optional)
pip install python-pptx

# Version pins (tested, stable)
# ultralytics>=8.3
# roboflow>=1.1
# supervision>=0.22
# yt-dlp>=2026.1
# opencv-python>=4.10
```

**External services required:**
- Roboflow account (free tier sufficient for demo)
- Google Colab account (free T4 GPU)
- RunPod Community (alternative, ~$0.34/hr if Colab is unavailable)

**Environment variables:**
```bash
ROBOFLOW_API_KEY=         # from app.roboflow.com/settings/api
ROBOFLOW_WORKSPACE=       # your workspace slug
```

---

## 11. Escalation Rules

- If mAP stays below 0.50 after 150 epochs → escalate to ML Engineer for dataset audit
- If client footage has extreme lighting variation → request MediaPipe or histogram equalization preprocessing from ML Engineer
- If client needs real-time inference on edge hardware → escalate to CTO for Jetson deployment spec
- If client asks for >10 classes → this is a T2 contract scope, not a presales demo — escalate to CEO for commercial conversation
