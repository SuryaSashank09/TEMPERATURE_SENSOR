# 🌡️ LM35 Temperature Sensor — Arduino

<div align="center">

**Real-time temperature monitoring using LM35 sensor and Arduino Uno**

*First Year College Project — Introduction to Embedded Systems*

[![Arduino](https://img.shields.io/badge/Board-Arduino%20Uno-teal?style=for-the-badge&logo=arduino)](.)
[![Sensor](https://img.shields.io/badge/Sensor-LM35-blue?style=for-the-badge)](.)
[![Language](https://img.shields.io/badge/Language-C%2B%2B%20%2F%20Arduino-orange?style=for-the-badge)](.)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## 📌 About

This project reads real-time temperature data from an **LM35 analog temperature sensor** connected to an **Arduino Uno**. The temperature is read via the ADC (Analog-to-Digital Converter), converted from voltage to Celsius and Fahrenheit, and printed to the **Serial Monitor** every second.

Built as my first embedded systems project in the first year of college — it was my introduction to microcontrollers, analog sensors, and hardware-software interfacing.

---

## ⚙️ How It Works

The LM35 outputs a voltage proportional to temperature:
- **10 mV per °C** (e.g. 250mV = 25°C)

The Arduino reads this via the analog pin (10-bit ADC, 0–1023 range):

```
Voltage = (ADC reading / 1024) × 5.0V
Temperature (°C) = Voltage × 100
Temperature (°F) = (°C × 9/5) + 32
```

Output is printed to the Serial Monitor every 1000ms:
```
Temperature : 28.32°C  |  82.98°F
Temperature : 28.81°C  |  83.86°F
Temperature : 29.10°C  |  84.38°F
```

---

## 🔌 Circuit

### Components Required

| Component | Quantity |
|-----------|----------|
| Arduino Uno | 1 |
| LM35 Temperature Sensor | 1 |
| Breadboard | 1 |
| Jumper Wires | 3 |

### Wiring

| LM35 Pin | Arduino Pin |
|----------|-------------|
| VCC (left) | 5V |
| OUT (middle) | A0 |
| GND (right) | GND |

```
LM35 (flat side facing you):
  [ VCC ] → Arduino 5V
  [ OUT ] → Arduino A0
  [ GND ] → Arduino GND
```

---

## 📂 Files

```
LM35-Temperature-Sensor-Arduino/
├── temperature_sensor.ino   ← Arduino sketch
├── .gitignore
└── README.md
```

---

## 🚀 How to Run

1. **Wire the circuit** as shown above
2. **Open Arduino IDE** (download at [arduino.cc](https://www.arduino.cc/en/software))
3. **Open** `temperature_sensor.ino`
4. **Select board:** Tools → Board → Arduino Uno
5. **Select port:** Tools → Port → COM3 (or whichever port your Arduino is on)
6. **Upload** the sketch (Ctrl+U)
7. **Open Serial Monitor** (Ctrl+Shift+M) — set baud rate to **9600**
8. Watch live temperature readings every second ✅

---

## 💻 Code

```cpp
#define sensorPin A0

void setup() {
  Serial.begin(9600);
}

void loop() {
  int reading = analogRead(sensorPin);

  // Convert ADC reading to voltage (5V reference, 10-bit ADC)
  float voltage = reading * (5.0 / 1024.0);

  // LM35 outputs 10mV per °C
  float temperatureC = voltage * 100;

  // Convert to Fahrenheit
  float temperatureF = (temperatureC * 9.0 / 5.0) + 32.0;

  Serial.print("Temperature : ");
  Serial.print(temperatureC);
  Serial.print("°C  |  ");
  Serial.print(temperatureF);
  Serial.println("°F");

  delay(1000);  // Read every 1 second
}
```

---

## 📊 Specifications

| Parameter | Value |
|-----------|-------|
| Sensor | LM35DZ |
| Supply Voltage | 4V – 30V |
| Temperature Range | −55°C to +150°C |
| Accuracy | ±0.5°C at 25°C |
| Output | 10 mV/°C linear |
| Arduino ADC | 10-bit (0–1023) |
| Sampling Rate | 1 reading/second |
| Serial Baud Rate | 9600 |

---

## 🔮 Possible Extensions

- Add an **LCD display** (16x2) to show temperature without a computer
- Add a **buzzer alarm** that triggers above a threshold temperature
- Use **DHT11/DHT22** for humidity + temperature combined
- Log data to **SD card** for long-term monitoring
- Send readings over **Bluetooth** to a phone using HC-05 module
- Build a web dashboard using **ESP8266 WiFi** module

---

## 📄 License

MIT © 2026
