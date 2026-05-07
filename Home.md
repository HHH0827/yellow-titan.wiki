# Yellow-Titan: Camera-based Object Sorting System

**Long Title:** Camera-based Object Sorting System Using ESP32-CAM, XIAO BLE nRF52840 and Zephyr-based Servo Control  
**Short Title:** Yellow-Titan  
**Team Members:** Yuehe Hao, Ruiman Sun  

## 1. Introduction and Scenario

## 2. System Overview

## 3. Hardware Architecture

## 4. Software Implementation

## 5. Sensor and Actuator Integration

## 6. Wireless Communication Design

## 7. Dashboard Design

## 8. Algorithm Scheme

## 9. DIKW Pyramid Abstraction

## 10. Zephyr RTOS Features

## 11. Deliverables and KPIs

## 12. Team Member Roles

## 13. Timeline

## 14. Current Progress

## 15. Risks and Backup Plan

## 1. Introduction and Scenario

This project develops a small-scale camera-based object sorting system using an ESP32-CAM module, a XIAO BLE nRF52840 development board and a servo motor. The ESP32-CAM captures images of coloured objects placed in the sorting area and streams the image data to a PC base station through Wi-Fi.

The PC base station applies an OpenCV-based HSV colour recognition algorithm to classify the object as red, green, blue or unknown. The classification result is then sent to the XIAO BLE nRF52840 board using Bluetooth Low Energy. The XIAO BLE board runs Zephyr RTOS and controls a servo motor through PWM signals.

Based on the detected colour, the servo motor rotates the sorting arm to guide the object into the corresponding bin. The dashboard on the PC displays the detected colour, object count, BLE connection status, servo status and overall system state in real time.

This system demonstrates an embedded IoT workflow that combines camera sensing, wireless communication, real-time decision-making and physical actuation.


