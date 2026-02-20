# Advanced Computer Programming – Course Project

A Python-based Computer Vision application built with OpenCV and PyQt5. The project demonstrates several image and video processing techniques through an interactive graphical user interface.

> **Group 1 | Members: 12, 21, 22, 23, 25**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Module Descriptions](#module-descriptions)

---

## Project Overview

This project explores the capabilities of **OpenCV** (Open Source Computer Vision Library) and demonstrates how Computer Vision simplifies real-world tasks such as object detection, tracking, image filtering, and lane detection. The application provides a PyQt5 GUI that serves as a launcher for six independent Computer Vision modules.

The entry point (`ACproject.py`) displays an animated Koch snowflake splash screen before launching the main application window (`acp.py`).

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Color Thresholding** | Real-time HSV color-space thresholding with interactive trackbars |
| 2 | **Shape Detection** | Detects and labels geometric shapes (circles, rectangles, triangles, etc.) in images |
| 3 | **Face & Eye Detection** | Real-time face and eye detection via Haar Cascade classifiers |
| 4 | **Hough Lines Detection** | Detects lane lines in a video using the Probabilistic Hough Transform |
| 5 | **Filters in OpenCV** | Applies Gamma Correction, Connected-Component Segmentation, and blurring filters (Averaging, Gaussian, Median, Bilateral) |
| 6 | **Object Tracking** | Real-time object tracking using three OpenCV trackers: CSRT, KCF, and MOSSE |

---

## Project Structure

```
CourseProject_ACP-CP-/
│
├── ACproject.py          # Entry point – Koch snowflake animation, then launches acp.py
├── acp.py                # Main PyQt5 application window (feature launcher)
├── OtherWindow.py        # Sub-window for Object Tracking (CSRT / KCF / MOSSE)
├── acpx.py               # Sub-window for Filters (Gamma, Segmentation, Blurring)
│
├── ct.py                 # Color Thresholding using HSV trackbars
├── detect_shapes.py      # Shape Detection using contour analysis
├── face.py               # Face & Eye Detection using Haar Cascades
├── solution.py           # Hough Lines lane detection (standalone script)
│
├── gammaCorrection.py    # Gamma / brightness-contrast correction filter
├── segmentation.py       # Image segmentation via Connected Components Analysis
├── filter.py             # Blurring filters: Averaging, Gaussian, Median, Bilateral
│
├── csrt.py               # Object tracking using the CSRT tracker
├── kcf.py                # Object tracking using the KCF tracker
├── mosse.py              # Object tracking using the MOSSE tracker
│
├── adjust_gamma.py       # Standalone script – batch gamma correction on an image
├── yellowFlare.py        # Advanced pipeline for yellow-flare detection in video
│
├── haarcascade_frontalface_default.xml  # Haar Cascade model – face detection
├── haarcascade_eye.xml                  # Haar Cascade model – eye detection
│
├── image1.png            # Sample input image (shape detection / segmentation)
├── image2.png            # Sample input image
├── example_01.png        # Sample image for filter demonstration
├── example_02.png        # Sample image
├── filter.jpg / filter.png              # Sample images for filter module
├── xray.jpg              # Sample X-ray image for gamma correction
├── input.mp4             # Sample video for Hough Lines lane detection
│
└── Report_ACP_G1_12,21,22,23,25.pdf    # Full project report
```

---

## Prerequisites

- Python 3.7 or higher
- A webcam (required for Color Thresholding, Face Detection, and Object Tracking modules)

### Python Libraries

| Library | Purpose |
|---------|---------|
| `opencv-python` (`cv2`) | Core Computer Vision operations |
| `opencv-contrib-python` | Extended OpenCV trackers (CSRT, KCF, MOSSE) |
| `PyQt5` | GUI framework |
| `numpy` | Numerical computing |
| `matplotlib` | Plotting and image display |
| `imutils` | Convenience functions for OpenCV |

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/akulka404/CourseProject_ACP-CP-.git
   cd CourseProject_ACP-CP-
   ```

2. **Install the required dependencies**

   ```bash
   pip install opencv-python opencv-contrib-python PyQt5 numpy matplotlib imutils
   ```

---

## Usage

### Run the full application

```bash
python ACproject.py
```

This plays the startup animation (Koch snowflake) and then opens the main GUI window.

### Run the main GUI directly

```bash
python acp.py
```

The main window presents six buttons. Click any button to launch the corresponding module:

- **Color Thresholding using OpenCV** – opens a live webcam feed with HSV sliders.
- **Shape detection using OpenCV** – processes `image1.png` and labels detected shapes.
- **Detection using haar-cascade** – opens a live webcam feed and draws bounding boxes around detected faces and eyes.
- **Hough Lines detection** – processes `input.mp4` and overlays detected lane lines.
- **Filters in OpenCV and their effect on images** – opens a sub-window with three filter options (Gamma, Segmentation, Blurring).
- **Tracking using OpenCV** – opens a sub-window to choose a tracker (CSRT, KCF, or MOSSE) for live webcam object tracking.

### Run individual modules directly

```bash
python ct.py               # Color Thresholding
python detect_shapes.py    # Shape Detection
python face.py             # Face & Eye Detection
python solution.py         # Hough Lines (processes input.mp4)
python gammaCorrection.py  # Gamma Correction (processes xray.jpg)
python segmentation.py     # Segmentation (processes image1.png)
python filter.py           # Blurring Filters (processes example_01.png)
python csrt.py             # CSRT Object Tracker
python kcf.py              # KCF Object Tracker
python mosse.py            # MOSSE Object Tracker
```

---

## Module Descriptions

### Color Thresholding (`ct.py`)
Converts a live webcam frame to HSV color space and applies an adjustable `inRange` threshold. Six trackbars control the lower and upper bounds of the H, S, and V channels, allowing real-time isolation of objects by color.

### Shape Detection (`detect_shapes.py`)
Reads `image1.png`, applies Gaussian blur and binary thresholding, finds contours, and classifies each contour as a known geometric shape using the `pyimagesearch` `ShapeDetector` helper. The detected shape name is drawn at the centroid of each contour.

### Face & Eye Detection (`face.py`)
Uses pre-trained Haar Cascade classifiers (`haarcascade_frontalface_default.xml` and `haarcascade_eye.xml`) to detect faces (blue rectangle) and eyes (green rectangle) in each frame of a live webcam stream.

### Hough Lines Detection (`solution.py` / inline in `acp.py`)
Reads `input.mp4`, applies Canny edge detection, masks a triangular region of interest, and runs the Probabilistic Hough Transform (`HoughLinesP`). Left and right lane lines are averaged and drawn on the original frame in green.

### Filters in OpenCV (`filter.py`, `gammaCorrection.py`, `segmentation.py`)
- **Gamma Correction** – applies a linear brightness/contrast transform (`α·p + β`) to `xray.jpg`.
- **Segmentation** – converts `image1.png` to grayscale via XYZ color space, applies Otsu thresholding and median blur, then counts and visualizes connected components.
- **Blurring Filters** – demonstrates Averaging (custom kernel), Gaussian Blur, Median Blur, and Bilateral Filter on `example_01.png`.

### Object Tracking (`csrt.py`, `kcf.py`, `mosse.py`)
Each script starts a webcam stream. Press **S** to draw a bounding box around the object to track; the chosen tracker (CSRT, KCF, or MOSSE) then follows the object in subsequent frames. Press **Q** to quit. The FPS and tracking success status are overlaid on the frame.
