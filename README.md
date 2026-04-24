# Accident Detection and Rescue System

## 📌 Overview
Road traffic accidents are a major global public safety concern. This project introduces an automated **Accident Detection and Rescue System** that leverages Computer Vision and Deep Learning to quickly and accurately identify accident scenarios from road images. By reducing reliance on manual monitoring, the system enables faster incident response and potentially saves lives.

## 🚀 Key Features
- **High Accuracy Detection:** Utilizes Deep Learning models to classify traffic images into 'Accident' or 'Non-Accident' categories.
- **Comparative Analysis:** Evaluated multiple architectures including MobileNetV2, ResNet50, and InceptionV3.
- **Web Integration:** A user-friendly Flask-based web application for image uploads and real-time predictions.
- **Incident Management:** Automatically records key details such as confidence scores, timestamps, and location data.
- **Rescue Dashboard:** A structured interface for administrators to track and manage rescue operations (Pending, Alert Sent, Resolved).

## 📊 Performance
The system was trained and tested using the **Road Accident Images Dataset (RAID)**. 
- **ResNet50:** 97% Accuracy (Selected for deployment)
- **MobileNetV2:** 90% Accuracy
- **InceptionV3:** 88% Accuracy

## 🛠️ Tech Stack
- **Languages:** Python
- **Deep Learning:** TensorFlow/Keras, CNN (ResNet50)
- **Web Framework:** Flask
- **Libraries:** OpenCV, NumPy, Pandas, Matplotlib
- **Dataset:** RAID (Kaggle)

## 📂 Project Structure
```text
├── app.py              # Flask Application
├── models/             # Pre-trained ResNet50 model weights
├── static/             # CSS, JS, and uploaded images
├── templates/          # HTML files for the web interface
├── requirements.txt    # List of dependencies
└── README.md           # Project documentation
