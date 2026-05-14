#IoT Pass-Box Sterilization System

> **Academic Project — ENICarthage, 2024**  
> Embedded Systems Engineering · IoT & Automation

---

## Overview

A complete IoT automation system for a **sterilization pass-box** used in pharmaceutical environments, laboratories, and cleanrooms. Built on ESP32 with MQTT communication via HiveMQ, real-time Node-RED monitoring, email alerts, and CSV logging.

---

##  Key Features

- **7-stage automated sterilization cycle** — air extraction, product injection, sterilization pause, sterile air renewal
- **Door interlock safety** — physically impossible to open both doors simultaneously
- **Real-time monitoring** — I2C LCD 16x2 display + Node-RED web dashboard
- **Dual email alert system** — emergency alert (immediate) + CSV report (on demand)
- **Local CSV logging** — all MQTT events timestamped and stored
- **Remote control** — start/stop cycle and emergency management via Node-RED
- **FreeRTOS mutex** — thread-safe LCD access with concurrent task protection

---

## System Architecture

```
┌─────────────────────────────────────────────┐
│              ESP32 (Pass-Box)               │
│  ┌──────────┐  ┌────────────┐  ┌────────┐  │
│  │ 6 Buttons│  │ LCD 16x2   │  │  WiFi  │  │
│  │  GPIO    │  │ I2C PCF8574│  │  MQTT  │  │
│  └──────────┘  └────────────┘  └────────┘  │
└─────────────────────┬───────────────────────┘
                      │ MQTT over WiFi
                      ▼
             ┌─────────────────┐
             │  HiveMQ Broker  │
             │broker.hivemq.com│
             └────────┬────────┘
                      │
             ┌────────▼──────────────────┐
             │         Node-RED          │
             │  • Web Dashboard          │
             │  • Local CSV Logging      │
             │  • Emergency Email Alert  │
             │  • CSV Report Email       │
             └───────────────────────────┘
```

---

## Sterilization Cycle — 7 Stages

| Step | Name | Duration | Description |
|------|------|----------|-------------|
| 1 | Air Extraction | 3s | Evacuate ambient air |
| 2 | Air Stop | 2s | Stabilization |
| 3 | Product Injection | 2s | Inject sterilizing agent |
| 4 | Sterilization Pause | 20s | Contact time (countdown) |
| 5 | Product Extraction | 3s | Evacuate sterilizing agent |
| 6 | Air Renewal | 3s | Filtered fresh air |
| 7 | Sterile Authorization | 2s | Unlock sterile door |

**Total duration:** ~35 seconds (test mode)

---

## Hardware

| Component | Qty | Description |
|-----------|-----|-------------|
| ESP32 DevKit | 1 | Main microcontroller |
| LCD 16x2 + I2C | 1 | Display (PCF8574, address 0x27) |
| Push buttons | 6 | Physical controls |
| 10kΩ resistors | 6 | Pull-up (or use internal) |

### GPIO Mapping

```
GPIO 27 → BTN_DEPART              (Start/Stop cycle)
GPIO 14 → BTN_ARRET               (Emergency toggle)
GPIO 26 → BTN_STERILE_OUVERT      (Open sterile door)
GPIO 25 → BTN_STERILE_FERME       (Close sterile door)
GPIO 13 → BTN_CONTAMINEE_OUVERT   (Open contaminated door)
GPIO 12 → BTN_CONTAMINEE_FERME    (Close contaminated door)
GPIO 21 → SDA (I2C LCD)
GPIO 22 → SCL (I2C LCD)
```

---

## MQTT Topics

### ESP32 → Node-RED (Publish)

| Topic | Values | Description |
|-------|--------|-------------|
| `cycle/depart` | true / false | Cycle running |
| `cycle/etape` | "1: Extraction air" … "8: Termine" | Current step |
| `urgence` | true / false | Emergency state |
| `porte/sterile` | true / false | Sterile door state |
| `porte/contaminee` | true / false | Contaminated door state |

### Node-RED → ESP32 (Subscribe)

| Topic | Values | Description |
|-------|--------|-------------|
| `cmd/cycle/depart` | ON / OFF | Start/Stop cycle |
| `cmd/urgence` | ON / OFF | Activate/Deactivate emergency |

---

## Safety & Interlock

### Sterile Door — Opening Conditions
-  Emergency active → **DENIED**
- Contaminated door open → **DENIED** (interlock)
- Cycle running without authorization → **DENIED**
- All conditions OK → **AUTHORIZED**

### Cycle Start — Conditions
-  Emergency active → **DENIED**
- Any door open → **DENIED**
- Both doors closed + no emergency → **START**

---

## Email Alert System

### 1 — Emergency Alert (Immediate)
Triggered automatically when emergency stop is activated.
- **Recipient:** hadjayedaziz@gmail.com
- **Subject:** Alerte urgence – Système IoT
- **Trigger:** GPIO 14 button OR Node-RED toggle

### 2 — CSV Report (On Demand)
Triggered via Node-RED dashboard button.
- **Recipient:** khawlahouki95@gmail.com
- **Content:** Total events, statistics per topic, last 15 events
- **Source:** Auto-reads and analyzes local CSV file

---

## CSV Logging

All MQTT events are automatically logged locally:

```
timestamp,topic,valeur
2025-12-18T23:26:32.084Z,cycle/depart,true
2025-12-18T23:26:35.052Z,cycle/etape,1: Extraction air
2025-12-18T23:26:35.256Z,urgence,true
```

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Firmware | C, ESP-IDF v5.5+, FreeRTOS |
| Communication | MQTT (HiveMQ Cloud), WiFi |
| Monitoring | Node-RED, I2C LCD 16x2 |
| Protocols | MQTT, I2C, GPIO |
| Alerts | SMTP Email (Gmail), CSV logging |

---

## Getting Started

### 1 — Prerequisites
- ESP-IDF v5.5.1+
- Node-RED installed
- HiveMQ Cloud account (free)

### 2 — Configure WiFi & MQTT
Edit `main/main.c`:
```c
#define WIFI_SSID   "your_ssid"
#define WIFI_PASS   "your_password"
#define MQTT_URI    "mqtt://broker.hivemq.com:1883"
```

### 3 — Build & Flash
```bash
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

### 4 — Import Node-RED Flow
1. Open Node-RED: `http://localhost:1880`
2. Menu → Import → paste `node-red-flow.json`
3. Configure MQTT broker and email credentials
4. Deploy

---

## Repository Structure

```
ESP32-PassBox-FreeRTOS-MQTT/
├── main/
│   └── main.c              # ESP32 firmware
├── node-red-flow.json      # Complete Node-RED flow
├── CMakeLists.txt
├── sdkconfig
└── README.md
```

---

##  Author

**Khawla Houki**  
Embedded Systems Engineering Student — ENICarthage  


## Academic Context

- **Institution:** École Nationale d'Ingénieurs de Carthage (ENICarthage), Tunisia
- **Year:** 2024
