<div align="center">

# Home Protection System
### Smart Fire, Gas Leak & Motion Detection with IoT Email Alerts

A dual-microcontroller embedded safety system combining **Arduino UNO** sensor processing, local **LCD/buzzer/LED** alarms, and **ESP32** Wi-Fi SMTP email notifications.

![Arduino UNO](https://img.shields.io/badge/Arduino_UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/Embedded_C%2FC%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino IDE](https://img.shields.io/badge/Arduino_IDE-00979C?style=for-the-badge&logo=arduino&logoColor=white)
![IoT](https://img.shields.io/badge/Wi--Fi_%26_SMTP-1F2937?style=for-the-badge&logo=wifi&logoColor=white)

<br />

<img src="./Images/Home-Protection-System.jpg" alt="Home Protection System physical prototype enclosure" width="80%" />

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [Hardware Prototype & Circuit Diagrams](#hardware-prototype--circuit-diagrams)
- [Technology Stack & Hardware](#technology-stack--hardware)
- [System Architecture](#system-architecture)
- [How the System Works](#how-the-system-works)
- [Core Technical Implementation](#core-technical-implementation)
- [Role & Technical Contributions](#role--technical-contributions)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Usage & Testing](#usage--testing)
- [Limitations & Future Improvements](#limitations--future-improvements)
- [Author & Contact](#author--contact)

---

## Project Overview

The **Home Protection System** (Smart Fire & Gas Leak Detection System) is an embedded systems and IoT prototype built to continuously monitor residential environments for fire hazards, gas leaks, and unauthorized motion.

The system splits responsibilities across two microcontrollers: an **Arduino UNO** acquires and evaluates readings from an MQ-2 gas sensor, an infrared flame sensor, and a PIR motion sensor while driving local alerts (16×2 I²C LCD, buzzer, and LED); an **ESP32** receives single-character hazard codes over serial UART and dispatches high-priority email alerts over Wi-Fi via Gmail SMTP.

| Attribute | Details |
| --- | --- |
| **Domain** | Embedded Systems & Internet of Things (IoT) |
| **Microcontrollers** | Arduino UNO (Sensing & Local Control) + ESP32 (Wi-Fi & SMTP Alerting) |
| **Project Type** | Academic Team Project |
| **Institution** | Egyptian Chinese University (ECU) — Faculty of Computer Science and Information Systems |

---

## Problem Statement & Objectives

### Problem Statement

Residential fire outbreaks, gas leaks, and security intrusions can escalate rapidly when occupants are asleep, in another room, or away from home. Relying solely on local audible alarms leaves remote homeowners unaware of emergencies, while single-sensor setups fail to cover multiple safety threats simultaneously.

### Objectives

- **Multi-Hazard Sensing:** Continuously monitor gas concentration (MQ-2), infrared flame presence, and motion (PIR) in a unified circuit.
- **Immediate Local Feedback:** Display clear hazard status messages on a 16×2 I²C LCD and trigger audible (buzzer) and visual (LED) warnings.
- **Remote IoT Alerting:** Bridge the Arduino UNO with an ESP32 over UART serial communication to send real-time, hazard-specific email alerts over Wi-Fi.
- **Physical Prototyping:** Assemble and integrate the complete sensing, display, and notification pipeline inside a physical model home enclosure.

---

## Key Features

All features listed below are implemented in the repository firmware (`Arduino_Code/Arduino_Code.ino` and `Esp_Code/Esp_Code.ino`):

- **Gas Leak Detection:** Reads analog values from the MQ-2 sensor (`A0`) and triggers an alert when readings exceed the calibrated threshold (`> 230`).
- **Flame Detection:** Monitors the infrared flame sensor (`A1`) and triggers a fire alert when analog readings drop below the threshold (`< 300`).
- **Motion Detection:** Reads digital `HIGH` signals from the PIR motion sensor (`D4`) to flag movement.
- **Local Multi-Modal Alerts:** Displays event-specific text on a 16×2 I²C LCD (`0x27`), sounds a 3V buzzer (`D8`), and flashes an indicator LED (`D9`) five times per alarm cycle.
- **Inter-Controller Serial Signaling:** Transmits single-byte event codes (`G` for gas, `F` for fire, `M` for motion) at `9600` baud from Arduino UNO to ESP32.
- **High-Priority SMTP Email Notifications:** Connects the ESP32 to Wi-Fi, synchronizes timestamps via NTP (`pool.ntp.org` / `time.nist.gov`), and sends high-priority Gmail SMTP alerts (port `587`) with event-specific subjects and messages.
- **ESP32 / ESP8266 Wi-Fi Compatibility:** Uses conditional compilation (`#if defined(ESP32)` / `#elif defined(ESP8266)`) for Wi-Fi library inclusion.
- **SMTP Delivery Diagnostics:** Logs delivery status, timestamps, recipients, and free heap memory to the Serial Monitor via an SMTP callback handler.

---

## Hardware Prototype & Circuit Diagrams

### Wiring Reference Diagram

The diagram below illustrates the hardware modules integrated into the system: Arduino UNO, ESP32 development board, MQ-2 gas sensor, infrared flame sensor, PIR motion sensor, 16×2 I²C LCD, 3V buzzer, and indicator LED.

<div align="center">
  <img src="./Images/Circuit-Wiring-Diagram.webp" alt="Home Protection System component wiring diagram" width="85%" />
  <br />
  <sub><em>Visual wiring overview of the Arduino UNO, ESP32, sensors, I²C LCD, buzzer, and LED.</em></sub>
</div>

### Proteus Circuit Simulation Schematic

The original Proteus schematic captures the pin-level connections used during circuit design, including the Arduino UNO (`ARD1`), ESP32 (`ESP1`), MQ-2 sensor (`GAS1`), flame sensor, PIR sensor, I²C LCD (`LCD1`), buzzer (`BUZ1`), and LED (`D1`).

<div align="center">
  <img src="./Images/Home-Protection-Circuit-Enhanced.png" alt="Proteus simulation schematic of the Home Protection System" width="80%" />
  <br />
  <sub><em>Original Proteus circuit schematic matching the firmware pin assignments (A0, A1, D4, D8, D9, A4/A5, and UART TX/RX).</em></sub>
</div>

> **Pinout Verification Note:** Always follow the firmware-defined pin mappings in the [Core Technical Implementation](#core-technical-implementation) section and verify TX/RX polarity and common ground between the Arduino UNO and ESP32 before powering the circuit.

---

## Technology Stack & Hardware

### Software, Libraries & Protocols

| Category | Technology | Role in Project |
| --- | --- | --- |
| **Language** | Embedded C / C++ (Arduino) | Firmware for both Arduino UNO and ESP32 |
| **Development Environment** | Arduino IDE | Compilation, serial monitoring, and board flashing |
| **Display Library** | `LiquidCrystal_I2C` | Drives the 16×2 LCD over I²C (`0x27`) |
| **Email Library** | `ESP_Mail_Client` | Handles Gmail SMTP authentication, NTP time sync, and email dispatch |
| **Networking** | `WiFi.h` / `ESP8266WiFi.h` | Connects the ESP microcontroller to local Wi-Fi |
| **Protocols** | UART Serial (`9600` baud), I²C, SMTP (Port `587`), NTP | Inter-MCU signaling, LCD control, email transmission, and timestamping |

### Hardware Components

| Component | Quantity | Function |
| --- | :---: | --- |
| **Arduino UNO** | 1 | Reads sensor inputs, evaluates thresholds, drives local outputs, and sends serial event codes |
| **ESP32 (30-pin Dev Board)** | 1 | Receives serial event codes and sends email notifications over Wi-Fi |
| **MQ-2 Gas Sensor** | 1 | Detects combustible gas and smoke concentrations (analog output) |
| **Infrared Flame Sensor Module** | 1 | Detects infrared light emitted by flames (analog output) |
| **PIR Motion Sensor Module** | 1 | Detects passive infrared motion (digital output) |
| **16×2 LCD with I²C Backpack** | 1 | Displays startup status and real-time hazard messages |
| **Buzzer (3V)** | 1 | Provides audible local warning |
| **LED (with resistor)** | 1 | Provides blinking visual warning during alarm cycles |
| **840-Pin Breadboard & Jumper Wires** | — | Prototyping and physical interconnections |

---

## System Architecture

The system follows a four-layer embedded-to-IoT architecture separating local real-time sensing from network-dependent alerting:

```mermaid
flowchart TB
    subgraph SENSING["1. Sensing Layer"]
        MQ2["MQ-2 Gas Sensor (A0)"]
        FLAME["Flame Sensor (A1)"]
        PIR["PIR Motion Sensor (D4)"]
    end

    subgraph MCU1["2. Processing Layer — Arduino UNO"]
        READ["Sensor Polling Loop"]
        EVAL["Threshold & State Evaluation"]
    end

    subgraph LOCAL["3. Local Alert Layer"]
        LCD["16x2 I2C LCD (0x27)"]
        BUZZER["Buzzer (D8)"]
        LED["LED Indicator (D9)"]
    end

    subgraph MCU2["4. IoT Notification Layer — ESP32"]
        UART["Serial UART Listener (9600 baud)"]
        WIFI["Wi-Fi & NTP Time Sync"]
        SMTP["ESP_Mail_Client (Gmail SMTP :587)"]
    end

    USER["Homeowner Email Inbox"]

    MQ2 --> READ
    FLAME --> READ
    PIR --> READ
    READ --> EVAL
    EVAL --> LCD
    EVAL --> BUZZER
    EVAL --> LED
    EVAL -- "Serial codes: 'G', 'F', 'M'" --> UART
    UART --> WIFI
    WIFI --> SMTP
    SMTP --> USER
```

---

## How the System Works

```mermaid
sequenceDiagram
    participant Sensors as Sensors (MQ-2 / Flame / PIR)
    participant UNO as Arduino UNO
    participant Local as LCD + Buzzer + LED
    participant ESP as ESP32 (Wi-Fi)
    participant SMTP as Gmail SMTP (587)

    Note over UNO,Local: Boot: Serial 9600, LCD displays "System Ready"
    Note over ESP: Boot: Serial 9600, connects to Wi-Fi

    loop Every ~1 second
        Sensors->>UNO: Analog (MQ-2, Flame) & Digital (PIR) readings
        alt Hazard Condition Met
            UNO->>Local: Display hazard message on LCD
            UNO->>Local: Activate buzzer & blink LED (5 cycles)
            UNO->>ESP: Send serial event code ('G', 'F', or 'M')
            ESP->>SMTP: Connect & send high-priority alert email
            SMTP-->>ESP: Delivery status callback logged to Serial
        end
    end
```

1. **Initialization:** The Arduino UNO initializes Serial (`9600` baud), sensor/actuator pins, and the I²C LCD (`"System Ready"` for 2 seconds). Simultaneously, the ESP32 initializes Serial (`9600` baud), connects to Wi-Fi, and registers its SMTP status callback.
2. **Continuous Monitoring:** On each loop iteration, the Arduino UNO reads analog values from `A0` (MQ-2) and `A1` (Flame) and the digital state from `D4` (PIR).
3. **Local Alerting:** When any threshold is crossed, the Arduino prints the corresponding alert message to the LCD, activates the buzzer, and flashes the LED 5 times (`100 ms` on / `100 ms` off).
4. **Serial Event Dispatch:** Immediately after triggering the local alarm, the Arduino transmits `'G'`, `'F'`, or `'M'` over hardware UART.
5. **Email Notification:** The ESP32 reads the incoming character, configures an `ESP_Mail_Session` with NTP time sync (`GMT+3`), and sends a high-priority email through `smtp.gmail.com:587`.

---

## Core Technical Implementation

### Hardware Pin Mapping

Pin assignments verified from `Arduino_Code/Arduino_Code.ino`:

| Component | Arduino UNO Pin | Signal Type | Mode |
| --- | :---: | --- | --- |
| **MQ-2 Gas Sensor** | `A0` | Analog | `INPUT` |
| **Flame Sensor** | `A1` | Analog | `INPUT` |
| **PIR Motion Sensor** | `D4` | Digital | `INPUT` |
| **Buzzer** | `D8` | Digital | `OUTPUT` |
| **LED Indicator** | `D9` | Digital | `OUTPUT` |
| **16×2 I²C LCD** | `A4` (SDA) / `A5` (SCL) | I²C (`0x27`) | Bus |
| **ESP32 Serial Link** | `D1` (TX) / `D0` (RX) | UART (`9600` baud) | Hardware Serial |

### Detection Thresholds & Serial Protocol

| Hazard Event | Trigger Condition | LCD Message | Serial Code | Email Subject |
| --- | --- | --- | :---: | --- |
| **Gas Leak** | `mq2Value > 230` | `Gas Leak Detected!` | `'G'` | `GAS LEAK IN YOUR HOUSE` |
| **Fire** | `flameValue < 300` | `Fire Detected!` | `'F'` | `FIRE EMERGENCY IN YOUR HOUSE` |
| **Motion** | `motionValue == HIGH` | `Motion Detected!` | `'M'` | `SOMEONE ENTERED YOUR HOUSE` |

### Firmware Module Summary

- **[Arduino_Code/Arduino_Code.ino](Arduino_Code/Arduino_Code.ino):** Implements sensor polling, threshold evaluation, LCD messaging (`lcdMessage()`), audible/visual alarm sequencing (`activateAlarm()`), and single-character UART signaling.
- **[Esp_Code/Esp_Code.ino](Esp_Code/Esp_Code.ino):** Manages Wi-Fi connection setup, UART polling (`Serial.available()`), three dedicated SMTP dispatch routines (`send_gasEmail()`, `send_flameEmail()`, `send_motionEmail()`), and delivery status reporting (`smtpCallback()`).

---

## Role & Technical Contributions

This project was developed as an **academic team project** at the Egyptian Chinese University (ECU), Faculty of Computer Science and Information Systems, and is maintained in this repository by **Noura Maher Elamin**.

Because the repository contains the consolidated project deliverables rather than per-contributor commit attribution, the demonstrable technical work represented in this project encompasses:

- **Embedded Firmware Design:** Dual-controller Arduino C/C++ implementation separating real-time sensor acquisition (Arduino UNO) from Wi-Fi SMTP alerting (ESP32).
- **Sensor & Peripheral Interfacing:** Integration of analog (MQ-2, infrared flame) and digital (PIR) sensors alongside an I²C 16×2 LCD, buzzer, and LED alarm routine.
- **Inter-Microcontroller Communication:** Lightweight UART protocol (`9600` baud) mapping detected hazard states to event-specific remote alerts.
- **IoT Cloud Alerting:** Configuration of `ESP_Mail_Client` for authenticated Gmail SMTP delivery over port `587` with NTP synchronization and delivery-status callbacks.
- **Hardware Prototyping & Documentation:** Circuit schematic design, physical model home integration, and technical documentation.

---

## Project Structure

```text
Home-Protection-System/
├── Arduino_Code/
│   └── Arduino_Code.ino                  # Arduino UNO sensor acquisition, local alarm & UART TX sketch
├── Esp_Code/
│   └── Esp_Code.ino                      # ESP32/ESP8266 Wi-Fi & Gmail SMTP alert sketch
├── Images/
│   ├── Home-Protection-System.jpg        # Physical prototype enclosure photograph
│   ├── Circuit-Wiring-Diagram.webp       # Component wiring reference diagram
│   └── Home-Protection-Circuit-Enhanced.png  # Proteus circuit simulation schematic
└── README.md                             # Project documentation
```

> **Architectural Note:** Each `.ino` sketch is intentionally kept inside a matching directory (`Arduino_Code/Arduino_Code.ino` and `Esp_Code/Esp_Code.ino`) to comply with the Arduino IDE sketch folder requirement, allowing either firmware target to be opened and flashed directly without restructuring.

---

## Installation & Setup

### Prerequisites

- **Arduino IDE** (1.8.x or 2.x)
- **Board Packages:**
  - Arduino AVR Boards (pre-installed for Arduino UNO)
  - ESP32 Board Package by Espressif Systems (install via *Boards Manager*)
- **Required Libraries** (install via Arduino IDE *Library Manager*):
  - `LiquidCrystal I2C` (for `LiquidCrystal_I2C.h`)
  - `ESP Mail Client` by Mobizt (for `ESP_Mail_Client.h`)

### Step-by-Step Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nouramaherelamin/Home-Protection-System.git
   cd Home-Protection-System
   ```

2. **Flash the Arduino UNO:**
   - Open `Arduino_Code/Arduino_Code.ino` in Arduino IDE.
   - Select **Board:** `Arduino Uno` and the corresponding COM port.
   - Click **Upload**. *(Disconnect wires on `D0`/`D1` while uploading over USB if connected to the ESP32.)*

3. **Configure and Flash the ESP32:**
   - Open `Esp_Code/Esp_Code.ino` in Arduino IDE.
   - Update the Wi-Fi, sender, and recipient placeholders (see [Configuration](#configuration)).
   - Select **Board:** `ESP32 Dev Module` (or your specific ESP32 board) and its COM port.
   - Click **Upload**.

4. **Assemble and Power the Hardware:**
   - Connect the sensors, I²C LCD, buzzer, and LED to the Arduino UNO according to the [Hardware Pin Mapping](#hardware-pin-mapping).
   - Connect Arduino UNO UART TX/RX to the ESP32 RX/TX (using appropriate logic-level shifting for the 5V Arduino TX to 3.3V ESP32 RX line) and share a common `GND`.

---

## Configuration

The repository uses placeholder constants in `Esp_Code/Esp_Code.ino` and calibration constants in `Arduino_Code/Arduino_Code.ino`. No `.env` file is used because both sketches compile directly for microcontrollers.

### ESP32 Credentials & Mail Settings (`Esp_Code/Esp_Code.ino`)

| Constant / Field | Default Placeholder | Description |
| --- | --- | --- |
| `WIFI_SSID` | `"WIFI NAME"` | Local 2.4 GHz Wi-Fi network name |
| `WIFI_PASSWORD` | `"WIFI PASSWORD"` | Wi-Fi password |
| `AUTHOR_EMAIL` | `"SENDER EMAIL"` | Gmail address used to send alert emails |
| `AUTHOR_PASSWORD` | `"SENDER PASSWORD"` | **Gmail App Password** (standard account passwords are rejected by Gmail SMTP) |
| `SMTP_HOST` | `"smtp.gmail.com"` | SMTP server hostname |
| `SMTP_PORT` | `587` | SMTP STARTTLS port |
| `message.addRecipient(...)` | `"Recipient name"`, `"Recipient E-mail"` | Alert recipient name and email (set in `send_gasEmail`, `send_motionEmail`, and `send_flameEmail`) |
| `session.time.gmt_offset` | `3` | Timezone offset in hours for NTP timestamps (currently `GMT+3`) |

### Sensor Calibration (`Arduino_Code/Arduino_Code.ino`)

| Constant | Default Value | Notes |
| --- | :---: | --- |
| `MQ2Threshold` | `230` | Increase or decrease based on ambient baseline readings after MQ-2 warm-up |
| `flameThreshold` | `300` | Adjust based on ambient IR light and flame sensor potentiometer sensitivity |

> **Security Notice:** Never commit real Wi-Fi passwords, Gmail App Passwords, or personal email addresses to version control.

---

## Usage & Testing

This project is verified through physical hardware testing and Serial Monitor diagnostics (there is no automated unit test suite in the repository).

1. **Power On:** Supply power to both the Arduino UNO and ESP32.
   - The 16×2 LCD displays `System Ready` for 2 seconds and then clears.
   - Open the ESP32 Serial Monitor at `9600` baud to verify `WiFi connected.` and confirm the assigned IP address.
2. **Test Gas Detection:** Expose the MQ-2 sensor to a safe test gas source (e.g., unlit lighter gas) after sensor warm-up. Verify the LCD displays `Gas Leak Detected!`, the buzzer and LED activate, and the gas alert email arrives.
3. **Test Flame Detection:** Bring a controlled flame source near the infrared flame sensor. Verify `Fire Detected!` appears on the LCD, the alarm triggers, and the fire alert email arrives.
4. **Test Motion Detection:** Move across the PIR sensor's field of view. Verify `Motion Detected!` appears on the LCD, the alarm triggers, and the motion alert email arrives.
5. **Inspect Delivery Logs:** Monitor the ESP32 Serial output (`9600` baud) for `Message sent success` confirmations from `smtpCallback()`.

---

## Limitations & Future Improvements

### Current Implementation Limitations

- **Blocking Delays:** Both sketches rely on `delay()` (`900 ms` LCD hold, `1000 ms` alarm blink, `1200 ms` post-alert pause, and `1000 ms` loop interval), which temporarily pauses other sensor checks during an active alert.
- **Unframed Serial Protocol:** Communication uses single ASCII characters (`'G'`, `'F'`, `'M'`) without message framing, acknowledgments, or error checking.
- **Duplicate Email Setup Code:** `send_gasEmail()`, `send_flameEmail()`, and `send_motionEmail()` repeat identical `ESP_Mail_Session` setup logic that could be refactored into a single parameterized helper.
- **Compile-Time Configuration:** Wi-Fi credentials, SMTP login details, and recipient addresses are hardcoded in `Esp_Code.ino` rather than provisioned dynamically (e.g., via Wi-Fi captive portal or NVS storage).
- **Unused Includes / Stubs:** `SoftwareSerial.h` in `Arduino_Code.ino`, `sd_diskio.h` and the empty `rootCACert` placeholder in `Esp_Code.ino` are currently unused.
- **No Automated Tests:** Verification relies on manual hardware-in-the-loop testing.

### Planned Future Improvements

- **Non-Blocking Firmware & Alert Cooldowns:** Replace `delay()` calls with `millis()`-based scheduling and add email rate-limiting to prevent inbox flooding during sustained hazards.
- **Expanded Gas Sensing:** Integrate additional sensors such as an MQ-135 for broader air-quality and toxic-gas coverage.
- **AI & Edge Vision:** Explore machine learning and edge-based computer vision for reduced false positives and richer threat classification.
- **Smart Assistant & Fail-Safe Integration:** Add voice-assistant alert integration, hardware redundancy, and battery backup for power-loss resilience.

---

## Author & Contact

<div align="center">

**Noura Maher Elamin**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nouramaherelamin/)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nouramaherelamin)

</div>
