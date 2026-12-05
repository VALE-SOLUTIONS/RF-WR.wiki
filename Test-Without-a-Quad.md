# Test without a quad

## The OSD simulator

Open it in **Chrome or Edge**:

- hosted: **https://vale-solutions.github.io/RF-WR/osd.html** (live once GitHub Pages is enabled), or
- offline: download [`tools/analog-osd-simulator.html`](https://github.com/VALE-SOLUTIONS/RF-WR/blob/main/tools/analog-osd-simulator.html) (choose **Download raw file**) and open it.

- **Version 3 · RFWR block (firmware)** is exactly what the flashed firmware draws, in the same place, next to the horizon bars. The other versions are earlier layouts and design ideas.
- **Try a situation:** clear band, analog video, digital video, RC + Remote ID, everything at once.
- **Our video link:** set your own channel and see what gets hidden.
- **Power up (zeroing):** runs the 10-second countdown.
- **Strength sliders:** change the dB number.
- **Video system:** NTSC 30 × 13 or PAL 30 × 16.

## Live from the C5 over USB

With the C5 flashed and plugged into USB, and no flight controller needed:

1. Open the simulator in Chrome or Edge.
2. Click **Connect C5 (live)** and pick the C5's port.
3. The picture now shows the C5's **real** OSD lines, refreshed every 2 seconds. The status line shows the scan phase, pass count and your own channel.

This is the quickest way to check detection on the bench: switch a VTX on and off, and watch the lines change.

> The simulator draws an approximation of the analog OSD font. Your goggles show Betaflight's real font.

## The cockpit HUD

RF-WR also has an F/A-18-style browser HUD with a scope and contact list: **https://vale-solutions.github.io/RF-WR/hud.html** (once Pages is enabled), or download [`dist/RF-WR.html`](https://github.com/VALE-SOLUTIONS/RF-WR/blob/main/dist/RF-WR.html). It's a simulator and design study, and runs offline.

## Bench checks with a serial terminal

| Send | Expect |
|---|---|
| `SCOUT?` | `ready=1 mode=ALL … errors=0`, with `passes` going up |
| (nothing; just watch) | `RWR PASS <n> <ms> ms` once per pass: about 4000 ms, every 4th about 8000 ms |
| `RWR OWN?` | Your own channel, e.g. `using=5880 …` |
| `RWR ZERO?` | `done` and the learned spots |

The C5 also prints every OSD line it sends, as `RWR OSD 1 "RFWR ON"`, and each analog lock, as `RWR AV lock 5806 MHz strength 2275`.
