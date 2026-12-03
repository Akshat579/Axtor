<h1 align="center">AXTOR</h1>

<p align="center">
  <strong>Advanced eXtended Technology for Observation and Response</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core-ESP32-00f3ff?style=for-the-badge&logo=espressif&logoColor=00f3ff&labelColor=0d1117" alt="ESP32">
  <img src="https://img.shields.io/badge/Display-SSD1306%20OLED-00d4ff?style=for-the-badge&labelColor=0d1117" alt="OLED">
  <img src="https://img.shields.io/badge/Architecture-Offline%20Standalone%20AP-00b4d8?style=for-the-badge&labelColor=0d1117" alt="Offline AP">
  <img src="https://img.shields.io/badge/Domain-Health%20%7C%20Environment%20%7C%20SOS-0096c7?style=for-the-badge&labelColor=0d1117" alt="Domain">
</p>

<p align="center">
  <img src="Axtor.jpg" width="100%" alt="AXTOR Banner">
</p>

<p align="center">
  <a href="https://www.instagram.com/reel/DYELsbWxurA/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Watch%20Full%20Project%20Demonstration%20(7%E2%80%938%20Minutes)-ff2a5f?style=for-the-badge&logo=instagram&logoColor=white&labelColor=0d1117" alt="Watch Full Project Demonstration">
  </a>
</p>

---

## Overview

**AXTOR** (*Advanced eXtended Technology for Observation and Response*) is a standalone, multi-functional smart hardware system powered by the **ESP32** microcontroller. It integrates real-time environmental sensing, air quality analysis, physiological health monitoring, GPS/GSM emergency response, tactical physical utilities, and two-way power management into a single portable device.

An onboard **SSD1306 OLED display** provides a 10-page interactive interface controlled via a multi-functional joystick, while a built-in **ESP32 Access Point** hosts a mobile-first, cyberpunk-futuristic web dashboard (`#00f3ff` cyan on deep black)—requiring **zero internet connection or external servers**.

---

## Hardware Architecture

| Subsystem | Component / Module | Function |
| :--- | :--- | :--- |
| **Core Controller** | **ESP32** | Concurrent task management, sensor processing, and local Wi-Fi AP web server |
| **Display** | **SSD1306 OLED** | 10-page onboard UI, Vector Intro boot sequence, live metrics, and interactive digital face |
| **Climate** | **DHT11** | Ambient temperature (°C / °F) and relative humidity (%) |
| **Air Quality** | **MQ135** | Analog air-pollutant sensing (`0–4095`) mapped to AQI (`0–500`) |
| **Pulse & Oximetry** | **MAX30100** | Blood oxygen (`SpO2`) and heart rate (`BPM`) on a **dedicated separate I2C bus** |
| **Body Temperature** | **DS18B20 + Servo Motor** | Automated servo-positioned body temperature probe with `+1.2°C` calibration offset |
| **Timekeeping** | **DS3231 RTC** | Battery-backed Real-Time Clock with custom garbage-value filtering |
| **Emergency & Location** | **GPS (TinyGPS++) + SIM GSM** | Satellite radar, 5-second hold SOS trigger, and Google Maps / tower-based SMS alerts |
| **Input & Audio** | **Joystick + Buzzer** | 10-page navigation, menu/scan controls, Cyber Tune, SOS siren, and Find My Device |
| **Tactical Utilities** | **High-Power LED + Dual Laser Diodes** | Dedicated physical switches for emergency illumination and directional signalling |
| **Power System** | **Li-ion Battery + TP4056** | Two-way charging system (device charging + emergency USB Power Bank output) |

---

## Boot Experience — *Vector Intro*

AXTOR opens with a multi-stage audiovisual boot sequence designed to give the device an interactive identity:

1. **Energy Ignition** — A central laser line expands rapidly outward across the OLED.
2. **Calibration Phase** — Dual horizontal lines scan simultaneously from top and bottom.
3. **Hardware Scan** — A vertical laser beam sweeps left-to-right, leaving randomized data traces.
4. **Holographic Reveal & Audio** — `AXTOR` flickers into place with locking brackets while the buzzer plays a synchronized *Cyber Tune*, followed by a full-screen invert flash and a laser-scan reveal of `BY AKSHAT SRIVASTAVA`.
5. **Interactive Digital Face** — An animated face opens its eyes, looks left and right **synchronized with the internal servo motor** (mimicking head movement), winks, and smiles.

---

## Core Engines & Analytical Capabilities

### 1. Climate Analysis Engine (`DHT11`)
- **Onboard OLED:** Displays ambient temperature in °C and °F, humidity percentage, and condition classification (`Dry`, `Ideal`, `Humid`).
- **Web Dashboard:** Features visual progress bars, **Dew Point**, and **Heat Index ("Feels Like")** calculated using the 9-variable **Rothfusz Regression** formula.
- **AI Advice Panel:**
  - `> 35°C` → Immediate hydration warning
  - `> 80% Humidity` → Mould and discomfort alert
  - `Extremely Dry` → Humidifier recommendation
- **Remote Control:** Sensor can be toggled ON/OFF directly from the web interface.

### 2. Air Quality Engine (`MQ135`)
- **AQI Mapping:** Converts raw `0–4095` analog readings into a `0–500` Air Quality Index.
- **Onboard Levels:** `Fresh Air`, `Moderate`, `Poor`, `Very Poor`, and `Dangerous`.
- **Web Analytics:**
  - **Estimated CO₂:** $\text{CO}_2\text{ (ppm)} = 400 + (\text{AQI} \times 2.5)$
  - **VOCs Percentage:** Estimates Volatile Organic Compounds in the air.
  - **Toxicity Index:** Classifies atmospheric risk as `Low`, `Medium`, or `High`.
- **Remote Control:** Sensor can be toggled ON/OFF from the web dashboard.

**Ventilation Protocol:**

| AQI Range | Actionable Instruction |
| :--- | :--- |
| `< 100` | Ventilation Not Required |
| `100 – 199` | Open Windows |
| `≥ 200` | Evacuate the Area Immediately |

### 3. SpO2 & Cardiac Engine (`MAX30100`)
- **Isolated Hardware Bus:** Connected on a separate I2C bus to eliminate signal interference with other peripherals.
- **Scan Flow:** Joystick navigation to the SpO2 page, finger placement, 100% initialization progress bar, and live readout.
- **Clinical Classifications:**
  - **SpO2 (5 Categories):** `Optimal` (98–100%), `Normal` (95–97%), `Mild Hypoxaemia` (90–94%), `Moderate Hypoxaemia` (85–89%), `Severe Hypoxaemia` (< 85%).
  - **Heart Rate (6 Zones):** Spans from `Bradycardia` to `Tachycardia`.
- **8 Advanced Health Mini-Cards:**
  1. **Cardiac Output** (Fick Equation): $\text{Cardiac Output (L/min)} = \frac{\text{BPM} \times 70}{1000}$
  2. **Oxygen Delivery Index:** $\text{HbO}_2 \times \text{Cardiac Output}$
  3. **Respiratory Rate Estimate** (derived from heart rate via Fick's physiological principle)
  4. **Perfusion Index**
  5. **Autonomic State** (Sympathetic Stress vs. Parasympathetic Rest)
  6. **Stress Index** (`0–100` scale)
  7. **Recovery Status**
  8. **Cardiovascular Risk**
- **Safety Alerts & Graphing:** Red emergency alert below `90%` SpO2, orange warning below `95%`, abnormal heart rate notifications, and a live **SpO2 History Chart** with a `95%` orange danger threshold line.

### 4. Smart Body Temperature (`DS18B20` + Servo Mechanism)
- **Automated Positioning:** Triggered via joystick or web app, the servo motor rotates to extend the DS18B20 probe for comfortable contact and retracts automatically after the scan.
- **Calibration & Estimates:**
  - Onboard OLED shows 100% scan progress bar and °C / °F with a `+1.2°C` surface-to-body calibration offset.
  - **Core Temperature Estimate:** $\text{Surface Temp} + 0.4^\circ\text{C}$
- **Web Thermal Analytics:** Tracks **Metabolic State** (`Normal Resting`, `Fever-Elevated`, `Conservation Mode`), **Thermal Variance**, **Session Average** (last 10 readings), and a live **Temperature History Chart** with an orange `37.5°C` fever threshold line.

---

## Safety, Connectivity & Utility Systems

### Emergency SOS & GPS Radar (`GPS` + `GSM`)
- **Accidental-Trigger Protection:** Requires pressing and holding the joystick for **5 continuous seconds** on the SOS page (`Hold to Send` progress bar + slow pulsating siren). Can also be triggered from the web dashboard.
- **Dual-Fallback Location SMS:** Sends an emergency SMS via GSM to a pre-designated number containing a **direct Google Maps link** (exact latitude/longitude). If indoors without GPS lock, it falls back to estimated location via nearby cellular towers and signal strength.
- **GPS Radar Page:** Displays live satellite count, HDOP accuracy, altitude, and coordinates.

### Offline Wireless Console & Unified Web App

| Parameter | Details |
| :--- | :--- |
| **Mode** | Standalone ESP32 Wi-Fi Access Point (No Internet Required) |
| **SSID** | `AXTOR` |
| **Password** | `12345678` |
| **Dashboard IP** | `http://192.168.4.2` |

- **Network Console Page:** Displays live connected device count, credentials, and IP address. Shows a **Diamond Core** animation when connected, pulsating Wi-Fi waves when idle, and a **Wave Disconnect Animation** when disconnecting a client via joystick.

### One-Click Automated PDF Health Report
- Pressing **Download Report** on the web dashboard generates a structured, timestamped HTML-to-PDF report across four sections: **Climate Analysis**, **Air Quality Analysis**, **Body Temperature Analysis**, and **SpO2 & Cardiac Analysis**.
- Every metric is color-coded: **Green** (Normal), **Yellow** (Caution), and **Red** (Danger).

### Additional Features, Timekeeping & Tactical Hardware
- **DS3231 RTC:** Battery-backed real-time clock synchronized with the web app, protected by a custom **Garbage Filter** that rejects invalid hardware timestamps (e.g., 62 hours) and retains the last valid time.
- **Find My Device:** Triggering this option on the web app sounds the onboard buzzer loudly for quick physical location.
- **Wellness & Utility Menu:** Includes **Melodies**, **Stopwatch**, **Breathing Exercise**, **Display Mode**, and **Wake-Up Mode**.
- **Tactical Controls:** Dedicated switches for a high-power **Emergency LED** and **Dual Laser Diodes** for signalling.
- **Two-Way Power Management:** High-capacity Li-ion battery managed by a **TP4056** module—charges AXTOR externally and doubles as an emergency **USB Power Bank** for smartphones.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Axtor.jpg` | Project banner image |
| `AXTOR_Documentation.pdf` | Complete technical overview and documentation report of AXTOR |
| `README.md` | Structured project documentation and hardware/software breakdown |

---

## Developer

**Akshat Srivastava**

<p align="center">
  Built with passion for embedded systems, practical innovation, and real-world engineering.
</p>
