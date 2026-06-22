# Desk Posture Monitor: AI Ergonomics Tracker
Real-time AI posture tracker using OpenCV and MediaPipe to prevent Text Neck.

# Overview
A real-time, computer vision health-tech application that acts as a digital mirror. It quietly monitors your seating alignment while you work and alerts you when your posture degrades into a "Text Neck" slouch for a sustained period. 

# Features
Real-Time 3D Depth Tracking: Utilizes MediaPipe's Z-axis depth tracking to measure how far forward the head is leaning relative to the chest.
Dynamic Calibration: Press the `c` key to lock in your personal baseline posture score for customized tracking. 
Time-Delay State Machine: Employs a timer to prevent annoying false alarms, only triggering an alert if bad posture is sustained for over 3 seconds.
Lightweight & Local: Runs entirely locally on your CPU using a standard webcam.

# Technologies Used
Python
OpenCV: Video capture and dynamic HUD overlays.
MediaPipe: Modern Pose Landmarker Tasks API for robust skeletal tracking.

# Installation & Setup
Step 1: Clone the repository and navigate into the directory.
Step 2: Install the required dependencies:
`pip install -r requirements.txt`
Step 3: Download the `pose_landmarker_full.task` model from the official MediaPipe storage and place it inside a `models/` folder in the root directory.
Step 4: Run the application:
`python main.py`

# How to Use
1. Launch the application.
2. Sit up perfectly straight in your chair.
3. Press the **`c`** key to calibrate your baseline posture.
4. Keep the app running in the background. If you lean forward and sustain a slouch, the HUD will change to a red ALERT status.
5. Click the window and press **`q`** to safely close the camera.
