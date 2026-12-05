# How it works and its limits

## The scanner

RF-WR runs the [FPV Scout](https://github.com/VALE-SOLUTIONS/FPV-Scout) all-signal scanner with no screen. The C5 has **one radio**, so it takes turns:

![Scan timeline](images/scan-timeline.svg)

| Phase | Looks for | How |
|---|---|---|
| Analog | Analog video on 48 preset channels (A, B, E, F, R, L) | Sweeps the band, shortlists channels with video sync, then confirms the best one |
| Digital | DJI O4, Walksnail Avatar, unknown digital | Wideband shape and timing of the signal |
| RC | ELRS and DJI-like 2.4 GHz control links | LoRa chirps and hop patterns |
| Remote ID | Drone Remote ID | Wi-Fi beacon, Wi-Fi NAN and Bluetooth LE broadcasts, decoded |

A pass covers analog, digital and RC in about **4 seconds**. Remote ID needs a 4-second listening window, so it's included only in **every 4th pass**, which takes about 8 seconds. Remote ID reports are kept for 30 s, so a sighting doesn't drop out between those windows. A new video or RC signal usually shows within one pass, and clears once its type has been scanned again without it.

> The faster pass pattern is new (December 2026) and not yet timed on hardware. Each pass prints `RWR PASS <n> <ms> ms` on USB, so you can check it yourself.

## Your own quad

Two filters keep your own quad off the display:

1. **Own channel.** The C5 reads your VTX frequency from Betaflight, or uses the one you set, and skips ±30 MHz around it (±10 MHz for analog hits when your link is digital).
2. **Zeroing.** For 10 s after power-up, every frequency the sweep shortlists is recorded with its strength, along with any ELRS or DJI link heard. Afterwards a hit within ±10 MHz of a recorded spot is hidden unless it's **15 dB stronger**, and recorded RC link types stay hidden.

## Strength

When the analog scanner locks a channel, the C5 takes one capture at a fixed receiver gain and compares the strongest point with the noise floor of the same capture. The difference in dB is the number after `⏉`. Digital hits use the contrast the digital detector already measures. The fixed gain matters: with automatic gain, a nearby VTX read no stronger than the noise.

## Talking to Betaflight

- **Text out:** `MSP2_SET_TEXT` (0x3007), text types 7–10 = Custom message 1–4. Changed lines go out at most 4 times a second, and all four are re-sent every 2 s, because Betaflight keeps them only in RAM.
- **Channel in:** `MSP_VTX_CONFIG` (88), polled every 2 s.
- **RSSI symbol:** byte `0x01` (`SYM_RSSI`). Betaflight copies custom-message text to the OSD unchanged, so it draws its own antenna glyph.

## Limits

- **Best guesses, not proof.** Classifications are hypotheses. One contact can be two transmitters, and a strong signal can trip a neighbouring channel.
- **Not dBm, not distance.** The strength number is relative to the noise floor and to your antenna.
- **Your own channel is blind.** Another pilot within ±30 MHz of your channel is hidden. They'd show in your goggles as breakup rather than on the OSD.
- **Zeroing trusts what it hears.** Anything transmitting during the 10 seconds is treated as yours. Another pilot's ELRS is hidden once your own ELRS is learned, because ELRS hops across the band.
- **One radio.** Scanning takes turns, so short bursts between visits can be missed, and Remote ID is only listened for on every 4th pass.
- **Not flight-tested yet.** Your VTX at full power in the air may desensitise the C5 more than on the bench. Keep the antennas apart.

## Credits

The radio backend, FFT and capture engine come from [ESPsoup](https://github.com/pit711/espsoup-firmware) and [ESPARGOS ESP-SDR](https://github.com/ESPARGOS/esp-sdr). Analog video detection adapts [C5VRX by Twotoz](https://github.com/Twotoz/C5VRX) (not an official C5VRX release). The detectors and their Rust core come from FPV Scout. Full attribution and licensing: [README](https://github.com/VALE-SOLUTIONS/RF-WR#attribution-and-license). RF-WR is GPL-3.0-only.
