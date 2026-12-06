# RF-WR wiki

**RF-WR (RF Warning Receiver)** is a small ESP32-C5 board that rides on your FPV quad. It listens to the airwaves around you and writes what it hears into your **Betaflight OSD**: other pilots' analog or digital video, RC links and Remote ID. It only listens and never transmits on the radio.

![RF-WR in the goggles: zeroing at power-up, all clear, and another pilot's VTX detected](images/osd-states.svg)

> **Status: experimental.** Bench-tested on a NeutronRC AT32F435 AIO with Betaflight 2026.6.2 and analog video, and confirmed in goggles. Not yet flight-tested.

## How it fits together

![System overview](images/system-overview.svg)

The C5 is wired to one spare UART on your flight controller. It sends four short text lines over MSP, and Betaflight draws them like any other OSD item. The flight controller also tells the C5 which channel your own VTX is on, so you are never warned about yourself.

## In the field

![RF-WR in the field: what it hears around your quad, and the routine for every flight](images/in-the-field.svg)

## Set it up step by step

| Step | Page | Time |
|---|---|---|
| 1 | [What you need](Step-1-What-You-Need) | – |
| 2 | [Flash the C5](Step-2-Flash-the-C5) | 2 min with the web flasher, 20 min building it yourself |
| 3 | [Wire it up](Step-3-Wire-It-Up) | 10 min |
| 4 | [Set up Betaflight](Step-4-Set-Up-Betaflight) | 5 min |
| 5 | [First power-up and zeroing](Step-5-First-Power-Up) | 1 min |

## Using it

- [Reading the OSD](Reading-the-OSD): every message, with pictures
- [Your own channel and commands](Own-Channel-and-Commands)
- [Test without a quad](Test-Without-a-Quad): the simulator and live USB view
- [Troubleshooting](Troubleshooting)
- [How it works and its limits](How-It-Works)

## Quick reference

| Goggles show | Meaning |
|---|---|
| `RFWR` `ZEROING` `7` | Learning your own quad, counting down |
| `RFWR ON` | Watching, nothing around |
| `AV R5` `5806⏉24` `DETECTED` | Another analog VTX on R5, 24 dB above the noise floor |
| `DV O4` `5795⏉14` | Digital video (O4 DJI, WS Walksnail, ? unknown) |
| `RC ELRS` / `RID 2` | Another RC link / Remote ID broadcasts |
| `NOVTX` | Your own channel is unknown: [fix it](Own-Channel-and-Commands) |
