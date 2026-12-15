# Smart Fire & Gas Leak Detection System
### IoT-Based Home Safety Monitoring | Embedded Systems

<p align="center">
  <img src="Images/Home-Protection-System.jpg" alt="Smart Fire and Gas Leak Detection System - Physical Prototype" width="82%">
</p>

<p align="center">
  <strong>Arduino UNO · ESP32 · Embedded C/C++ · Sensors · Wi-Fi · Email Alerts</strong>
</p>

<p align="center">
  <a href="https://github.com/nouramaherelamin/Home-Protection-System">GitHub Repository</a>
</p>

---

## Project Overview

The **Smart Fire & Gas Leak Detection System** is an embedded systems and IoT project developed to improve home safety through continuous environmental monitoring and alerting.

The prototype combines gas, flame, and motion sensing with an Arduino UNO and an ESP32 development board. When a monitored condition is detected, the system provides local feedback through an LCD, buzzer, and LED indicators. The ESP32 provides Wi-Fi connectivity for sending email notifications.

The project brings together hardware interfacing, embedded programming, sensor-based detection, microcontroller communication, and IoT connectivity in a physical home-protection prototype.

## The Problem

Fire incidents and gas leaks can cause serious harm to people and property. A safety system needs to identify potential hazards and communicate alerts promptly so that occupants can respond.

This project addresses that need with a prototype that combines multiple sensors, local warning outputs, and email-based notifications.

## Project Objectives

- Monitor the environment using gas and flame sensors.
- Include motion sensing as an additional home-monitoring input.
- Process sensor readings using an Arduino UNO.
- Provide local status and warning indicators.
- Use an ESP32 and Wi-Fi connectivity to send email alerts.
- Demonstrate the integration of embedded hardware and IoT communication.

## System Architecture

The prototype is organized into sensing, processing, local alert, and IoT notification functions.

```mermaid
flowchart TB
    subgraph INPUT["SENSING LAYER"]
        MQ2["MQ-2 Gas Sensor"]
        FLAME["Flame Sensor Module"]
        PIR["PIR Motion Sensor"]
    end

    subgraph CONTROL["PROCESSING — ARDUINO UNO"]
        ACQ["Read Sensor Inputs"]
        LOGIC["Detection & Control Logic"]
    end

    subgraph LOCAL["LOCAL ALERTS & DISPLAY"]
        LCD["16×2 LCD"]
        BUZZER["Buzzer (3V)"]
        LED["LED Indicator"]
    end

    subgraph IOT["IoT COMMUNICATION — ESP32"]
        ESP["ESP32 Development Board"]
        WIFI["Wi-Fi Connectivity"]
        SMTP["Email Notification Service"]
    end

    USER["Email Recipient"]

    MQ2 --> ACQ
    FLAME --> ACQ
    PIR --> ACQ
    ACQ --> LOGIC
    LOGIC --> LCD
    LOGIC --> BUZZER
    LOGIC --> LED
    LOGIC --> ESP
    ESP --> WIFI
    WIFI --> SMTP
    SMTP --> USER
```

**Architecture summary**

- **Sensing:** MQ-2, flame, and PIR modules provide environmental and motion inputs.
- **Processing:** The Arduino UNO reads sensor inputs and applies the programmed detection logic.
- **Local feedback:** The LCD, buzzer, and LED communicate system status and alerts.
- **IoT notifications:** The ESP32 provides Wi-Fi connectivity for email notifications.

*The diagram presents the functional architecture. Refer to the source code and circuit schematic for exact pin assignments and communication settings.*

## Hardware Components

| Component | Role |
|---|---|
| Arduino UNO | Main sensor-processing and control board |
| ESP32 30-pin development board | Wi-Fi connectivity and email communication |
| MQ-2 gas sensor | Gas detection |
| Flame sensor module | Flame detection |
| PIR motion sensor module | Motion detection |
| 16×2 LCD | Local status and alert display |
| Buzzer (3V) | Audible warning |
| LED kit | Visual indication |
| 840-pin breadboard | Circuit assembly and prototyping |
| 200 mm jumper wires | Component interconnections |

## Software & Technologies

- **Programming:** Embedded C/C++
- **IDE:** Arduino IDE
- **Microcontrollers:** Arduino UNO and ESP32
- **Sensing:** MQ-2, flame, and PIR sensor modules
- **Connectivity:** Wi-Fi
- **Notifications:** Email communication
- **Display:** 16×2 LCD

## How the System Works

1. The sensor modules monitor the surrounding environment.
2. The Arduino UNO reads the sensor inputs.
3. The programmed logic evaluates the readings and identifies detected conditions.
4. The LCD provides local status information.
5. The buzzer and LED provide audible and visual warnings when the alert conditions are met.
6. The ESP32 uses Wi-Fi connectivity to support email notifications.

## Circuit & Wiring Diagram

The following diagram illustrates the hardware arrangement of the prototype, including the Arduino UNO, ESP32 development board, MQ-2 gas sensor, flame sensor, PIR motion sensor, LCD, buzzer, and LED.

<p align="center">
  <img src="Images/Circuit-Wiring-Diagram.webp" alt="Home Protection System circuit and wiring diagram" width="100%">
</p>

**Wiring verification note:** This image is included as a visual wiring reference. The Arduino source code defines MQ-2 on A0, flame sensor on A1, PIR on D4, buzzer on D8, LED on D9, and the I²C LCD on A4/A5 (address 0x27). The sketches use `Serial.begin(9600)` on both boards, but do not explicitly define a separate UART pin mapping. Verify the physical TX/RX connections and compare every wire in this illustration with the actual assembled circuit before treating it as the definitive pinout.

## Repository Structure

```text
Home-Protection-System/
│
├── Arduino_Code/
├── Esp_Code/
├── Images/
│   ├── Home-Protection-System.jpg
│   └── Circuit-Wiring-Diagram.webp
│
└── README.md
```

*The folder names above reflect the current repository layout. Add the `Images` folder and the two image files to display the prototype and schematic in this README.*

## Setup & Configuration

### Requirements

- Arduino IDE
- Arduino UNO
- ESP32 development board
- MQ-2 gas sensor
- Flame sensor module
- PIR motion sensor module
- 16×2 LCD
- Buzzer and LED
- Breadboard and jumper wires
- Wi-Fi network for email notification functionality

### Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/nouramaherelamin/Home-Protection-System.git
   ```

2. Open the Arduino and ESP32 sketches in Arduino IDE.
3. Select the correct board for each sketch.
4. Review the circuit schematic and source code for the required wiring and configuration.
5. Configure the Wi-Fi and email settings in the ESP32 sketch.
6. Upload the corresponding sketches to the Arduino UNO and ESP32.
7. Test the sensors and verify the local indicators and email notification flow.

**Security:** Do not commit Wi-Fi passwords, email credentials, or other secrets to a public repository. Use placeholders in shared code.

## Engineering Skills Demonstrated

- Embedded C/C++ programming
- Microcontroller interfacing
- Sensor integration and data acquisition
- Detection logic and threshold-based monitoring
- LCD and output-device control
- Arduino-to-ESP32 system integration
- Wi-Fi-enabled IoT communication
- Hardware prototyping and circuit assembly

## Future Work

The project presentation identifies the following possible extensions. These are proposed improvements, not claims about the current implementation:

- Explore AI and machine-learning techniques.
- Investigate edge computing and computer vision.
- Add further gas-sensing capabilities, such as an MQ-135 sensor.
- Explore integration with smart assistants for voice alerts.
- Investigate fail-safe design and redundant components.

## Project Information

| Item | Details |
|---|---|
| Project | Smart Fire & Gas Leak Detection System |
| Repository | Home Protection System |
| Project Area | Embedded Systems & IoT |
| Project Type | Academic Team Project |
| Institution | Egyptian Chinese University (ECU) |
| Faculty | Computer Science and Information Systems |

---

<p align="center">
  <strong>Smart Fire & Gas Leak Detection System</strong><br>
  <sub>Embedded sensing. Local alerts. IoT-enabled notifications.</sub>
</p>
