<div align="center">

# 🧠 IoT-Driven Panic Attack Detection System for Autism Spectrum Disorder (ASD)

[![IEEE Published](https://img.shields.io/badge/IEEE-Published-blue?logo=ieee)](https://ieeexplore.ieee.org/document/11502258)
[![Conference](https://img.shields.io/badge/RAAICON-2025-orange)](https://ieeexplore.ieee.org/document/11502258)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32--CAM-red?logo=espressif)](https://github.com/rakibdipu)
[![Status](https://img.shields.io/badge/Status-Published-brightgreen)](https://ieeexplore.ieee.org/document/11502258)

**Peer-reviewed research published at the 2025 IEEE 4th International Conference on Robotics, Automation, Artificial Intelligence, and Internet-of-Things (RAAICON)**

[📄 Read on IEEE Xplore](https://ieeexplore.ieee.org/document/11502258) · [🌐 Portfolio](https://rakibdipu.github.io) · [👤 Author Profile](https://github.com/rakibdipu)

</div>

---

## 📖 Publication Details

| Field | Detail |
|:---|:---|
| **Title** | Lightweight IoT-Driven Panic Attack Detection and Caregiver Alert System for Autism Spectrum Disorder |
| **Authors** | **MD Rakib Hassan Dipu** (First Author), **Aar Raisatunnesa Hridika** (Co-Author), et al. |
| **Conference** | IEEE 4th RAAICON 2025, MIST, Dhaka, Bangladesh |
| **Publisher** | IEEE |
| **Status** | ✅ Published & Indexed on IEEE Xplore |
| **DOI/Link** | [IEEE Xplore — Document #11502258](https://ieeexplore.ieee.org/document/11502258) |

---

## 🔬 Abstract

Autism Spectrum Disorder (ASD) individuals frequently experience sudden sensory overloads resulting in acute panic episodes. This paper proposes a **lightweight, non-invasive IoT wearable and edge computing framework** that monitors physiological micro-variations and behavioral anomalies in real-time.

By deploying optimized machine learning models on microcontrollers, the system detects panic triggers before escalation and transmits multi-channel emergency alerts to caregivers while activating calming ambient stimuli (adaptive lighting and soothing acoustics).

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    SENSING LAYER (Edge Nodes)                    │
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │  ESP32-CAM Node │    │  Wearable Node   │                     │
│  │                 │    │  (ESP32 + HRV)   │                     │
│  │ • Behavioral cue│    │                  │                     │
│  │ • Motion delta  │    │ • Heart Rate(HRV)│                     │
│  │ • Optical flow  │    │ • Galvanic Skin  │                     │
│  │   agitation     │    │   Response (GSR) │                     │
│  └────────┬────────┘    └────────┬─────────┘                     │
└───────────┼──────────────────────┼──────────────────────────────┘
            │                      │
            └──────────┬───────────┘
                       │ Wi-Fi / BLE Telemetry
┌──────────────────────▼───────────────────────────────────────────┐
│                  EDGE PROCESSING LAYER                            │
│                                                                   │
│  ESP32 Master Node — Lightweight ML Inference                     │
│  • Feature extraction: HRV RMSSD, pNN50, GSR slope, motion delta  │
│  • On-device classifier: Decision Tree / SVM (fixed-point math)   │
│  • Decision FSM: 3-consecutive-trigger confirmation window        │
└──────────────────────┬───────────────────────────────────────────┘
                       │ Alert Dispatch
         ┌─────────────┴─────────────┐
         │                           │
┌────────▼────────┐       ┌──────────▼──────────┐
│  GSM/SMS Alert  │       │   MQTT Alert         │
│  (SIM800L)      │       │   (Wi-Fi Broker)     │
│                 │       │                       │
│ • SMS to parent │       │ • Mobile notification│
│ • GPS location  │       │ • Live dashboard     │
│ • Zero internet │       │ • Ambient calming cue│
└─────────────────┘       └──────────────────────┘
```

---

## ⚡ Key Technical Innovations

### 1. Non-Intrusive Physiological Sensor Fusion
- **HRV (Heart Rate Variability):** Photoplethysmography sensor (MAX30102) captures inter-beat intervals (RR intervals). On-chip DSP extracts time-domain RMSSD and pNN50 indices reflecting autonomic nervous system arousal.
- **GSR (Galvanic Skin Response):** High-gain analog electrodermal sensor records skin conductance response (SCR) peaks associated with acute sympathetic stress.
- **Ambient Behavioral Monitoring:** ESP32-CAM calculates lightweight optical flow vectors to flag repetitive motor agitation without intrusive image recording (preserving subject privacy).

### 2. Lightweight Edge ML Classifier
- **Feature Vector:** 12 normalized physiological and behavioral indicators.
- **Microcontroller Optimization:** Quantized decision boundaries executable under 2ms inference latency on ESP32 without floating-point coprocessor bottleneck.
- **Confirmation Window:** 3 consecutive anomalous windows required before state transition to reduce false alarms below 5%.

### 3. Dual-Channel Caregiver Alert Dispatch
- **MQTT Telemetry (Wi-Fi):** Low-latency (< 500ms) broker publish for in-home caregivers and local dashboard telemetry.
- **GSM / Cellular Fallback (SIM800L):** Automatic failover transmitting emergency SMS alerts and cellular geolocation even during power or internet outages.

### 4. Ambient Calming Interventions
- Upon confirmed panic detection, triggers localized ambient stimuli:
  - Smart lighting shift to calming warm spectrum (2700K).
  - Soothing acoustic frequencies delivered via connected speaker nodes to de-escalate sensory overload.

---

## 📁 Repository Structure

```
IoT-Panic-Attack-Detection-ASD/
│
├── firmware/
│   ├── esp32-cam-node/          ← Optical flow and motion disturbance sensing
│   └── sensor-fusion-node/     ← MAX30102 HRV + Grove GSR + on-device ML
│
├── ml_pipeline/
│   ├── notebooks/               ← Data preprocessing, feature analysis, training
│   └── models/                  ← Quantized model weights and scalers
│
├── alert_system/
│   ├── gsm_sms/                 ← SIM800L cellular failover controller
│   └── mqtt_broker/             ← MQTT publisher and telemetry handler
│
├── dashboard/
│   └── web/                     ← Real-time caregiver monitoring interface
│
├── hardware/
│   ├── schematics/              ← Circuit diagrams and pinout mapping
│   └── pcb/                     ← EasyEDA / Altium board layout files
│
└── docs/
    └── paper/                   ← Conference publication summary and citations
```

---

## 🛠️ Hardware Specifications

| Component | Model | Interface | Function |
|:---|:---|:---:|:---|
| Main MCU | ESP32-WROOM-32D | Dual Core 240MHz | Feature extraction & ML classification |
| Camera Node | ESP32-CAM (OV2640) | Wi-Fi P2P | Optical flow behavioral agitation sensing |
| Pulse Oximeter | MAX30102 | I2C | High-precision PPG & HRV extraction |
| Electrodermal Sensor | Grove GSR v1.2 | ADC | Galvanic Skin Response telemetry |
| Cellular Transceiver | SIM800L GSM/GPRS | UART | Redundant SMS alert & location dispatch |
| Ambient Lighting | WS2812B NeoPixel | GPIO | Adaptive sensory calming illumination |

---

## 📊 Experimental Results

> *Published in IEEE Xplore (DOI: [10.1109/RAAICON64319.2025.11502258](https://ieeexplore.ieee.org/document/11502258))*

- **Classification Accuracy:** > 93% across validation stress datasets
- **In-Network Alert Latency (MQTT):** < 500 ms
- **Cellular Alert Latency (SMS):** < 8 seconds
- **False Positive Rejection:** > 95% using 3-window FSM gating

---

## 🔗 Citation

```bibtex
@inproceedings{dipu2025panic,
  author    = {Dipu, MD Rakib Hassan and others},
  title     = {Lightweight IoT-Driven Panic Attack Detection and Caregiver Alert System for Autism Spectrum Disorder},
  booktitle = {2025 IEEE 4th International Conference on Robotics, Automation, Artificial Intelligence, and Internet-of-Things (RAAICON)},
  year      = {2025},
  address   = {Dhaka, Bangladesh},
  publisher = {IEEE},
  url       = {https://ieeexplore.ieee.org/document/11502258}
}
```

---

## 👥 Authors

**MD Rakib Hassan Dipu** (First Author)  
B.Sc. in IoT and Robotics Engineering, University of Frontier Technology, Bangladesh (UFTB)  
Email: [rakibdipu007@gmail.com](mailto:rakibdipu007@gmail.com) · Portfolio: [rakibdipu.github.io](https://rakibdipu.github.io) · LinkedIn: [rakibhassandipu](https://linkedin.com/in/rakibhassandipu)

**Aar Raisatunnesa Hridika** (Co-Author)  
GitHub: [@aar-raisatunnesa-hridika](https://github.com/aar-raisatunnesa-hridika)

---

<div align="center">
<sub>Published at IEEE RAAICON 2025 · Military Institute of Science and Technology (MIST), Dhaka</sub>
</div>
