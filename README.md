# 🏠 Home Protection System

### Smart Home Security & Hazard Detection | Embedded Systems & IoT

<p align="center">
  <img src="Images/Home-Protection-System.jpg" alt="Home Protection System Prototype" width="85%">
</p>

<p align="center">
  <strong>Embedded C++ · Arduino · ESP32/ESP8266 · IoT · Sensor Integration · SMTP</strong>
</p>

<p align="center">
  <a href="https://github.com/nouramaherelamin/Home-Protection-System">Repository</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/nouramaherelamin/Home-Protection-System/issues">Issues</a>
</p>

---

## 01. Project Overview

**Home Protection System** is an embedded IoT-based home monitoring prototype designed to detect potential environmental hazards and security events.

The system integrates multiple sensors with two microcontroller-based units to provide local alerts and remote email notifications.

By combining sensor acquisition, event detection, serial communication, Wi-Fi connectivity, and SMTP-based messaging, the project demonstrates the practical integration of embedded systems and IoT technologies.

## 02. System Architecture

The system follows a two-unit architecture:

- **Arduino:** Responsible for sensor acquisition, event detection, LCD updates, and local alarms.
- **ESP32 / ESP8266:** Responsible for Wi-Fi connectivity, event identification, and remote email notifications.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph S["SENSING LAYER"]
        A["MQ-2 Gas Sensor"]
        B["Flame Sensor"]
        C["PIR Motion Sensor"]
    end

    subgraph AR["ARDUINO — PROCESSING UNIT"]
        D["Sensor Data Acquisition"]
        E["Event Detection Logic"]
        F["16x2 LCD Display"]
        G["Buzzer & LED Controller"]
    end

    subgraph COM["COMMUNICATION"]
        H["Serial Communication<br/>9600 Baud"]
    end

    subgraph ESP["ESP32 / ESP8266 — IoT UNIT"]
        I["Wi-Fi Connectivity"]
        J["Event Identification<br/>G / F / M"]
        K["Gmail SMTP Client"]
    end

    subgraph OUT["NOTIFICATION"]
        L["Email Notifications"]
        M["Configured Recipient"]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    H --> J
    I --> K
    J --> K
    K --> L
    L --> M
```

## 03. Key Features

| Feature | Description |
|---|---|
| Gas Leakage Detection | Detects abnormal gas sensor readings |
| Fire Detection | Identifies potential fire events |
| Motion Detection | Detects unexpected movement |
| LCD Monitoring | Displays detected events |
| Audible Alerts | Activates the buzzer |
| Visual Alerts | Flashes the LED indicator |
| Wi-Fi Connectivity | Enables wireless communication |
| Email Notifications | Sends remote alerts through Gmail SMTP |

## 04. Hardware Components

| Component | Role |
|---|---|
| Arduino | Main processing and control |
| ESP32 / ESP8266 | Wireless communication |
| MQ-2 Sensor | Gas detection |
| Flame Sensor | Fire detection |
| PIR Sensor | Motion detection |
| I2C LCD 16×2 | Status display |
| Buzzer | Audible warning |
| LED | Visual warning |

## 05. Technology Stack

- **Programming Language:** Embedded C/C++
- **Development Environment:** Arduino IDE
- **Microcontrollers:** Arduino, ESP32 / ESP8266
- **Communication:** Serial Communication
- **Wireless Connectivity:** Wi-Fi
- **Email Protocol:** SMTP
- **Display Interface:** I2C
- **Libraries:** LiquidCrystal_I2C, ESP Mail Client

## 06. Detection Logic

The Arduino continuously reads sensor inputs and evaluates them against configured thresholds.

| Sensor | Detection Condition | Event |
|---|---|---|
| MQ-2 | Reading > 230 | Gas Leakage |
| Flame | Reading < 300 | Fire Detection |
| PIR | Output = HIGH | Motion Detection |

*Thresholds are configurable and should be calibrated against actual sensor readings.*

## 07. Communication Protocol

The Arduino communicates detected events to the ESP module through serial communication at 9600 baud.

| Event Code | Meaning |
|---|---|
| G | Gas Leakage |
| F | Fire Detection |
| M | Motion Detection |

The ESP module reads the incoming event identifier and invokes the corresponding email notification function.

## 08. System Workflow

1. Sensors continuously monitor the surrounding environment.
2. Arduino acquires and processes sensor readings.
3. The detection logic identifies abnormal conditions.
4. The LCD displays the corresponding event.
5. The buzzer and LED provide local warnings.
6. An event identifier is transmitted to the ESP module.
7. ESP processes the event and establishes the email session.
8. An email notification is sent to the configured recipient.

## 09. Repository Structure

```text
Home-Protection-System/
│
├── Arduino_Code.ino
├── Esp_Code.ino
├── Images/
│   └── Home-Protection-System.jpg
│
└── README.md
```

## 10. Installation & Setup

### Prerequisites

- Arduino IDE
- Compatible Arduino board
- ESP32 or ESP8266 module
- Required sensors and electronic components
- Wi-Fi connection
- Gmail account with an App Password

### Configuration

**Step 1 — Clone the repository**

```bash
git clone https://github.com/nouramaherelamin/Home-Protection-System.git
cd Home-Protection-System
```

**Step 2 — Configure Arduino**

1. Open `Arduino_Code.ino`.
2. Install the `LiquidCrystal_I2C` library.
3. Configure the hardware connections.
4. Upload the firmware to the Arduino board.

**Step 3 — Configure ESP**

1. Open `Esp_Code.ino`.
2. Install the `ESP Mail Client` library.
3. Configure the Wi-Fi credentials.
4. Configure the sender email and Gmail App Password.
5. Set the recipient email address.
6. Select the appropriate ESP board and upload the firmware.

**Important:** Never publish real Wi-Fi credentials or email passwords in a public repository.

## 11. Engineering Highlights

This project demonstrates practical experience in:

- Embedded programming and microcontroller integration.
- Multi-sensor data acquisition.
- Threshold-based event detection.
- Serial communication between processing units.
- IoT connectivity and wireless networking.
- SMTP-based email notification integration.
- Hardware-software system integration.

## 12. Future Development

- Web-based monitoring dashboard.
- Mobile application integration.
- Cloud-based event logging.
- Historical sensor data visualization.
- Remote system monitoring and configuration.

---

## Project Information

| Category | Details |
|---|---|
| Project Name | Home Protection System |
| Domain | Embedded Systems & IoT |
| Project Type | Academic Team Project |
| Institution | Egyptian Chinese University |
| Faculty | Computer Science and Information Systems |

**Developed as a practical application of embedded systems and IoT technologies for smart home safety monitoring.**

---

<p align="center">
  <strong>Home Protection System</strong><br>
  <sub>Connecting Sensors, Embedded Intelligence & Remote Notifications.</sub>
</p>
