# 🏭 Simulink-Based Digital Twin for Factory Environment Monitoring

A 5D Digital Twin implemented in MATLAB Simulink for real-time factory environment monitoring and autonomous regulation, aligned with Industry 4.0 principles.

---

## 📌 Overview
This project develops a simulation-based Digital Twin that monitors and controls factory environmental parameters including temperature, AQI, humidity, and noise levels using physics-based dynamic modeling and closed-loop control.

---

## 🧠 5D Digital Twin Framework
| Dimension | Description |
|---|---|
| Physical Entity | Factory environment (Temp, AQI, Humidity, Noise) |
| Virtual Model | Simulink physics-based dynamic model |
| Data | Sensor readings, comfort index, alert signals |
| Services | Monitoring, comfort evaluation, cooling control |
| Connections | Closed-loop cyber-physical architecture |

---

## ⚙️ System Architecture
Four subsystems:
- **Environment_Dynamics** — First-order differential equation models
- **Sensor_Model** — Band-Limited White Noise emulation
- **Comfort_Evaluation** — Threshold-based comfort index computation
- **Control_System** — Relay-based ON/OFF cooling control

---

## 🔬 Technical Details
- **Tool:** MATLAB Simulink
- **Modeling:** First-order thermal, AQI accumulation-decay, humidity, and noise algebraic models
- **Control:** Relay-based closed-loop feedback controller
- **Sensor Emulation:** Band-Limited White Noise blocks

---

## 📊 Results
- Real-time environmental stabilization under disturbances
- Automated cooling activation on threshold breach
- Comfort index computed continuously across all parameters
- Alert signals triggered on unsafe environmental conditions

---

## 🚀 Future Scope
- PID / AI-based advanced control
- Multi-zone factory modeling
- Real hardware integration (DHT22, MQ135, sound sensors)
- Cloud-based analytics via MQTT / OPC UA

---

## 👤 Author
**Vedha Reddy Valluru**
B.Tech, Amrita Vishwa Vidyapeetham Chennai (2023–2027)
