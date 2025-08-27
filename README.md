# MediVision: Real-Time Medicine Detection with OCR

##  Overview
MediVision is a real-time medicine detection and text recognition system built with **YOLOv8** for object detection and **EasyOCR** for text extraction. The system captures live webcam feed, detects medicines using a custom-trained YOLOv8 model, and overlays recognized text (medicine names, expiry dates, etc.) directly on the video stream.

---

## Features
- Real-time medicine detection using **YOLOv8**.  
- **OCR text extraction** (EasyOCR) for identifying medicine details.  
- Bounding boxes and labels drawn using **Supervision** annotators.  
- Integrated **live webcam feed** with detection and recognition overlays.  
- High accuracy on custom dataset (YOLOv8 model achieved **83% accuracy**).  

---
---

## Tech Stack
- **Deep Learning Framework**: PyTorch (via Ultralytics YOLOv8)  
- **Object Detection**: YOLOv8  
- **OCR Engine**: EasyOCR  
- **Annotation & Visualization**: Supervision, OpenCV  
- **Programming Language**: Python  

---

## Model Performance
- **Accuracy:** 83%  
- **Precision:** 0.84  
- **Recall:** 0.81  
- **F1-Score:** 0.82  

---

## Installation & Usage

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/MediVision.git
cd MediVision

Install Dependencies

pip install -r requirements.txt

requirements.txt should include:

ultralytics
easyocr
opencv-python
supervision
torch

Run the Application
python detect_medicine.py


Press ESC to close the webcam window.

Demo Workflow

Open webcam feed.

Detect medicine packaging with YOLOv8.

Apply EasyOCR to extract text (e.g., medicine name, expiry).

Overlay bounding boxes + text on video stream.

 Code Explanation

YOLOv8 model (medmodel1.pt) detects medicines in each video frame.

EasyOCR extracts text from detected regions.

Supervision annotators add bounding boxes and labels for visualization.

Output video feed is resized to 1920x1080 for display.


