# Step 3: Wire it up

> **Power everything off** before soldering. Unplug the battery and both USB cables.

## The rule: TX to RX, RX to TX

The C5 talks on its **TX** pin and listens on its **RX** pin. Your flight controller does the same, so the wires cross over.

![Flight controller to XIAO ESP32-C5 or NiceMCU ESP32-C5 Mini](images/wiring-fc-xiao-nicemcu.svg)

| C5 Mini header | XIAO ESP32-C5 | Flight controller |
|---|---|---|
| **TX** (GPIO11) | D6 | **RX** pad of a free UART (e.g. RX2) |
| **RX** (GPIO12) | D7 | **TX** pad of the **same** UART (e.g. TX2) |
| **GND** | GND | **GND** |
| **5V** (vin) | 5V | **5V** pad, once the C5 is mounted on the quad |

## Example: NeutronRC AT32F435 Mini AIO (UART2)

![NeutronRC AIO right-edge pads](images/wiring-neutronrc-aio.svg)

On this board the UART pads sit in two columns on the right edge: **RX pads on the inside, TX pads on the outside**. UART2 is the fourth row, with **5 V and GND directly above it**, so all four wires go to one spot.

| Wire | From C5 | To AIO pad |
|---|---|---|
| Red / any | TX | **R2** (inner, row 4) |
| Green / any | RX | **T2** (outer, row 4) |
| Black | GND | **G** (outer, row 3) |
| Yellow | 5V | **5** (inner, row 3), only once mounted |

## Bench first, then the 5 V wire

- **On the bench:** leave the 5 V wire off and power the C5 from its own USB cable. That way you can watch it on USB and flash it while it's connected to the flight controller.
- **On the quad:** connect the 5 V wire so the C5 runs from the flight controller's regulator (it draws well under 200 mA). Don't plug the C5's USB in while its 5 V wire is connected to a powered flight controller: the two supplies can back-feed each other.

## Mounting tips

- **Keep it away from your own VTX antenna.** Your VTX is the loudest signal the C5 hears. Every centimetre of separation helps.
- **Fit the antenna.** On the NiceMCU, use the IPEX socket. With nothing plugged in, it hears very little.
- **XIAO only:** leave D0, D1, D8, D9 and D10 unconnected. The radio capture drives them as outputs.
- Wrap or heat-shrink the board so nothing touches the frame or the ESC.

**Next:** [Step 4: Set up Betaflight](Step-4-Set-Up-Betaflight)
