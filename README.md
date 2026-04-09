# 🌿 Creating A Virtual Garden

> AI-powered interactive virtual garden platform with real-time plant detection using YOLOv5, immersive 2D/3D visualization using React & Three.js, an intelligent plant-care chatbot, and a scalable MERN Stack backend.

![Tech](https://img.shields.io/badge/Stack-MERN-1D9E75?style=flat)
![AI](https://img.shields.io/badge/AI-YOLOv5-7F77DD?style=flat)
![3D](https://img.shields.io/badge/3D-Three.js-378ADD?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-1D9E75?style=flat)

---

## 📌 Overview

Creating A Virtual Garden is a full-stack AI-integrated web application that lets users upload images of real gardens, detect and classify plants using a YOLOv5 computer vision model, and visualize them in an interactive 2D/3D environment. The platform also features an AI chatbot for plant care guidance and a dedicated medicinal plant identification module.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 AI Plant Detection | YOLOv5 model detects & classifies plants from uploaded images in real time |
| 🌐 3D Visualization | Explore garden in immersive Three.js 3D environment |
| 🗺️ 2D Layout Designer | Drag-and-drop garden planner with snap-to-grid |
| 🤖 AI Chatbot | Plant care, gardening techniques & medicinal plant Q&A |
| 🌿 Medicinal Plant Module | Dedicated module for identifying medicinal plants |
| 💾 Persistent Storage | Garden layouts & AI results saved to MongoDB |

---

## 🏗️ System Architecture

```
React.js + Three.js  →  Node.js/Express API  →  Python/YOLOv5 AI Service  →  MongoDB
     (Frontend)              (Backend)                 (AI Microservice)        (Database)
```

---

## 🛠️ Tech Stack

**Frontend:** React.js · Three.js · HTML5 · CSS3 · JavaScript · Axios
**Backend:** Node.js · Express.js · REST APIs · Middleware
**AI/ML:** Python · YOLOv5 · OpenCV · Flask
**Database:** MongoDB
**Tools:** Git · Postman · VS Code

---

## 📁 Folder Structure

```
creating-a-virtual-garden/
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── Garden2D/
│       │   ├── Garden3D/
│       │   └── Chatbot/
│       ├── pages/
│       ├── services/
│       └── styles/
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── middleware/
│
└── ai-service/
    ├── detect.py
    ├── model/
    └── requirements.txt
```

---

## ▶️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Darshan7484/creating-a-virtual-garden.git
cd creating-a-virtual-garden
```

### 2. Start the frontend
```bash
cd frontend
npm install
npm start
```

### 3. Start the backend
```bash
cd backend
npm install
node server.js
```

### 4. Start the AI service
```bash
cd ai-service
pip install -r requirements.txt
python detect.py
```

### 5. Environment variables
Create a `.env` file inside `backend/`:
```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
AI_SERVICE_URL=http://localhost:5001
```

---

## 📸 Screenshots

> Add screenshots of the 3D garden view, plant detection output, and chatbot here.

---

## 🔮 Future Improvements

- User authentication & personal garden profiles
- More plant species in the YOLOv5 training dataset
- AR (Augmented Reality) garden preview mode
- Mobile-responsive PWA version

---

## 👤 Author

**Darshan S**
- GitHub: [@Darshan7484](https://github.com/Darshan7484)
- LinkedIn: [darshan-s-75893b24b](https://linkedin.com/in/darshan-s-75893b24b)
- Email: darshandarahu044@gmail.com

---

## 📜 License

This project is licensed under the MIT License.
