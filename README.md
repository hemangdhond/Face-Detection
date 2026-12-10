# Real-Time Face Detection

A small Python project that uses OpenCV's Haar Cascade classifier to detect faces from a webcam feed. Detected faces are highlighted with rectangles in a live window.

## Requirements

- Python 3.8 or later
- A connected webcam
- OpenCV for Python (`opencv-python`)

Install OpenCV:

```bash
pip install opencv-python
```

## Run

Keep `face_detection.py` and `haarcascade_frontalface_default.xml` in the same folder. In a terminal opened in that folder, run:

```bash
python face_detection.py
```

A window titled **Face Detection** opens and displays the webcam feed. Press **q** while the window is active to quit.

## Project files

| File | Purpose |
| --- | --- |
| `face_detection.py` | Opens the webcam, detects faces, draws rectangles, and displays the video |
| `haarcascade_frontalface_default.xml` | Haar Cascade model file loaded by the script |
| `python face_detection.csv` | Contains the run command `python face_detection.py`; it is not needed to run the project |

## Troubleshooting

- If the webcam does not open, check that it is connected and available to other applications. You may need to change the camera index in `cv2.VideoCapture(0)`.
- If the cascade classifier cannot load, run the script with the project folder as the current directory and confirm the XML file is present beside the script.
