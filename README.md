# 🎯 Sensor Fusion: OV7670 Camera + VL53L0X LiDAR
## Real-Time Sensor Fusion using FPGA, Arduino, and YOLOv5

---

## 📌 Project Overview

This project implements a real-time **sensor fusion** system that integrates image data from the **OV7670 camera** and depth data from the **VL53L0X LiDAR** sensor. It enhances object detection accuracy by fusing visual and distance inputs using a modified **YOLOv5** model.

---

## 🎯 Motivation

Traditional systems process camera and LiDAR data **separately**, which can limit performance. Our system **fuses both** to improve:

- ✅ **Object Localization** — LiDAR provides precise real-world distances.
- ✅ **Robustness** — Fusion improves performance in poor lighting or reflective environments.

---

## ✨ Key Features

- 📷 Real-time video capture from **OV7670** via **ZedBoard FPGA**
- 📏 Continuous LiDAR distance measurements via **Arduino Nano**
- 🧠 YOLOv5-based object detection with **live distance overlay**
- 🖥️ Real-time visualization using **OpenCV**

---

## 🏗️ System Architecture

<p align="center">
  <img src="images/Block_diagram.jpg" alt="System Architecture" width="700">
</p>
 
### 🔧 Hardware Flow

```
[OV7670 Camera] ---> [ZedBoard FPGA] ---> [PC Display via HDMI]
                         |
                         +--> [Host PC for YOLOv5]

[VL53L0X LiDAR] ---> [Arduino Nano] ---> [Host PC via USB Serial]
```

### 💻 Software Stack

| Component | Technology Used |
|------------|-----------------|
| FPGA (ZedBoard) | Verilog for OV7670 interface + HDMI |
| Arduino | C++ (I²C read & serial transmit) |
| Host PC | Python + OpenCV + YOLOv5 |

## 📦 Components

| Component | Qty | Description |
|-----------|-----|-------------|
| OV7670 Camera Module | 1 | CMOS image sensor |
| ZedBoard FPGA | 1 | Xilinx Zynq-7000 development board |
| VL53L0X Sensor | 1 | Time-of-flight distance sensor |
| Arduino Nano | 1 | ATmega328P microcontroller |
| HDMI Cable | 1 | For video output to monitor |
| USB Cables | 2 | For Arduino and FPGA serial connections |

---

## 🔌 Wiring Connections

### OV7670 to ZedBoard

- D0–D7 → FPGA GPIOs
- VSYNC, HREF, PCLK → Timing signals
- XCLK → 24 MHz from FPGA

### VL53L0X to Arduino

- SDA → A4
- SCL → A5
- VCC → 5V
- GND → GND

---

## 📈 Results

| Metric | Value |
|--------|-------|
| Frame Rate | ~22 FPS (Intel i5) |
| Per-frame Latency | ~40 ms |
| Detection Accuracy | ~70% mAP (basic set) |

---

## 📸 Output Images

## Hardware Setup

<p align="center">
  <img src="images/setup.jpg" alt="Hardware Setup" width="700">
</p>

## Output

<p align="center">
  <img src="images/Output_1.png" alt="System Output" width="500">
</p>

<p align="center">
  <img src="images/Output_2.png" alt="System Output" width="500">
</p>

---

## ⚠️ Known Limitations

- ❌ No hardware sync between camera and LiDAR
- ❌ Single frame buffer → possible frame drops under high load

---

## 🚀 Future Enhancements

- 🔄 Add GPIO-based trigger for hardware synchronization
- 🧵 Implement double buffering on FPGA
- 🧭 Expand to multi-modal fusion (e.g., IMU, GPS)

---

## 📚 Glossary

**FPGA:** Field-Programmable Gate Array (reconfigurable digital hardware)

**YOLOv5:** Real-time object detection neural network

**I²C:** Two-wire communication protocol

**mAP:** Mean Average Precision — accuracy metric for object detection