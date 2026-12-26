# Posture-Helper

Real-time ergonomic webcam posture monitor built with **MediaPipe Pose** and **OpenCV**. It tracks your upper-body pose continuously and fires desktop notifications and an audio alert when poor posture or prolonged sitting persists.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square)

## Features

- **Posture checks:** Detects forward head / right neck tilt, left neck tilt, slouching, and neck-down posture in real time.
- **Sitting timer:** Tracks continuous time seated in front of the webcam and alerts after 1 hour.
- **Grace period:** Uses a 5-second buffer (`margin_time`) before alerting to avoid false positives from brief movement.
- **Alerts:** Displays an on-screen banner, sends desktop notifications via `plyer`, and plays `clock-alarm-8761.mp3`.

## How It Works

Each frame is processed with MediaPipe Pose (`min_detection_confidence=0.8`, `min_tracking_confidence=0.5`). Normalized landmark coordinates from `LEFT_EYE_OUTER`, `LEFT_EAR`, `LEFT_SHOULDER`, and `MOUTH_LEFT` are compared against calibrated thresholds:

- **Forward head / right neck tilt:** `left_shoulder_x - left_eye_outer_x >= 0.29`
- **Left neck tilt:** `left_shoulder_x - left_eye_outer_x <= 0.235`
- **Slouching:** `left_shoulder_y >= 0.89`
- **Neck down:** `left_shoulder_y - mouth_y <= 0.25`

If a person leaves the frame for more than 60 seconds, the continuous sitting timer resets.

## Project Structure

```text
Posture-Helper/
├── pose_module.py          # Main real-time posture monitoring script
├── clock-alarm-8761.mp3    # Audio alert played when posture thresholds trigger
├── requirements.txt        # Python dependencies
└── notebooks/              # Early webcam, preprocessing, and inference prototypes
    ├── 1_data_collector.ipynb
    ├── 2_preProcessing.ipynb
    └── 4_inference.ipynb
```

## Getting Started

### 1. Clone and install dependencies

```bash
git clone https://github.com/iam-tanveer/Posture-Helper.git
cd Posture-Helper
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Run the monitor

```bash
python pose_module.py
```

Press `q` in the OpenCV preview window to exit.

> **Note:** Audio playback currently uses `os.startfile("clock-alarm-8761.mp3")`, which is Windows-specific. Threshold values are also tuned to a standard desktop webcam framing and may need minor adjustment for your camera distance and angle.
