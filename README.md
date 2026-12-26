
# Node.IO V1 – IoT Environmental Data Logger

**PCBMentor | Open Source Hardware Academy**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Hardware](https://img.shields.io/badge/Hardware-Open%20Source-blue)
![MCU](https://img.shields.io/badge/MCU-ESP32--C3-red)
![EDA](https://img.shields.io/badge/EDA-KiCad-purple)
![Version](https://img.shields.io/badge/Version-1.0-orange)

<p align="center">
  <img src="Data%20Logger_Node.IO%20V1/Images/real.jpg" width="650" alt="Node.IO V1 Manufactured PCB">
</p>

## Project Overview

Node.IO V1 is an open-source IoT hardware platform designed for environmental monitoring, motion sensing, data acquisition, and local data logging.

The board is built around the ESP32-C3 microcontroller and integrates environmental sensors, wireless communication, microSD card storage, USB connectivity, and a rechargeable battery management system.

The platform is designed to support the development of portable data loggers, wireless sensor nodes, environmental monitoring systems, and other IoT applications.

This project was developed as part of the PCBMentor Open Source Hardware Academy to provide students, electronics enthusiasts, and hardware engineers with practical exposure to real-world hardware product design.

## Key Features

- ESP32-C3 microcontroller
- Wi-Fi and Bluetooth Low Energy connectivity
- Temperature, humidity, and atmospheric pressure sensing
- Three-axis acceleration and motion sensing
- MicroSD card interface for local data storage
- USB Type-C connectivity
- USB-to-UART programming and debugging
- Rechargeable lithium-ion battery support
- Battery charging and protection
- Power-path management
- Regulated 3.3V power supply
- RGB status indicator
- Boot and reset buttons
- Compact PCB design
- Open-source hardware design files

## Major Hardware Components

| Component | Part Number | Function |
|---|---|---|
| Microcontroller | ESP32-C3-MINI-1-N4 | Processing and wireless communication |
| Environmental Sensor | BME280 | Temperature, humidity and pressure sensing |
| Accelerometer | BMA400 | Three-axis acceleration and motion detection |
| Battery Charger | BQ24075 | Battery charging and power-path management |
| Battery Protection IC | BQ297xx | Lithium-ion battery protection |
| USB-to-UART Converter | CP2102N | Firmware programming and serial communication |
| Voltage Regulator | 3.3V LDO | System voltage regulation |
| RGB LED | SK6812 | Visual status indication |
| MicroSD Card Interface | DM3D-SF | Local data storage |

## Technical Specifications

| Parameter | Specification |
|---|---|
| Processor Architecture | 32-bit RISC-V |
| Microcontroller | ESP32-C3 |
| Flash Memory | 4 MB |
| Wireless Connectivity | 2.4 GHz Wi-Fi and BLE |
| System Voltage | 3.3V |
| USB Interface | USB Type-C |
| Sensor Communication | I2C |
| MicroSD Communication | SPI |
| Programming Interface | UART |
| Environmental Parameters | Temperature, Humidity, Pressure |
| Motion Detection | Three-axis acceleration |
| Power Source | USB or rechargeable lithium-ion battery |
| PCB Design Software | KiCad |
| Hardware Version | V1.0 |

## System Architecture

The Node.IO V1 hardware architecture is divided into five major functional blocks.

### Processing and Wireless Communication

The ESP32-C3 serves as the central processing unit, responsible for sensor communication, data processing, storage management, and wireless connectivity.

### Environmental and Motion Sensing

The BME280 environmental sensor measures temperature, humidity, and atmospheric pressure.

The BMA400 accelerometer provides three-axis acceleration measurements for motion detection and activity monitoring.

### Data Storage

The microSD card interface provides local storage for sensor measurements and application data, enabling offline data logging and subsequent analysis.

### Power Management

The power management section integrates USB power input, battery charging, battery protection, power-path management, and voltage regulation for portable battery-powered operation.

### Programming and Debugging

The USB-to-UART interface enables firmware uploading, serial communication, and debugging during embedded software development.

## Schematic Design

The schematic is organized into functional blocks, including the microcontroller, power management, sensor interfaces, communication interfaces, and data storage circuitry.

<p align="center">
  <img src="Data%20Logger_Node.IO%20V1/Images/Schematics.png" width="1000" alt="Node.IO V1 Schematic Design">
</p>

## PCB Layout

The PCB layout demonstrates the practical integration of multiple hardware subsystems, with consideration for component placement, signal routing, grounding, power distribution, and manufacturability.

<p align="center">
  <img src="Data%20Logger_Node.IO%20V1/Images/pcblayout.png" width="750" alt="Node.IO V1 PCB Layout">
</p>

## 3D PCB Visualization

The 3D visualization provides a representation of the board's physical structure, component arrangement, connector placement, and mechanical configuration.

<p align="center">
  <img src="Data%20Logger_Node.IO%20V1/Images/3D.png" width="750" alt="Node.IO V1 3D PCB Render">
</p>

## Hardware Prototype

Node.IO V1 has been manufactured as a physical hardware prototype, demonstrating the transition from schematic design and PCB layout to physical hardware implementation.

The prototype provides a platform for hardware bring-up, firmware development, sensor integration, and functional testing.

## Applications

- Environmental monitoring systems
- Wireless IoT sensor nodes
- Portable data loggers
- Weather monitoring stations
- Motion and activity monitoring
- Smart agriculture
- Remote sensing systems
- Embedded systems development
- Research and electronics prototyping
- Hardware engineering education

## Learning Objectives

By studying and working with this project, learners can develop practical knowledge in:

- Hardware system architecture
- Electronic component selection
- Datasheet interpretation
- ESP32-based hardware design
- Lithium-ion battery management
- Power supply circuit design
- Digital communication protocols
- Sensor integration
- MicroSD card interfacing
- Schematic capture
- PCB layout and routing
- Design for manufacturing (DFM)
- Hardware prototyping and testing

## Hardware Design Files

The hardware design files are available for educational purposes, further development, and hardware design exploration.

[Access Node.IO V1 Project Files](./Data%20Logger_Node.IO%20V1/)

## Getting Started

1. Clone or download this repository.
2. Open the hardware design files using KiCad.
3. Review the schematic and functional blocks.
4. Study the component datasheets.
5. Explore the PCB layout and design decisions.
6. Develop firmware for sensor acquisition and data logging.
7. Modify and improve the design for your application.

Before manufacturing or deploying the board, verify the electrical ratings, component requirements, battery compatibility, and design performance.

## About PCBMentor

PCBMentor is an Open Source Hardware Academy dedicated to making electronics, PCB design, and hardware engineering education accessible to everyone.

Our mission is to bridge the gap between theoretical knowledge and practical engineering skills by providing open-source hardware projects, practical training, educational resources, and community-driven learning opportunities.

We believe that access to quality hardware engineering education should not be limited by financial or geographical barriers.

## Contributing

Contributions are welcome from students, engineers, developers, and hardware enthusiasts.

You can contribute by:

- Improving the hardware design
- Developing firmware
- Creating additional documentation
- Reporting design issues
- Developing new applications
- Submitting pull requests

## License

Copyright (c) 2026 Joseph Ogbonna | PCBMentor

This project is licensed under the MIT License.

You are free to use, modify, and distribute the design files for personal, educational, and commercial purposes, subject to the license terms.

See the [LICENSE](LICENSE) file for full details.

## Support PCBMentor

If you find this project valuable:

- Star this repository
- Share it with other engineers and students
- Contribute to the project
- Support open-source hardware education

Together, we can make hardware engineering education accessible to everyone.

---

**Designed by [Joseph Ogbonna](https://github.com/Ogbonna-Joseph)**

**PCBMentor – Open Source Hardware Academy**

*Learn. Design. Build. Share.*
