# ProctorAI — Browser-Based Exam Proctoring System

An AI-powered proctoring system that runs entirely in the browser. No server, no installation required.

## Live Demo
🔗 [Open ProctorAI](https://your-username.github.io/proctorai-browser/)

---

## Features

| Feature | How |
|---|---|
| Head pose monitoring | MediaPipe FaceLandmarker — flags yaw > ±30° |
| Face absence detection | Flags when face disappears from frame |
| Phone / object detection | COCO-SSD — scans every 2 seconds |
| Multi-person detection | Flags when more than 1 person is visible |
| Live integrity score | Starts at 100, drops per violation |
| Event log | Timestamped violation console |

---

## How to Use

1. Open the link in **Chrome or Edge** (not Firefox)
2. Wait ~15 seconds for AI models to load from CDN
3. Click **START PROCTORING**
4. Grant camera permission

---

## Tech Stack

- [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) — face landmarks + head pose
- [TensorFlow.js + COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) — object & person detection
- Vanilla HTML/CSS/JS — zero build tools, zero dependencies

---

## Local Development

Just open `index.html` in Chrome. No build step needed.

```bash
git clone https://github.com/your-username/proctorai-browser
cd proctorai-browser
# open index.html in Chrome
```

---

## Notes

- Camera access is required and stays local — no video is sent anywhere
- Works best in good lighting
- Designed for desktop/laptop use
