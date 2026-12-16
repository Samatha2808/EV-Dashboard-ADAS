# EV-Dashboard-ADAS
Real-Time Electric Vehicle Dashboard and ADAS Warning System using STM32, Embedded C and FreeRTOS.

# Real-Time Electric Vehicle Dashboard and ADAS Warning System

## Project Overview
This project was developed during an Embedded Systems internship at Emertxe. It is a laboratory-scale prototype that monitors electric vehicle parameters and provides driver warning alerts using sensors and an STM32 microcontroller.

## Technologies Used
- Embedded C
- STM32F103C8T6 Microcontroller
- FreeRTOS
- STM32CubeIDE
- STM32CubeMX
- Git

## Hardware Components
- STM32F103C8T6
- HC-SR04 Ultrasonic Sensor
- A3144 Hall Effect Sensor
- ACS712 Current Sensor
- LM35 / NTC Temperature Sensor
- MPU6050 IMU
- IR Sensors
- ILI9341 TFT Display
- Buzzer and LEDs

## Main Features
1. Vehicle speed monitoring.
2. Battery voltage and current monitoring.
3. Battery State of Charge estimation.
4. Temperature monitoring.
5. Forward obstacle detection.
6. Time-to-Collision estimation for warning purposes.
7. Blind-spot and lane-departure-style alerts.
8. Visual and audible driver alerts.

## Working
The STM32 microcontroller collects data from the connected sensors. FreeRTOS manages different tasks such as sensor monitoring, ADAS processing, dashboard display and alert generation.

The measured information is displayed on the TFT screen. When an obstacle or warning condition is detected, the system activates the buzzer and LEDs.

## Communication Interfaces
- GPIO
- ADC
- I2C
- SPI
- UART
- PWM
- Timers

## Internship Details
- Organization: Emertxe
- Role: Embedded Systems Intern
- Duration: 2 June 2026 – 3 July 2026
- Domain: Embedded Systems

## Project Limitation
This is a laboratory-scale driver-warning prototype. It does not control the vehicle's motor or brakes and is not a production-certified automotive safety system.

## Author
Thatikonda Samatha

B.Tech – Electronics and Communication Engineering
