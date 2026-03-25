# 🚀 Real-Time Web Traffic Anomaly Monitoring Dashboard

## 📌 Overview
This project implements a **near real-time web traffic monitoring system** that detects abnormal spikes or drops in website traffic using **statistical anomaly detection** and visualizes the results in **Power BI Desktop**.

The system simulates live website traffic, aggregates requests per minute, calculates anomaly scores using a **Z-score–based approach**, and exposes the data through a **Flask REST API**. Power BI consumes this API and updates visuals using **Auto Page Refresh**.

---

## 🎯 Problem Statement
Web platforms often experience unexpected traffic fluctuations due to:
- Marketing campaigns  
- System failures  
- Sudden user surges  

Without real-time monitoring, these anomalies can go unnoticed, leading to **delayed response and potential business impact**.

### ✅ Objective
To build a system that:
- Continuously tracks web traffic  
- Detects anomalies in near real-time  
- Enables faster operational decisions  

---

## ⚙️ Technologies Used

- **Python**
- **Flask**
- **Pandas**
- **NumPy**
- **Power BI Desktop**

---

## 🚦 Key Features

- 🔄 Simulated real-time website traffic generation  
- 📊 Requests-per-minute (RPM) aggregation  
- ⚠️ Statistical anomaly detection using Z-score thresholds  
- 🌐 REST API serving live and historical traffic data  
- 📈 Near real-time dashboard with auto-refresh in Power BI  
- 🚨 Visual alerts for traffic spikes and anomalies  

---

## 📊 Dashboard Visuals

The Power BI dashboard includes:

- 📉 Traffic trend line chart (near real-time)  
- 🔢 Current traffic (RPM) indicator  
- 🚨 Anomaly detection alert card
<img width="1164" height="655" alt="image" src="https://github.com/user-attachments/assets/3c3c5231-a61d-43c2-8ff0-313547f312fb" />


---

## 🧠 Anomaly Detection Approach

This project uses the **Z-score method** to detect anomalies:

- Measures how far a data point is from the mean  
- Flags values beyond a threshold (e.g., ±3 standard deviations)  
- Helps identify sudden spikes or drops in traffic  

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
