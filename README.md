# 🛡️ AI Suspect Tracker

A real-time AI-powered suspect detection system that uses **CNN face recognition** to identify suspects from a live webcam feed — with instant **Telegram alerts**, sound alarms, automatic photo capture, and a live dashboard UI.

---

## 📸 Preview

> *(Add a screenshot of your app running here)*

---

## 🧠 About the Project

The **AI Suspect Tracker** monitors a live camera feed and compares detected faces against a database of known suspects. When a suspect is found, the system:

- 🔔 Plays a **beep alarm**
- 📸 **Saves a capture photo**
- 📨 Sends a **Telegram alert** with the photo instantly
- 📋 Logs the detection to a **CSV file**
- 🖥️ Shows live stats on a **Tkinter dashboard**

There are **two modes** — a desktop app (`cnn_face_recognize.py`) and a web-based live stream (`app.py` + `cnn_engine.py`).

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🎥 Live camera monitoring | Real-time webcam feed |
| 🧠 CNN face recognition | Using `face_recognition` + dlib |
| 📨 Telegram alerts | Photo + message sent instantly (async, no lag) |
| 🔔 Sound alarm | Windows beep on suspect detected |
| 📸 Auto photo capture | Saved to `captures/` folder |
| 📋 CSV logging | Timestamp + name logged to `logs.csv` |
| 🖥️ Live dashboard | Suspect count, unknown count, FPS display |
| ⚡ Optimized speed | Frame resized 50%, HOG model for fast detection |
| 🌐 Web stream mode | Flask app streams camera to browser |
| 🔁 Smart alert delay | Telegram alert max once per 10 sec per suspect |

---

## 🗂️ Project Structure

```
suspect-detection/
│
├── cnn_face_recognize.py   # Main desktop app (Tkinter UI + camera + alerts)
├── cnn_engine.py           # Flask camera stream engine
├── app.py                  # Flask web app (browser live stream)
├── camera_test.py          # Quick camera connectivity test
│
├── cnn_face_recognize.spec # PyInstaller build config (for .exe)
│
├── suspects/               # ⚠️ Add suspect photos here (.jpg / .png)
│   └── john_doe.jpg
│
├── captures/               # Auto-saved suspect detection photos
├── logs.csv                # Detection log (Time, Name)
│
└── requirements.txt
```

---

## ⚙️ Installation

### Prerequisites
- Python 3.8 – 3.10
- Windows (for sound alarm; other OS needs minor change)
- Webcam
- Telegram Bot (for alerts)

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/suspect-detection.git
cd suspect-detection
```

### 2. Create a virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> ⚠️ **`dlib` installation tip for Windows** — use Anaconda:
> ```bash
> conda create -n suspect_cnn python=3.9
> conda activate suspect_cnn
> pip install face_recognition opencv-python flask requests
> ```

---

## 🚀 Usage

### ✅ Test your camera first
```bash
python camera_test.py
```
Press `Q` to quit.

### 🖥️ Run the Desktop App (Tkinter + Alerts)
```bash
python cnn_face_recognize.py
```
- Live camera window opens
- Dashboard shows Suspects, Unknowns, FPS
- Toggle alarm with the checkbox
- Press `ESC` to exit

### 🌐 Run the Web Stream App (Browser)
```bash
python app.py
```
Then open your browser at: [http://localhost:5000](http://localhost:5000)

---

## 👤 Adding Suspects

1. Place a clear face photo (`.jpg` or `.png`) in the `suspects/` folder
2. Name the file after the person: `john_doe.jpg`
3. Run the app — it auto-loads all suspects on startup

```
suspects/
├── john_doe.jpg
├── jane_smith.png
└── suspect_003.jpg
```

---

## 📨 Telegram Alert Setup

The system sends real-time alerts to your Telegram when a suspect is detected.

### Steps:
1. Create a bot via [@BotFather](https://t.me/BotFather) → get your `BOT_TOKEN`
2. Get your `CHAT_ID` from [@userinfobot](https://t.me/userinfobot)
3. Update these lines in `cnn_face_recognize.py`:

```python
BOT_TOKEN = "your_bot_token_here"
CHAT_ID   = "your_chat_id_here"
```

### What you'll receive:
- 🚨 Text: `Suspect detected: john_doe`
- 📸 Photo of the detected face

> Smart delay: alerts send max **once every 10 seconds** per suspect to avoid spam.

---

## 📊 Detection Log

Every detection is saved to `logs.csv`:

```
Time,Name
20260211_212447,john_doe
20260211_212501,john_doe
```

Captures are saved to `captures/` as:
```
captures/john_doe_20260211_212447.jpg
```

---

## 🧠 How It Works

```
Webcam Frame
      │
      ▼
Resize to 50% (speed boost)
      │
      ▼
HOG Face Detection (fast)
      │
      ▼
CNN Face Encoding (128-point vector)
      │
      ▼
Compare with suspects/ database
      │
      ├── Distance < 0.40 → SUSPECT MATCHED
      │       ├── 🔔 Beep alarm
      │       ├── 📸 Save capture photo
      │       ├── 📨 Send Telegram alert (async)
      │       └── 📋 Log to CSV
      │
      └── Distance ≥ 0.40 → Unknown face
```

---

## 📦 Build as .exe (Windows)

Package into a standalone executable (no Python needed):

```bash
pyinstaller cnn_face_recognize.spec
```

Output will be in the `dist/` folder.

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `face_recognition` | Face encoding & matching |
| `opencv-python` | Camera capture & display |
| `dlib` | Underlying CNN/HOG model |
| `Flask` | Web stream app |
| `tkinter` | Desktop dashboard UI |
| `requests` | Telegram API calls |
| `threading` | Async alerts (no lag) |
| `winsound` | Beep alarm (Windows) |
| `csv` | Detection logging |

---

## ⚠️ Disclaimer

This project is for **educational and authorised security purposes only**.  
Do not use for unlawful surveillance or without proper consent.

---

## 👨‍💻 Author

**Iniyan** — [GitHub](https://github.com/YOUR_USERNAME)
