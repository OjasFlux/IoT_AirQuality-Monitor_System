<h1 align="center">🌫️ IoT Air Quality Monitor (ESP32)</h1>
 
<p align="center">
  Real-time smart environmental monitoring system with instant email alerts 🚨
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue" alt="ESP32" />
  <img src="https://img.shields.io/badge/IDE-Arduino-00979D" alt="Arduino IDE" />
  <img src="https://img.shields.io/badge/Sensors-MQ135%20%7C%20MQ7%20%7C%20DHT22%20%7C%20GP2Y1010-green" alt="Sensors" />
  <img src="https://img.shields.io/badge/Cloud-Live%20Monitoring-orange" alt="Cloud" />
  <img src="https://img.shields.io/badge/Alerts-Email-red" alt="Email Alerts" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License" />
</p>
 
---
 
## 📑 Table of Contents
 
- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Hardware Requirements](#-hardware-requirements)
- [Software & Tech Stack](#-software--tech-stack)
- [Circuit Connections](#-circuit-connections)
- [Getting Started](#-getting-started)
- [Alert Thresholds](#-alert-thresholds)
- [Working Flow](#-working-flow)
- [Applications](#-applications)
- [Project Structure](#-project-structure)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
 
---
 
## 📖 Overview
 
This project is an **ESP32-based IoT air quality monitoring system** that continuously measures temperature, humidity, harmful gases, and airborne dust. Readings are pushed to a cloud dashboard for live viewing, and an **email alert is triggered automatically** whenever any parameter crosses a predefined safety threshold.
 
---
 
## ❗ Problem Statement
 
Poor indoor and outdoor air quality is a growing health and safety concern. Harmful gases such as carbon monoxide (CO), volatile compounds, and fine particulate matter (PM2.5) are often invisible and odorless, so people are exposed without realizing it. Manual or periodic measurement is not enough to catch sudden spikes.
 
---
 
## 💡 Proposed Solution
 
The system combines gas sensors, environmental sensors, and IoT connectivity to **monitor air quality 24/7**. When any measured value exceeds its safety limit, the ESP32 immediately sends an alert notification, helping users take action before conditions become dangerous.
 
---
 
## ✨ Features
 
- 🌡️ **Temperature & humidity monitoring** using DHT22
- 🧪 **Air quality detection** using MQ135 (general air pollutants) and MQ7 (carbon monoxide)
- 💨 **PM2.5 dust detection** using GP2Y1010 optical dust sensor
- ☁️ **Cloud dashboard integration** for live data and history
- 📧 **Real-time email alerts** when thresholds are exceeded
- 📶 **Wi-Fi enabled**, with no wired connection required
- ⚙️ **Configurable thresholds** for easy calibration per environment
 
---
 
## 🏗️ System Architecture
 
```
┌──────────────────────┐
│  Sensors             │
│  MQ135 · MQ7 · DHT22 │
│  GP2Y1010            │
└──────────┬───────────┘
           │ analog / digital signals
           ▼
┌──────────────────────┐
│  ESP32               │
│  Read · Process ·    │
│  Compare thresholds  │
└──────────┬───────────┘
           │ Wi-Fi
           ▼
┌──────────────────────┐        ┌────────────────────┐
│  IoT Cloud Dashboard │───────▶│  Email Alert       │
│  Live graphs & logs  │        │  (if unsafe)       │
└──────────────────────┘        └────────────────────┘
```
 
---
 
## 🔧 Hardware Requirements
 
| Component | Purpose |
|-----------|---------|
| ESP32 Development Board | Main controller with built-in Wi-Fi |
| MQ135 Gas Sensor | Detects NH₃, NOx, benzene, smoke, CO₂ (approx.) |
| MQ7 CO Sensor | Detects carbon monoxide |
| DHT22 Sensor | Temperature and humidity |
| GP2Y1010 Dust Sensor | PM2.5 / particulate density |
| Resistors, capacitor, jumper wires, breadboard | Circuit connections |
| 5V power supply (USB) | Powering ESP32 and sensors |
 
---
 
## 💻 Software & Tech Stack
 
- **Microcontroller:** ESP32
- **IDE:** Arduino IDE
- **Language:** C/C++ (Arduino framework)
- **Connectivity:** Wi-Fi (HTTP/MQTT to IoT cloud)
- **Alerts:** Email notification
- **Libraries (typical):**
  - `WiFi.h`
  - `DHT sensor library` (Adafruit)
  - Your IoT cloud library (e.g., ThingSpeak, Blynk, or similar)
  - `ESP Mail Client` (for SMTP email alerts)
 
---
 
## 🔌 Circuit Connections
 
> ⚠️ **Update the pins below to match your own wiring.** Use **ADC1 pins (GPIO 32–39)** for analog sensors, since ADC2 pins do not work while Wi-Fi is active.
 
| Sensor | Sensor Pin | ESP32 Pin |
|--------|-----------|-----------|
| DHT22 | DATA | GPIO 4 |
| MQ135 | AO | GPIO 34 |
| MQ7 | AO | GPIO 35 |
| GP2Y1010 | Vo (analog out) | GPIO 32 |
| GP2Y1010 | LED (control) | GPIO 33 |
| All sensors | VCC / GND | 5V (3.3V for DHT22) / GND |
 
**Hardware notes**
- MQ sensors output up to 5V on AO. Use a **voltage divider** before connecting to the ESP32 (max 3.3V on ADC).
- GP2Y1010 needs a **150 Ω resistor** and **220 µF capacitor** on its LED line, and the LED must be pulsed (about 0.32 ms) for accurate readings.
- MQ sensors require a **warm-up period** (a few minutes, ideally 24 hours for first-time burn-in) before readings stabilize.
 
---
 
## 🚀 Getting Started
 
### 1. Clone the repository
 
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```
 
### 2. Set up Arduino IDE
 
1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Add ESP32 board support via **Boards Manager** (`esp32` by Espressif Systems).
3. Install the required libraries from **Library Manager**.
 
### 3. Configure credentials
 
Edit the configuration section of the sketch:
 
```cpp
// Wi-Fi
const char* WIFI_SSID     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
 
// Cloud
const char* CLOUD_API_KEY = "YOUR_CLOUD_API_KEY";
 
// Email alerts
const char* ALERT_EMAIL   = "recipient@example.com";
```
 
> 🔒 **Never commit real credentials.** Keep them in a separate `secrets.h` file and add it to `.gitignore`.
 
### 4. Upload and run
 
1. Connect the ESP32 via USB.
2. Select the correct **Board** and **Port** in Arduino IDE.
3. Click **Upload**.
4. Open the **Serial Monitor** (115200 baud) to view live readings.
 
---
 
## ⚠️ Alert Thresholds
 
Thresholds are configurable and should be **calibrated for your sensors and environment**. Example defaults:
 
| Parameter | Threshold | Sensor |
|-----------|-----------|--------|
| Temperature | > 40 °C | DHT22 |
| Humidity | > 80 % or < 20 % | DHT22 |
| Air Quality Index (raw/ppm) | > 300 ppm (calibrated) | MQ135 |
| Carbon Monoxide | > 50 ppm | MQ7 |
| PM2.5 | > 35 µg/m³ | GP2Y1010 |
 
```cpp
#define TEMP_LIMIT     40.0
#define HUMIDITY_HIGH  80.0
#define MQ135_LIMIT    300
#define MQ7_LIMIT      50
#define PM25_LIMIT     35.0
```
 
---
 
## 🔄 Working Flow
 
1. **Sense:** Sensors collect environmental data.
2. **Process:** ESP32 reads, filters, and converts the signals.
3. **Transmit:** Data is sent to the cloud dashboard over Wi-Fi.
4. **Evaluate:** Values are compared against safety thresholds.
5. **Alert:** If unsafe → an email alert is triggered immediately.
 
---
 
## 🌍 Applications
 
- 🏠 **Smart Homes**: monitor indoor air and detect gas or smoke early
- 🏭 **Industrial Safety Monitoring**: detect hazardous gas leaks in workplaces
- 🎓 **Smart Campus Systems**: monitor classrooms, labs, and libraries
- 🏥 **Healthcare & Air Quality Control**: maintain safe air in hospitals and clinics
- 🌆 **Urban Pollution Monitoring**: low-cost distributed sensing nodes
 
---
 
## 📂 Project Structure
 
```
├── src/
│   └── air_quality_monitor.ino   # Main ESP32 sketch
├── include/
│   └── secrets.h                 # Wi-Fi / API credentials (not committed)
├── docs/
│   ├── circuit-diagram.png       # Wiring diagram
│   └── dashboard-preview.png     # Dashboard screenshot
├── .gitignore
├── LICENSE
└── README.md
```
 
---
 
## 🔮 Future Enhancements
 
- SMS / Telegram / WhatsApp alert integration
- Mobile app for live monitoring
- Buzzer and LED local alarm
- OLED display for on-device readings
- Data logging to SD card or database
- Machine learning-based air quality prediction
- Solar-powered, battery-backed deployment
- OTA (over-the-air) firmware updates
 
---
 
## 🤝 Contributing
 
Contributions are welcome!
 
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request
 
---
 
## 📜 License
 
This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
 
---
 
<p align="center">
  Made with ❤️ for a safer, healthier environment.<br/>
  ⭐ If you found this project useful, consider giving it a star!
</p>
 
