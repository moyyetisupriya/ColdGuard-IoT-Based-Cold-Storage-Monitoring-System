# ColdGuard: IoT-Based Cold Storage Monitoring System

**An IoT-enabled temperature, humidity and door monitoring system for cold-storage environments, built on the LPC2148 (ARM7TDMI-S) microcontroller with an ESP-01 Wi-Fi module and ThingSpeak cloud.**

ColdGuard continuously measures temperature and humidity, tracks how long a door stays open, raises a local buzzer alarm when limits are exceeded, and uploads readings to the cloud through an ESP-01 Wi-Fi module and ThingSpeak. Alarm thresholds and the access password are configured on the device itself through a keypad-driven, password-protected menu and are stored in non-volatile EEPROM.

![Hardware setup](docs/images/hardware-setup-1.jpeg)

---

## Table of Contents

1. [Aim](#aim)
2. [Features](#features)
3. [Hardware Requirements](#hardware-requirements)
4. [Software Requirements](#software-requirements)
5. [System Architecture](#system-architecture)
6. [Pin Assignment](#pin-assignment)
7. [Clock Configuration](#clock-configuration)
8. [Software Architecture](#software-architecture)
9. [Firmware Operation](#firmware-operation)
10. [Menu and Password System](#menu-and-password-system)
11. [Door Monitoring Logic](#door-monitoring-logic)
12. [Cloud Integration (ThingSpeak)](#cloud-integration-thingspeak)
13. [LCD Display States](#lcd-display-states)
14. [Getting Started](#getting-started)
15. [Configuration Reference](#configuration-reference)
16. [Project Structure](#project-structure)
17. [Results](#results)
18. [Security Notes](#security-notes)
19. [Future Improvements](#future-improvements)
20. [Author](#author)

---

## Aim

To design and develop an IoT-based cold storage monitoring system (ColdGuard) using the LPC2148 and ESP-01 for real-time monitoring of temperature, relative humidity and storage door status, with remote data access and automated alert generation, to ensure safe storage conditions and minimize product spoilage.

## Features

- **Environmental monitoring**: temperature and relative humidity measured every second with a DHT11 sensor.
- **Threshold alarms**: buzzer activates when temperature or humidity exceeds the configured setpoint.
- **Door supervision**: a live countdown is shown on the LCD while the door is open; an alert and buzzer trigger once it stays open for more than 15 seconds.
- **Cloud logging**: temperature, humidity, door status and alarm code are uploaded to ThingSpeak through an ESP-01 (ESP8266) module.
- **Password-protected configuration**: a 4-digit PIN guards the settings menu, with lock-out after repeated wrong attempts.
- **Persistent settings**: setpoints and password are saved in an external AT24C256 I2C EEPROM and survive power loss.
- **Fault tolerance**: if the DHT11 fails repeatedly, the system keeps running using the last valid reading.
- **Non-blocking design**: the menu is triggered by an external interrupt, so it can be opened at any time.

## Hardware Requirements

| Component | Description |
|-----------|-------------|
| Microcontroller | LPC2148 (ARM7TDMI-S, 512 KB Flash, 32 KB SRAM) on an ARM7 development board |
| Temperature / humidity sensor | DHT11 |
| Display | 16x2 character LCD (HD44780), 8-bit mode |
| Wi-Fi module | ESP-01 (ESP8266) |
| EEPROM | AT24C256 (256 Kbit, I2C) |
| Input | 4x4 matrix keypad, menu push button |
| Door sensor | Reed / limit switch connected to an external interrupt |
| Alarm | Active buzzer |
| Power | 7-12 V DC input, on-board 5 V and 3.3 V regulators |
| Programming | DB-9 cable or USB-UART converter for ISP flashing |

## Software Requirements

| Tool | Purpose |
|------|---------|
| Keil uVision (C compiler) | Building the firmware |
| Embedded C | Programming language |
| Flash Magic | Flashing the `.hex` file to the LPC2148 over UART |
| ThingSpeak account | Cloud data logging and visualization |

## System Architecture

The LPC2148 reads the sensor, keypad and two switches, drives the LCD and buzzer, stores settings in the EEPROM, and sends data to ThingSpeak through the ESP-01 module.

```mermaid
flowchart LR
    DHT["DHT11 sensor<br/>P0.4"] --> MCU
    KEY["4x4 keypad<br/>P1.16 - P1.23"] --> MCU
    DOOR["Door switch<br/>P0.7, EINT2"] --> MCU
    MENU["Menu switch<br/>P0.20, EINT3"] --> MCU
    MCU["LPC2148<br/>ARM7, 60 MHz"]
    MCU --> LCD["16x2 LCD<br/>P0.8 - P0.17"]
    MCU --> BUZ["Buzzer<br/>P0.19"]
    MCU <-->|"I2C P0.2 / P0.3"| EEP["AT24C256 EEPROM"]
    MCU <-->|"UART0 P0.0 / P0.1"| ESP["ESP-01 Wi-Fi"]
    ESP --> TS["ThingSpeak cloud"]
    TS --> DASH["Dashboard<br/>laptop or mobile"]
```

The pin numbers above match the [Pin Assignment](#pin-assignment) table and `config.h`.

## Pin Assignment

| Function | LPC2148 Pin | Notes |
|----------|-------------|-------|
| UART0 TXD | P0.0 | To ESP-01 RX |
| UART0 RXD | P0.1 | From ESP-01 TX |
| I2C0 SCL | P0.2 | AT24C256 EEPROM |
| I2C0 SDA | P0.3 | AT24C256 EEPROM |
| DHT11 data | P0.4 | GPIO |
| Door switch | P0.7 | External interrupt EINT2, active low |
| LCD data D0-D7 | P0.8 - P0.15 | 8-bit mode |
| LCD RS | P0.16 | |
| LCD EN | P0.17 | |
| Buzzer | P0.19 | Active high |
| Menu switch | P0.20 | External interrupt EINT3, active low |
| Keypad rows | P1.20 - P1.23 | Outputs |
| Keypad columns | P1.16 - P1.19 | Inputs |

## Clock Configuration

![Clock configuration](docs/images/clock-configuration.jpeg)

| Parameter | Value |
|-----------|-------|
| Crystal (FOSC) | 12 MHz |
| PLL | M = 5, P = 2 |
| CCLK (CPU clock) | 60 MHz |
| VPBDIV | 0x00, so PCLK = CCLK / 4 = 15 MHz |
| UART baud rate | 9600 (divisor 97) |
| MAM | Fully enabled (MAMCR = 2, MAMTIM = 4) |

## Software Architecture

The firmware is organised in four layers so that each module has a single responsibility.

![Software architecture](docs/images/software-architecture.jpeg)

| Layer | Modules |
|-------|---------|
| Application | `main.c` |
| Middleware | `password.c`, `menu.c`, `app_config.h`, `config.h` |
| Drivers | `dht11.c`, `lcd.c`, `uart0.c`, `esp01.c`, `eeprom.c`, `i2c.c`, `keypad.c`, `buzzer.c`, `door_interrupt.c`, `delay.c`, `rtc.c` |
| Hardware | Startup code, LPC214x register definitions, `defines.h`, `types.h` |

## Firmware Operation

After boot, the main loop repeats every second. The menu button can interrupt it at any time.

```mermaid
flowchart TD
    A["Power on"] --> B["Initialise peripherals<br/>Load settings from EEPROM"]
    B --> C["Read DHT11<br/>retry up to 3 times"]
    C --> D["Show temperature, humidity<br/>and door status on LCD"]
    D --> E["Check temperature<br/>and humidity alarms"]
    E --> F["Door logic<br/>15 s countdown, alert, buzzer"]
    F --> G["Upload to ThingSpeak<br/>every 60 s"]
    G --> H["Wait 1 s"]
    H --> C
    M["Menu button EINT3"] -.->|interrupt| P["Password check"]
    P --> S["Set limits or change password<br/>Save to EEPROM"]
    S -.-> C
```

![Boot sequence and main loop](docs/images/boot-and-main-loop.jpeg)

**Boot sequence:** system clock, Timer0, UART0, LCD, buzzer, keypad, EEPROM (load saved configuration), DHT11, ESP-01 and door interrupt are initialised in order. The LCD shows progress messages from "ColdGuard Initialising..." to "ColdGuard Running...".

**Main loop (repeats every second):**

1. Check whether the menu button (EINT3) was pressed, and if so verify the password and open the menu.
2. Poll the keypad and flush its buffer.
3. Read the DHT11. On failure, retry up to 3 times; after that, use the last known value.
4. Refresh the monitoring screen (temperature, humidity, door status).
5. Evaluate alarms and build the alarm code.
6. Run the door logic (countdown, alert, cloud event).
7. Upload data to ThingSpeak every 60 seconds.
8. Wait using Timer0 in short chunks so the menu interrupt stays responsive.

**Alarm code**

| Bit | Meaning |
|-----|---------|
| 0 | Temperature above setpoint |
| 1 | Humidity above setpoint |

## Menu and Password System

![Menu and password flow](docs/images/menu-password-flow.jpeg)

Press the menu button to open the password prompt, then enter the 4-digit PIN on the keypad. After 3 wrong attempts the system locks out and returns to monitoring mode.

| Menu option | Function |
|-------------|----------|
| 1 - Setpoints | Set the temperature threshold (0-50 °C) or humidity threshold (20-95 %RH) |
| 2 - Password | Change the 4-digit PIN |
| 3 - Status | View the current setpoints |
| * | Exit to monitoring mode |

**Keypad keys while entering a value:** digits `0-9` to type, `D` to delete, `#` to confirm, `*` to cancel. Changes are written to EEPROM immediately.

## Door Monitoring Logic

![Door event flow](docs/images/door-event-flow.jpeg)

- When the door opens, a countdown from 15 seconds is shown on the LCD.
- If the door stays open for 15 seconds or more, the LCD shows `DOOR >15s ALERT` and the buzzer sounds until the door closes.
- When the door closes after an alert, two updates are sent to ThingSpeak: `field3 = 1` (open event), then `field3 = 0` (closed event) after a 16-second gap, because ThingSpeak enforces a minimum interval between updates. The difference between the two timestamps gives the time the door was open.
- If the door closes within 15 seconds, no cloud event is sent.

## Cloud Integration (ThingSpeak)

Data is sent over HTTP GET (port 80) through the ESP-01 module.

| Field | Data |
|-------|------|
| `field1` | Temperature (°C) |
| `field2` | Humidity (%RH) |
| `field3` | Door status (1 = open, 0 = closed) |
| `field4` | Alarm code (0 normal, 1 temperature, 2 humidity, 3 temperature and humidity, 4 door) |

![ThingSpeak dashboard](docs/images/thingspeak-dashboard.jpeg)

## LCD Display States

![LCD display states](docs/images/lcd-display-states.jpeg)

| Screen | Meaning |
|--------|---------|
| `T:24°C  RH:58%` / `Door:Closed` | Normal monitoring |
| `Door:Open T 12s` | Door open, seconds remaining before alert |
| `DOOR >15s ALERT` | Door open too long, buzzer on |
| `DHT11 Err(last)` | Sensor communication failed, showing last valid reading |

Live reading on the hardware:

![LCD live reading](docs/images/lcd-live-reading.jpeg)

## Getting Started

### Prerequisites

- Keil uVision (or another ARM7-compatible toolchain)
- Flash Magic (or equivalent) for programming the LPC2148 over UART ISP
- A ThingSpeak account with a channel containing four fields
- A 2.4 GHz Wi-Fi network

### Build and flash

1. Clone or download this repository.
2. Open the project in Keil uVision and add all `.c` files together with the startup file.
3. Edit `config.h` and set your Wi-Fi name, Wi-Fi password and ThingSpeak Write API key (see [Configuration Reference](#configuration-reference)).
4. Build the project to generate the `.hex` file.
5. Put the board in ISP mode, flash the `.hex` file with Flash Magic, then reset the board.

### First run

1. On power-up the LCD shows the boot messages, then live temperature, humidity and door status.
2. The default keypad password is set by `DEFAULT_PASSWORD` in `config.h`. Change it from the menu after first use.

## Configuration Reference

All settings are in `config.h`.

| Setting | Description | Default |
|---------|-------------|---------|
| `DEFAULT_TEMP_SETPOINT` | Temperature alarm threshold (°C) | 35 |
| `DEFAULT_HUMIDITY_SETPOINT` | Humidity alarm threshold (%RH) | 65 |
| `DEFAULT_PASSWORD` | Factory keypad PIN | see `config.h` |
| `MAX_PASSWORD_ATTEMPTS` | Wrong attempts before lock-out | 3 |
| `DOOR_OPEN_ALERT_SECONDS` | Door-open time before alert | 15 |
| `SENSOR_SAMPLE_DELAY_MS` | Main loop period | 1000 |
| `ESP_ENABLE` | Enable or disable Wi-Fi upload | 1 |
| `WIFI_SSID` | Wi-Fi network name | set by you |
| `WIFI_PASSWORD` | Wi-Fi password | set by you |
| `THINGSPEAK_WRITE_API_KEY` | ThingSpeak channel write key | set by you |
| `EEPROM_FIRST_TIME_SETUP` | Set to 1 only for a factory reset, then rebuild with 0 | 0 |

> **Warning:** leaving `EEPROM_FIRST_TIME_SETUP` at `1` erases saved settings on every power-up. Keep it at `0` for normal operation.

## Project Structure

```
coldguard_project/
├── main.c                 Application entry point and main loop
├── config.h               Pin map, defaults, Wi-Fi and ThingSpeak settings
├── app_config.h           System configuration structure
├── menu.c / menu.h        Settings menu
├── password.c / .h        PIN entry, verification and change
├── dht11.c / .h           Temperature and humidity sensor driver
├── lcd.c / .h             16x2 LCD driver
├── keypad.c / .h          4x4 keypad driver
├── buzzer.c / .h          Buzzer control
├── door_interrupt.c / .h  Door and menu external interrupts
├── uart0.c / .h           UART0 driver
├── esp01.c / .h           ESP-01 Wi-Fi and ThingSpeak upload
├── i2c.c / .h             I2C driver
├── eeprom.c / .h          AT24C256 storage
├── rtc.c / .h             Real-time clock
├── delay.c / .h           Timer-based delays
├── defines.h, types.h     Macros and data types
└── docs/images/           Diagrams, photos and screenshots
```

## Results

| Hardware setup | Hardware setup |
|----------------|----------------|
| ![Setup 1](docs/images/hardware-setup-1.jpeg) | ![Setup 2](docs/images/hardware-setup-2.jpeg) |

The ThingSpeak charts above show temperature, humidity, door status and alarm code logged from the running prototype.

## Security Notes

- Never commit real Wi-Fi passwords or ThingSpeak API keys to a public repository.
- Move `WIFI_SSID`, `WIFI_PASSWORD` and `THINGSPEAK_WRITE_API_KEY` into a separate `secrets.h` file, and add it to `.gitignore`.
- Change the default keypad PIN after the first start.

## Future Improvements

- Replace the DHT11 with a higher-accuracy sensor such as the DHT22 or SHT31.
- Add SMS or e-mail alerts for alarm events.
- Add a real-time clock timestamp to local logging.
- Support configurable door-open timeout from the menu.

## Author

**Supriya**
