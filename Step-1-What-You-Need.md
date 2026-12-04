# Step 1: What you need

## Hardware

| Item | Notes |
|---|---|
| **ESP32-C5 board** | **NiceMCU ESP32-C5 Mini** (tested: 4 MB flash, no PSRAM, 27.9 × 17.8 mm) or **Seeed XIAO ESP32-C5**. Other ESP32-C5 boards need their own build config |
| **Antenna** | Fit a 2.4/5 GHz antenna to the board's IPEX socket if it has one. Keep it as far from your own VTX antenna as the frame allows |
| **Flight controller** | Running **Betaflight 4.5 or later** (Custom message OSD elements), with **one free UART** |
| **Analog OSD** | An FC with an analog OSD chip (AT7456E / MAX7456) and an analog VTX. Digital systems should work through MSP DisplayPort but are untested |
| **Wire** | 4 thin wires (TX, RX, GND, 5 V) and a soldering iron |
| **USB-C data cable** | For flashing. Charge-only cables won't show up on the PC |

Tested combination: NiceMCU ESP32-C5 Mini + NeutronRC AT32F435 Mini AIO V1.2 (Betaflight 2026.6.2, target `NEUTRONRCF435MINI`), analog VTX controlled over SmartAudio.

## Software (on your PC)

| Tool | Used for |
|---|---|
| [ESP-IDF v6.0.2](https://docs.espressif.com/projects/esp-idf/en/v6.0.2/esp32c5/get-started/) | Building the firmware |
| [Rust](https://rustup.rs/) 1.100.0 + target `riscv32imac-unknown-none-elf` | The signal detectors are written in Rust |
| [Git](https://git-scm.com/) | Getting the source |
| Betaflight Configurator | Ports and OSD setup |
| A serial terminal (optional) | Commands such as `RWR OWN` (PuTTY, Arduino Serial Monitor, or the simulator page) |

## Check your flight controller has a free UART

In Betaflight's **Ports** tab, a UART with every switch off is free. A typical analog quad already uses:

| Function | UART |
|---|---|
| Receiver (ELRS / CRSF) | 1 |
| VTX control (SmartAudio / Tramp) | 1 |
| **RF-WR** | **1** |
| GPS (optional) | 1 |

**Next:** [Step 2: Flash the C5](Step-2-Flash-the-C5)
