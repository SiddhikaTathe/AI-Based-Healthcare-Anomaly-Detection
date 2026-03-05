
# 🏥 AI-Driven Healthcare Anomaly Detection System

## 📌 Overview
The AI-Driven Healthcare Anomaly Detection System is an end-to-end real-time monitoring and decision-support platform designed to detect abnormal patterns in patient vital signs and generate early health risk alerts.

Unlike traditional healthcare monitoring systems that rely on static thresholds or post-incident analysis, this system continuously analyzes live physiological data streams using machine learning models to identify anomalies as they occur.

---

## 🚀 Key Features

- Real-time streaming of patient vitals using Apache Kafka
- Anomaly detection using:
  - Isolation Forest (Scikit-learn)
  - Autoencoder Neural Network (TensorFlow/Keras)
- Severity classification (LOW, MEDIUM, HIGH)
- PostgreSQL database integration
- Flask-based REST APIs
- Interactive dashboard visualization
- Automated email alerts for critical anomalies

---

## 🏗 Technical Architecture

Kafka Producer → Kafka Broker → Kafka Consumer →  
ML Model (Isolation Forest + Autoencoder) →  
PostgreSQL Database → Flask API → Dashboard → Email Alerts

---

## 🛠 Tech Stack

- Python 3.9+
- Apache Kafka
- Scikit-learn
- TensorFlow / Keras
- PostgreSQL
- Flask
- Chart.js
- HTML / CSS / JavaScript

---

## ⚙ Installation & Setup

1. Clone the repository:
git clone https://github.com/SiddhikaTathe/AI-Based-Healthcare-Anomaly-Detection.git

2. Create virtual environment:
python -m venv venv
venv\Scripts\activate

3. Install dependencies:
pip install -r requirements.txt

4. Start Kafka & Zookeeper

5. Run Kafka Producer:
python vitals_producer.py

6. Run Kafka Consumer:
python consumer.py

7. Start Flask Backend:
python app.py

---

## 📊 Dashboard Preview
(Add screenshots here)

---

## 🎥 Demo Video
(Add YouTube demo link here)

---

## 👩‍💻 Team Members

- Shreyash Dabhade (Team Lead)
- Shubham Pathare
- Shubhang Lalsinge
- Siddhika Tathe

---

## 🎯 Future Enhancements

- JWT-based authentication
- Explainable AI (SHAP)
- Docker containerization
- Cloud deployment
- Predictive health risk modeling
Apache Kafka

Scikit-learn

TensorFlow

PostgreSQL

Flask
