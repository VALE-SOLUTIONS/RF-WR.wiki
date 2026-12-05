# Troubleshooting

## In the goggles

| You see | Likely cause | Try |
|---|---|---|
| `CUSTOM_MSG1` … `CUSTOM_MSG4` | Betaflight isn't receiving text | Check C5 **TX → FC RX** and **RX → TX** on the same UART; MSP switched on for that UART at 115200; the C5 powered |
| Nothing at all | The Custom message elements aren't placed | Switch them on in the OSD tab, or run `osd-place.ps1` |
| `FWR` instead of `RFWR`, or text cut off | The lines sit on the cropped screen edge | Move them one column in: `osd-place.ps1 -Column` |
| Text overlaps the horizon bars | The fields are inside the sidebar area | Use column 22 (right of the bar), rows 3–6 |
| `NOVTX` | Your own channel is unknown | `RWR OWN <mhz> A` or `D`: see [Own channel](Own-Channel-and-Commands) |
| A contact near your own channel that isn't there | Your VTX's stray emissions weren't learned | Power-cycle with only your own gear on, or send `RWR ZERO` |
| `RC ELRS` with only your own radio on | Your ELRS wasn't heard during zeroing | Turn the radio on before plugging in the battery, then zero again |
| The same VTX changes name or number | Expected: the strength is re-measured at every lock and varies | Treat the number as stronger vs weaker, not exact |
| A real VTX doesn't show | It's within ±30 MHz of your own channel, or it was on during zeroing | Test with a channel at least 50 MHz away, switched on after `RFWR ON` |

## On the PC

| You see | Try |
|---|---|
| The C5 doesn't appear in Device Manager | Use a USB **data** cable, plug straight into the PC, push the connector fully in |
| `Access is denied` on a COM port | Close what holds it: Betaflight Configurator, a serial terminal, RGB/lighting software |
| `Write timeout` when flashing, or the web flasher can't connect | The C5 is running: put it in [download mode](Step-2-Flash-the-C5#24-put-it-in-download-mode) |
| The web flasher says the browser has no Web Serial | Use Chrome or Edge on a desktop. Firefox, Safari and phones can't flash |
| The C5 stops answering after opening a terminal | The terminal pulsed DTR/RTS and the C5 dropped into download mode: run the flash command again, or unplug it and plug it back in |
| `osd-place.ps1`: `Unexpected OSD layout` | Your Betaflight build has fewer than 89 OSD elements (older than 4.5): update Betaflight |
| The flight controller won't connect over USB with the C5 wired | Disconnect the C5's 5 V wire while the FC is on USB |

## Still stuck?

Send `SCOUT?`, `RWR OWN?` and `RWR ZERO?` on the C5's console. Note what the goggles show and [open an issue](https://github.com/VALE-SOLUTIONS/RF-WR/issues) with those three replies.
