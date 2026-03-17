# Secure-Modbus-MQTT-Industrial-Gateway-ESP32-FreeRTOS-IIoT-
A low-cost industrial gateway based on ESP32 and FreeRTOS for secure Modbus device monitoring via MQTTS, featuring Python-based anomaly detection.
# Secure Modbus–MQTT Industrial Gateway

A robust, low-cost embedded solution designed to bridge the gap between legacy Operational Technology (OT) and modern Information Technology (IT) infrastructures.

## 🚀 Overview
In critical infrastructure and defense sectors, data integrity is paramount. This project implements an intelligent gateway that:
- **Polls** legacy Modbus RTU/TCP devices.
- **Encrypts** data using TLS 1.2 (MQTTS).
- **Analyzes** traffic patterns for anomaly detection using a Python-based backend.

## 🛠️ Technical Stack
* **Microcontroller:** ESP32-WROOM (Dual-core).
* **RTOS:** FreeRTOS (Deterministic task management, queues, and semaphores).
* **Communication:** Modbus RTU (RS-485) & MQTT over TLS (MQTTS).
* **Security:** X.509 certificate authentication and hardware-accelerated encryption (AES/SHA).
* **Data Analysis:** Python 3.x (Real-time monitoring and anomaly detection).

## 🏗️ System Architecture
*(Insert your block diagram image here)*

## 🛡️ Key Features
- **Cyber-Resilience:** Protects insecure Modbus traffic by tunneling it through an encrypted MQTTS connection.
- **Real-Time Performance:** High-priority FreeRTOS tasks ensure consistent Modbus polling rates regardless of network latency.
- **Intelligent Monitoring:** Python backend identifies out-of-range values or suspicious communication patterns to prevent industrial accidents or cyber-attacks.

---
*Project developed as a Capstone Project (TFG) in Industrial Electronics Engineering - University of Málaga (UMA).*
