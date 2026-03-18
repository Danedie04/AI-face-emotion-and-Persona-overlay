<div align="center">

```
███████╗███╗   ███╗ ██████╗ ████████╗██╗ ██████╗ ███╗   ██╗    ██╗  ██╗██╗   ██╗██████╗ 
██╔════╝████╗ ████║██╔═══██╗╚══██╔══╝██║██╔═══██╗████╗  ██║    ██║  ██║██║   ██║██╔══██╗
█████╗  ██╔████╔██║██║   ██║   ██║   ██║██║   ██║██╔██╗ ██║    ███████║██║   ██║██║  ██║
██╔══╝  ██║╚██╔╝██║██║   ██║   ██║   ██║██║   ██║██║╚██╗██║    ██╔══██║██║   ██║██║  ██║
███████╗██║ ╚═╝ ██║╚██████╔╝   ██║   ██║╚██████╔╝██║ ╚████║    ██║  ██║╚██████╔╝██████╔╝
╚══════╝╚═╝     ╚═╝ ╚═════╝    ╚═╝   ╚═╝ ╚═════╝ ╚═╝  ╚═══╝    ╚═╝  ╚═╝ ╚═════╝ ╚═════╝ 
```

# 🤖 AI Face Emotion & Persona Overlay
### *Your face is the interface. Your emotions are the data.*

<br/>

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?style=for-the-badge&logo=opencv&logoColor=white)
![DeepFace](https://img.shields.io/badge/DeepFace-Latest-ff69b4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-LIVE-brightgreen?style=for-the-badge)
![Vibes](https://img.shields.io/badge/Vibes-MAXIMUM-ff00ff?style=for-the-badge)

<br/>

> **"I built a heads-up display that reads your soul in real time."**
> *— You, after running this for 5 minutes*

<br/>

---

</div>

## ⚡ What Is This Sorcery?

**AI Face Emotion HUD** is a real-time emotion detection overlay that turns your webcam feed into a live biometric dashboard. Think Iron Man's HUD, but instead of missiles it tracks whether you're **angry**, **happy**, **sad**, **surprised**, or just vibing in **neutral**.

Powered by **DeepFace** + **OpenCV**, this thing:

- 🧠 **Analyzes your face** every 0.6 seconds using neural networks
- 📊 **Renders live emotion bars** like a sci-fi status monitor
- 💗 **Highlights your dominant emotion** in glowing neon pink
- 🪟 **Draws a floating face-tracking box** in the center of the frame
- 🔥 Runs entirely **locally** — no cloud, no API key, no surveillance capitalism

---

## 🎬 Demo

```
┌──────────────────────────────────────────────────┐
│  AI FACE EMOTION HUD                (neon pink)  │
├──────────────────────────────────────────────────┤
│                                                  │
│  Tracked emotions:        ┌──────────────────┐  │
│  angry   ▓░░░░░░░░  3%   │                  │  │
│  happy   ▓▓▓▓▓▓▓▓░ 82%  │   happy (82%)    │  │
│  sad     ▓░░░░░░░░  5%   │                  │  │
│  surprise▓▓░░░░░░░  8%   │   [your face]    │  │
│  neutral ▓░░░░░░░░  2%   │                  │  │
│                           └──────────────────┘  │
│                                  Press 'q' quit  │
└──────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-face-emotion-and-Persona-overlay.git
cd AI-face-emotion-and-Persona-overlay
```

### 2. Install Dependencies

```bash
pip install opencv-python deepface tf-keras
```

> 💡 **Pro tip:** Use a virtual environment to keep things clean:
> ```bash
> python -m venv venv
> source venv/bin/activate   # Windows: venv\Scripts\activate
> pip install opencv-python deepface tf-keras
> ```

### 3. Plug In Your Webcam & Launch

```bash
python emotion_hud.py
```

**That's it. You're live.**

---

## 🧬 How It Works

```
 ┌────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌──────────┐
 │  Webcam    │────▶│  OpenCV      │────▶│  DeepFace        │────▶│  HUD     │
 │  Feed      │     │  Frame Grab  │     │  Emotion Analyze │     │  Overlay │
 └────────────┘     └──────────────┘     └─────────────────┘     └──────────┘
                           │                      │
                    Flip + Mirror          Every 0.6 seconds
                    for natural feel       (non-blocking loop)
```

### The Core Loop

1. **Frame captured** → OpenCV grabs a raw BGR frame from your camera
2. **Mirror flip** → Frame is horizontally flipped so it feels natural (like a mirror)
3. **DeepFace analysis** → Every 0.6 seconds, the frame is fed to a pretrained facial analysis model
4. **Score extraction** → 5 emotion probabilities (0–100%) are pulled from the result
5. **HUD rendering** → Bars, boxes, labels, and neon highlights are drawn directly onto the frame
6. **Display** → Final composited frame is shown in a live OpenCV window

### Why 0.6 Seconds?

The `ANALYZE_EVERY = 0.6` interval is the sweet spot between:
- 🚀 **Fast enough** to feel responsive (not laggy)
- 🧠 **Slow enough** that your CPU/GPU doesn't melt

Between analysis frames, the HUD keeps rendering at full camera FPS using the **last known emotion scores** — so it's always smooth.

---

## 🧩 Project Structure

```
AI-face-emotion-and-Persona-overlay/
│
├── emotion_hud.py          # 🔥 Main script — the whole thing lives here
├── README.md               # 📖 You are here
└── requirements.txt        # 📦 (optional) pip freeze output
```

### Key Variables at a Glance

| Variable | Default | What It Does |
|---|---|---|
| `ANALYZE_EVERY` | `0.6` | Seconds between DeepFace calls |
| `EMOTIONS` | 5 tracked | `angry, happy, sad, surprise, neutral` |
| `NEON_PINK` | `(255, 0, 255)` | Dominant emotion highlight color |
| `WHITE` | `(255, 255, 255)` | HUD text + bar color |
| `max_bar_w` | `160px` | Maximum width of emotion bars |

---

## 🎨 HUD Layout Breakdown

```python
# Top bar — always visible
cv2.rectangle(frame, (0, 0), (w, 40), (0,0,0), -1)       # Black bar
cv2.putText(frame, "AI FACE EMOTION HUD", ...)             # Neon title

# Center face box — tracks where your face should be
cv2.rectangle(frame, (x, y), (x+box_w, y+box_h), WHITE, 2)  # White box
# Label above box: "happy (82%)"

# Left panel — live emotion bars for all 5 emotions
# Pink bar = dominant emotion
# Gray bars = everything else
```

---

## 📦 Dependencies

| Package | Why It's Needed |
|---|---|
| `opencv-python` | Camera capture, frame rendering, drawing |
| `deepface` | Face emotion analysis via pretrained models |
| `tf-keras` | Backend for DeepFace's neural networks |

Install them all at once:

```bash
pip install opencv-python deepface tf-keras
```

---

## 🛠 Customization

### Change the Analysis Speed
```python
ANALYZE_EVERY = 0.6   # Lower = faster but more CPU
                       # Higher = smoother but laggier emotion updates
```

### Track Different Emotions
```python
EMOTIONS = ["angry", "happy", "sad", "surprise", "neutral"]
# DeepFace also supports: "fear", "disgust"
# Add them here and the bars will auto-render!
```

### Change the Accent Color
```python
NEON_PINK = (255, 0, 255)   # BGR format
# Try:
# (0, 255, 255)   ← Cyber Yellow
# (0, 255, 0)     ← Matrix Green
# (255, 128, 0)   ← Blade Runner Orange
```

### Switch Camera
```python
cap = cv2.VideoCapture(0)   # 0 = default webcam
                             # 1 = external USB cam
                             # 2 = second external, etc.
```

---

## ⚠️ Troubleshooting

**Camera not opening?**
```bash
# Check if OpenCV can see your camera
python -c "import cv2; print(cv2.VideoCapture(0).isOpened())"
```

**DeepFace downloading models on first run?**  
That's normal! It pulls pretrained weights (~100MB) on the first launch. Just wait — subsequent runs are instant.

**Laggy / slow performance?**
- Increase `ANALYZE_EVERY` to `1.0` or `1.5`
- Make sure no other apps are hammering your CPU
- Try running on GPU if available (DeepFace supports it automatically)

**`enforce_detection=False` — what does that mean?**  
It tells DeepFace: *"If you can't find a clear face, don't crash — just do your best."* This keeps the HUD running even if you look away or lighting is bad.

---

## 🔮 Roadmap / Ideas

- [ ] 🎭 **Persona overlays** — cartoon face masks that match your emotion
- [ ] 📈 **Emotion timeline graph** — scroll-back history of your emotional state
- [ ] 🔊 **Sound effects** — plays a sound when emotions spike
- [ ] 💾 **Session logging** — exports emotion data to CSV
- [ ] 🌐 **WebSocket stream** — pipe emotion data to other apps in real time
- [ ] 🤝 **Multi-face support** — track multiple people simultaneously
- [ ] 🎮 **Game integration** — control a game character with your expressions

---

## 🧠 Under the Hood — DeepFace

[DeepFace](https://github.com/serengil/deepface) is a lightweight Python library wrapping state-of-the-art face analysis models:

- **VGG-Face**, **FaceNet**, **OpenFace**, **DeepFace**, **DeepID**, **ArcFace** — all supported
- Default model for emotion: **Mini-XCEPTION** trained on FER-2013 dataset
- Returns probability scores per emotion class — we grab all 5 and normalize visually to 100%

```python
result = DeepFace.analyze(
    frame_bgr,
    actions=["emotion"],
    enforce_detection=False
)
# result[0]["emotion"] → {"happy": 82.3, "neutral": 7.1, ...}
```

---

## 📜 License

```
MIT License — do whatever you want with this.
Build something wild. Attribution appreciated but not required.
```

---

## 🤝 Contributing

Pull requests welcome. Ideas even more welcome. If you build a persona overlay on top of this — **please share it.**

```bash
git checkout -b feature/your-insane-idea
git commit -m "feat: added ar demon mask that appears when angry"
git push origin feature/your-insane-idea
# open a PR
```

---

<div align="center">

**Built with 💗 neon pink and a webcam pointed at a human face**

*If this project made you feel seen — literally — give it a ⭐*

```
[ EMOTION DETECTED: proud ]  ████████████████ 100%
```

</div>
