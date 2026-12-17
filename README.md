# Smart Lab – IoT-Based Laboratory Management System

An IoT-based Smart Laboratory Management System designed to automate laboratory access control, attendance tracking, online examinations, and remote laboratory monitoring.

## Project Status

This repository currently contains project documentation, system design, and supporting materials.

The project was developed as an IoT-based Smart Laboratory Management System integrating RFID authentication, face recognition, attendance management, and laboratory monitoring.

The source code and hardware implementation files are not currently included in this repository.

## 📌 Project Overview

Smart Lab is an integrated IoT and software solution developed to modernize traditional academic laboratories by improving security, automating administrative tasks, and providing a centralized platform for laboratory management.

The system combines **RFID authentication** and **Face Recognition** to provide secure access control, automatically records student attendance, supports online examinations, and enables remote control of laboratory devices.

## ✨ Key Features

### 🔐 Smart Access Control
- Dual-factor authentication using RFID cards and Face Recognition.
- Real-time face verification using computer vision.
- Automatic door locking and unlocking using a servo motor.
- LCD display for authentication status.
- LED indicators for access feedback.

### 📝 Automated Attendance
- Automatic attendance recording after successful authentication.
- Date and time logging.
- Student attendance history.
- Integration with the laboratory management platform.

### 🖥️ Web-Based Management Platform

**Doctor Module**
- Secure login system.
- Create and manage online examinations.
- View student examination results.
- Remotely control laboratory lighting.

**Student Module**
- Secure login system.
- View available examinations.
- Take and submit examinations.
- View examination results.
- Check attendance records.

### 🤖 IoT Integration
- ESP32-based hardware communication.
- RFID reader integration using MFRC522.
- ESP32-CAM integration.
- Servo motor control.
- LCD and LED management.
- Communication between hardware components and the software platform.

## 🏗️ System Architecture

The access authentication workflow:

1. The student scans their RFID card.
2. The camera captures the student's face.
3. The Face Recognition system verifies the identity.
4. The system grants or denies access.
5. Attendance is recorded automatically after successful authentication.
6. The servo motor unlocks the laboratory door.
7. The door locks again automatically.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python, C/C++ |
| Computer Vision | OpenCV, Face Recognition |
| Web Development | HTML, CSS, JavaScript |
| Backend | Flask (where applicable) |
| Database | MySQL |
| Microcontrollers | ESP32, ESP32-CAM |
| Hardware | MFRC522, Servo Motor, LCD, LEDs |
| Development Tools | Arduino IDE |

## 🖼️ Project Gallery

### 3D Laboratory Design

## Project Images
## Project Images

![Smart Lab 3D Design 1](Smart-Lab-IOT-Based-Laboratory-Management-System-main/SmartLab%203D%20Image%201.jpg)

![Smart Lab 3D Design 2](Smart-Lab-IOT-Based-Laboratory-Management-System-main/SmartLab%203D%20Image%202.jpg)
## 🎓 Graduation Project

**Faculty:** Faculty of Computers and Artificial Intelligence  
**University:** Damietta University  
**Academic Year:** 2025–2026

**Supervisor:** Prof. Dr. Ahmed Mohamed Rabea

### 👥 Team Members

- Ibrahim El-Sayed Shaaban Mustafa
- Ehab Mustafa Abd El-Monem Al-Rifai
- Muhamed Osama Attia Ahmed Yousef
- Ahmed Muhamed Mohamed Abdo El-Sady
- Emad Mohamed Abd El-Aziz Shabana

## 📄 Project Documentation

The repository includes the project documentation and presentation materials:

- Smart Lab Graduation Book
- Smart Lab Graduation Banner
- 3D Laboratory Design Images
- Project Demonstration Video

## 🚀 Project Goal

The main goal of Smart Lab is to transform traditional educational laboratories into smarter, more secure, and automated environments through the integration of IoT, computer vision, and web technologies.

---

**Developed as a Graduation Project – 2025/2026**  
**Faculty of Computers and Artificial Intelligence – Damietta University**
