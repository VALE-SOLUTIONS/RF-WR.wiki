# Step 5: First power-up and zeroing

Every time it powers up, RF-WR spends **10 seconds learning your own quad**. This is called zeroing.

## Why zeroing is needed

Your VTX sits a few centimetres from the C5. Besides its own channel, it leaks weak copies of its picture onto other channels. On the test quad, a VTX on R7 (5880 MHz) showed up near 5725 and 5740 MHz. Without zeroing, those copies look like another pilot. Your own ELRS link would also show as an RC contact.

Zeroing records everything it hears during those 10 seconds and hides it afterwards, unless it comes back **at least 15 dB stronger**. That's what a real quad flying close to you looks like.

## Power-up order

1. Make sure **nobody else's** VTX or radio is on nearby. Anything heard during zeroing is treated as yours.
2. Turn on **your own radio**.
3. Plug in the **battery**.
4. Watch the OSD:

![Zeroing, all clear and a detection](images/osd-states.svg)

| Goggles | What's happening |
|---|---|
| `RFWR` / `ZEROING` / `10 … 1` | Learning your quad. Keep other gear off |
| `RFWR ON` | Done; watching |
| `RFWR ON` / `NOVTX` | Working, but your own channel is unknown: see [Own channel](Own-Channel-and-Commands) |

## Check it works

Switch on a **second** VTX on a different channel, at least 50 MHz from yours. Within a scan pass or two (passes take about 4 seconds) you should see:

```
RFWR ON
AV R5
5806⏉24
DETECTED      (lines 2-4 blink)
```

Switch it off again: after the next analog scan the contact clears and you're back to `RFWR ON`.

## When it zeros again

- At every power-up.
- When Betaflight reports a **new VTX channel**, for example after you change channel in the OSD menu.
- When you send `RWR ZERO` on the USB console.

To see what was learned, send `RWR ZERO?`:

```
RWR ZERO done spots=3 5705/2981 5732/2856 5752/466 elrs=0 dji=0
```

Each spot is a frequency and its strength in 0.01 dB. `elrs=1` means your own ELRS link was learned. If you see `elrs=0` and then `RC ELRS` appears with only your own radio on, zero again with the radio switched on first.

**Next:** [Reading the OSD](Reading-the-OSD)
