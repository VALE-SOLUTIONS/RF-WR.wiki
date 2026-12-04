# Your own channel and commands

## How RF-WR knows your own channel

Every 2 seconds the C5 asks the flight controller for its VTX settings (`MSP_VTX_CONFIG`). If Betaflight controls your VTX over **SmartAudio** or **IRC Tramp**, it knows the frequency, and RF-WR hides everything within **±30 MHz** of it.

| Your VTX | What to do |
|---|---|
| Analog, controlled by Betaflight (SmartAudio / Tramp) | Nothing: it's automatic |
| Analog, set with its own button | Set it by hand: `RWR OWN 5806 A` |
| HDZero, Walksnail (MSP VTX) | Usually automatic (treated as digital, 40 MHz wide) |
| DJI O3 / O4 | Set it by hand: `RWR OWN 5795 D` |

If neither is known, the OSD shows `NOVTX` and your own VTX isn't hidden.

## Sending commands

Connect the C5 to your PC with USB and open a serial terminal on its COM port at **115200**, with lines ending in a newline. PuTTY and the Arduino Serial Monitor both work. Turn **DTR and RTS off** if your terminal has the option, because pulsing them can reset the C5 into download mode.

## Commands

| Command | Does |
|---|---|
| `RWR OWN 5806 A` | My VTX is **analog** on 5806 MHz. Hides ±30 MHz. Saved across reboots |
| `RWR OWN 5806 A 15` | Same, hiding only ±15 MHz (10–60). Use this once the antennas are well apart |
| `RWR OWN 5795 D` | My VTX is **digital** on 5795 MHz (40 MHz wide) |
| `RWR OWN 5795 D 20` | Digital, 20 MHz wide (10–60) |
| `RWR OWN OFF` | Forget the manual setting; use what Betaflight reports |
| `RWR OWN?` | Show what's in use, e.g. `RWR OWN using=5880 A20 skip30 manual=none fc=5880 A20 skip30` |
| `RWR ZERO` | Zero again now (10 s) |
| `RWR ZERO?` | List the learned frequencies and whether ELRS/DJI links were learned |
| `SCOUT?` | Scanner status: current phase, completed passes, capture errors, free memory |

A manual setting overrides Betaflight. **Update it whenever you change channel**, or clear it with `RWR OWN OFF`.

## Example: button-set analog VTX on R3

```
RWR OWN 5732 A
OK
RWR OWN?
RWR OWN using=5732 A20 skip30 manual=5732 A20 skip30 fc=none
```

The next power-up zeros with your VTX known, and `NOVTX` no longer appears.
