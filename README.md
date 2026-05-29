# 😴 Sleep Alarm Detector

A smart **AI-powered drowsiness detection system** that monitors your face through the webcam and alerts you when you fall asleep at your desk.

The app detects prolonged eye closure using **real-time facial landmark tracking** and instantly triggers a loud alarm to wake you up.

---

## ✨ Features

✅ **Real-Time Sleep Detection** using webcam
✅ **Face Tracking with MediaPipe Face Mesh**
✅ **Eye Closure Monitoring (EAR Detection)**
✅ **Visual Status Indicators**

* 🟢 **Green Box** → Awake
* 🟠 **Orange Progress Bar** → Eyes Closing
* 🔴 **Red Pulsing Alert** → Sleeping Detected

✅ **Alarm Sound Playback**
✅ **Automatic Wake-Up Alert**
✅ **Lightweight & Fast Performance**

---

## 📌 Preview

| Status      | Indicator | Display                     |
| ----------- | --------- | --------------------------- |
| 👁️ Awake   | 🟢 Green  | Face box + **AWAKE** status |
| 😴 Drowsy   | 🟠 Orange | Sleep timer progress bar    |
| 🚨 Sleeping | 🔴 Red    | Pulsing alert + alarm sound |

---

## 🛠️ Tech Stack

* **Python 3.8+**
* **OpenCV** — Webcam processing
* **MediaPipe** — Face landmark detection
* **NumPy** — Mathematical operations
* **Pygame** — Alarm sound playback

---

## 📋 Requirements

Before running the project, make sure you have:

* Python **3.8 or higher**
* Working **webcam**
* Alarm sound file (`.mp3` or `.wav`)

Install dependencies:

```bash
pip install mediapipe opencv-python numpy pygame
```

---

## ⚙️ Setup

### 1. Clone or Download the Project

```bash
git clone <your-repository-link>
cd sleep-alarm-detector
```

Or simply download the ZIP and extract it.

### 2. Add Alarm Sound

Place your preferred **alarm sound file** inside the project folder.

Update the file path inside `sleep_alarm.py`:

```python
ALARM_SOUND_FILE = "alarm.mp3"
```

Example:

```python
ALARM_SOUND_FILE = r"C:/Users/YourName/Desktop/alarm.mp3"
```

---

## 🔧 Configuration

You can customize sensitivity settings in `sleep_alarm.py`.

| Variable             | Default | Description                                       |
| -------------------- | ------- | ------------------------------------------------- |
| `EAR_THRESHOLD`      | `0.22`  | Eye openness sensitivity (lower = less sensitive) |
| `EYE_CLOSED_SECONDS` | `2.5`   | Time before alarm triggers                        |

### Recommended Tweaks

**Too many false alerts?**

```python
EAR_THRESHOLD = 0.25
```

**Alarm triggers too fast?**

```python
EYE_CLOSED_SECONDS = 3.0
```

---

## ▶️ Run the Project

Start the application using:

```bash
python sleep_alarm.py
```

or

```bash
python3 sleep_alarm.py
```

### Controls

| Key | Action           |
| --- | ---------------- |
| `Q` | Quit Application |

---

## 🧠 How It Works

The system uses **MediaPipe Face Mesh** to track **468 facial landmarks** in real time.

It calculates the **Eye Aspect Ratio (EAR)** for both eyes:

* **Eyes Open → Normal State**
* **Eyes Closed Briefly → Countdown Starts**
* **Eyes Closed Too Long → Alarm Triggers**

Once sleep is detected:

🚨 A **red warning screen** appears
🔊 The **alarm sound loops continuously**
👀 Opening your eyes stops the alert

---

## 🐞 Troubleshooting

| Problem                    | Solution                                              |
| -------------------------- | ----------------------------------------------------- |
| Camera not opening         | Change `cv2.VideoCapture(1)` to `cv2.VideoCapture(0)` |
| Alarm not playing          | Verify `ALARM_SOUND_FILE` path                        |
| Too many false detections  | Increase `EAR_THRESHOLD`                              |
| Alarm triggers too quickly | Increase `EYE_CLOSED_SECONDS`                         |

---

## 📁 Project Structure

```plaintext
sleep-alarm-detector/
│── sleep_alarm.py
│── alarm.mp3
│── README.md
```

---

## 🚀 Future Improvements

* Dark mode interface
* Multiple alarm sounds
* Sleep analytics dashboard
* Blink tracking statistics
* Mobile notification support

---

## 📜 License

This project is free to use for learning and personal projects.

---

### ⭐ If you found this useful, consider giving the project a star!
