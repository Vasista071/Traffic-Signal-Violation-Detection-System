# 🚦 Traffic Signal Violation Detection System

A real-time traffic signal violation detection system using **YOLOv3**, **Darknet-53**, and **OpenCV**, integrated with a user-friendly **Tkinter GUI**. The system detects vehicles crossing red lights and marks violations visually in the video stream.

---

## 📌 Introduction

With the rapid increase in traffic congestion, ensuring safety through the enforcement of traffic rules is crucial. This project presents a real-time traffic signal violation detection system to automate the monitoring process and assist traffic authorities by detecting red-light violations accurately and efficiently.

---

## 🎯 Objectives

- Automate red-light violation detection from road footage.
- Detect and classify vehicles using deep learning.
- Provide a graphical interface for live monitoring and control.
- Enable fast, visual feedback on traffic violations.

---

## 🧠 System Overview

The system is composed of:

- **Vehicle Detection Model**: YOLOv3 (with Darknet-53)
- **Graphical User Interface (GUI)**: Built with Tkinter

### 📷 Sample Flow:
![System Flow](images/system_flow.png)

---

## 🛠️ Methodology

### 🚗 Vehicle Detection: YOLOv3 + Darknet-53

YOLOv3 detects objects in real time with high speed and accuracy.

- **Bounding Box Prediction**
- **Multi-label Classification**
- **Multi-scale Detection**
- **Darknet-53 Backbone** (53 convolutional layers + residuals)

### 🚦 Violation Detection

A **traffic line** is manually drawn on a preview frame. If a vehicle crosses the line while the signal is red, the system flags it as a violation.

- Vehicles are marked with a **green box**
- Violators are flagged with a **blue box**

---

## 🧪 Implementation

### 🧠 Core Libraries:

- `OpenCV` for image and video processing
- `TensorFlow` for deep learning integration
- `Tkinter` for GUI components

### 🖼 GUI Screenshots

#### 1. File Manager – Load Video
![File Manager](images/gui_open.png)

#### 2. Drawing Region of Interest (Signal Line)
![ROI](images/gui_roi.png)

#### 3. Console Output – Line Coordinates
![Console](images/gui_console.png)

#### 4. Frame Output with Violation Detection
![Detection](images/gui_output.png)

### 📂 Output

- Frame-wise detection shown in GUI
- `output.mp4` saved in `Resources/output/`

---

## 🔄 Software Flow

![Software Flow](images/software_flow.png)

---

## ✅ Results

- Successfully detected red-light violations in real-time
- Detected vehicles were accurately classified and tracked
- Bounding boxes change color based on violation status
- User-friendly GUI makes operation seamless for administrators

---

## 💡 Future Improvements

- 🔍 Add **License Plate Detection** using OCR
- 🚀 Improve speed using GPU acceleration
- 📊 Integrate a violation log/report generator
- 🔁 Handle multiple frames/videos in queue
- 🧠 Explore lightweight models for edge deployment

---

## 📎 References

1. G. Ou et al., "Real Time Vehicular Traffic Violation Detection," IEEE/WIC/ACM, 2012.
2. X. Wang et al., "A Video-based Traffic Violation Detection System," MEC, 2013.
3. J. Redmon & A. Farhadi, "YOLOv3: An Incremental Improvement", arXiv, 2018.

---

## 👨‍💻 Author

**Vasista sowrya vardhan reddy**  
B.Tech AI Engineering  
Amrita Vishwa Vidyapeetham  
📫 [vasista071@gmail.com](mailto:vasista071@gmail.com)

---


