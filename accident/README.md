# 🚨 AI-Based Road Accident Detection System

## 📌 Overview

The AI-Based Road Accident Detection System is a computer vision project designed to detect possible road accidents from traffic video footage.

The system uses YOLO-based object detection to identify vehicles such as cars, buses, trucks, and motorcycles. It then analyzes the positions and overlap of detected vehicles to identify possible collision events.

When a possible accident is detected, the system generates a visual warning and saves an accident frame for further analysis.

## 🎯 Objectives

* Detect vehicles automatically from traffic videos.
* Monitor interactions between vehicles.
* Identify possible collision events.
* Generate an accident warning.
* Save accident evidence.
* Provide a foundation for real-time traffic monitoring.

## ✨ Features

* Vehicle detection using YOLO.
* Road traffic video processing.
* Collision analysis.
* Accident warning.
* Accident frame extraction.
* Processed video generation.
* Simple and easy-to-understand implementation.

## 🛠️ Technologies Used

* Python
* OpenCV
* YOLO
* Ultralytics
* NumPy
* Computer Vision
* Deep Learning

## 📂 Project Structure

```text
AI-Road-Accident-Detection/
│
├── main.py
├── requirements.txt
├── README.md
│
├── models/
│   └── yolov8n.pt
│
├── input/
│   └── traffic.mp4
│
├── output/
│   ├── accident_detected.jpg
│   └── result.mp4
│
└── screenshots/
    └── detection.png
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/AI-Road-Accident-Detection.git
```

Open the project directory:

```bash
cd AI-Road-Accident-Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Running the Project

Place the traffic video inside:

```text
input/traffic.mp4
```

Run:

```bash
python main.py
```

Press `Q` to stop the program.

## 🔄 System Workflow

```text
Traffic Video
      ↓
Frame Extraction
      ↓
YOLO Vehicle Detection
      ↓
Vehicle Position Analysis
      ↓
Distance & IoU Calculation
      ↓
Collision Detection
      ↓
Accident Alert
      ↓
Save Evidence
```

## 📊 Sample Output

```text
========================================
AI ACCIDENT DETECTION COMPLETED
========================================

Result: Accident detected

Processed video: output/result.mp4
Accident frame: output/accident_detected.jpg
```

## 🚗 Detected Vehicles

The system can detect common vehicle categories including:

* Cars
* Motorcycles
* Buses
* Trucks

## 🌍 Applications

* Smart cities
* Highway surveillance
* Traffic monitoring
* CCTV monitoring
* Emergency response systems
* Road safety systems
* Traffic police assistance
* Incident monitoring

## ⚠️ Limitations

The prototype uses vehicle overlap and distance as indicators of a possible collision. These rules can produce false positives in crowded traffic or unusual camera conditions.

The system is intended as an educational/research prototype and should not be treated as a safety-critical emergency system without further validation.

## 🚀 Future Improvements

* Real-time CCTV integration
* DeepSORT vehicle tracking
* Dedicated accident classification model
* Speed estimation
* Accident severity classification
* GPS location extraction
* SMS/email emergency notifications
* Web dashboard
* Cloud deployment
* Edge/IoT deployment

## 📈 Expected Impact

An automated accident detection system can help reduce the time required to identify incidents from surveillance footage and can provide useful information to traffic-management and emergency-response systems.

## 👩‍💻 Author

Developed as an AI and Computer Vision academic project.

## 📜 License

This project is intended for educational and research purposes.
