# 👋 Hello World! I'm Lesedi Magongoa

### Computer Vision & Machine Learning Engineer (in progress) | Python • Java | Deep Learning | Data Analytics

📍 South Africa, Gauteng

I build **computer vision and machine learning systems** that measure, detect, and monitor in real environments - from security to industrial inspection. My focus is on turning models into working systems: detection, recognition, segmentation, anomaly detection, deployment, and the operational layer that keeps them reliable.

My experience includes individual and group projects involving Python programming, machine learning, computer vision, data cleaning, data visualisation and interactive dashboards.

---

## 👩‍💻 About Me

- 🖼️ Building **computer vision systems** that run in the real world — not just notebooks.
- 🤖 Experience working on machine learning projects using Python.
- 📊 Interested in extracting insights from data and communicating them through dashboards.
- 🔐 Developed a **Smart Intrusion Detection System** using computer vision, with real-time detection, recognition, and alarm pipelines.
- 🤝 Participated in collaborative software development projects.
- 📚 Continuously learning and expanding my technical skills toward **MLOps and deployed ML systems**.

---

## ⚡ Technical Skills

| Category | Technologies |
|---|---|
| Programming | Python, Java, JavaScript |
| Web Development | HTML, CSS, FastAPI |
| Machine Learning | Scikit-learn, Pandas, NumPy |
| Deep Learning | PyTorch, CNNs, transfer learning |
| Computer Vision | OpenCV, YuNet, SFace, object detection, segmentation |
| MLOps / Deployment | ONNX, TensorRT, Docker, model monitoring |
| Data Analytics | Python, Excel |
| Data Visualisation | Tableau, Streamlit |
| Databases | SQL, SQLite |
| Development Tools | Git, GitHub, Jupyter Notebook |

---

## 🖼️ Computer Vision & Deep Learning

> Vision systems that run in the real world — not just notebooks. Detection, recognition, segmentation, and anomaly detection, packaged into usable applications.



### 🛡️ SecureVision – Intrusion Detection System

**Model choices:**
- **YuNet** for lightweight face detection (fast enough for real-time webcam inference).
- **SFace** for face embeddings and similarity matching against registered owners.
- Thresholds tuned for `[edit: describe, e.g. a low false-alarm rate on registered owners while still catching unknowns]`.

**Metrics:**

| Metric | Value |
|---|---|
| Owner recognition accuracy | `[edit: value]` |
| Unknown-person detection recall | `[edit: value]` |
| False-alarm rate | `[edit: value]` |
| Inference latency (per frame) | `[edit: value]` |

**Technologies:** Python, OpenCV, YuNet, SFace, FastAPI, HTML, CSS, JavaScript

🔗 [View SecureVision on GitHub](https://github.com/LesediM20/SecureVision-Intrusion-System)

---

### 🛡️ SecureVision – Anti-Spoofing Extension *(in progress)*

Extending SecureVision with **liveness detection** so the system rejects photo, screen, and replay attacks instead of accepting any face that matches.

**Work involved:**
- Building a spoof vs. live face classifier on cropped face regions.
- Evaluating under attack conditions (printed photo, phone screen, video replay).
- Integrating the liveness gate into the existing recognition pipeline.

**Technologies:** Python, OpenCV, PyTorch, FastAPI

---

### 🌡️ Thermal Fuel Tank Fill-Level Measurement *(in progress)*

A non-intrusive measurement system that estimates fuel tank fill level from **thermal camera imagery**, for industrial and fuel-management environments where invasive sensors are impractical or hazardous.

**Pipeline:**

**Work involved:**
- Dataset collection and annotation (detection boxes, liquid masks, shadow/reflection regions, reference fill readings).
- Object detection for tank localisation.
- Semantic segmentation for the liquid-vapor interface.
- Interference model for thermal shadows and reflections.
- Calibration against existing reference measurement.
- Edge deployment and benchmarking.

**Technologies:** Python, PyTorch, OpenCV, ONNX / TensorRT, edge hardware

---

## 🚀 MLOps & Deployment

> Taking models from "it works on my machine" to "it runs reliably where it matters" — packaging, optimisation, monitoring, and observability.

### 📦 Edge Deployment Package *(in progress)*

Packaging a vision model for constrained edge hardware.

**Work involved:**
- Model export and optimisation (ONNX / TensorRT, quantization).
- Containerised inference service.
- Benchmark report: latency, memory, throughput on target hardware.

**Technologies:** ONNX, TensorRT, Docker, Python

---

### 📡 Drift Monitoring Pipeline – SecureVision *(planned)*

Adding operational monitoring to SecureVision so model health is observable over time.

**Work involved:**
- Inference logging (predictions, confidence scores, timestamps).
- Embedding-distribution shift tracking for new faces.
- Drift alerts and a simple monitoring view.

**Technologies:** Python, FastAPI, monitoring dashboard

---

## 📊 Classical Machine Learning

> Fundamentals done properly: data cleaning, feature engineering, model evaluation, and reasoning about results — including privacy and compliance constraints.

### 🚕 NYC Taxi Trip Duration Prediction

A regression project focused on predicting taxi trip duration.

**Work involved:**
- Data cleaning and preprocessing.
- Missing-value treatment.
- Outlier detection and treatment.
- Linear regression.
- Residual analysis and model evaluation.

**Technologies:** Python, Pandas, Scikit-learn, Jupyter Notebook

---

### ✈️ Flight Delay Prediction

A classification project exploring the prediction of flight arrival delays.

**Work involved:**
- Missing-value analysis and treatment.
- Feature preparation and encoding.
- K-Nearest Neighbours classification.
- Model evaluation using classification metrics.

**Technologies:** Python, Pandas, Scikit-learn

---

### 🏦 Loan Default Prediction (POPIA-aware)

A classification project exploring loan default prediction, with explicit attention to data privacy and South African POPIA requirements.

**Work involved:**
- Dataset exploration.
- Target variable analysis.
- Hypothesis development.
- Data privacy considerations, including POPIA: `[edit: describe how you handled sensitive attributes and lawful processing]`.

**Technologies:** Python, Pandas, Machine Learning

---

## 📈 Data Visualization & Business Intelligence

> Turning analysis into decisions — dashboards and case studies built around a business question, not just charts.

### 📊 Tableau Dashboard Case Studies

A collection of data visualisation and business intelligence case studies:

- Video game console industry analysis.
- Brazil tourism analysis.
- Starbucks sales and location analysis.
- ABC vs XYZ acquisition analysis.
- Rest-Well Hotels survey analysis.

**Technologies:** Tableau, Excel, Data Visualisation

---

### 📈 Streamlit Dashboard Development

Exploratory data analysis and interactive dashboard development, including the presentation of insights through dashboards and executive summaries.

**Technologies:** Python, Pandas, Streamlit

---

## 🛠️ Systems & Full-Stack

### 🚚 SmartFlow-TMS – Group Project

A collaborative transport management system project.

**My role:** `[edit: describe — modules built, design decisions owned, technologies used]`

🔗 [View the original SmartFlow-TMS repository](https://github.com/l-moukangwe/SmartFlow-TMS)

---

## 🧠 Areas of Interest

- Computer Vision
- Machine Learning & Deep Learning
- MLOps & Deployed ML Systems
- Industrial AI (inspection, measurement, monitoring)
- Software Engineering
- Data Analytics
- Business Intelligence
- Web Application Development

---

## 📚 Work-Integrated Learning

My workplace learning experience involved practical exposure to:

- Python programming and machine learning.
- Data cleaning and exploratory data analysis.
- NYC taxi trip duration prediction.
- Flight delay classification.
- Excel data analysis.
- Tableau dashboard development.
- Streamlit interactive dashboards.
- Collaborative group projects.

---

## 📊 GitHub Statistics

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=LesediM20&show_icons=true&theme=tokyonight)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=LesediM20&layout=compact&theme=tokyonight)

---

## 🤝 Let's Connect

- 💻 GitHub: [@LesediM20](https://github.com/LesediM20)
- 🔗 LinkedIn: `[www.linkedin.com/in/lesedi-magongoa-67a310377]`
- 📧 Email: `magongoalesedi016@gmail.com]`

---

⭐ *Learning, building and creating technology that solves real-world problems.*
