# Reading the OSD

![Every RF-WR message](images/osd-gallery.svg)

## The block

RF-WR uses up to four lines:

| Line | Shows |
|---|---|
| 1 | `RFWR` while zeroing, then `RFWR ON`. Always steady |
| 2–3 | The contact, or `ZEROING` and the countdown, or `NOVTX` |
| 4 | `DETECTED` while something is there |

Lines 2–4 **blink slowly** (1 s on, 0.5 s off) while a contact is shown, like Betaflight's own warnings.

## Contacts

| Lines | Example | Meaning |
|---|---|---|
| 2 | `AV R5` then `5806⏉24` | **Analog video** on R5 (5806 MHz), 24 dB above the noise floor |
| 2 | `DV O4` then `5795⏉14` | **Digital video**: `O4` likely DJI O4, `WS` likely Walksnail Avatar, `?` unknown digital |
| 1 | `RC ELRS`, `RC DJI`, `RC 2` | An **RC control link**: ELRS-like, DJI-like, or both |
| 1 | `RID 2` | **Remote ID** broadcasts heard recently. It counts broadcasts, not drones: one drone sends many |

There's room for **one video contact**, or an RC line plus a RID line. The most urgent is shown: analog video, then digital video, then RC, then Remote ID.

## The strength number

`⏉` is Betaflight's own RSSI antenna symbol. The number after it is how far the signal stands above the noise floor, in dB:

| Number | Roughly |
|---|---|
| under 10 | Faint or far |
| 10–25 | Clear |
| over 25 | Strong or close |

It is **not dBm**. The C5 isn't calibrated, so it can't measure absolute power, and the number also depends on your antenna and on how close the signal is to the channel it's tuned to. Use it to compare stronger and weaker, not to judge distance.

## Channel names

Each frequency always gets the same name. RF-WR picks the first channel within 3 MHz in band order **Raceband, Fatshark, A, B, E**, and shows that channel's frequency. A VTX on 5805 MHz (A4) or 5806 MHz (R5) always reads `R5` / `5806`. If no standard channel is within 3 MHz, the name is `?` and the measured frequency is shown.

## What it never shows

- **Your own VTX:** it's skipped using the channel Betaflight reports, or the one you set.
- **Anything learned while zeroing,** unless it comes back 15 dB stronger.
- **Direction or distance:** one antenna can't tell where a signal comes from.
