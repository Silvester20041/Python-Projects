# Python Projects

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5-5C3EE8?style=flat&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1.11-EE4C2C?style=flat&logo=pytorch&logoColor=white)

A collection of Python projects focused on Computer Vision, Machine Learning, and Automation.

---

## Projects

### 1. Automatic License Plate Recognition

Real-time license plate detection and recognition using **YOLOv5** and **EasyOCR**.

| Component | Technology |
|-----------|------------|
| Detection | YOLOv5 (custom trained) |
| OCR | EasyOCR |
| Image Processing | OpenCV |
| Deep Learning | PyTorch |

**Features:**
- Detect license plates from images and video
- Real-time webcam detection
- Custom trained YOLOv5 model for Indian number plates
- Text extraction using EasyOCR

**Run:**
```bash
cd numberplaterecognition-main/numberplaterecognition-main
pip install -r requirements.txt
python deploy.py
```

---

### 2. Real-Time Object Detection

Real-time object detection using **MobileNet SSD** and OpenCV's deep learning module.

| Component | Technology |
|-----------|------------|
| Model | MobileNet SSD (Caffe) |
| Framework | OpenCV DNN |
| Input | Webcam / Video stream |

**Features:**
- Detects 20 object classes (person, car, dog, cat, etc.)
- Real-time webcam detection
- FPS counter for performance monitoring

**Run:**
```bash
pip install opencv-python imutils numpy
python real_time_object_detection.py
```

---

### 3. Weather Fetcher

Fetch real-time weather data using APIs.

**Tech:** Python, Requests API

---

### 4. Payment Interface

Payment integration interface built with Python.

**Tech:** Python, API Integration

---

### 5. CV Projects

Collection of computer vision experiments and utilities.

**Tech:** Python, OpenCV

---

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Language | Python 3.10 |
| Deep Learning | PyTorch, YOLOv5, MobileNet SSD |
| Computer Vision | OpenCV, EasyOCR |
| Libraries | NumPy, Matplotlib, Pillow |
| API | Requests |

## Installation

```bash
git clone https://github.com/Silvester20041/Python-Projects.git
cd Python-Projects
pip install -r requirements.txt
```

## Author

**Silvester** - [GitHub](https://github.com/Silvester20041)
