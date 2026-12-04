# Step 2: Flash the C5

You build the firmware once on your PC and then copy it onto the C5 over USB.

## 2.1 Install the tools (first time only)

1. Install **ESP-IDF v6.0.2** with Espressif's installer ([guide](https://docs.espressif.com/projects/esp-idf/en/v6.0.2/esp32c5/get-started/)) and open the **ESP-IDF PowerShell** it creates.
2. Install **Rust** from [rustup.rs](https://rustup.rs/), then add the toolchain and target:

   ```powershell
   rustup toolchain install 1.100.0
   rustup target add riscv32imac-unknown-none-elf --toolchain 1.100.0
   ```

3. Get the source:

   ```powershell
   git clone https://github.com/VALE-SOLUTIONS/RF-WR.git
   cd RF-WR
   ```

## 2.2 Build

In the ESP-IDF PowerShell, from the `RF-WR` folder:

**NiceMCU ESP32-C5 Mini**

```powershell
$env:RUSTUP_TOOLCHAIN = '1.100.0'
idf.py -C quad -B quad/build-nicemcu -DIDF_TARGET=esp32c5 "-DSDKCONFIG=quad/build-nicemcu/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.esp32c5;sdkconfig.defaults.cyd-c5;sdkconfig.defaults.quad;sdkconfig.defaults.nicemcu" build
```

**Seeed XIAO ESP32-C5**: the same command with `quad/build-quad` in both places, and without `;sdkconfig.defaults.nicemcu` at the end.

The first build takes several minutes. It ends with `Project build complete`.

## 2.3 Find the C5's COM port

Plug the C5 into USB, open **Device Manager → Ports (COM & LPT)** and look for **USB Serial Device (COM##)**. Unplug it and plug it back in if you're not sure which one it is.

## 2.4 Put it in download mode

![Hold BOOT, tap RST, release BOOT](images/download-mode.svg)

1. Hold **BOOT**.
2. Tap **RST** while still holding BOOT.
3. Release **BOOT**.

The board now waits for the flasher. It does nothing else until it's flashed or reset.

## 2.5 Flash

```powershell
cd quad/build-nicemcu        # or quad/build-quad for the XIAO
python -m esptool --chip esp32c5 -p COM37 --before no-reset --after watchdog-reset write-flash "@flash_args"
```

Replace `COM37` with your port. Each part ends with `Hash of data verified`. The board then restarts by itself and starts scanning.

## 2.6 Check it runs (optional)

Open a serial terminal on the same port at **115200** and type `SCOUT?` followed by Enter. A reply like this means the scanner is running:

```
FPV_SCOUT 1.19.0 ready=1 mode=ALL phase=CONTROL ... passes=5 errors=0
```

> **Tip:** use a terminal with **DTR and RTS off**. Some terminals pulse them when connecting, and that can drop the C5 back into download mode. If it stops answering, run the esptool command from 2.5 again, or unplug it and plug it back in.

## If flashing fails

| Message | Fix |
|---|---|
| `Write timeout` | The C5 was running, not in download mode: repeat 2.4 |
| `could not open port … Access is denied` | Another program holds the port: Betaflight Configurator, a serial terminal, or RGB software (for example SignalRGB) |
| `could not open port … not find the file` | Wrong COM number, or the cable is charge-only |
| `Failed to connect` | Repeat 2.4; check the cable is fully in |

**Next:** [Step 3: Wire it up](Step-3-Wire-It-Up)
