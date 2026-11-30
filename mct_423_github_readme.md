# Input & Output Control - Intelligent AI

**Institution:** Air Force Institute of Technology, Kaduna  
**Faculty / Department:** Faculty of Air Engineering — Department of Mechatronics  
**Course:** MCT 423 — Artificial Intelligence  
**Student:** Muhammad Aminu (`U23MTE1016`)  
**Date:** November 30, 2026  

---

## 📄 Full Report
* **Download / View Report:** [MCT423_Input_Output_Control_Report.pdf](report/MCT423_Input_Output_Control_Report.pdf)

---

## 1. Introduction
Input and Output (I/O) control is the foundation of embedded systems and intelligent automation. A microcontroller reads environmental states through input peripherals, evaluates those inputs against programmed decision logic, and drives output devices such as LEDs, buzzers, and actuators in response.

This repository documents two simulated circuits demonstrating both digital and analog I/O control:
1. **Arduino Uno:** A motion-activated security controller using discrete, event-driven digital I/O.
2. **ESP32:** A multi-stage adaptive threshold controller using 12-bit analog-to-digital conversion (ADC).

---

## 2. Application Used
* **Simulator:** [Wokwi Online Simulator](https://wokwi.com/)
* **Key Advantages:** Browser-based (no local toolchain required), native support for both Arduino Uno and ESP32, interactive real-time simulation of sensors and actuators, and a built-in Serial Monitor for live state debugging.

---

## 3. Repository Structure
```text
MCT423-arduino-esp32-project/
├── README.md
├── report/
│   └── MCT423_Input_Output_Control_Report.pdf
├── arduino-uno/
│   ├── sketch.ino
│   └── diagram.json
├── esp32/
│   ├── sketch.ino
│   └── diagram.json
└── media/
    ├── arduino_circuit.png
    ├── arduino_recording.mp4
    └── esp32_circuit.png
```

---

## 4. Design Procedure
1. **Project Initialization:** Created separate Arduino Uno and ESP32 projects in Wokwi.
2. **Component Placement:** Added input and output components (PIR sensor, pushbutton, potentiometer, LEDs, resistors, and buzzers) via the `+` menu and arranged them on the workspace.
3. **Circuit Wiring:** Connected power, ground, and GPIO pins according to the wiring tables below, with layouts stored in `diagram.json`.
4. **Firmware Development:** Implemented the C++ control logic in `sketch.ino` for each microcontroller.
5. **Testing & Media Capture:** Executed live simulations, interacted with virtual inputs, verified Serial Monitor output, and captured screenshots and screen recordings.

---

## 5. Circuit 1: Arduino Uno — Motion-Activated Security Controller
**Concept:** A PIR motion sensor monitors the protected area. Detecting movement switches the system from **Standby** (Green LED) to **Alert** (Red LED + Buzzer). The alarm remains latched until an operator presses the manual override pushbutton to reset the system.

### State Behavior
| State | Green LED | Red LED | Buzzer / Trigger |
| :--- | :--- | :--- | :--- |
| **Standby** | ON | OFF | Silent (No motion) |
| **Alert** | OFF | ON | Sounding (PIR output `HIGH`) |
| **Reset** | ON | OFF | Silent (Override button pressed) |

### Wiring Connections
| Component | Component Pin | Arduino Uno Pin | Notes |
| :--- | :--- | :--- | :--- |
| PIR Sensor | VCC / GND / OUT | 5V / GND / Pin 2 | Digital input |
| Pushbutton | Terminal 1 / Terminal 2 | Pin 3 / GND | `INPUT_PULLUP` (active-low) |
| Red LED + $220\,\Omega$ Resistor | Anode / Cathode | Pin 8 / GND | Alert indicator |
| Green LED + $220\,\Omega$ Resistor | Anode / Cathode | Pin 9 / GND | Standby indicator |
| Buzzer | Positive / Negative | Pin 10 / GND | Driven via `tone()` / `noTone()` |

### Source Files & Media
* **Firmware:** [arduino-uno/sketch.ino](arduino-uno/sketch.ino)
* **Wiring Layout:** [arduino-uno/diagram.json](arduino-uno/diagram.json)
* **Screen Recording:** [Watch Arduino Simulation Recording](media/arduino_recording.mp4)

![Arduino Uno Motion-Activated Security Controller](media/arduino_circuit.png)

---

## 6. Circuit 2: ESP32 — Multi-Stage Adaptive Threshold Controller
**Concept:** A potentiometer simulates a continuous analog sensor. The ESP32 reads the 12-bit ADC value ($0$ to $4095$) and classifies the reading into three graded response states.

### State Behavior
| State | ADC Range | LED | Buzzer |
| :--- | :--- | :--- | :--- |
| **Normal** | $< 1365$ | Green | Off |
| **Warning** | $1365$ to $2729$ | Yellow | Off |
| **Critical** | $\ge 2730$ | Red | On |

### Wiring Connections
| Component | Component Pin | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| Potentiometer | VCC / GND / SIG | 3V3 / GND / GPIO 34 | Analog input (ADC1) |
| Green LED + $220\,\Omega$ Resistor | Anode / Cathode | GPIO 25 / GND | Normal indicator |
| Yellow LED + $220\,\Omega$ Resistor | Anode / Cathode | GPIO 26 / GND | Warning indicator |
| Red LED + $220\,\Omega$ Resistor | Anode / Cathode | GPIO 27 / GND | Critical indicator |
| Buzzer | Positive / Negative | GPIO 14 / GND | Driven via `tone()` / `noTone()` |

### Source Files & Media
* **Firmware:** [esp32/sketch.ino](esp32/sketch.ino)
* **Wiring Layout:** [esp32/diagram.json](esp32/diagram.json)

![ESP32 Multi-Stage Adaptive Threshold Controller](media/esp32_circuit.png)

> **Technical Note:** During screenshot capture, Wokwi's ESP32 board graphic timed out on `Loading esp32-devkit-c-v4`. All external components (potentiometer, LEDs, resistors, and buzzer) are visible on the canvas, and the complete firmware (`esp32/sketch.ino`) and pin-to-pin wiring layout (`esp32/diagram.json`) are included in this repository.

---

## 7. Conclusion
Together, these two circuits demonstrate contrasting I/O control paradigms. The Arduino Uno implements discrete, event-driven binary logic suited for latched security alerts, while the ESP32 leverages its 12-bit ADC ($4096$ levels) to partition continuous sensor data into graded, multi-stage automated responses.