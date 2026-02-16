# daysiduino

Arduino sketches for wearable light and activity sensing on Mini Ultra 8 MHz boards with ADXL362 accelerometer.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
flowchart LR
    A[ADXL362 Sensor]:::input --> B[SPI Bus]
    B --> C[Mini Ultra 8MHz]
    C --> D[Low-Power Processing]
    D --> E[Data Output]:::output

    classDef input fill:#FDF2E9,stroke:#D4A574
    classDef output fill:#EAFAF1,stroke:#82C9A1
```

## Overview

A collection of Arduino sketches for the [Rocket Scream Mini Ultra 8 MHz](http://www.rocketscream.com/shop/mini-ultra-8-mhz-arduino-compatible) boards, targeting low-power wearable sensing for chronobiology research. The primary use case is continuous actigraphy (ADXL362 accelerometer over SPI) combined with ambient UV light sensing and persistent data logging.

## Key Features

- **ADXL362 low-power actigraphy** -- Ultra-low-power accelerometer sampling via SPI with configurable wake-on-motion
- **UV sensor integration** -- Analog UV sensor sketches with external AREF for calibrated readings
- **Memory logging** -- EEPROM, SPI flash, and FRAM storage backends with a Python front-end for data retrieval
- **Timekeeping** -- DS1307 RTC integration for timestamped recordings
- **BLE communication** -- BLE Firmata sketch for wireless data streaming

## Hardware

| Component | Role |
|-----------|------|
| Mini Ultra 8 MHz / Mini Ultra+ 8 MHz | Main MCU ([Rocket Scream](http://www.rocketscream.com/shop/mini-ultra-8-mhz-arduino-compatible)) |
| ADXL362 | 3-axis accelerometer, SPI interface |
| DS1307 | Real-time clock for timestamps |
| UV sensor | Ambient UV light measurement |

## Dependencies

- [Low-Power Library](http://www.rocketscream.com/blog/2011/07/04/lightweight-low-power-arduino-library/) -- Sleep mode management
- [ADXL362 Library](http://annem.github.io/ADXL362/) -- Accelerometer SPI driver

## Quick Start

1. Install the Arduino IDE and the libraries listed above.
2. Open `ADXL362_LoPower/ADXL362_LoPower.ino` in the IDE.
3. Select "Mini Ultra 8 MHz" as the board target.
4. Upload and open the serial monitor to view accelerometer output.

## License

MIT License. See [LICENSE](LICENSE) for details.
