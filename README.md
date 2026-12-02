# CarePulse – Smart Pregnancy Health Monitoring Framework
## Overview
CarePulse is an IoT-based health monitoring system designed to monitor maternal health parameters and detect abnormal conditions.
The system uses an ESP32 with sensors to measure heart rate, SpO₂, temperature and body activity. It detects falls and abnormal readings, provides voice alerts, and sends emergency SMS notifications.
A Flask-based web dashboard displays the latest sensor readings received through ThingSpeak.
## Features
- Heart rate monitoring
- SpO₂ monitoring
- Body temperature monitoring
- Fall detection using MPU6050
- Activity monitoring
- OLED display for sensor readings
- Voice alerts using DFPlayer Mini
- Emergency SMS notifications
- ThingSpeak cloud data integration
- Flask-based health monitoring dashboard
## Technologies Used
- ESP32
- Arduino IDE
- Embedded C/C++
- Python
- Flask
- ThingSpeak
- HTML, CSS and JavaScript
## Hardware Components
- ESP32
- MAX30105 sensor
- MPU6050 sensor
- OLED display
- SIM800L GSM module
- DFPlayer Mini audio module
- Buzzer
## Project Files
```text
CarePulse/
│
├── README.md
├── dashboard.py
└── health_voice_sms.ino
```
## How the Project Works
1. The MAX30105 sensor collects heart rate, SpO₂ and temperature readings.
2. The MPU6050 detects motion and fall-related changes.
3. The ESP32 processes the sensor readings.
4. Abnormal health conditions and falls trigger alerts.
5. Voice alerts are played through the audio module.
6. SMS notifications are sent to configured emergency contacts.
7. Sensor readings are uploaded to ThingSpeak.
8. The Flask dashboard retrieves and displays the latest readings.
## How to Run the Project
### 1. Upload the ESP32 Code
1. Install Arduino IDE.
2. Install the required ESP32 board package.
3. Install the required sensor and display libraries.
4. Open `health_voice_sms.ino`.
5. Configure your Wi-Fi and ThingSpeak credentials.
6. Connect the ESP32 and required hardware.
7. Select the correct ESP32 board and COM port.
8. Upload the program.
### 2. Run the Flask Dashboard
Install Python on your computer.
Open a terminal in the folder containing `dashboard.py`.
Install the required packages:
```bash
pip install flask requests
```
Run the dashboard:
```bash
python dashboard.py
```
Open your browser and visit:
```text
http://127.0.0.1:5000
```
The dashboard displays the latest sensor readings from ThingSpeak and refreshes automatically.
## Dashboard Information
The dashboard displays:
- Heart rate
- Blood oxygen level
- Temperature
- Activity status
- Health status
- Motion and acceleration values
- ThingSpeak channel information
- Last data update time
## Future Scope
- Improved sensor accuracy
- Additional maternal health sensors
- Enhanced voice guidance
- Improved dashboard functionality
- Advanced maternal health risk analysis
## Disclaimer
CarePulse is an academic prototype developed for educational and research purposes. It is not intended to replace professional medical diagnosis or treatment.
## Author
Yamini D  
Department of CSE (Data Science)  
Ballari Institute of Technology and Management
