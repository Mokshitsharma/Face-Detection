# Face detection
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

## License

This project is open-source and available under the MIT License.

***

This README provides a clear description, usage instructions, and basic project details for your face detection code. Let me know if you want it customized further!
