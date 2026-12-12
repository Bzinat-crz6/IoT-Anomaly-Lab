# IoT-Anomaly-Lab

Interactive web dashboard developed for a research project at Satbayev University (6B06301 – Information Security) on detecting anomalies in IoT sensor data.

# Overview
This web application simulates an IoT sensor network (`ESP32` -> `Gateway` -> `MQTT`) and demonstrates how hidden anomalies behave compared to standard threshold monitoring.

# Main Features
* **Sensor Network Simulation:** Visualizes telemetry across `N=25` sensor nodes.
* **Stealthy Attack & Masking:** Simulates gradual False Data Injection (`0.05 °C/s` FDI) and `±3σ` threshold masking.
* **Data & Model Analysis:** Includes correlation analysis, Min-Max scaling, and comparison of ML/DL detection models (F1-score, FPR) validated with Friedman and Wilcoxon tests.

***Live Demo:** https://bzinat-crz6.github.io/IoT-Anomaly-Lab/

# Note on Language
The interface of this web dashboard is in **Kazakh**, as it was built for our university research project and academic defense.

# Tech Stack
* HTML5, CSS3, JavaScript (Single-page interactive dashboard)
