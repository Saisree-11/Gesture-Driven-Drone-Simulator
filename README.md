# Gesture-Driven Drone Simulator 🚁

This project is a real-time gesture-controlled drone simulator built using Python, OpenCV, and MediaPipe. It allows users to control a virtual drone using hand gestures captured via a webcam.

## 🔥 Features
- Real-time hand tracking using MediaPipe
- Gesture recognition based on finger detection
- Smooth drone movement using gesture stabilization
- Simulated 3D drone environment
- Interactive UI with radar and HUD

## 🧠 How it Works
Webcam → Hand Detection → Gesture Recognition → Command Mapping → Drone Simulation

## ✋ Gestures
- Fist → LAND
- Open Palm → HOVER
- Two Fingers → MOVE FORWARD
- One Finger → MOVE BACKWARD
- Three Fingers → MOVE LEFT

## 🛠️ Tech Stack
- Python
- OpenCV
- MediaPipe
- NumPy

## ▶️ How to Run
```bash
pip install opencv-python mediapipe numpy
python gesture_drone_sim.py

-> While uploading my project to GitHub, I initially faced an issue because I accidentally included my virtual environment folder, which contains large dependency files like OpenCV and MediaPipe. GitHub has file size limits, so the push was rejected. I fixed it by removing the virtual environment from the repository and using a .gitignore file to prevent such unnecessary files from being uploaded in the future. This helped keep my repository clean and lightweight.
