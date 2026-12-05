# Smart Rainwater Tank Monitoring System

An IoT-based water level monitoring and automated pump control system built using an **ESP8266 (NodeMCU)** and an **HC-SR04 ultrasonic sensor**.

## Live Dashboard
View the web interface here: [Open Live Dashboard](https://github.io)

## Hardware Components
* **Microcontroller:** ESP8266 (NodeMCU / ESP8266MOD)
* **Sensor:** HC-SR04 Ultrasonic Distance Sensor
* **Actuator:** 5V Relay Module (for water pump control)

## Wiring Connections (GPIO)

| HC-SR04 / Relay Pin | ESP8266 Pin |
| :--- | :--- |
| VCC | 5V / VIN |
| GND | GND |
| TRIG | D1 (GPIO 5) |
| ECHO | D2 (GPIO 4) |
| Relay IN | D5 (GPIO 14) |

*(Update the GPIO numbers above if your `.cpp` file uses different pins.)*

## Features
* Real-time water level measurement in centimeters and percentage
* Automatic pump ON/OFF control via relay module
* Web-based monitoring dashboard
*
