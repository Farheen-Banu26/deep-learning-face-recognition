# AI Master Face Recognition Project

This project implements **Face Recognition using Artificial Intelligence and Computer Vision** techniques.  
It follows the same workflow and concepts taught in the webinar session.

---

## 📌 Project Overview

The system captures face images, extracts deep learning–based facial features, trains a machine learning model, and performs **real-time face recognition** using a webcam.

---

## 🧠 Technologies Used

- Python  
- OpenCV  
- Deep Learning (DNN)  
- Machine Learning (SVM)  
- Haar Cascade  
- OpenFace Embeddings  

---

## 📂 Project Structure

AI_MASTER_FACE_RECOGNITION/
├── dataset/
├── model/
│ ├── deploy.prototxt
│ ├── res10_300x300_ssd_iter_140000.caffemodel
├── output/
├── dataset_capture.py
├── extract_embeddings.py
├── train_model.py
├── recognize.py
├── openface_nn4.small2.v1.t7


---

## ⚙️ How the Project Works

1. **Dataset Capture**  
   Captures face images using webcam and stores them in the dataset folder.

2. **Feature Extraction**  
   Extracts facial embeddings using a deep learning model.

3. **Model Training**  
   Trains an SVM classifier on extracted embeddings.

4. **Real-Time Recognition**  
   Detects and recognizes faces from live video stream.

---

## ▶️ How to Run the Project

### 1️⃣ Install Dependencies
```bash
pip install opencv-python imutils numpy scikit-learn
2️⃣ Run Scripts in Order
python dataset_capture.py
python extract_embeddings.py
python train_model.py
python recognize.py

🎯 Applications
Attendance systems

Security systems

Smart surveillance

Identity verification

⚠️ Limitations
Sensitive to lighting conditions

Performance depends on camera quality

🚀 Future Enhancements
Multiple face recognition

Masked face recognition

Cloud-based storage

Mobile integration

