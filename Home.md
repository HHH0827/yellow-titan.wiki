# Yellow-Titan: Camera-based Object Sorting System

**Long Title:** Camera-based Object Sorting System Using ESP32-CAM, XIAO BLE nRF52840 and Zephyr-based Servo Control  
**Short Title:** Yellow-Titan  
**Team Members:** Yuehe Hao, Ruiman Sun  

---

## Contents

1. [Introduction and Scenario](#1-introduction-and-scenario)
2. [System Overview](#2-system-overview)
3. [Hardware Architecture](#3-hardware-architecture)
4. [Software Implementation](#4-software-implementation)
5. [Sensor and Actuator Integration](#5-sensor-and-actuator-integration)
6. [Wireless Communication Design](#6-wireless-communication-design)
7. [Dashboard Design](#7-dashboard-design)
8. [Algorithm Scheme](#8-algorithm-scheme)
9. [DIKW Pyramid Abstraction](#9-dikw-pyramid-abstraction)
10. [Zephyr RTOS Features](#10-zephyr-rtos-features)
11. [Deliverables and KPIs](#11-deliverables-and-kpis)
12. [Team Member Roles](#12-team-member-roles)
13. [Timeline](#13-timeline)
14. [Current Progress](#14-current-progress)
15. [Risks and Backup Plan](#15-risks-and-backup-plan)

---

## 1. Introduction and Scenario

This project develops a small-scale camera-based object sorting system using an ESP32-CAM module, a XIAO BLE nRF52840 development board and a servo motor. The ESP32-CAM captures images of coloured objects placed in the sorting area and streams the image data to a PC base station through Wi-Fi.

The PC base station applies an OpenCV-based HSV colour recognition algorithm to classify the object as red, green, blue or unknown. The classification result is then sent to the XIAO BLE nRF52840 board using Bluetooth Low Energy. The XIAO BLE board runs Zephyr RTOS and controls a servo motor through PWM signals.

Based on the detected colour, the servo motor rotates the sorting arm to guide the object into the corresponding bin. The dashboard on the PC displays the detected colour, object count, BLE connection status, servo status and overall system state in real time.

This system demonstrates an embedded IoT workflow that combines camera sensing, wireless communication, real-time decision-making and physical actuation.

---

## 2. System Overview

The system consists of three main parts:

1. **ESP32-CAM Camera Node**  
   The ESP32-CAM captures images of coloured objects and streams image frames to the PC base station over Wi-Fi.

2. **PC Base Station**  
   The PC receives the ESP32-CAM image stream, performs HSV-based colour recognition using OpenCV, updates the dashboard and sends sorting commands to the XIAO BLE board through BLE.

3. **XIAO BLE nRF52840 Actuator Node**  
   The XIAO BLE board runs Zephyr RTOS, receives BLE sorting commands and controls the servo motor using PWM signals.

The overall workflow is:

**Object placed in sorting area → ESP32-CAM image capture → PC colour recognition → BLE command → XIAO BLE servo control → object sorted into bin → dashboard updated.**

---

## 3. Hardware Architecture

```mermaid
flowchart LR
    A["ESP32-CAM<br/>Camera Image Capture<br/>Wi-Fi Image Stream"] -->|Wi-Fi / HTTP Stream| B["PC Base Station<br/>OpenCV Colour Detection<br/>Dashboard<br/>BLE Central Client"]
    B -->|BLE GATT Command| C["XIAO BLE nRF52840<br/>Zephyr RTOS<br/>BLE Peripheral<br/>PWM Servo Control"]
    C -->|PWM Signal| D["Servo Motor<br/>Sorting Arm / Gate"]
```

---

## 4. Software Implementation

### 4.1 ESP32-CAM Flow

```mermaid
flowchart TD
    A["Start ESP32-CAM"] --> B["Connect to Wi-Fi"]
    B --> C["Initialise Camera Module"]
    C --> D["Start HTTP / MJPEG Stream"]
    D --> E["Continuously Stream Frames to PC"]
```

### 4.2 PC Base Station Flow

```mermaid
flowchart TD
    A["Start PC Program"] --> B["Connect to ESP32-CAM Stream"]
    B --> C["Connect to XIAO BLE"]
    C --> D["Capture Image Frame"]
    D --> E["Crop Region of Interest"]
    E --> F["Convert RGB/BGR to HSV"]
    F --> G["Detect Dominant Colour"]
    G --> H["Update Dashboard and Object Count"]
    H --> I["Send BLE Command to XIAO BLE"]
    I --> D
```

### 4.3 XIAO BLE Zephyr Flow

```mermaid
flowchart TD
    A["Start Zephyr RTOS"] --> B["Initialise BLE Peripheral"]
    B --> C["Initialise PWM for Servo Motor"]
    C --> D["Wait for BLE Command"]
    D --> E{"Command Received?"}
    E -- RED --> F["Move Servo to 30 Degrees"]
    E -- GREEN --> G["Move Servo to 90 Degrees"]
    E -- BLUE --> H["Move Servo to 150 Degrees"]
    E -- UNKNOWN --> I["Move Servo to Neutral Position"]
    F --> J["Send Status Back to PC"]
    G --> J
    H --> J
    I --> J
    J --> D
```

---

## 5. Sensor and Actuator Integration

### 5.1 Sensor Integration

The main sensor used in this project is the ESP32-CAM image sensor. It captures image frames of objects placed in the sorting area.

The camera data is used to extract:

- Object colour
- Region of interest
- Classification confidence
- Timestamp

The PC processes the image stream and converts raw image data into colour classification results.

### 5.2 Actuator Integration

The main actuator is the servo motor connected to the XIAO BLE nRF52840 board. The XIAO BLE board controls the servo motor using PWM signals generated under Zephyr RTOS.

| Detected Colour | Servo Angle | Sorting Direction |
|---|---:|---|
| Red | 30° | Left bin |
| Green | 90° | Centre bin |
| Blue | 150° | Right bin |
| Unknown | 90° | Reject / Neutral |

---

## 6. Wireless Communication Design

The system uses two wireless communication methods:

1. **Wi-Fi image streaming** between the ESP32-CAM and the PC base station.
2. **Bluetooth Low Energy communication** between the PC base station and the XIAO BLE nRF52840 board.

The XIAO BLE board acts as a BLE peripheral, while the PC acts as a BLE central device. The PC writes the sorting command to a custom BLE GATT characteristic. The command can be simplified into a one-byte message for reliable communication.

| BLE Command | Meaning |
|---|---|
| 0x01 | Red object |
| 0x02 | Green object |
| 0x03 | Blue object |
| 0x00 | Unknown / Neutral |

### Message Protocol Diagram

```mermaid
sequenceDiagram
    participant CAM as ESP32-CAM
    participant PC as PC Base Station
    participant XIAO as XIAO BLE nRF52840
    participant SERVO as Servo Motor

    CAM->>PC: Wi-Fi image stream
    PC->>PC: OpenCV HSV colour recognition
    PC->>XIAO: BLE GATT write command
    XIAO->>SERVO: PWM servo control
    XIAO->>PC: BLE status notification
    PC->>PC: Dashboard update
```

---

## 7. Dashboard Design

The PC dashboard will be used to visualise the system state in real time. The dashboard is planned to display:

1. Live camera frame or latest captured frame
2. Current detected colour
3. Classification confidence score
4. Servo angle
5. Object count, including red_count, green_count, blue_count and unknown_count
6. BLE connection status
7. Event log, including timestamp, detected colour and servo action

---

## 8. Algorithm Scheme

### 8.1 Colour Recognition Algorithm

The system uses OpenCV-based colour recognition. The basic algorithm is:

1. Receive image frame from the ESP32-CAM stream.
2. Crop a fixed region of interest.
3. Convert the image from RGB/BGR to HSV colour space.
4. Apply HSV threshold masks for red, green and blue.
5. Count the valid pixels in each colour mask.
6. Select the colour with the largest valid mask area.
7. If the largest mask area is below the threshold, classify the object as unknown.

### 8.2 Majority Voting

To reduce misclassification, the system will use five-frame majority voting.

| Frame | Detected Colour |
|---|---|
| 1 | Red |
| 2 | Red |
| 3 | Unknown |
| 4 | Red |
| 5 | Blue |

The final classification result is red because red appears most frequently.

### 8.3 Decision Logic

| Detected Colour | BLE Command | Servo Angle |
|---|---|---:|
| Red | RED | 30° |
| Green | GREEN | 90° |
| Blue | BLUE | 150° |
| Unknown | UNKNOWN | 90° |

---

## 9. DIKW Pyramid Abstraction

| DIKW Layer | Project Mapping |
|---|---|
| Data | Raw image frames from ESP32-CAM, BLE command data and servo status |
| Information | Detected colour, confidence score, object count and current servo angle |
| Knowledge | The system determines the correct sorting category and corresponding servo angle based on colour recognition |
| Wisdom | The system automatically controls the servo motor to guide the object into the correct bin and updates the dashboard for monitoring |

In this project, raw camera frames are first collected as data. The PC base station processes the raw frames into colour classification information. Based on the detected colour, the system determines the appropriate sorting decision. Finally, the servo motor performs the physical sorting action, and the dashboard records the result for user monitoring.

---

## 10. Zephyr RTOS Features

The XIAO BLE nRF52840 board runs Zephyr RTOS. The following Zephyr features are planned for the implementation:

| Zephyr Feature | Use in This Project |
|---|---|
| Bluetooth LE GATT | Receives sorting commands from the PC through a custom BLE characteristic |
| PWM driver | Generates PWM signals to control the servo motor angle |
| GPIO driver | Controls onboard LED for system status indication |
| k_msgq | Passes BLE commands from the BLE callback to the servo control logic |
| k_work_delayable | Moves the servo back to the neutral position after a fixed delay |
| DeviceTree overlay | Configures PWM and GPIO pins for the XIAO BLE board |
| Logging subsystem | Logs BLE connection state, received commands and servo movement |

---

## 11. Deliverables and KPIs

| Deliverable | KPI |
|---|---|
| ESP32-CAM image streaming | The ESP32-CAM provides a stable image stream to the PC for at least 3 minutes |
| Colour recognition | The system classifies red, green and blue objects with at least 80% accuracy under controlled lighting |
| BLE communication | The PC sends the colour command to the XIAO BLE within 1 second after classification |
| Servo control | The servo rotates to the correct target angle in at least 8 out of 10 trials |
| Dashboard visualisation | The dashboard updates colour, count and servo status within 1 second |
| Full system integration | The complete pipeline from image capture to servo movement succeeds in at least 8 out of 10 test objects |

---

## 12. Team Member Roles

### Yuehe Hao

Responsible for ESP32-CAM setup, Zephyr RTOS setup, BLE GATT peripheral implementation, PWM servo control, DeviceTree configuration, command handling and actuator testing.

### Ruiman Sun

Responsible for the PC base station, BLE central client, OpenCV colour detection, colour classification testing, Wi-Fi image streaming, ROI selection, HSV threshold tuning, dashboard development, event logging, system integration, wiki documentation and demo preparation.

---

## 13. Timeline

| Week | Task | Responsible Member |
|---|---|---|
| Week 9 | Finalise architecture, topic description and equipment list | All |
| Week 10 | ESP32-CAM image stream working | Yuehe Hao |
| Week 10 | Basic OpenCV colour detection working | Ruiman Sun |
| Week 10 | XIAO BLE Zephyr PWM servo control working | Yuehe Hao |
| Week 10 | BLE communication test between PC and XIAO BLE | All |
| Week 11 | Milestone demo: image stream, colour detection, BLE command and servo movement | All |
| Week 12 | Dashboard, object counting and event logging | Ruiman Sun |
| Week 12 | Improve colour detection stability using majority voting | Ruiman Sun |
| Week 13 | Final integration, poster, wiki update and final demo testing | All |

---

## 14. Current Progress

The current progress of the project includes:

- Project topic and short title have been finalised.
- Main hardware components have been selected: ESP32-CAM, XIAO BLE nRF52840 and servo motor.
- Overall system architecture has been designed.
- Wireless communication approach has been selected: Wi-Fi image streaming and BLE GATT command transmission.
- Initial colour recognition algorithm has been planned using OpenCV and HSV thresholding.
- Servo angle mapping for red, green, blue and unknown categories has been defined.

The next step is to implement the ESP32-CAM image stream, test basic colour recognition and develop BLE communication between the PC and XIAO BLE board.

---

## 15. Risks and Backup Plan

| Risk | Backup Plan |
|---|---|
| ESP32-CAM image stream is unstable | Reduce image resolution or use still-image capture instead of continuous streaming |
| Colour recognition is affected by lighting | Use fixed lighting, fixed camera position and fixed region of interest |
| BLE communication is unstable | Use simple one-byte commands instead of long JSON messages |
| Servo motor jitters or lacks power | Use an external 5V power supply and connect common ground with XIAO BLE |
| Full physical sorting structure is not ready | Demonstrate correct servo angle control first, then improve the mechanical sorting gate |