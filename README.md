# WaveBeats 🎶

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Smart, webcam-driven media control using hand gestures — a small prototype that maps simple gestures to media actions for hands-free playback control.

**Tagline:** Control playback and volume with intuitive hand gestures (play, pause, skip, volume) using OpenCV + MediaPipe.

---

## Description

WaveBeats captures a live webcam feed, extracts hand landmarks with MediaPipe, and maps a concise set of gestures into system media actions. It is designed as a lightweight, extendable prototype to explore gesture-driven interaction for media playback.

Core behavior is implemented in `main.py` (capture & UI), `gestures.py` (gesture detection), and `actions.py` (system key mapping).

---

## Purpose

This project serves two goals: it's a personal, hands-free media controller you can actually use, and a compact demo of computer vision, gesture recognition, and OS automation skills. It showcases practical engineering decisions (threshold tuning, cooldowns, fallbacks) and provides a clear, extensible codebase recruiters and technical reviewers can inspect.

---

## Features

- 👍 Thumbs Up → Volume Increase
- 👎 Thumbs Down → Volume Decrease
- ⇠ Swipe Left → Previous Track
- ⇢ Swipe Right → Next Track
- ✋ Palm → Play/Pause
- 🤏 Pinch (Thumb + Index) → Quit Program
- Real-time webcam overlay showing detected gesture
- Configurable thresholds in `config.json`
- Lightweight CPU-only operation (no GPU required)

---

## Tech stack

- **Python** 3.9–3.12 (tested on 3.12)
- **OpenCV (`cv2`)** — camera capture & display
- **MediaPipe Hands** — hand landmark detection
- **pyautogui / keyboard** — media keys (platform-dependent)
- Standard libs: `math`, `collections`, `json`

Key files:

- `main.py` — capture loop and overlay
- `gestures.py` — gesture detection heuristics
- `actions.py` — maps gestures to system/media actions
- `utils.py` — cooldown and history helpers
- `config.json` — runtime thresholds and options

---

## Installation (Windows — PowerShell)

1. Clone the repository and open PowerShell in the project folder.
2. Create & activate a virtual environment and install requirements:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
