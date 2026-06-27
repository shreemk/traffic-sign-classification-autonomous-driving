# traffic-sign-classification-autonomous-driving
Deep Learning project for traffic sign classification using Convolutional Neural Networks (CNN) on the German Traffic Sign Recognition Benchmark (GTSRB) dataset.
# 🚦 Traffic Sign Classification for Autonomous Driving using CNN

## 📌 Overview

This project implements a **Convolutional Neural Network (CNN)** to classify traffic signs using the **German Traffic Sign Recognition Benchmark (GTSRB)** dataset. The model automatically recognizes **43 different traffic sign classes**, making it suitable for applications in **Autonomous Driving** and **Advanced Driver Assistance Systems (ADAS)**.

The project demonstrates the complete deep learning workflow, including data preprocessing, CNN model development, training, validation, and performance evaluation.

---

## ✨ Features

- Image classification using Convolutional Neural Networks (CNN)
- Traffic sign recognition across 43 classes
- Image preprocessing and normalization
- Data augmentation to improve model performance
- Model training and validation using TensorFlow and Keras
- High accuracy for autonomous driving applications

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Google Colab

---

## 📂 Dataset

**German Traffic Sign Recognition Benchmark (GTSRB)**

- 50,000+ traffic sign images
- 43 traffic sign classes
- Images resized to **32 × 32**
- Data augmentation applied to improve generalization

---

## 🧠 Model Architecture

The CNN model consists of:

- 3 Convolutional Layers
- MaxPooling Layers
- Dropout Layers
- Fully Connected Dense Layers
- Softmax Output Layer (43 Classes)

### Training Configuration

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Batch Size: 128
- Epochs: 15

---

## 📊 Results

| Metric | Value |
|---------|-------|
| Training Accuracy | **99%** |
| Validation Accuracy | **97.6%** |

The trained model demonstrates strong performance across different lighting conditions, viewing angles, and environmental variations.

---

## 🚀 Applications

- Autonomous Vehicles
- Advanced Driver Assistance Systems (ADAS)
- Smart Traffic Management
- Driver Assistance Systems
- Traffic Sign Recognition

---

## 📁 Project Structure

```
traffic-sign-classification-autonomous-driving/
│
├── Traffic_Sign_Classification.ipynb
└── README.md
```

---

## 🔮 Future Improvements

- Real-time traffic sign detection using live camera input
- Integration with object detection models (YOLO)
- Deployment using Flask or Streamlit
- TensorFlow Lite optimization for edge devices
- Mobile application deployment

---

## 👨‍💻 Author

**Bhumi K S**

Computer Science Engineering Student

Deep Learning | Machine Learning | Artificial Intelligence
