# 🌱 Plant Disease Detection Web Application

A full-stack machine learning web application that detects plant diseases from leaf images using a **MobileNet-based Convolutional Neural Network (CNN)**.

The application allows users to upload a plant leaf image and receive a real-time disease prediction through a web interface.

---

## 📌 Project Overview

Plant diseases can significantly affect crop production and agricultural productivity. Early identification of diseases can help farmers take appropriate preventive and corrective measures.

This project develops a **web-based plant disease detection system** that uses deep learning-based image classification to identify diseases from plant leaf images.

The system combines:

* **TensorFlow/Keras** for deep learning
* **MobileNet** for image classification
* **Flask** for backend/API development
* **HTML5, CSS3 and JavaScript** for the frontend
* **Google Colab** for model training
* **InfinityFree** for deployment

The application accepts a leaf image from the user, processes the image, passes it through the trained CNN model, and displays the predicted disease.

---

## 🎯 Objectives

The main objectives of this project are:

1. Develop an automated plant disease detection system.
2. Use deep learning for leaf image classification.
3. Build a user-friendly web interface for image upload.
4. Provide real-time predictions through a web application.
5. Develop a Flask-based backend for model inference.
6. Deploy the application so that it can be accessed through the web.
7. Support disease detection across multiple crops.

---

## 🚀 Features

* 🌿 Plant leaf image upload
* 🤖 Deep learning-based disease classification
* 🧠 MobileNet-based CNN model
* ⚡ Real-time prediction
* 🌐 Web-based interface
* 🔌 Flask backend
* 📱 Responsive frontend
* 📊 Multi-crop disease detection
* ☁️ Google Colab model training
* 🚀 Web deployment

---

## 🌾 Supported Crops

The application was designed to support **17 crops**:

|  # | Crop       |
| -: | ---------- |
|  1 | Apple      |
|  2 | Blueberry  |
|  3 | Banana     |
|  4 | Corn       |
|  5 | Grapes     |
|  6 | Orange     |
|  7 | Tomato     |
|  8 | Potato     |
|  9 | Carrot     |
| 10 | Raspberry  |
| 11 | Soybean    |
| 12 | Squash     |
| 13 | Mango      |
| 14 | Pineapple  |
| 15 | Watermelon |
| 16 | Kiwi       |
| 17 | Papaya     |

The system classifies uploaded leaf images into the disease/healthy categories represented by the trained model.

---

# 🏗️ System Architecture

The overall system follows this workflow:

```text
                    USER
                      │
                      ▼
              ┌───────────────┐
              │  Web Browser  │
              │ HTML/CSS/JS   │
              └───────┬───────┘
                      │
                Upload Leaf Image
                      │
                      ▼
              ┌───────────────┐
              │ Flask Backend │
              │   REST API    │
              └───────┬───────┘
                      │
                Image Processing
                      │
                      ▼
              ┌───────────────┐
              │ MobileNet CNN │
              │    Model      │
              └───────┬───────┘
                      │
                 Prediction
                      │
                      ▼
              ┌───────────────┐
              │ Flask Backend │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ Prediction UI │
              │ Disease Name  │
              └───────────────┘
```

---

# 🧠 Machine Learning Architecture

The project uses a **MobileNet-based Convolutional Neural Network** for image classification.

### Why MobileNet?

MobileNet is designed for efficient image classification with significantly fewer computational resources compared with many traditional deep CNN architectures.

This makes it suitable for applications where model size and inference efficiency are important.

### General pipeline

```text
Input Leaf Image
       │
       ▼
Image Resizing
       │
       ▼
Normalization
       │
       ▼
MobileNet Feature Extraction
       │
       ▼
CNN Classification Layers
       │
       ▼
Disease Class Prediction
       │
       ▼
Predicted Disease
```

---

# 🔬 CNN Workflow

The model performs image classification through several stages.

### 1. Input Image

The user uploads a photograph of a plant leaf.

### 2. Image Preprocessing

The image is prepared before being passed to the neural network.

Typical preprocessing includes:

* Resizing
* Pixel normalization
* Conversion to the required image format
* Preparation of the image tensor

### 3. Feature Extraction

MobileNet extracts important visual characteristics from the leaf image.

These characteristics may include:

* Leaf texture
* Color patterns
* Spots
* Lesions
* Shape characteristics
* Disease-related visual patterns

### 4. Classification

The extracted features are passed to the classification portion of the network.

The model calculates the probability associated with the possible classes.

### 5. Prediction

The class with the highest predicted probability is returned as the model's prediction.

---

# 📊 Model Development

The model development process was performed using **Google Colab**.

The development process consisted of:

```text
Dataset
   ↓
Data Preparation
   ↓
Image Preprocessing
   ↓
Training / Validation
   ↓
MobileNet CNN
   ↓
Model Evaluation
   ↓
Model Selection
   ↓
Web Application Integration
```

---

# 📈 Model Performance

Two stages of development were performed.

### Initial Prototype

An initial model was developed using a smaller **three-crop pilot dataset**.

The prototype achieved approximately:

**93% accuracy**

This initial experiment was used to validate the feasibility of the approach.

### Full Application

The model was subsequently expanded to support the complete multi-crop application covering **17 crops**.

The reported accuracy for the full application was approximately:

**82%**

The reduction in accuracy compared with the initial prototype is expected when increasing the number and diversity of classes.

More crops and disease categories introduce additional visual similarity between classes, making classification more challenging.

> **Note:** The exact evaluation methodology, dataset split, and training configuration should be taken from the original training experiment if the model is reproduced.

---

# 📚 Dataset

The project uses the **New Plant Diseases Dataset** available through Kaggle.

### Dataset

[New Plant Diseases Dataset – Kaggle](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset)

The complete dataset is **not included in this repository** because of its large size.

Users who want to reproduce the training process should download the dataset directly from Kaggle.

### Dataset Usage

The dataset was used for:

* Training the image classification model
* Validation
* Testing/evaluation
* Developing the multi-crop disease detection system

---

# ☁️ Google Colab Training

The model training and experimentation were performed using Google Colab.

### Training Notebook

[Open Google Colab Training Notebook](https://colab.research.google.com/drive/17ig5335mn1QkQZm_vg5QSTXdNLAAWbAu)

Google Colab provided a convenient environment for training the deep learning model using available computational resources.

---

# 🖥️ Web Application

The web application consists of two major components:

## Frontend

The frontend was developed using:

* HTML5
* CSS3
* JavaScript

The frontend provides an interface where users can:

1. Open the application.
2. Select a plant leaf image.
3. Upload the image.
4. Send the image for prediction.
5. View the predicted disease.

---

## Backend

The backend was developed using **Flask**.

The Flask application is responsible for:

* Receiving uploaded images
* Processing incoming requests
* Preparing images for model inference
* Loading the trained model
* Performing prediction
* Returning the prediction result to the frontend

---

# 🔌 REST API

The Flask backend acts as an API layer between the frontend and machine learning model.

General request flow:

```text
Frontend
   │
   │ HTTP Request
   ▼
Flask API
   │
   ▼
Image Processing
   │
   ▼
ML Model
   │
   ▼
Prediction
   │
   ▼
Flask API
   │
   │ Response
   ▼
Frontend
```

A typical prediction request contains an uploaded image.

The backend processes the image and returns the predicted class.

---

# 🌐 Deployment

The web application was deployed using **InfinityFree**.

The deployed application was made publicly accessible through the web.

### Live Application

**Nandhini.infinityfree.me**

The deployment demonstrates the complete flow from:

```text
User
 ↓
Web Application
 ↓
Flask Backend
 ↓
Machine Learning Model
 ↓
Prediction
 ↓
User
```

---

# 🛠️ Technology Stack

| Technology   | Purpose                                 |
| ------------ | --------------------------------------- |
| Python       | Application and ML development          |
| TensorFlow   | Deep learning framework                 |
| Keras        | Neural network development              |
| MobileNet    | Image feature extraction/classification |
| CNN          | Image classification                    |
| Flask        | Backend/API                             |
| HTML5        | Web structure                           |
| CSS3         | Web styling                             |
| JavaScript   | Frontend interaction                    |
| Google Colab | Model training                          |
| Kaggle       | Dataset                                 |
| InfinityFree | Web deployment                          |

---

# 📂 Repository Structure

```text
plant-disease-detection-web-app/
│
├── README.md
│
├── dataset/
│   └── README.md
│
├── training/
│   └── README.md
│
├── docs/
│   └── architecture.md
│
├── screenshots/
│   └── README.md
│
├── requirements.txt
├── .gitignore
└── LICENSE
```

> The original application source code and trained model are not currently included in this repository. The repository documents the architecture, dataset, training process, technologies and implementation approach of the project.

---

# 🔄 End-to-End Workflow

The complete application works as follows:

### Step 1 — User Upload

The user selects an image of a plant leaf.

### Step 2 — HTTP Request

The frontend sends the image to the Flask backend.

### Step 3 — Image Processing

The backend prepares the image in the format expected by the trained model.

### Step 4 — Model Inference

The processed image is passed to the MobileNet-based CNN.

### Step 5 — Classification

The model predicts the most likely disease/class.

### Step 6 — Response

The Flask backend sends the prediction back to the frontend.

### Step 7 — Display

The web interface displays the prediction to the user.

---

# 📊 Initial Prototype vs Full Application

| Feature           | Initial Prototype   | Full Application       |
| ----------------- | ------------------- | ---------------------- |
| Crops             | 3                   | 17                     |
| Model             | MobileNet-based CNN | MobileNet-based CNN    |
| Purpose           | Proof of concept    | Production application |
| Reported accuracy | ~93%                | ~82%                   |
| Interface         | Prototype           | Full web application   |
| Deployment        | Development         | Public deployment      |

---

# ⚠️ Limitations

The system has several limitations:

1. Prediction accuracy depends on image quality.
2. Poor lighting may affect classification.
3. Images with unclear leaves may produce incorrect predictions.
4. The model may not generalize perfectly to diseases or crops that were not represented in its training data.
5. Similar-looking diseases can be difficult to distinguish.
6. The reported 82% full-system accuracy leaves room for further improvement.
7. The application should be treated as a decision-support tool rather than a replacement for professional agricultural diagnosis.

---

# 🚀 Future Improvements

Possible improvements include:

### 1. Larger and More Diverse Dataset

Collect more images from different:

* Geographical regions
* Lighting conditions
* Growth stages
* Camera devices
* Background environments

### 2. Better Model Architecture

Experiment with:

* EfficientNet
* ResNet
* DenseNet
* Vision Transformers

### 3. Transfer Learning

Fine-tune pretrained models on a more representative agricultural dataset.

### 4. Explainable AI

Integrate techniques such as **Grad-CAM** to highlight the regions of the leaf that influenced the prediction.

### 5. Confidence Score

Display the model's confidence alongside the prediction.

### 6. Mobile Application

Develop an Android/iOS application so farmers can use the system directly from a smartphone.

### 7. Agricultural Recommendations

Provide additional information such as:

* Disease description
* Symptoms
* Prevention
* Recommended treatment
* General crop-care information

### 8. Improved Deployment

Deploy the ML backend on a platform optimized for Python/ML workloads rather than relying on basic shared hosting.

---

# 🎓 Academic Project Information

**Project:** Plant Disease Detection Web Application

**Project Type:** Major Project — Final Year B.Tech

**Domain:** Machine Learning / Deep Learning / Web Development

**Primary Language:** Python

**ML Framework:** TensorFlow/Keras

**Model:** MobileNet-based CNN

**Backend:** Flask

**Frontend:** HTML5, CSS3, JavaScript

**Training Platform:** Google Colab

**Dataset:** New Plant Diseases Dataset

**Deployment:** InfinityFree

---

# 💡 Key Learning Outcomes

Through this project, the following concepts were explored:

* Python programming
* Machine learning
* Deep learning
* Convolutional Neural Networks
* Transfer learning
* MobileNet architecture
* Image preprocessing
* Image classification
* TensorFlow/Keras
* REST API development
* Flask
* Frontend development
* Model integration
* Web deployment
* Debugging and testing

---

# 👨‍💻 Project Summary for Interviews

> "I developed a full-stack plant disease detection web application as my final-year B.Tech major project. The system uses a MobileNet-based CNN model developed with TensorFlow and Keras to classify plant leaf images. I trained the model using Google Colab and used the New Plant Diseases Dataset from Kaggle. The application supports 17 different crops. The initial three-crop prototype achieved around 93% accuracy, while the expanded 17-crop application achieved around 82% accuracy. I integrated the trained model with a Flask backend that handles image uploads and performs real-time inference. I also developed the frontend using HTML, CSS and JavaScript and deployed the application for public access."

---

# 📌 Project Resources

### Dataset

[New Plant Diseases Dataset – Kaggle](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset)

### Model Training

[Google Colab Training Notebook](https://colab.research.google.com/drive/17ig5335mn1QkQZm_vg5QSTXdNLAAWbAu)

### Live Application

[Nandhini.infinityfree.me](https://nandhini.infinityfree.me)

---

# ⭐ Project Highlights

* **17 crops supported**
* **MobileNet-based CNN**
* **TensorFlow/Keras**
* **Flask REST API**
* **Real-time image prediction**
* **HTML/CSS/JavaScript frontend**
* **Google Colab training**
* **Kaggle dataset**
* **Public web deployment**
* **~93% initial prototype accuracy**
* **~82% full application accuracy**

---

## 📜 License

This repository contains documentation and project information related to the Plant Disease Detection Web Application.

Dataset licensing and usage rights are governed by the original dataset provider. Please review the Kaggle dataset's license before redistributing or using the dataset.

---

## ⭐ Acknowledgements

* Kaggle for providing the plant disease dataset.
* Google Colab for providing the model training environment.
* TensorFlow/Keras for the deep learning framework.
* MobileNet for the efficient CNN architecture.
* Flask for the backend web framework.
