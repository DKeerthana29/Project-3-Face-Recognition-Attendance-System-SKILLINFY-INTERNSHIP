# Project-3-Face-Recognition-Attendance-System-SKILLINFY-INTERNSHIP
Building an AI tool to mark attendance using facial recognition from webcam input.


# Face Recognition Attendance System

## Project Description
The **Face Recognition Attendance System** is an AI-powered computer vision application that automatically marks student attendance using facial recognition through webcam input.

The system captures live video feed, detects faces in real time, identifies registered individuals using a trained facial recognition model, and records attendance in a CSV file.

This project demonstrates the practical implementation of **Artificial Intelligence, Computer Vision, and Real-Time Automation** for educational and organizational attendance management.

---

## Objective
The primary objective of this project is to build an intelligent attendance management system that:

- Detects faces in real time
- Recognizes registered users
- Automatically marks attendance
- Eliminates manual attendance tracking
- Improves efficiency and accuracy

---

## Features

### Real-Time Face Detection
Detects human faces through webcam feed.

### Face Recognition
Identifies individuals using trained facial data.

### Automatic Attendance Marking
Records attendance automatically.

### CSV-Based Attendance Storage
Stores attendance data in CSV format.

### Fast Processing
Processes video frames in real time.

### Contactless Attendance
Reduces manual intervention.

---

## Technologies Used

- **Python**
- **OpenCV**
- **Face Recognition Library**
- **NumPy**
- **Pandas**
- **CSV File Handling**

---

## Concepts & Skills Learned

This project covers:

- Computer Vision
- Face Detection
- Face Encoding
- Deep Learning-based Recognition
- Real-Time Video Processing
- Attendance Automation
- Data Recording Systems

---

## System Workflow

### Step 1: Register Known Faces
Images of authorized users are stored in the dataset.

---

### Step 2: Face Encoding
The system extracts unique facial features.

These encodings act as identity signatures.

---

### Step 3: Webcam Activation
The webcam captures live video feed.

---

### Step 4: Face Detection
Faces are detected in each frame using OpenCV.

---

### Step 5: Face Recognition
Detected faces are compared with stored encodings.

---

### Step 6: Identity Matching
If a match is found, the person is identified.

---

### Step 7: Attendance Marking
The recognized user's attendance is recorded.

The CSV file stores:

- Name
- Date
- Time
- Attendance Status

---

## Project Structure

```plaintext
Face-Recognition-Attendance-System/
│
├── dataset/
│   ├── student1.jpg
│   ├── student2.jpg
│
├── attendance/
│   └── attendance.csv
│
├── src/
│   ├── encode_faces.py
│   ├── recognize.py
│   ├── attendance.py
│
├── app.py
├── requirements.txt
└── README.md
```

---

## Installation Guide

### Clone the Repository

```bash
git clone https://github.com/yourusername/Face-Recognition-Attendance-System.git
```

---

### Navigate to Project Directory

```bash
cd Face-Recognition-Attendance-System
```

---

### Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## Running the Project

### Start the Attendance System

```bash
python app.py
```

---

## How It Works

### Register Faces
Add clear images of registered individuals in the dataset folder.

---

### Train Encodings
Generate face encodings from images.

---

### Launch Recognition System
Start webcam-based recognition.

---

### Mark Attendance
Attendance is automatically saved.

---

## Sample Attendance CSV Output

| Name | Date | Time | Status |
|------|------|------|--------|
| John | 2026-05-02 | 09:05 AM | Present |
| Alice | 2026-05-02 | 09:06 AM | Present |

---

## Sample Execution

**System detects face**

↓

**Matches stored encoding**

↓

**Displays name on screen**

↓

**Marks attendance automatically**

---

## Face Detection Techniques Used

### Haar Cascade Classifier
Used for detecting faces quickly.

Advantages:
- Fast
- Lightweight
- Suitable for real-time applications

---

### Deep Learning Face Recognition
Used for identifying individual faces accurately.

Advantages:
- High accuracy
- Better feature extraction
- Robust matching

---

## Future Enhancements

This project can be improved by adding:

### Cloud Database Integration
Store attendance online.

---

### Mobile App Integration
Access attendance remotely.

---

### Voice Alerts
Announce recognized names.

---

### Dashboard Analytics
Visualize attendance trends.

---

### Anti-Spoofing Detection
Prevent fake photo-based attendance.

---

### Multi-Camera Support
Monitor multiple classrooms.

---

## Learning Outcomes

Through this project, you will learn:

- Real-time computer vision implementation
- Face recognition techniques
- Image preprocessing
- Webcam integration
- Attendance automation
- AI-powered identity recognition

---

## Applications

This system can be used in:

- Schools
- Colleges
- Offices
- Training Institutes
- Secure Access Systems

---

## Challenges Faced

Some common challenges include:

- Lighting variations
- Face angle differences
- Webcam quality issues
- Recognition accuracy optimization

---

## Contribution

Contributions are welcome.

Steps:

1. Fork repository
2. Create branch
3. Make improvements
4. Submit pull request

---

## License

This project is developed for **educational and academic purposes**.

---

## Acknowledgement

Developed as part of an academic AI project to demonstrate real-time face recognition and attendance automation.

---

## Author

**Dondluru Keerthana**  
B.Tech CSE (AI)  
Amrita Vishwa Vidyapeetham
