# 🔒 Smart Lab Guardian

> An Intelligent Laboratory Security and Automation System based on the LPC2148 ARM7 Microcontroller.

![Project Banner](images/project_setup.jpg)

---

## 📖 Overview

Smart Lab Guardian is an embedded automation and security solution designed to manage laboratory equipment securely and efficiently. The system integrates authentication, scheduling, remote control, device management, and emergency monitoring into a single platform.

The project utilizes the LPC2148 ARM7 microcontroller as the central processing unit and combines multiple peripherals such as a keypad, RTC module, LCD display, IR receiver, buzzer, and relay-controlled devices.

---

## 🚀 Key Features

✅ Password-Protected Access Control

✅ Real-Time Device Scheduling

✅ IR Remote Device Operation

✅ Emergency Alert System

✅ LCD Status Monitoring

✅ Multi-Device Control

✅ RTC-Based Automation

✅ Secure Laboratory Management

---

# 🏗️ System Architecture

## Block Diagram
![Project Banner](images/block_diagram.png)

The Smart Lab Guardian system consists of several input modules connected to the LPC2148 microcontroller, which processes user commands and controls laboratory devices through output modules.

---

# 🧩 Hardware Components

## 1️⃣ LPC2148 ARM7 Microcontroller

<img src="images/lpc2148.jpg" width="350"/>

### Role
The LPC2148 serves as the central controller that coordinates all operations within the system.

### Responsibilities

- User authentication
- Device control
- RTC management
- LCD communication
- Emergency monitoring
- Alert generation

---

## 2️⃣ 4×4 Matrix Keypad

<img src="images/keypad.jpg" width="250"/>

### Purpose

Used for:

- Password entry
- System configuration
- Menu navigation

### Benefits

- Easy operation
- Secure user authentication

---

## 3️⃣ RTC Module

<img src="images/rtc_image.html" width="250"/>

### Purpose

Maintains accurate date and time information.

### Benefits

- Scheduled operation
- Time-based automation
- Event logging support

---

## 4️⃣ TSOP1738 IR Receiver

<img src="images/tsop1738_image.jpg" width="250"/>

### Purpose

Receives commands from the IR Remote Control.

### Applications

- Remote device management
- Wireless operation

---

## 5️⃣ IR Remote Control

<img src="images/remote_image.jpg" width="250"/>

### Functionality

- Turn devices ON/OFF
- Control system remotely
- Quick access to operations

---

## 6️⃣ 16×2 LCD Display

<img src="images/lcd.png" width="350"/>

### Purpose

Displays:

- Menu options
- Device status
- User prompts
- Emergency messages

---

## 8️⃣ Buzzer

<img src="images/buzzer_image.jpg" width="200"/>

### Purpose

Provides audible notifications for:

- Emergency alerts
- Security alarms
- System warnings

---

## 9️⃣ Emergency Switch

<img src="images/push_button.jpg" width="200"/>

### Purpose

Allows immediate emergency intervention.

### Functions

- Emergency shutdown
- Alert triggering
- Safety protection

---

# ⚙️ Working Principle

```text
User Authentication
        │
        ▼
   Keypad Input
        │
        ▼
LPC2148 Verification
        │
 ┌──────┼────────┐
 ▼      ▼        ▼
LCD   Devices   Buzzer
Display Control Alerts
        │
        ▼
RTC Scheduling &
IR Remote Commands
```

### Workflow

1. User enters credentials through the keypad.
2. LPC2148 validates authentication.
3. LCD displays system status.
4. Devices are controlled via:
   - Keypad
   - IR Remote
   - RTC Scheduling
5. Emergency events activate buzzer alerts.
6. System continuously monitors and manages connected devices.

---

# 📸 Hardware Prototype

![Prototype](images/project_setup.jpg)

The complete Smart Lab Guardian prototype demonstrating integrated laboratory access control, automation, and security monitoring.

---

# 📊 Hardware Specifications

| Component | Specification |
|------------|--------------|
| Controller | LPC2148 ARM7 |
| Display | 16×2 LCD |
| Input Device | 4×4 Keypad |
| RTC | Real-Time Clock Module |
| IR Receiver | TSOP1738 |
| Alarm | Piezo Buzzer |
| Control Unit | Relay Driver Circuit |
| Remote Control | Infrared Remote |

---

# 🎯 Applications

- Engineering Laboratories
- Research Labs
- Computer Laboratories
- Electronics Laboratories
- Industrial Automation
- Educational Institutions

---

# ✅ Advantages

- Enhanced security
- Automated device scheduling
- Reduced power wastage
- User-friendly operation
- Fast emergency response
- Reliable embedded solution

---

# 🔮 Future Enhancements

- IoT Connectivity
- Mobile Application Control
- RFID Authentication
- Biometric Access Control
- Cloud Monitoring Dashboard
- Data Logging System

---
