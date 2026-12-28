# 🚀 Arduino Radar System

This project uses an **Arduino**, a **servo motor**, an **ultrasonic sensor**, and **Processing** software to create a working **Radar Simulation**. The radar scans an area, detects objects, and visualizes them on your computer screen in real-time.

---

## 🧰 Components Needed
- Arduino Uno (or compatible board)
- Servo motor (e.g., SG90)
- Ultrasonic sensor (HC-SR04)
- Jumper wires
- Breadboard
- Computer with Arduino IDE and Processing IDE installed

---

## 📸 Image
![Image](images/Arduino-Radar.jpg)

---

## 🧑‍💻 Arduino Code Overview

The Arduino:
- Rotates a servo motor from 15° to 165° and back.
- Measures distance using the ultrasonic sensor at each angle.
- Sends the angle and distance data to the computer over the Serial port.

**Main Features:**
- Servo motor sweeps between 15° and 165°.
- Ultrasonic sensor measures distance for each angle.
- Sends angle,distance. format data over Serial to Processing.

---

## 🔌 Wiring

### Wiring for the Arduino Radar System:
- **Servo Motor**:
  - **VCC (Red Wire)** → **5V** on Arduino
  - **GND (Brown/Black Wire)** → **GND** on Arduino
  - **Signal (Yellow/Orange Wire)** → **Pin 12** on Arduino

- **Ultrasonic Sensor (HC-SR04)**:
  - **VCC** → **5V** on Arduino
  - **GND** → **GND** on Arduino
  - **Trig Pin** → **Pin 10** on Arduino
  - **Echo Pin** → **Pin 11** on Arduino

---

## ⚙️ Before You Run It

Change these three settings in `Processing/processing.pde` to match your setup:

- **Baud rate:** the Arduino sketch sends at `Serial.begin(9600)`, but the Processing sketch opens the port at `115200`. Both must be the same, so change `115200` to `9600` in `processing.pde`. If they don't match, the radar screen receives unreadable data.
- **Serial port:** replace `/dev/cu.usbserial-110` with your board's port (for example `COM3` on Windows, `/dev/ttyACM0` or `/dev/ttyUSB0` on Linux).
- **Screen size:** set `size(1540, 845)` to your screen resolution.

Close the Arduino IDE's Serial Monitor before starting the Processing sketch, because only one program can use the serial port at a time.

---

## 🎥 Video Demonstration
Watch the project demo [here](https://youtube.com/shorts/Nq2yGhgC0b0?si=AfD9jan9X_aWJutV).

---
