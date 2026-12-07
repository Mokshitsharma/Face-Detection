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

## Solution

A short OpenCV script that reads the webcam, runs a pre-trained Haar cascade on each frame and draws a box
around every face it finds.

## Features

- Real-time face detection from the default webcam.
- OpenCV's pre-trained Haar cascade for frontal faces.
- Rectangles drawn around each detected face; press `q` to quit.

## Architecture

```
Webcam frame -> grayscale -> Haar cascade (frontal face) -> rectangles drawn -> display window
```

## Tech stack

Python, OpenCV.

## Setup

```bash
pip install opencv-python
python facedetection.py
```

## Results

Detects frontal faces live on a laptop webcam in real time.

## Limitations and future work

- Haar cascades miss side faces and struggle in poor light.
- A DNN detector (OpenCV's SSD or MediaPipe) would be more accurate.

---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer --><!-- 8-layer-body -->
