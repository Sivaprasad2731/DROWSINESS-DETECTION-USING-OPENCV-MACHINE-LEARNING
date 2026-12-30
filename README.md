# Drowsiness Detection Using OpenCV & Machine Learning

A real-time, non-intrusive driver fatigue monitoring system built with **Python, OpenCV, and dlib**. Using a standard webcam feed (`1024 × 576`), the system tracks **68 facial landmarks** to compute **Eye Aspect Ratio (EAR)**, **Mouth Aspect Ratio (MAR)**, and **head tilt angle**, triggering an audible alarm when prolonged eye closure is detected.

* **Institution:** Department of ECE, Sri Vasavi Engineering College (Autonomous), Tadepalligudem (Affiliated to JNTUK Kakinada) — 2021–2025
* **Guide:** Dr. Purnima K. Sharma, M.Tech, Ph.D.
* **Team:** E. Chandra Surya Siva Prasad (21A81A0480), V. Dhanush (21A81A04D2), V. Rekha Prathyusha (21A81A04C6), K. Tanvi (21A81A0487), M. Charan (21A81A0495)

---

## Project Overview

Driver fatigue is a leading cause of road accidents. This system monitors a driver's face frame-by-frame in real time without requiring invasive sensors:

1. **Face & Landmark Detection:** Uses dlib's HOG-based frontal face detector and `shape_predictor_68_face_landmarks.dat` to locate 68 facial key points.
2. **Eye Closure Detection (`EAR.py`):** Computes the Eye Aspect Ratio for both eyes and averages them. If EAR stays below `0.25` for `3` consecutive frames, `"Eyes Closed!"` is displayed and `alarm.wav` plays via `pygame`.
3. **Yawn Detection (`MAR.py`):** Tracks mouth landmarks (indices 49–68), calculates Mouth Aspect Ratio, and displays `"Yawning!"` when MAR exceeds `0.79`.
4. **Head Pose Estimation (`HeadPose.py`):** Uses `cv2.solvePnP` and Euler angle conversion to calculate the head tilt angle in degrees and overlay pose vectors from the nose tip.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `drow_ detection.py` | Main real-time webcam detection, visualization, and alarm script |
| `EAR.py` | Eye Aspect Ratio (EAR) calculation using SciPy Euclidean distance |
| `MAR.py` | Mouth Aspect Ratio (MAR) calculation using SciPy Euclidean distance |
| `HeadPose.py` | 3D-to-2D head pose & tilt angle estimation using `cv2.solvePnP` |
| `Final Report[1].pdf` | Complete B.Tech project report |
| `requirements.txt` | Python package dependencies |

---

## Detection Thresholds & Formulas

| Parameter | Threshold | Condition |
| :--- | :---: | :--- |
| `EYE_AR_THRESH` | `0.25` | Eyes flagged as closed when `EAR < 0.25` |
| `EYE_AR_CONSEC_FRAMES` | `3` | Alert & `alarm.wav` triggered after 3 consecutive frames |
| `MOUTH_AR_THRESH` | `0.79` | Yawning flagged when `MAR > 0.79` |

* **EAR:** `(||eye[1] - eye[5]|| + ||eye[2] - eye[4]||) / (2.0 * ||eye[0] - eye[3]||)`
* **MAR:** `(||mouth[2] - mouth[10]|| + ||mouth[4] - mouth[8]||) / (2.0 * ||mouth[0] - mouth[6]||)`

---

## Installation & Usage

### 1. Clone the repository
```bash
git clone [https://github.com/Sivaprasad2731/DROWSINESS-DETECTION-USING-OPENCV-MACHINE-LEARNING.git](https://github.com/Sivaprasad2731/DROWSINESS-DETECTION-USING-OPENCV-MACHINE-LEARNING.git)
cd DROWSINESS-DETECTION-USING-OPENCV-MACHINE-LEARNING
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add required runtime files
Place both files in the project root directory alongside `drow_ detection.py`:
* `shape_predictor_68_face_landmarks.dat` — dlib's pre-trained 68-point facial landmark model
* `alarm.wav` — Audio alert file played when eye closure is detected

### 4. Run the application
```bash
python "drow_ detection.py"
```
Press **`q`** to exit the video window and stop the camera stream.

---

## Future Scope
* Deep learning classification (CNNs/RNNs) for user-independent, adaptive detection.
* Infrared (IR) camera support for low-light and nighttime driving.
* IoT-based alert notifications for fleet monitoring and emergency contacts.
* Multi-modal sensor fusion (steering angle, lane departure, heart rate variability) and ADAS integration.
