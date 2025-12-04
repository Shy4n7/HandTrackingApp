# Real-Time Hand Tracking Module ✋

[![Python](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![Mediapipe](https://img.shields.io/badge/Mediapipe-Solution-orange.svg)](https://google.github.io/mediapipe/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Vision-green.svg)](https://opencv.org/)

A robust and modular hand tracking application capable of detecting 21 3D hand landmarks in real-time. Designed as a foundational module for gesture control projects and computer vision applications.

## 🎯 Features

- **High Performance**: Runs at 60+ FPS on standard CPUs
- **Multi-Hand Support**: Detects and tracks multiple hands simultaneously
- **21 Landmark Points**: Precise tracking of knuckles, fingertips, and wrist
- **Modular Design**: Easy to import and use in other projects
- **Visual Debugging**: Real-time skeleton drawing and landmark highlighting

## 🚀 Quick Start

### Prerequisites

```bash
Python 3.7+
Webcam
```

### Installation

```bash
# Clone repository
git clone https://github.com/Shy4n7/HandTrackingApp.git
cd HandTrackingApp

# Install dependencies
pip install -r requirements.txt
# Or manually: pip install opencv-python mediapipe
```

### Usage

**Run as standalone app:**
```bash
python src/hand_tracking_app.py
```

**Use as a module in your code:**
```python
from HandTrackingModule import HandDetector
import cv2

detector = HandDetector()
cap = cv2.VideoCapture(0)

while True:
    success, img = cap.read()
    img = detector.findHands(img)
    lmList = detector.findPosition(img)
    
    if len(lmList) != 0:
        print(lmList[4]) # Print tip of thumb position
        
    cv2.imshow("Image", img)
    cv2.waitKey(1)
```

## 🛠️ Tech Stack

- **Language**: Python
- **Framework**: Google Mediapipe
- **Library**: OpenCV (cv2)

## 🎓 Skills Demonstrated

- Computer Vision Fundamentals
- Modular Software Design
- Real-time Performance Optimization
- API Integration (Mediapipe)
- Geometric Transformation

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## 📝 License

This project is licensed under the MIT License.

## 📧 Contact

**Shyan**
- GitHub: [@Shy4n7](https://github.com/Shy4n7)

---

*Empowering interaction through vision*
