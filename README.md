# 🌾 Smart Crop Advisory System (Agri Partner)

> **An AI-Powered Decision Support System for Smart and Sustainable Agriculture**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7+-green)
![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-teal)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.12-orange)
![Status](https://img.shields.io/badge/Status-Third%20Year%20Engineering%20Project-success)

---

# 📌 Project Overview

The **Smart Crop Advisory System (Agri Partner)** is an AI-driven agricultural decision support platform developed as a **Third-Year Engineering Major Project**. The system combines Machine Learning, Deep Learning, Weather Intelligence, and Natural Language Processing to help farmers make informed agricultural decisions.

The platform provides intelligent recommendations for crop selection, fertilizer optimization, disease detection, and farming guidance, helping improve productivity, reduce resource wastage, and promote sustainable farming practices.

---

# 🎓 Academic Information

| Field             | Details                                                                          |
| ----------------- | -------------------------------------------------------------------------------- |
| **Project Title** | Smart Crop Advisory System (Agri Partner)                                        |
| **Project Type**  | Third-Year Engineering Major Project                                             |
| **Domain**        | Artificial Intelligence, Machine Learning, Deep Learning, Agriculture Technology |
| **Technologies**  | Python, FastAPI, Spring Boot, TensorFlow, Scikit-Learn                           |
| **Developer**     | Mohammed Haji Mudabbir                                                           |
| **Year**          | Third Year Engineering                                                           |

---

# 📑 Table of Contents

* Project Overview
* Key Features
* System Architecture & Models
* Technologies Used
* Dataset Details
* Project Structure
* Installation & Setup
* Future Enhancements
* Disclaimer
* Author

---

# 🚀 Key Features

| Feature                            | Description                                                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 🌱 **Crop Recommendation**         | Recommends the most suitable crop based on soil nutrients, pH levels, temperature, humidity, and rainfall. |
| 🧪 **Fertilizer Recommendation**   | Suggests appropriate fertilizers based on soil deficiencies and crop requirements.                         |
| 🌿 **Disease Detection**           | Uses Deep Learning to identify plant diseases from leaf images.                                            |
| 🌦️ **Weather Advisory**           | Integrates weather information to support farming decisions.                                               |
| 🤖 **Agricultural Chatbot**        | Provides guidance and answers farmer queries using NLP.                                                    |
| 📝 **Community Knowledge Sharing** | Facilitates information exchange between farmers and agricultural experts.                                 |

---

# 🧠 System Architecture & Models

The Smart Crop Advisory System integrates Machine Learning and Deep Learning modules into a unified agricultural assistance platform.

## 1. Crop Recommendation System

### Algorithm

* Random Forest
* XGBoost
* Ensemble Learning

### Input Parameters

* Nitrogen (N)
* Phosphorus (P)
* Potassium (K)
* Temperature
* Humidity
* pH
* Rainfall

### Output

Recommended crops with high suitability and productivity.

---

## 2. Fertilizer Recommendation System

### Algorithm

Classification-Based Machine Learning Model

### Training Dataset

Approximately 5,500 agricultural records

### Output

Recommended fertilizers such as:

* Urea
* DAP
* 14-35-14
* 28-28
* 17-17-17

Based on nutrient deficiencies and soil conditions.

---

## 3. Plant Disease Detection System

### Architecture

MobileNetV2 Transfer Learning Model

### Capabilities

* Detects multiple crop diseases
* Classifies healthy and infected plants
* Supports image-based diagnosis

### Dataset

PlantVillage Dataset

### Framework

TensorFlow & Keras

---

# 🛠️ Technologies Used

## Backend Development

* Python
* FastAPI
* Java
* Spring Boot
* REST APIs

## Machine Learning & AI

* Scikit-Learn
* TensorFlow
* Keras
* Pandas
* NumPy

## Frontend Development

* HTML5
* CSS3
* JavaScript
* Bootstrap

## Database

* MySQL

## External Services

* Weather APIs

---

# 📊 Dataset Details

The system is trained using publicly available agricultural datasets obtained from Kaggle and research repositories.

### Data Includes

#### Soil Parameters

* Nitrogen (N)
* Phosphorus (P)
* Potassium (K)
* pH Values

#### Environmental Parameters

* Temperature
* Humidity
* Rainfall

#### Disease Detection Data

* Healthy Leaf Images
* Diseased Leaf Images
* PlantVillage Dataset

---

# 📂 Project Structure

```text
Smart_crop_advisory_system/
│
├── code/
│   ├── crop recommendation/
│   ├── fertilizer recommendation/
│   ├── disease detection/
│   ├── EDA/
│   └── website_code/
│
├── data/
│   ├── crop_recommendation_data/
│   └── fertilizer_recommendation_data/
│
├── documents/
│   ├── ER Diagram
│   ├── Workflow
│   ├── Research Paper
│   ├── Project Report
│   └── Presentation
│
├── README.md
├── LICENSE
├── .gitignore
└── .gitattributes
```

---

# 💻 Installation & Setup

## Prerequisites

* Python 3.10+
* Java JDK 17+
* MySQL Server

---

## Clone Repository

```bash
git clone https://github.com/Mohammed-Haji-Mudabbir/Smart-Crop-Advisory-System.git
cd Smart-Crop-Advisory-System
```

---

## Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## Run FastAPI Services

```bash
uvicorn main:app --reload
```

---

## Run Spring Boot Application

```bash
./mvnw spring-boot:run
```

---

## Access Application

```text
http://localhost:8080
```

---

# 🎯 Objectives of the Project

* Improve crop productivity through AI recommendations.
* Reduce agricultural losses caused by poor crop selection.
* Optimize fertilizer usage.
* Detect plant diseases at an early stage.
* Promote sustainable and data-driven farming.
* Empower farmers with intelligent digital tools.

---

# 🔮 Future Enhancements

* Mobile Application Integration
* IoT-Based Soil Monitoring
* Satellite Data Integration
* Voice-Based Farmer Assistance
* Regional Language Support
* Real-Time Government Scheme Recommendations
* Advanced Yield Prediction Models

---

# ⚠️ Disclaimer

This project is developed strictly for educational and academic purposes.

The recommendations generated by the system are advisory in nature and should not replace professional agricultural consultation. Farmers should verify recommendations with local agricultural experts before making significant financial or farming decisions.

---

# 👨‍💻 Author

### Mohammed Haji Mudabbir

Third-Year Engineering Student

**GitHub:** https://github.com/Mohammed-Haji-Mudabbir

**Project:** Smart Crop Advisory System (Agri Partner)

**Domain:** Artificial Intelligence, Machine Learning, Deep Learning & Agricultural Technology

---

<p align="center">
Made with ❤️ to empower farmers through Artificial Intelligence and Smart Agriculture.
</p>
