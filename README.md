# Vision-Based Road Surface Roughness Estimation

## 📌 Overview
This project estimates road surface roughness (Smooth, Moderate, Rough) using computer vision and machine learning. It eliminates the need for physical sensors by analyzing road images from the KITTI dataset.

---

## 🎯 Objectives
- Classify road surfaces into Smooth, Moderate, and Rough  
- Build a vision-based alternative to sensor-based systems  
- Extract meaningful texture features from images  

---

## ⚙️ Methodology

### 1. Image Preprocessing
- Convert images to grayscale  
- Apply noise reduction and contrast enhancement  
- Extract Region of Interest (ROI) focusing on road surface  

### 2. Feature Extraction
- GLCM (Gray-Level Co-occurrence Matrix) features  
- Gabor filter-based texture features  
- Statistical features (mean, variance, entropy)  

### 3. Label Generation
- Created heuristic scoring using texture irregularity  
- Categorized into Smooth, Moderate, Rough  

### 4. Model Training
- Trained ML models using extracted features  
- Evaluated using classification metrics  

---

## 🧠 Tech Stack
- Python  
- OpenCV  
- NumPy, Pandas  
- Scikit-learn  
- Matplotlib  

---

## 📊 Results
- Successfully classified road roughness using image-based features  
- Demonstrated feasibility of replacing physical sensors  

---

## 🚀 Applications
- Autonomous driving  
- Smart transportation  
- Road condition monitoring  

---

## ⚠️ Limitations
- Heuristic labeling may introduce bias  
- Sensitive to lighting and image quality  
- Limited generalization  

---

## 🔮 Future Work
- Implement deep learning (CNNs)  
- Use real-world labeled datasets  
- Deploy real-time system  

---

## 📁 Project Structure
