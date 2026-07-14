# Real-Time AI Gym Trainer

*Developed an interactive AI fitness application leveraging computer vision and LLMs for real-time user coaching. (Self Project - Mar '26)*

## 🚀 Key Features & Achievements

* **Real-Time Pose Detection:** Captured live video feeds via **WebRTC** and implemented real-time spatial pose detection using **MediaPipe** and **OpenCV**, successfully sustaining a continuous processing speed of **24+ FPS** on standard user hardware.
* **Intelligent Form Correction:** Engineered custom rule-based AI logic for rep counting and form correction across 3 core exercises, achieving **95% accuracy** in fault identification.
* **Performance Tracking:** Tracked historical user performance metrics using **SQLite**.
* **Dynamic Audio Coaching:** Integrated an **LLM API** to provide dynamic coaching feedback with **gTTS** voice output under **1.2s latency**.
* **Full-Stack Deployment:** Successfully deployed the interactive full-stack web interface using **Streamlit** for seamless user access.

## 🛠️ Tech Stack

* **Computer Vision:** OpenCV, MediaPipe
* **Web Framework & Streaming:** Streamlit, WebRTC
* **AI & Audio:** LLM API, gTTS (Google Text-to-Speech)
* **Database:** SQLite
