# Step 4: Set up Betaflight

Two settings: switch on MSP for the C5's UART, and place the four Custom message lines in the OSD.

## 4.1 Ports tab: switch on MSP

![Ports tab with MSP on for UART2](images/betaflight-ports.svg)

1. Connect the flight controller in Betaflight Configurator and open **Ports**.
2. On the row for the C5's UART (UART2 in this example), switch on **Configuration/MSP** and leave it at **115200**.
3. Leave your receiver and VTX ports exactly as they are.
4. Click **Save and Reboot**.

**CLI alternative** (replace `UART2` with your UART):

```
serial UART2 1 115200 57600 0 115200
save
```

## 4.2 OSD tab: place Custom message 1–4

RF-WR uses Betaflight's four **Custom message** elements, one line each, in a column. The recommended spot is **just right of the horizon bar: column 22, rows 3–6**. Lines there are at most 8 characters, so they fit between the bar and the screen edge.

### Option A: drag them in the Configurator

1. Open the **OSD** tab and switch on **Custom message 1**, **2**, **3** and **4**.
2. Drag them into a column, 1 at the top and 4 at the bottom, just right of the artificial horizon's right-hand sidebar.
3. **Save**.

### Option B: let the script place them

Close the Configurator first (it holds the COM port), then from the `RF-WR` folder:

```powershell
.\tools\bf-msp\osd-place.ps1 -Port COM45                    # column 22, rows 3-6 (recommended)
.\tools\bf-msp\osd-place.ps1 -Port COM45 -Column 1 -Row 9    # or anywhere else
```

It sets elements 81–84, saves, and reads them back to confirm only those four changed:

```
before 81..84: 234, 234, 234, 234
set element 81 -> x=22 y=3 (value 14454)
...
saved
read back 81..84: 14454, 14486, 14518, 14550
elements changed: 81, 82, 83, 84
```

## Pick a spot that won't be cut off

- **Stay off the outer columns.** Analog goggles crop the picture edge: on the test quad, text in column 0 lost its first letter (`RFWR` showed as `FWR`).
- **Stay clear of the horizon bars.** With the sidebars at their default position, the bars sit in columns 7 and 21, rows 3–9.
- **Avoid your other OSD items.** In the test quad's layout, battery voltage (22,1) and altitude (23,2) sit just above the block.

> The text itself is never saved on the flight controller. The C5 re-sends it every 2 seconds, so it comes back by itself after a reboot.

**Next:** [Step 5: First power-up and zeroing](Step-5-First-Power-Up)
