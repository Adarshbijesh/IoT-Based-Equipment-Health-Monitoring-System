# Equipment Health Monitoring System

A real-time IoT system built on the ESP32 that monitors industrial equipment for abnormal temperature and vibration, triggers local alerts, and pushes live data to the Blynk cloud dashboard.

---

## Features

- Real-time temperature monitoring via DHT22 sensor
- Vibration monitoring via MPU6050 accelerometer/gyroscope
- Live data visualization on the Blynk IoT dashboard
- Smart alert system — red LED blink speed scales with vibration severity
- Buzzer alarm on threshold breach
- 16x2 I2C LCD for on-device status display
- Blynk push notification with temperature and vibration values on first alert trigger
- Green LED indicates healthy/normal state

---

## Hardware Requirements

| Component                           | Quantity |
| ----------------------------------- | -------- |
| ESP32 Development Board             | 1        |
| DHT22 Temperature & Humidity Sensor | 1        |
| MPU6050 Accelerometer/Gyroscope     | 1        |
| 16x2 I2C LCD Display (0x27)         | 1        |
| Green LED                           | 1        |
| Red LED                             | 1        |
| Buzzer                              | 1        |
| Resistors (220Ω for LEDs)           | 2        |
| Breadboard & Jumper Wires           | —        |

---

## Pin Configuration

| Component   | ESP32 Pin |
| ----------- | --------- |
| DHT22 Data  | GPIO 15   |
| MPU6050 SDA | GPIO 21   |
| MPU6050 SCL | GPIO 22   |
| LCD SDA     | GPIO 21   |
| LCD SCL     | GPIO 22   |
| Green LED   | GPIO 25   |
| Red LED     | GPIO 26   |
| Buzzer      | GPIO 5    |

> The MPU6050 and LCD share the I2C bus (SDA/SCL).

---

## Circuit Diagram

![Circuit Diagram](circuit_diagram.png.png)

---

## Hardware Setup

![Hardware Setup](hardware_setup.jpg.jpeg)

---

## Blynk Dashboard

![Blynk Dashboard](blynk_dashboard.jpg.jpeg)
![Blynk Dashboard 2](blynk_dashboard_2.jpg.jpeg)

---

## Alert Thresholds

| Parameter                        | Normal    | Alert     |
| -------------------------------- | --------- | --------- |
| Temperature                      | ≤ 50°C    | > 50°C    |
| Vibration (sum of absolute axes) | ≤ 20 m/s² | > 20 m/s² |

When either threshold is exceeded:

- Red LED blinks (faster blink = higher vibration, mapped from 500ms at 20 m/s² down to 30ms at 60+ m/s²)
- Buzzer activates
- LCD shows `STATUS: ALERT`
- Blynk virtual pin V2 is set to `"ALERT"`
- A one-time Blynk push notification is sent via the `machine_alert` event

---

## Blynk Virtual Pins

| Virtual Pin | Data                                    |
| ----------- | --------------------------------------- |
| V0          | Temperature (°C)                        |
| V1          | Vibration (m/s²)                        |
| V2          | Status string — `"NORMAL"` or `"ALERT"` |

---

## Software Dependencies

Install the following libraries via the Arduino Library Manager:

- [Blynk](https://github.com/blynkkk/blynk-library) — `BlynkSimpleEsp32`
- [DHT sensor library](https://github.com/adafruit/DHT-sensor-library) — Adafruit
- [Adafruit MPU6050](https://github.com/adafruit/Adafruit_MPU6050)
- [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor)
- [LiquidCrystal I2C](https://github.com/johnrickman/LiquidCrystal_I2C)
- ESP32 board support via Arduino Boards Manager (`esp32` by Espressif)

---

## Setup & Configuration

1. **Clone or download** this repository.

2. **Open** `equipment_monitoring.ino` in the Arduino IDE.

3. **Update credentials** at the top of the file:

```cpp
#define BLYNK_TEMPLATE_ID   "YOUR_BLYNK_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Equipment Moniter"
#define BLYNK_AUTH_TOKEN    "YOUR_BLYNK_AUTH_TOKEN"

char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";
```

4. **Create a Blynk template** at [blynk.cloud](https://blynk.cloud) with:
   - Datastream V0 → Temperature (double)
   - Datastream V1 → Vibration (double)
   - Datastream V2 → Status (string)
   - Event `machine_alert` with push notification enabled

5. **Wire up** the hardware according to the pin configuration table above.

6. **Select your ESP32 board** in Arduino IDE: `Tools → Board → ESP32 Dev Module`

7. **Upload** the sketch and open Serial Monitor at `115200` baud to verify sensor readings.

---

## How It Works

```
Startup
  └─ Connect to WiFi → Connect to Blynk → Init sensors

Loop (every ~50ms)
  ├─ Read DHT22 → temperature
  ├─ Read MPU6050 → acceleration on X, Y, Z axes
  ├─ Compute vibration = |ax| + |ay| + |az|
  ├─ Send temp + vibration to Blynk (V0, V1)
  ├─ Update LCD display
  └─ Evaluate alert condition
       ├─ NORMAL → Green LED on, buzzer off, V2 = "NORMAL"
       └─ ALERT  → Red LED blinks (speed ∝ vibration), buzzer on,
                   V2 = "ALERT", one-time push notification sent
```

---

## Serial Monitor Output

```
========== MACHINE DATA ==========
Temperature: 34.50
Vibration: 10.23
==================================
```

---

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).
