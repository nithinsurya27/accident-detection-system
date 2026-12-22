# 🚨 Smart Vehicle Accident Detection & Alert System (Team Alert X)

An IoT-based embedded hardware system built with **Arduino UNO** that automatically detects vehicle collisions or sudden impacts and dispatches real-time emergency alerts with live GPS coordinates.

---

## 📖 Overview
Delayed medical assistance is one of the leading causes of fatalities in road accidents. This system continuously monitors vehicle motion and orientation using an inertial measurement sensor. Upon detecting a sudden impact or abnormal tilt, it triggers immediate local audio-visual warnings and sends an automated SMS containing a Google Maps location link to registered emergency contacts.

---

## ✨ Key Features
* **Real-Time Impact & Tilt Detection:** Uses an MPU6050 accelerometer and gyroscope to detect sudden G-force spikes or vehicle rollover.
* **Instant Local Alerts:** Activates a loud piezo buzzer and continuously flashing LED indicators to alert nearby bystanders and traffic.
* **Live GPS Tracking:** Fetches accurate latitude and longitude coordinates via a NEO-6M GPS module.
* **Automated Emergency SMS:** Uses a GSM module to immediately transmit an emergency alert message with a clickable Google Maps link to preset phone numbers.
* **Portable Battery Power:** Runs independently on an 11.1V 3000mAh Li-ion battery pack for reliable in-vehicle operation.

---

## 🔄 System Architecture

```text
[ MPU6050 Sensor ]  ──▶  Detects impact and sudden movement
        │
        ▼
[  Arduino UNO   ]  ──▶  Processes sensor thresholds & accident logic
        │
        ├──▶ [   Buzzer   ]  ──▶  Triggers loud audio alarm
        ├──▶ [ LED Lights ]  ──▶  Activates continuous warning flashing
        ├──▶ [ GPS Module ]  ──▶  Captures live accident coordinates
        └──▶ [ GSM Module ]  ──▶  Sends emergency SMS with map link
                                          │
                                          ▼
                            [ Emergency Contact Number ]
```

---

## 🛠️ Hardware Components

| Component | Description / Role |
| :--- | :--- |
| **Arduino UNO** | Central microcontroller processing sensor data and controlling peripherals |
| **MPU6050** | 6-axis Accelerometer & Gyroscope for impact and tilt detection |
| **NEO-6M GPS Module** | Captures real-time latitude and longitude coordinates (with ceramic patch antenna) |
| **GSM Module** | Transmits emergency SMS alerts over cellular network |
| **Piezo Buzzer** | Emits a high-decibel alarm upon accident detection |
| **LED Indicators** | Provides continuous visual warning signals |
| **Power Supply** | 11.1V 3000mAh Rechargeable Battery Pack (with breadboard & jumper wires) |

---

## 💻 Tech Stack & Libraries
* **Languages:** C / C++ (Embedded C)
* **IDE:** Arduino IDE
* **Libraries Used:**
  * `Wire.h` (I2C communication for MPU6050)
  * `MPU6050.h` (Accelerometer & gyroscope data reading)
  * `TinyGPS++.h` (NMEA sentence parsing for GPS coordinates)
  * `SoftwareSerial.h` (Serial communication with GPS and GSM modules)

---

## 🚀 Getting Started

### 1. Hardware Wiring
1. **MPU6050 → Arduino UNO:** Connect `VCC` to `5V`/`3.3V`, `GND` to `GND`, `SDA` to `A4`, and `SCL` to `A5`.
2. **GPS Module → Arduino UNO:** Connect `VCC` to `5V`, `GND` to `GND`, `TX` to Digital Pin `4`, and `RX` to Digital Pin `3`.
3. **GSM Module → Arduino UNO:** Connect `TX` and `RX` to designated `SoftwareSerial` digital pins (ensure common `GND` and adequate power).
4. **Alerts → Arduino UNO:** Connect the **Buzzer** and **LEDs** (with current-limiting resistors) to configured digital output pins.

### 2. Installation & Upload
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open the `.ino` source file in the **Arduino IDE**.
3. Install the required libraries (`TinyGPS++` and `MPU6050`) via **Sketch → Include Library → Manage Libraries**.
4. Update the emergency contact number in the code:
   ```cpp
   String emergencyNumber = "+91XXXXXXXXXX";
   ```
5. Select **Arduino UNO** and the appropriate **COM Port**, then click **Upload**.

---

## 📸 Project Prototype
*(Add your prototype images inside an `assets/` folder in your repository to display them here)*

```markdown
![Hardware Prototype](assets/prototype.jpg)
![System Block Diagram](assets/block-diagram.png)
```

---

## 🔮 Future Enhancements
* Add a **cancel button** with a 10-second countdown to prevent false alarms from minor bumps.
* Integrate a **cloud dashboard / mobile app** for live fleet or family tracking.
* Add **heart-rate / driver drowsiness monitoring** for proactive accident prevention.

---

## 👥 Team & Author
* **Team Alert X** — Developed by **Nithinsurya M D** (B.E. Electronics and Communication Engineering, KPRIET, Coimbatore)
