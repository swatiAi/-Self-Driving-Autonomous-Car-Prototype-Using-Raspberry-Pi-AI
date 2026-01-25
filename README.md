
# 🤖 Self-Driving Car Prototype using Raspberry Pi, OpenCV, and AI

A modular, low-cost, self-driving car system developed as a Final Year Project (FYP). It uses Raspberry Pi 4 and Pico for AI-based perception and real-time actuation, supporting manual, wireless, and automated control modes.

---

## 🚀 Features

- Manual & wireless control (buttons, keyboard, Bluetooth, Wi-Fi, SMS)
- Real-time AI inference using YOLOv5 and OpenCV
- Object detection with 8 custom-trained classes
- Lane following using black-line detection
- Ultrasonic obstacle detection with auto-stop
- GPS-based auto-stop logic (Tasker + Flask)
- I2C LCD for live feedback (speed, direction, turning angle)
- Flask-based dashboard with live data
- IoT dashboard via ThingsBoard

---

## 📸 Project Preview


```
📷 images/demo1.jpg  
📷 images/lane-detection.png  
📷 images/flask-dashboard.png  
```

---

## 🧰 Technologies Used

### 🖥️ Hardware
- Raspberry Pi 4
- Raspberry Pi Pico (UART serial)
- L298N Motor Driver
- Servo Motor
- IR Sensors (x3)
- Ultrasonic Sensor
- RPM Sensor
- DHT22 Temperature Sensor
- I2C 16x2 LCD
- HC-05 Bluetooth Module

### 🔧 Software & Libraries
- Python 3
- Flask
- OpenCV
- TFLite / YOLOv5
- ThingsBoard
- Tasker (Android GPS → Flask)

---

## 🛠️ Setup Instructions

### 📦 Raspberry Pi 4
```bash
# Clone repository
git clone https://github.com/swatiAi/SelfDrivingAutonomousCarPrototypeUsingRaspberryPi-AI.git
cd self-driving-car

# Setup Python environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### ⚙️ Run Flask Web Server
```bash
python3 app.py
```

### 📡 Connect UART to Raspberry Pi Pico
- USB serial (e.g., `/dev/ttyACM0`)
- Send commands like: `forward`, `speed60`, `servo105`

---

## 🎮 Controls

| Action      | Method                        |
|-------------|-------------------------------|
| Forward     | Button / Keyboard / Web UI    |
| Backward    | Button / Keyboard / Web UI    |
| Left/Right  | Buttons / Servo angle control |
| Stop        | Button / SMS / Flask logic    |
| Speed Up/Down | Button / + − on keyboard     |

---

## 🧠 AI Logic

- **Object Detection** (YOLOv5 → TFLite)
  - 8 classes: `stop`, `red_light`, `green_light`, `person`, `zebra_cross`, `speed_60`, `speed_100`, `none`
  - Confidence threshold: 93%
  - Action Mapping:
    - `stop`, `person`, `red_light` → stop car
    - `zebra_cross` → slow down
    - `green_light` → resume
    - `speed_60`/`speed_100` → set speed

- **Lane Detection** (OpenCV or YOLOv5)
  - Estimates direction: `left`, `right`, `straight`
  - Adjusts servo accordingly

---

## 🛤️ Project Milestones

| Phase | Description |
|-------|-------------|
| 1     | Manual & wireless control (buttons, Bluetooth, Flask) |
| 2     | Sensor integration (IR, ultrasonic, LCD, DHT22, RPM)  |
| 3     | AI-based detection (lane + object with logic)         |
| 4     | Smart system integration (GPS, Flask, Tasker, IoT)    |

---

## 📹 Demo Video

> Add a link to your Google Drive or YouTube demo video here  
[🎥 Watch Demo]([https://yourlink.com](https://drive.google.com/file/d/1KCMJWrg5kOszp-tMu3WMO3MpgGJJ3eRz/view?usp=drive_link))

---

## 👨‍💻 Authors

- Usman Javed Swati (BAIB232004)  
- Taha Saddiqui (BAIB232005)  
- Osarum Khurshid (BAIB232006)  
- Saad Khan (BAIB232002)  
- M. Fakhar-ul-Islam (BAI212006)  

**Supervisor:** Dr. Shamim Baig  
**Co-Supervisor:** Rana Muddassar

---

## 📄 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
