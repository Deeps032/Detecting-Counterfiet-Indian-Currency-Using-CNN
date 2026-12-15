# 💵 Detecting Counterfeit Indian Currency Using Convolutional Neural Networks

## 📌 Project Overview

Counterfeit currency is a major concern in financial transactions, especially for small business owners, shopkeepers, and rural vendors. Identifying fake currency manually can be difficult and time-consuming.

This project aims to develop an automated counterfeit Indian currency detection system using **Convolutional Neural Networks (CNN)**. The system analyzes currency note images and classifies them as **Real or Fake** using deep learning techniques.

The project focuses on Indian ₹500 and ₹2000 currency notes to help users identify counterfeit currency quickly and efficiently.

## 🎯 Objectives

- To develop an automated counterfeit currency detection system.
- To classify Indian currency notes as Real or Fake.
- To implement deep learning techniques for image classification.
- To reduce manual verification efforts.
- To provide a simple and user-friendly interface for currency verification.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| TensorFlow / Keras | Deep Learning Framework |
| CNN | Image Classification |
| Xception | Pre-trained Deep Learning Architecture |
| OpenCV | Image Processing |
| NumPy | Numerical Computations |
| Matplotlib | Data Visualization |

## 🧠 Model Architecture

The project uses the **Xception architecture**, a deep convolutional neural network based on depthwise separable convolutions.

- Input Image Size: 299 × 299 pixels
- Model: Xception
- Task: Binary Image Classification
- Class 0: Fake Currency
- Class 1: Real Currency

The model extracts important visual features from currency images and uses them to distinguish between genuine and counterfeit notes.

## 🔍 Key Features

- **Currency Classification:** Identifies whether a currency note is Real or Fake.
- **Image Upload:** Allows users to upload currency note images.
- **Camera-Based Detection:** Supports camera-based image capture, depending on the application setup.
- **Image Processing:** Uses OpenCV for image preprocessing and analysis.
- **Deep Learning:** Uses the Xception model for image classification.
- **User-Friendly Interface:** Designed to make currency verification simple.

## 🔐 Security Features Analyzed

The system focuses on visual characteristics of Indian currency notes, including:

- Gandhi watermark
- Security thread
- Micro-lettering
- Latent image
- Identification mark
- Colour-shifting ink

These features provide visual information that can assist in distinguishing genuine and counterfeit currency images. The model's prediction should not be treated as official authentication.

## 📊 Dataset Details

- Dataset Size: 232 Images
- Currency Denominations: ₹500 and ₹2000
- Classification Categories: Real and Fake
- Image Preprocessing: Resizing to 299 × 299 pixels
- Labels:
  - 0 – Fake
  - 1 – Real

## 📈 Model Performance

The trained Xception model achieved the following results during evaluation:

| Metric | Result |
|---|---:|
| Training / Reported Accuracy | 93.34% |
| Validation Accuracy | 97.00% |

*Note: These are the observed project results. Performance on unseen real-world currency images may differ.*

## ⚙️ Project Workflow

1. Collect real and counterfeit currency images.
2. Prepare and label the dataset.
3. Preprocess images using resizing and other image-processing techniques.
4. Train the CNN-based Xception model.
5. Evaluate model performance.
6. Upload or capture a currency image.
7. Predict whether the currency note is Real or Fake.
8. Display the classification result.

## 🚀 Future Enhancements

- Expand the dataset with more Indian currency denominations.
- Improve model generalization using a larger and more diverse dataset.
- Develop a real-time mobile application.
- Integrate advanced image-processing techniques.
- Improve detection under different lighting and image conditions.
- Explore additional security-feature verification methods.

## 👩‍💻 Project Domain

**Artificial Intelligence | Machine Learning | Deep Learning | Computer Vision**

## 📌 Conclusion

This project demonstrates how deep learning and computer vision can be applied to counterfeit Indian currency detection. By utilizing the Xception architecture and image-processing techniques, the system provides an automated approach to classifying currency images as real or fake.

The project highlights the practical application of AI in improving the accessibility and efficiency of currency verification.

---

**Developed as an academic project using Python, CNN, Xception, and OpenCV.**
