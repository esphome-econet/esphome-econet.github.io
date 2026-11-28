---
layout: page
title: Installation
permalink: /install/
---

## Install ESPHome-Econet Using USB

Select your appliance type from the list below, then click the button to install ESPHome-econet on the device over USB:

{% include improvSerialButton.html %}

After the installation finishes, ESP Web Tools will automatically guide you through configuring Wi-Fi on the device using Improv over Serial (no extra software required). Please complete that step before disconnecting the device from USB. If you skipped it or the serial configuration did not succeed, you can reconnect the device and use the button above again at any time.

## Supported Hardware and Preconfigured Pins

The web installer automatically picks the firmware for your chip with these preconfigured UART pins (and no `flow_control_pin`):

| Chip | Default Hardware | `tx_pin` | `rx_pin` |
| :--- | :--- | :--- | :--- |
| ESP32-S3 | M5Stack AtomS3 Lite + ATOMIC RS485 Base (A131) | `GPIO6` | `GPIO5` |
| ESP32 | M5Stack ATOM Lite + ATOMIC RS485 Base (A131) | `GPIO19` | `GPIO22` |
| ESP32-C3 | Generic ESP32-C3 board | `GPIO21` | `GPIO20` |
| ESP8266 | Wemos D1 mini + auto-direction RS485 module | `GPIO4` | `GPIO5` |

If you are using different hardware—such as the M5Stack Tail485, a generic ESP32 wired to other pins, or an RS485 module with a `DE`/`RE`/`EN` flow control pin—follow the [YAML installation guide](https://github.com/esphome-econet/esphome-econet/wiki/Initial-ESPHome%E2%80%90econet-Software-Configuration-and-Installation) and [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware) wiki pages instead so you can customize the pins.

## Next Steps and Troubleshooting

1. **Wire to the appliance by pin number, not wire color** (`Pin 3 -> B`, `Pin 4 -> A`, `Pin 5 -> G`). See [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions) for the RJ11/RJ12 pinout and optional 120-ohm termination resistor details.
2. **Add the device in Home Assistant** via the ESPHome integration.
3. **All appliance entities showing `unknown`?** Note that `WiFi Signal Strength` is the ESP device's Wi-Fi, not the appliance's. See the [Troubleshooting guide](https://github.com/esphome-econet/esphome-econet/wiki/Troubleshooting) to diagnose wiring, termination, and board pin issues.
