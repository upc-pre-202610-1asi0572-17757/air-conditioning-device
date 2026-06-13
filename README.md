# Air Conditioning Device Controller

An event-driven IoT air conditioning control system built on the **Modest-IoT Framework** for ESP32. This project demonstrates advanced multi-sensor, multi-actuator coordination using FreeRTOS and a non-blocking architecture.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Components](#hardware-components)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Pinout Configuration](#pinout-configuration)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)

## 🎯 Overview

This project implements a smart temperature control system that:
- Continuously monitors room temperature and humidity
- Allows users to set a target temperature using physical buttons
- Automatically controls an air handler servo motor to maintain the target temperature
- Displays real-time environmental data and target settings on an LCD screen
- Operates using an event-driven architecture with FreeRTOS background tasks

## ✨ Features

- **Real-time Sensor Monitoring**: Reads temperature and humidity from a DHT22 sensor
- **User-Friendly Control**: Push buttons to increase/decrease target temperature
- **Live Feedback Display**: 16x2 I2C LCD shows current temperature, humidity, and target temperature
- **Automated Actuation**: Servo motor controls air flow based on temperature difference
- **Event-Driven Architecture**: Asynchronous event handling via FreeRTOS
- **Low-Power Design**: Main loop yields to background workers for optimal resource usage

## 🔧 Hardware Components

| Component | Model | Quantity | Purpose |
|-----------|-------|----------|---------|
| Microcontroller | ESP32 DevKit v1 | 1 | Main processing unit |
| Temperature/Humidity Sensor | DHT22 | 1 | Environmental monitoring |
| LCD Display | 16x2 I2C LCD | 1 | Status display |
| Servo Motor | Standard Servo | 1 | Air handler vent control |
| Push Button | Standard Button | 2 | Temperature adjustment (up/down) |
| Resistor | 10kΩ | 1 | Pull-up for DHT22 |

## 📦 Software Requirements

### Dependencies (Arduino Libraries)

- **Modest-IoT-Nano-Framework** - Event-driven IoT framework
- **DHT sensor library** - DHT sensor interface
- **LiquidCrystal_I2C** - I2C LCD display control
- **ESP32Servo** - Servo motor control
- **PubSubClient** - MQTT support (bundled)
- **ArduinoJson** - JSON handling (bundled)

### Platform

- Arduino IDE or PlatformIO
- Board: ESP32 DevKit v1
- CPU Frequency: 240 MHz (default)

## 🚀 Installation

### Option 1: Using Wokwi (Simulation)

1. Visit the [Wokwi project](https://wokwi.com/projects/466549410813494273)
2. Click "Start Simulation" to run the project in your browser
3. No hardware setup required

### Option 2: Arduino IDE

1. **Install ESP32 Board Support**:
    - Go to Tools → Board Manager
    - Search for "esp32" and install the latest version

2. **Install Required Libraries**:
    - Tools → Manage Libraries
    - Install each library from the `libraries.txt` file

3. **Upload the Sketch**:
    - Open `sketch.ino` in Arduino IDE
    - Select Board: ESP32 DevKit v1
    - Select COM port
    - Click Upload

## 📍 Pinout Configuration

```
ESP32 Pin  | Component              | Type
-----------|------------------------|----------
D4         | DHT22 SDA (I2C)       | Data
GND        | DHT22 GND             | Ground
3V3        | DHT22 VCC             | Power
D26        | Up Button             | Input
D27        | Down Button           | Input
D13        | Servo Motor PWM       | Output
D21        | LCD SDA (I2C)         | Data
D22        | LCD SCL (I2C)         | Clock
GND        | Common Ground         | Reference
VIN        | Servo Power Supply    | Power
```

### I2C Addresses

- LCD Display: `0x27` (default, may vary based on module)

## 💡 Usage

1. **Power On**: Connect the ESP32 to power
2. **Monitor Serial Output**: Open Serial Monitor at 115200 baud to see debug information
3. **View Display**: The LCD shows:
    - **Line 1**: Current temperature (°C) and humidity (%)
    - **Line 2**: Target temperature (°C)
4. **Adjust Temperature**:
    - Press the **red button (+)** to increase target temperature
    - Press the **blue button (-)** to decrease target temperature
5. **Automatic Control**: The servo motor automatically adjusts:
    - **Maximum Position**: When room temp > target temp (cooling)
    - **Minimum Position**: When room temp ≤ target temp (idle)

## 🔄 How It Works

### System Architecture

```
Sensors                  Event Handler              Actuators
─────────────────────────────────────────────────────────────
DHT22 ───────────────── AirConditioningDevice ──────→ Servo Motor
(periodic)              (Modest-IoT Device)         (air handler)
                               ↑
Button (up) ────────────────────┤
Button (down) ──────────────────┤
            Event Queue
```

### Event Flow

1. **Initialization**:
    - All sensors and actuators are registered with the scheduler
    - FreeRTOS background task queue is initialized (depth: 8)
    - Initial display is rendered
    - Air handler state is evaluated

2. **Runtime Loop**:
    - Scheduler triggers DHT22 sensor every 2000ms (configurable)
    - User button presses trigger interrupt events
    - Events are queued and processed by `on()` method
    - Display is updated with new readings
    - Air handler position is re-evaluated based on temperature delta
    - Main loop yields to FreeRTOS workers

3. **State Management**:
    - `currentTemperature`: Real-time reading from DHT22
    - `currentHumidity`: Real-time reading from DHT22
    - `targetTemperature`: User-set target (persists across updates)

## 📂 Project Structure

```
air-conditioning-device/
├── README.md                     # This file
├── sketch.ino                    # Main Arduino sketch
├── libraries.txt                 # Wokwi library dependencies
├── diagram.json                  # Hardware circuit diagram
└── wokwi-project.txt            # Wokwi project reference
```

### Key Classes

- **AirConditioningDevice**: Main application mediator extending `Device` base class
    - Coordinates all inputs (sensors, buttons) and outputs (LCD, servo)
    - Implements event-driven temperature control logic
    - Manages display updates and actuator state

## 🛠️ Customization

### Change Temperature Polling Interval

Edit `sketch.ino` line 82:
```cpp
Device(2000, 0),  // Change 2000 to desired milliseconds
```

### Change Default Target Temperature

Edit `sketch.ino` line 90:
```cpp
targetTemperature(22)  // Change to desired default (Celsius)
```

### Modify LCD Address

Edit `sketch.ino` line 14:
```cpp
static const int STATUS_DISPLAY_ADDRESS = 0x27;  // Adjust if needed
```

### Adjust Servo Thresholds

Edit `sketch.ino` lines 65-69 in `evaluateAirHandlerOperationState()`:
```cpp
if (currentTemperature > targetTemperature) {
    // Cooling logic: adjust comparison if needed
}
```

## 📚 References

- [Modest-IoT Framework Documentation](https://github.com/your-repo/modest-iot)
- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [DHT Sensor Guide](https://learn.adafruit.com/dht)
- [Wokwi Simulator](https://wokwi.com)

## 🎓 Learning Objectives

This project demonstrates:
- **Event-driven architecture** with FreeRTOS
- **I2C communication** with sensors and displays
- **GPIO input/output** handling
- **PWM control** for actuators
- **State machine design** patterns
- **IoT sensor integration** best practices
- **Asynchronous programming** paradigms

## 📝 License

Educational project. See individual library licenses for more information.

---

**Author**: Angel Velasquez  
**Platform**: Wokwi IoT Simulator & ESP32  
**Framework**: Modest-IoT Nano Framework  
**Last Updated**: June 2026