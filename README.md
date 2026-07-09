<div align="center">
  <h1>✋ Hand Sign Detection with Real-Time Video Calling (ISL) 🎥</h1>
  <p><strong>A Computer Vision & WebRTC Communication Platform for Indian Sign Language (ISL)</strong></p>

  <p>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python" alt="Language" /></a>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-orange?style=for-the-badge&logo=tensorflow" alt="Framework" /></a>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Video%20SDK-Agora%20AI-red?style=for-the-badge&logo=agora" alt="Video SDK" /></a>
  </p>
</div>

---

## 📌 Table of Contents
* [Overview & Problem Statement](#-overview--problem-statement)
* [System Architecture](#-system-architecture)
* [Key Features](#-key-features)
* [Tech Stack & Technologies Used](#-tech-stack--technologies-used)
* [Installation & Config](#-installation--config)
* [Running the App](#-running-the-app)
* [Dataset & Neural Network Model](#-dataset--neural-network-model)
* [Use Case & Future Scope](#-use-case--future-scope)
* [Authors](#-authors)
* [License](#-license)

---

## 🔍 Overview & Problem Statement

Sign language is a visual language essential for communication, but most modern video calling platforms lack automated translation tools. 

This project bridges the gap for **deaf and mute individuals** by implementing a real-time **Indian Sign Language (ISL)** hand gesture translation system and embedding it directly into a live, low-latency video streaming environment powered by **Agora AI**.

---

## 🏗️ System Architecture

```
                                +-------------------+
                                |   Webcam Input    |
                                +---------+---------+
                                          |
                                          v
                                +---------+---------+
                                |  MediaPipe Hand   |
                                |   Landmarking     |
                                +---------+---------+
                                          |
                                          v
                                +---------+---------+
                                | TensorFlow Model  |
                                |  Classification   |
                                +---------+---------+
                                          |
                                          v
                                +---------+---------+
                                | Live Agora Video  |
                                |  Channel Overlay  |
                                +-------------------+
```

---

## ✨ Key Features
* 📷 **Real-Time Hand Tracking:** Leverages Google MediaPipe to map hand landmarks across frame feeds.
* 🧠 **Neural Sign Translation:** Integrates a deep-learning classifier that maps landmark coordinates to letters/words at **82% accuracy**.
* 🗣️ **Live Text Overlay:** Embeds the translated text directly onto the active video calling feed without lag.
* ⚡ **Integrated Agora Calling:** Built-in connection capabilities for multi-user channels.

---

## 🛠️ Tech Stack & Technologies Used

### 💻 Software Specs
* **Languages:** Python (v3.9+)
* **Libraries:** OpenCV, Google MediaPipe, NumPy, TensorFlow, Keras
* **Communication:** Agora WebRTC SDK
* **Utilities:** Serialization and Serial IO helpers

### ⚙️ Hardware Specs
* Standard PC/Laptop with a webcam.
* Network access to link with Agora WebRTC servers.

---

## 📥 Installation & Config

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform.git
cd Hand-sign-detection-integrated-with-Video-calling-platform
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Setup Agora API Credentials
1. Register on [Agora.io](https://www.agora.io) and create a developer project.
2. Edit the channel configs in `agora_call.py`:
   ```python
   APP_ID = "YOUR_AGORA_APP_ID"
   TOKEN = "YOUR_TEMPORARY_TOKEN"
   CHANNEL_NAME = "isl_translation_channel"
   ```

---

## 🏃‍♂️ Running the App

Run both modules concurrently to use the hand sign translation over video calls:

### Start Gesture Tracking
```bash
python detect.py
```

### Start Video Call Session
```bash
python agora_call.py
```

---

## 📊 Dataset & Neural Network Model
* **Data Source:** Custom-curated dataset containing normalized coordinates of Indian Sign Language (ISL) hand shapes.
* **Architecture:** Multi-layered Artificial Neural Network (ANN) that processes 21 landmark points (x, y, z dimensions).
* **Performance:** Evaluated at a **82% inference accuracy** with low latency.

---

## 🎯 Use Case & Future Scope
* **Accessible Conferencing:** Aids remote learning and work meetings for deaf/mute team members.
* **Audio Synthesis:** Future plans include text-to-speech engine integration for vocalized outputs.
* **Sentence Translation:** Upgrading the classifier from letter gestures to continuous phrase sequence recognition (using LSTMs/Transformers).

---

## ✍️ Authors
* **Neha Raj** - Lead Project Architect
* **Ashwin Suresh** - Project Collaborator

---

## 📜 License
This project is for educational and research purposes.

---

<div align="center">
  <h2>🤝 Connect with Me</h2>
  <p>Feel free to reach out for collaborations, queries, or just to say hi!</p>
  <a href="https://github.com/neharaj123346"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/neha-raj-528193286"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:neharaj03.rhythm@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
</div>
