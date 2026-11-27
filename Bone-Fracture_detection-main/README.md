# 🦴 Bone Fracture Detection System

Bone Fracture Detection System is an AI-powered web application that detects bone fractures from X-ray images using **Convolutional Neural Networks (CNN)**. The application leverages deep learning to analyze uploaded X-ray images and predict whether a fracture is present, providing fast and accurate results through an easy-to-use web interface.

🌐 **Live Demo:**  
https://bone-fracture-detection-5ivv.vercel.app/

---

## 🚀 About the Project

Bone Fracture Detection System is designed to assist in the preliminary analysis of bone X-ray images using Artificial Intelligence. The application uses a **pre-trained CNN model** built with **TensorFlow** and **Keras** to classify X-ray images as fractured or non-fractured. Image preprocessing is performed using **OpenCV** to improve prediction accuracy before the image is passed to the deep learning model.

The frontend provides a simple interface where users can upload an X-ray image, while the Python backend processes the image, runs the AI model, and displays the prediction in real time.

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask
- TensorFlow
- Keras
- OpenCV
- NumPy

### AI & Machine Learning
- Convolutional Neural Network (CNN)
- Image Classification
- Deep Learning
- Image Preprocessing

---

## 📁 Project Structure

```
Bone-Fracture-Detection/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── assets/
│   └── images/
│
├── backend/
│   ├── app.py
│   ├── model/
│   │   └── fracture_model.h5
│   ├── routes/
│   ├── utils/
│   ├── static/
│   ├── templates/
│   ├── uploads/
│   ├── requirements.txt
│   └── prediction.py
│
├── dataset/
├── README.md
└── .gitignore
```

---

## ✨ Features

- Upload bone X-ray images for analysis
- AI-based fracture detection using CNN
- Real-time prediction results
- Image preprocessing with OpenCV
- Secure Python Flask backend
- Fast and responsive web interface
- User-friendly design
- Deep learning-powered image classification

---

## 🖥️ Frontend

The frontend is developed using **HTML**, **CSS**, and **JavaScript**, providing an intuitive interface for users to upload X-ray images and view prediction results. It communicates with the Flask backend through API requests.

---

## ⚙️ Backend

The backend is built using **Python** and **Flask**. It handles image uploads, preprocesses X-ray images using **OpenCV**, loads the trained **TensorFlow/Keras CNN model**, performs fracture prediction, and returns the result to the frontend.

---

## 🤖 AI Model

The fracture detection model is based on a **Convolutional Neural Network (CNN)** trained on labeled bone X-ray images.

The AI pipeline includes:

- Image upload
- Image preprocessing using OpenCV
- Image resizing and normalization
- CNN-based feature extraction
- Fracture classification using TensorFlow/Keras
- Prediction result returned to the web application

---

## 👨‍💻 Developed By

**Sricharan Goud**

- 🌐 Portfolio: https://sricharangoud.github.io/Personal_Portfolio/
- 💻 GitHub: https://github.com/sricharangoud

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
