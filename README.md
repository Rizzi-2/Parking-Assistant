# Parking-Assistant

## Description
Parking-Assistant is an Arduino-based smart parking system that uses an ultrasonic sensor to measure the distance between a vehicle and a nearby wall or obstacle. When an obstacle is detected within 20 cm, an LED lights up to warn the driver and help prevent collisions while parking.

## Components Used
- Arduino Nano
- HC-SR04 Ultrasonic Sensor
- LED
- Resistor
- Breadboard
- Jumper Wires
- USB Cable

## Pin Connections

| Component | Arduino Nano |
|---|---|
| LED (with resistor) | D2 |
| Ultrasonic VCC | 5V |
| Ultrasonic GND | GND |
| Ultrasonic Trig | D9 |
| Ultrasonic Echo | D10 |

## How It Works
1. The ultrasonic sensor sends out sound waves.
2. The sound waves bounce back after hitting an obstacle.
3. The Arduino Nano calculates the distance using the returning signal.
4. If the obstacle is 20 cm or closer, the LED turns ON.
5. Otherwise, the LED remains OFF.

## Software
- Arduino IDE
- C++

## Project Status
Completed – The ultrasonic sensor and LED were tested successfully.

