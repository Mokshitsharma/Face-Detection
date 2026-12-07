<!-- readme-refresh 2026-11 -->
<div align="center">

# 🙂 Face Detection

**Real-time webcam face detection**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />

</div>

## Problem statement

Many camera features (auto-focus, attendance, blurring faces for privacy) start with one step: finding faces
in a live video. This project shows that step in the simplest working form.

## ✨ Highlights

- Haar cascade face detection
- Runs live on the webcam feed

<!-- body -->
Here is a README file for the face detection project on GitHub:

***

# Face Detection Project

This project demonstrates a simple real-time face detection application using OpenCV. It utilizes the Haar Cascade classifier to detect faces in video captured from a webcam.

## Features

- Real-time face detection using a webcam
- Uses OpenCV's pre-trained Haar Cascade classifier for frontal face detection
- Draws rectangles around detected faces in the video feed

## Requirements

- Python 3.x
- OpenCV (cv2)

## Installation

1. Clone this repository or download the script.
2. Install OpenCV if not already installed:

```bash
pip install opencv-python
```

## Usage

Run the Python script to start the face detection:

```bash
python face_detection.py
```

- A window will open showing live video from your webcam with detected faces highlighted.
- Press the `q` key to quit the application.

## Code Overview

- Loads the Haar Cascade classifier for frontal face detection.
- Captures video from the default camera.
- Converts each frame to grayscale for detection.
- Detects faces and draws rectangles around them.
- Displays the resulting video stream with detections.
- Exits cleanly on pressing `q`.

## Architecture

```
Webcam frame -> grayscale -> Haar cascade (frontal face) -> rectangles drawn -> display window (q to quit)
```

## Tech stack

Python, OpenCV.

## Results

Detects frontal faces live on a laptop webcam in real time.

## Limitations and future work

- Haar cascades miss side faces and struggle in poor light.
- A DNN detector (OpenCV's SSD or MediaPipe) would be more accurate.


## License

This project is open-source and available under the MIT License.

***

This README provides a clear description, usage instructions, and basic project details for your face detection code. Let me know if you want it customized further!

---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
