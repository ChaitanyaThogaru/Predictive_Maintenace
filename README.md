# ⚙️ Real-Time Industrial Fault & Anomaly Detection System

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML_Pipeline-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Live_Dashboard-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![SQLite](https://img.shields.io/badge/SQLite-Telemetry_Store-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

An end-to-end **Predictive Maintenance & MLOps Inference System** designed to detect and classify multi-class industrial machinery faults in real time. Built around a multi-threaded **Producer–Consumer architecture**, the system ingests high-frequency simulated sensor telemetry, computes rolling time-series features on the fly, serves low-latency predictions via serialized ML models, and visualizes machine health in a live Streamlit dashboard.

🔗 **Live Dashboard:** [Add Streamlit Cloud Link Here]

---

## 🏗️ System Architecture

```text
[ Sensor Telemetry Producer Thread ]
                 │  (High-Frequency Stream: Temp, Vibration, Pressure, RPM)
                 ▼
       [ Thread-Safe Queue ]
                 │
                 ▼
[ Consumer & Feature Engine Thread ] ──► Rolling Window Calculations (RMS Vibration, Moving Mean Temp, Thermal Stress)
                 │
                 ▼
    [ Serialized ML Classifier ] ──────► Multi-Class Fault & Anomaly Inference
                 │
         ┌───────┴───────┐
         ▼               ▼
 [ SQLite Persistence ] [ Live Streamlit Telemetry & Alert Dashboard ]
```

---

## ✨ Key Engineering Highlights

* **Multi-Threaded Producer–Consumer Pipeline:** Decoupled data ingestion from feature engineering and model inference using thread-safe queues to prevent blocking and maintain consistent real-time throughput.
* **Streaming Time-Series Feature Engineering:** Engineered rolling window features—including **Root Mean Square (RMS) vibration**, **moving mean temperature**, and **thermal stress indices**—from raw sensor streams to capture temporal degradation patterns before catastrophic failure.
* **Comprehensive Model Benchmarking:** Trained and evaluated **6 supervised classification algorithms** (including **Random Forest, Extra Trees, and K-Nearest Neighbors**) on a **10,000-sample multi-class industrial dataset**, selecting the optimal model based on macro F1-score, recall on critical fault classes, and inference latency.
* **Persistent Telemetry & Audit Logging:** Integrated **SQLite** to log raw sensor readings, engineered feature vectors, predicted fault states, and confidence scores for historical trend analysis and post-incident auditing.
* **Live Operator Dashboard:** Built an interactive **Streamlit** monitoring interface displaying real-time sensor waveforms, equipment health KPIs, fault probability distributions, and automated threshold alerts.

---

## 🛠️ Tech Stack

| Component | Technologies |
| :--- | :--- |
| **Core Language** | Python (`threading`, `queue`, `joblib` / `pickle`) |
| **Machine Learning** | Scikit-Learn, NumPy, Pandas |
| **Visualization & UI** | Streamlit, Matplotlib / Plotly |
| **Storage** | SQLite (Relational Telemetry & Inference Logs) |

---

## 📂 Repository Structure

```text
industrial-fault-detection/
├── data/                   # Training dataset & sensor simulation schemas
├── models/                 # Serialized ML models & feature scalers (.pkl / .joblib)
├── notebooks/              # EDA, feature engineering & 6-model benchmark evaluation
├── src/
│   ├── producer.py         # Multi-threaded sensor telemetry generator
│   ├── consumer.py         # Rolling feature extraction & inference worker
│   └── database.py         # SQLite schema & thread-safe logging utilities
├── app.py                  # Streamlit real-time monitoring dashboard
├── requirements.txt        # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
* Python `3.10+`
* `pip`

### Installation & Execution

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/industrial-fault-detection.git
   cd industrial-fault-detection
   ```

2. **Create a virtual environment & install dependencies**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Launch the live monitoring dashboard**
   ```bash
   streamlit run app.py
   ```
