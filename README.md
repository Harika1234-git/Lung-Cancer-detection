# 🫁Hybrid Deep Learning Framework for Automated Lung Cancer Diagnosis

An AI-powered web application that assists in the early detection of lung cancer by analyzing CT scan and Chest X-ray images using a Hybrid Deep Learning framework. The system combines **InceptionV3** and **Vision Transformer (ViT)** to classify medical images into **Normal**, **Benign**, or **Malignant** with real-time predictions and confidence scores.

---

# 🧰 Tech Stack

**Frontend:** HTML5, CSS3, JavaScript, Bootstrap

**Backend:** Python, Flask

**Deep Learning:** TensorFlow, Keras

**Models:** InceptionV3 + Vision Transformer (ViT)

**Database:** SQLite3

**Image Processing:** OpenCV, NumPy

**Visualization:** Matplotlib

**Development Tools:** VS Code, Jupyter Notebook, Google Colab

---

# 👨‍⚕️ User Roles

### 👤 User
- Register and Login
- Upload CT Scan / X-ray images
- View prediction results
- Check prediction history

### 🤖 AI Model
- Preprocess uploaded images
- Perform classification
- Generate confidence scores
- Store prediction history

---

# ✨ Key Features

🔐 Secure User Authentication

🫁 Lung Cancer Detection using CT Scan & Chest X-ray Images

🤖 Hybrid Deep Learning Model (InceptionV3 + Vision Transformer)

📤 Image Upload with Automated Preprocessing

📊 Predicts:
- Normal
- Benign
- Malignant

📈 Displays Prediction Confidence Score

📋 Prediction History Dashboard

⚡ Real-Time AI Inference

📱 Responsive Web Interface

---

# 🧠 Deep Learning Architecture

The system integrates multiple deep learning techniques:

✅ InceptionV3 for local and multi-scale feature extraction

✅ Vision Transformer (ViT) for capturing global contextual information

✅ Automated Image Preprocessing using OpenCV

✅ Ensemble Prediction Strategy for improved classification accuracy

---

# 📂 Project Structure

```text
Lung-Cancer-Detection/

├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── uploads/

├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── predict.html
│   ├── history.html
│   └── result.html

├── model/
│   ├── inceptionv3_model.h5
│   ├── vit_model.h5
│   └── hybrid_model.h5

├── database/
│   └── lung_cancer.db

├── app.py

├── predict.py

├── train.py

├── requirements.txt

├── README.md

└── screenshots/
```

---

# 🚀 Installation & Setup Guide

This project uses Flask as the backend and a Hybrid Deep Learning model for lung cancer detection.

## 🧰 Prerequisites

✅ Python 3.8+

✅ VS Code

✅ TensorFlow

✅ OpenCV

✅ NumPy

✅ SQLite3

---

## ⚙️ Installation Steps

```bash
# Step 1: Clone the Repository
git clone https://github.com/your-username/Lung-Cancer-Detection.git

# Step 2: Navigate to Project Folder
cd Lung-Cancer-Detection

# Step 3: Install Required Packages
pip install -r requirements.txt

# Step 4: Run the Flask Application
python app.py
```

Open the application in your browser:

```
http://127.0.0.1:5000/
```

---

# 📊 Workflow

1️⃣ User Login

2️⃣ Upload CT Scan or Chest X-ray Image

3️⃣ Image Preprocessing

4️⃣ Feature Extraction using InceptionV3

5️⃣ Global Context Learning using Vision Transformer

6️⃣ AI Prediction

7️⃣ Display Result with Confidence Score

8️⃣ Save Prediction History

---

# 📸 Output Screenshots

| Screen | Screenshot |
|---------|------------|
| Home Page | home.png |
| User Login | login.png |
| Dashboard | dashboard.png |
| Upload Image | upload.png |
| Prediction Result | prediction.png |
| Prediction History | history.png |

> Store all screenshots inside the **screenshots/** folder.

---

# 📈 Model Performance

✔ High Classification Accuracy

✔ Precision

✔ Recall

✔ F1-Score

✔ Real-Time Prediction

✔ Confidence Score Generation

---

# 🎯 Prediction Classes

🟢 Normal

🟡 Benign

🔴 Malignant

---

# ✅ Advantages

✔ Hybrid Deep Learning improves prediction accuracy

✔ Early detection of lung cancer

✔ Reduces manual diagnosis errors

✔ Faster diagnosis through real-time inference

✔ User-friendly web interface

✔ Secure prediction history management

---

# 💡 Future Enhancements

💳 Hospital Information System (HIS) Integration

📱 Android & iOS Mobile Application

☁️ Cloud Deployment

📊 Explainable AI (Grad-CAM Heatmaps)

🫁 Multi-Disease Detection (Pneumonia, Tuberculosis, COVID-19)

🔬 3D CT Scan Analysis

---

# 🙋‍♀️ Author

### 👩‍💻 Harika Bandla

📧 Email: **bandlaharika1999@gmail.com**

🔗 GitHub: https://github.com/Harika1234-git

🔗 LinkedIn: https://linkedin.com/in/bandla-harika-0794a5347

---

# 📄 License

This project is licensed under the **MIT License**.
