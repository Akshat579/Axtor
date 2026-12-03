<h1 align="center">
  <strong>A X T O R</strong>
</h1>

<p align="center">
  <sub><strong>BY AKSHAT SRIVASTAVA</strong></sub>
</p>

<p align="center">
  <em>Standalone Multi-Functional Health, Environment & Emergency Response System</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core-ESP32-0891B2?style=for-the-badge&logo=espressif&logoColor=00F3FF&labelColor=0D1117" alt="ESP32">
  <img src="https://img.shields.io/badge/Display-SSD1306%20OLED-0891B2?style=for-the-badge&labelColor=0D1117" alt="SSD1306 OLED">
  <img src="https://img.shields.io/badge/Architecture-Offline%20Standalone%20AP-0891B2?style=for-the-badge&labelColor=0D1117" alt="Offline AP">
  <img src="https://img.shields.io/badge/Domain-Health%20%7C%20Climate%20%7C%20SOS-0891B2?style=for-the-badge&labelColor=0D1117" alt="Domain">
</p>

<p align="center">
  <img src="Axtor.jpg" width="100%" alt="AXTOR Banner">
</p>

<p align="center">
  <a href="https://www.instagram.com/reel/DYELsbWxurA/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Watch%20Full%20Project%20Demonstration-E4405F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=111827" alt="Watch Full Project Demonstration">
  </a>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-hardware-architecture">Hardware</a> •
  <a href="#-boot-experience--vector-intro">Boot Sequence</a> •
  <a href="#-core-monitoring-engines">Core Engines</a> •
  <a href="#-emergency-sos--gps-radar">Emergency SOS</a> •
  <a href="#-offline-web-dashboard--reporting">Web Dashboard</a> •
  <a href="#-tactical-hardware--power">Tactical & Power</a>
</p>

---

## 📌 Overview

**AXTOR** (*Advanced eXtended Technology for Observation and Response*) is a standalone, multi-functional smart hardware system engineered around the **ESP32** microcontroller. It brings together real-time climate meteorology, air quality & toxicity analysis, clinical-grade physiological monitoring, GPS/GSM emergency response, tactical physical utilities, and two-way power management inside a single portable unit.

* **Dual-Interface Experience:** An onboard **SSD1306 OLED** provides a **10-page** interactive interface navigated via a multi-functional joystick, while a built-in **ESP32 Access Point** serves a mobile-first, cyberpunk-futuristic web dashboard (`#00f3ff` glowing cyan on deep black).
* **100% Standalone & Offline:** Operates completely independently—requiring zero external internet connectivity or cloud servers to monitor vitals, analyse the environment, or generate diagnostic reports.

---

## ⚙️ Hardware Architecture

| Subsystem | Component / Module | Technical Role & Integration |
| :--- | :--- | :--- |
| **Core Controller** | **ESP32** | Concurrent multi-task execution, sensor orchestration, and local Wi-Fi AP web server |
| **Onboard Display** | **SSD1306 OLED** | 10-page UI, Vector Intro boot sequence, animated digital face, live metrics, and 100% scan bars |
| **Climate Sensor** | **DHT11** | Ambient temperature (°C / °F), relative humidity (%), and atmospheric condition tagging |
| **Air Quality Sensor** | **MQ135** | Raw analog pollutant sensing (`0–4095`) mapped to standard AQI (`0–500`) |
| **Pulse & Oximetry** | **MAX30100** | Red/IR optical blood oxygen (`SpO2`) and heart rate (`BPM`) on a **dedicated isolated I2C bus** |
| **Body Temperature** | **DS18B20 + Servo Motor** | Automated servo-actuated thermal probe with `+1.2°C` surface calibration offset |
| **Timekeeping** | **DS3231 RTC** | Battery-backed Real-Time Clock with custom garbage-value filter and real-time web sync |
| **Emergency & Tracking** | **GPS (`TinyGPS++`) + SIM GSM** | Live satellite radar, 5-second hold SOS trigger, and Google Maps / cell-tower SMS fallback |
| **Navigation & Audio** | **Joystick + Buzzer** | 10-page navigation, menu/scan controls, Cyber Tune, SOS siren, and Find My Device alert |
| **Tactical Utilities** | **High-Power LED + 2× Laser Diodes** | Dedicated physical switches for emergency illumination and directional signalling |
| **Power Management** | **High-Capacity Li-ion + TP4056** | Two-way charging architecture (external charging + emergency USB Power Bank output) |

---

## 🚀 Boot Experience — *Vector Intro*

AXTOR powers on with a multi-stage audiovisual sequence engineered to give the hardware a distinct personality:

1. **Energy Ignition** — An intense central laser line emerges and expands rapidly outward in both directions across the OLED.
2. **Calibration Phase** — Dual horizontal lines scan simultaneously from the top and bottom edges.
3. **Hardware Scan** — A vertical laser beam sweeps left-to-right across the display, leaving randomized data traces.
4. **Holographic Reveal & Audio** — `AXTOR` flickers into place with closing locking brackets while the onboard buzzer plays a synchronized *Cyber Tune*, followed by a full-screen invert flash and a laser-scan reveal of `BY AKSHAT SRIVASTAVA`.
5. **Interactive Digital Face** — A lifelike digital face opens its eyes, looks left and right **synchronized with the internal servo motor** (mimicking physical head movement), winks, and welcomes the user with a smile.

---

## 🧠 Core Monitoring Engines

### 1. Climate Analysis Engine (`DHT11`)
* **Onboard OLED:** Displays real-time temperature in **°C** and **°F**, humidity percentage, and instant atmospheric condition (`Dry`, `Ideal`, `Humid`).
* **Web Dashboard Analytics:** Features visual progress bars along with two meteorological calculations:
  * **Dew Point:** Determines atmospheric moisture level and exact condensation temperature.
  * **Heat Index ("Feels Like"):** Computed using the standard **9-variable Rothfusz Regression** formula combining temperature and humidity products/squares for perceived temperature.
* **AI Advice Panel:**

| Condition Trigger | Automated Health & Environment Alert |
| :--- | :--- |
| **Temperature > 35°C** | Immediate hydration warning |
| **Humidity > 80%** | Mould risk and discomfort alert |
| **Extremely Dry Air** | Humidifier usage recommendation |

* **Remote Control:** Sensor can be activated or deactivated anytime directly from the web interface.

---

### 2. Air Quality Engine (`MQ135`)
* **AQI Mapping:** Converts raw `0–4095` analog readings into a `0–500` Air Quality Index across five onboard OLED levels: `Fresh Air`, `Moderate`, `Poor`, `Very Poor`, and `Dangerous`.
* **Web Dashboard Analytics:**
  * **Estimated CO₂:** $\text{CO}_2\text{ (ppm)} = 400 + (\text{AQI} \times 2.5)$
  * **VOCs Percentage:** Estimates Volatile Organic Compounds (chemicals from paint, cleaning products, and industrial processes).
  * **Toxicity Index:** Classifies atmospheric toxicity risk as `Low`, `Medium`, or `High`.
* **Ventilation Protocol:**

| AQI Range | Actionable Safety Instruction |
| :--- | :--- |
| **`< 100`** | Ventilation Not Required |
| **`100 – 199`** | Open Windows |
| **`> 200`** | Evacuate the Area Immediately |

* **Remote Control:** Sensor can be toggled ON/OFF directly from the web dashboard.

---

### 3. SpO2 & Cardiac Engine (`MAX30100`)
* **Isolated I2C Bus:** Wired on a dedicated separate I2C bus to guarantee zero signal interference with other sensors.
* **Guided Scan Flow:** Navigate to the SpO2 page via joystick, place a finger on the optical sensor, and follow the 100% initialization loading bar for live readings.
* **Clinical Classifications:**

| Metric | Categories / Zones |
| :--- | :--- |
| **SpO2 (5 Levels)** | `Optimal` (98–100%) • `Normal` (95–97%) • `Mild Hypoxaemia` (90–94%) • `Moderate Hypoxaemia` (85–89%) • `Severe Hypoxaemia` (< 85%) |
| **Heart Rate (6 Zones)** | Spans across 6 clinical zones from `Bradycardia` to `Tachycardia` |

* **8 Advanced Health Mini-Cards (Web Dashboard):**

| # | Metric | Formula / Clinical Basis |
| :---: | :--- | :--- |
| **1** | **Cardiac Output** | Fick Equation: $\text{Cardiac Output (L/min)} = \frac{\text{BPM} \times 70}{1000}$ *(70 mL average adult stroke volume)* |
| **2** | **Oxygen Delivery Index** | $\text{HbO}_2 \times \text{Cardiac Output}$ *(oxygen reaching body tissues per minute)* |
| **3** | **Respiratory Rate Estimate** | Derived from heart rate via Fick's physiological principle |
| **4** | **Perfusion Index** | Peripheral pulse strength indicator |
| **5** | **Autonomic State** | Identifies **Sympathetic** (stress) vs. **Parasympathetic** (rest) state |
| **6** | **Stress Index** | Real-time physiological stress score (`0–100`) |
| **7** | **Recovery Status** | Current physiological recovery readiness |
| **8** | **Cardiovascular Risk** | Composite cardiovascular risk evaluation |

* **Safety Alerts & Live Graphing:** Triggers a **Red** emergency warning below `90%` SpO2, an **Orange** warning below `95%`, abnormal heart rate notifications, and plots a live **SpO2 History Chart** with an orange `95%` danger threshold line.

---

### 4. Smart Body Temperature (`DS18B20` + Servo Mechanism)
* **Automated Probe Positioning:** Triggered via joystick or web app, the internal servo rotates the DS18B20 probe outward for comfortable holding—even as a stationary unit—and retracts automatically once the reading completes.
* **Precision Calibration & Thermal Analytics:**
  * **Onboard OLED:** 100% scan progress bar with °C and °F output, applying a **`+1.2°C` calibration offset** to compensate for surface-to-internal body temperature differential.
  * **Core Temperature Estimate:** $\text{Core Temp} = \text{Surface Temp} + 0.4^\circ\text{C}$
  * **Metabolic State:** Classifies into `Normal Resting`, `Fever-Elevated`, or `Conservation Mode`.
  * **Trend Tracking:** Computes **Thermal Variance** (deviation from prior readings), **Session Average** (last 10 readings), and plots a live **Temperature History Chart** with an orange `37.5°C` fever line.

---

## 🆘 Emergency SOS & GPS Radar

* **5-Second Hold Safety Lock:** On the dedicated **Emergency SOS** page, pressing and holding the joystick continuously for **5 seconds** fills a smooth `Hold to Send` progress bar accompanied by a slow pulsating siren—eliminating false alerts from accidental touches. SOS can also be triggered remotely from the web dashboard.
* **Dual-Fallback Alerting (`TinyGPS++` + `GSM`):**
  * **Outdoor / GPS Lock:** Sends an Emergency SMS to a pre-designated contact containing a **one-tap Google Maps link** with exact latitude and longitude.
  * **Indoor / No GPS Signal:** Automatically falls back to estimated location data derived from nearby cellular towers and signal strength.
* **GPS Radar Page:** Displays live **Satellite Count**, **HDOP** (accuracy indicator), **Altitude**, and **Latitude/Longitude**.

---

## 🌐 Offline Web Dashboard & Reporting

### Wireless Access Point Configuration

| Parameter | Configuration |
| :--- | :--- |
| **Mode** | Standalone ESP32 Wi-Fi Access Point *(Zero Internet Required)* |
| **Network SSID** | `AXTOR` |
| **Password** | `12345678` |
| **Dashboard URL** | `http://192.168.4.2` |
| **UI Theme** | Mobile-first Cyberpunk-Futuristic (`#00f3ff` Cyan on Deep Black) |

* **Network Console Page:** Displays live connected device count, credentials, and IP address. Renders a **Diamond Core** animation when a client is connected, pulsating Wi-Fi waves when idle, and a **Wave Disconnect Animation** when disconnecting a device via joystick.

### One-Click Automated PDF Health Report
* Clicking **Download Report** on the web dashboard generates a structured, timestamped HTML-to-PDF report across four sections: **Climate Analysis**, **Air Quality Analysis**, **Body Temperature Analysis**, and **SpO2 & Cardiac Analysis**.
* Every metric is automatically colour-coded for instant readability:
  * 🟢 **Green** — Normal Range
  * 🟡 **Yellow** — Caution Required
  * 🔴 **Red** — Danger Zone
* *A real sample report generated directly by AXTOR is included in this repository.*

---

## 🔦 Tactical Hardware, Utilities & Power

* **DS3231 RTC with Garbage Filter:** Battery-backed real-time clock keeps accurate time and date even when powered off or depleted, synchronized with the web app. A custom **Garbage Filter** rejects impossible hardware timestamps (e.g., `62 hours`) and safely retains the last valid time.
* **Find My Device:** Activating this option on the web dashboard triggers a loud onboard buzzer alert to locate AXTOR indoors.
* **Additional Features Menu:** Built-in life-companion utilities including **Melodies**, **Stopwatch**, **Breathing Exercise**, **Display Mode**, and **Wake-Up Mode**.
* **Tactical Controls:** Dedicated physical switches for a high-power **Emergency Illumination LED** and **Two Laser Diodes** for directional signalling.
* **Two-Way Power Management:** High-capacity Li-ion battery regulated by a **TP4056** module—charges AXTOR from external power and doubles as an emergency **USB Power Bank** to charge smartphones in remote or disaster scenarios.

---

## 📂 Repository Contents

| File | Description |
| :--- | :--- |
| `Axtor.jpg` | Official project banner image |
| `AXTOR_Sample_Report.pdf` | Sample automated health & environmental report generated directly by AXTOR's web dashboard |
| `README.md` | Complete hardware architecture, analytics, and system documentation |

---

## 👨‍💻 Developer

**Akshat Srivastava**

<p align="center">
  Built with passion for embedded systems, practical innovation, and real-world engineering.
</p>
