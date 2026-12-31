# S1 Plus local-only ESPHome firmware

Replacement firmware for the InfinityFlow S1 Plus automatic filament loader. It runs entirely on your network: Home Assistant plus a web page served by the S1 itself, with no cloud connection.

This is an unofficial project, reverse engineered from the stock hardware and firmware. It is not affiliated with or supported by InfinityFlow.

> [!IMPORTANT]
> This project **only** works on a board whose ESP32-S3 has been replaced with a blank one due to the ESP32 Chip having Secure Boot enabled directly from the factory.
> A hot air station **IS** required to remove the chip

> [!WARNING]
> **Do not flash this to a stock S1 Plus. It will not run, and will brick the unit.**
> The chip only starts a bootloader signed with the maker's key, no matter how it is flashed (USB, ESPHome's Install button, or wired directly to the programming pins), so writing this firmware replaces that bootloader and the unit will not boot. Secure Download Mode also blocks reading the flash, so there is no way to back up or inspect the stock firmware.

## Features

- Local only - no cloud, hub or app connection
- Automatic loading and feeding for both channels, with switchover when one runs out
- Adjustable preload force
- Web page on the device and native Home Assistant integration, kept in sync
- Lever calibration and jam detection
- Easy-to-read [LED statuses](#led-status), also shown in the web page and Home Assistant, with an optional switch to turn the LEDs off
- Restarts a motor driver after a short circuit, following the driver's datasheet (turn the driver off, clear the flag, turn it on) and giving up after three tries. The stock code polls the drivers at the same rate, but as compiled it rarely acts on a short.
- Works out which filament is already in the extruder
- Keeps feeding if Home Assistant or Wi-Fi drops

## Chip Security Information

Every stock S1 Plus checked so far has ESP32 Secure Boot enabled from the factory — expect yours to be locked too. That isn't something this project can turn off or work around — it's enforced in the chip's own eFuses, independent of the stock firmware.

**Your only option is to replace the ESP32-S3 module with a blank, unlocked one.** This needs hot-air rework skill to remove and resolder the module.

```
esptool v5.7.0
Chip type:          ESP32-S3 in Secure Download Mode

Security Information:
=====================
Flags: 0x000000f5 (0b11110101)
Key Purposes: (9, 0, 0, 0, 0, 0, 12)
  BLOCK_KEY0 - SECURE_BOOT_DIGEST0
  BLOCK_KEY1 - USER/EMPTY
  BLOCK_KEY2 - USER/EMPTY
  BLOCK_KEY3 - USER/EMPTY
  BLOCK_KEY4 - USER/EMPTY
  BLOCK_KEY5 - USER/EMPTY
Chip ID: 9
API Version: 0
Secure Boot: Enabled
Secure Boot Key Revocation Status:

        Secure Boot Key1 is Revoked

        Secure Boot Key2 is Revoked

Flash Encryption: Disabled
SPI Boot Crypt Count (SPI_BOOT_CRYPT_CNT): 0x0
JTAG: Permanently Disabled
```

### Replacing the ESP32-S3 module

Confirmed on a REV10 mainboard: the chip is a standard **Espressif ESP32-S3-WROOM-1** module on castellated edge pads, soldered directly to the board — not a bare chip, and not a specialty rework job. The USB-C port connects straight to the ESP32-S3's built-in USB.

**Part to buy:** `ESP32-S3-WROOM-1-N8` (8 MB flash, no PSRAM). As this project's firmware doesn't use PSRAM, there's no reason to pay extra for a PSRAM variant, though an `-N8R8` works too: it's what the REV10 board has (marked `MCN8R8`).
Available from Mouser, DigiKey, or Amazon/AliExpress listings for the bare module.

Before you start:

- **Orient the module by its antenna.** Pin 1 is at the antenna end, the end with the bare meander trace and no metal shield. Don't rely on the small dot printed on the shield: on the stock module it isn't at the pin 1 end. Photograph the old module's orientation before lifting it and fit the new one the same way, as there's no mechanical keying.
- **Shield neighboring parts** (the tact switch beside the module, any connectors) with kapton tape before using hot air.
- **Low-melt solder paste, or flux and solder wick on the pads first**, makes lifting the old module and seating the new one much easier than reworking the original solder directly.
- **Be careful of the ground in the middle of the ESP chip**
- **Keep the original locked module instead of discarding it**, as a fallback if anything about the swap doesn't go cleanly.

## What you need

- Home Assistant with ESPHome Device Builder, up to date
- A 2.4 GHz Wi-Fi network
- A USB data cable and a computer with Chrome or Edge, for the first flash through [web.esphome.io](https://web.esphome.io)

## 1. Add it to ESPHome

1. In ESPHome Device Builder, create a device and replace its YAML with [`s1plus-local.yaml`](s1plus-local.yaml). You don't need to copy the `.h` file: ESPHome downloads it from this repository when it builds.
2. Open **Secrets** and add these entries. [`secrets.yaml.example`](secrets.yaml.example) has the same list.

| Secret | What to put |
|---|---|
| `wifi_ssid` | Your 2.4 GHz network name |
| `wifi_password` | Your Wi-Fi password |
| `s1plus_api_key` | A key from the [ESPHome API page](https://esphome.io/components/api/) |
| `s1plus_ota_password` | Password for wireless updates |
| `s1plus_ap_password` | Password for the fallback hotspot, at least 8 characters |
| `s1plus_web_password` | Password for the web page |

3. Choose **Validate**.

## 2. Flash

1. Choose **Install → Manual download** and pick the factory format. The first build can take several minutes.
2. Open [web.esphome.io](https://web.esphome.io).
3. Connect the S1 using its USB-C port, hold the button at the bottom (the one that slightly protrudes out of the case when it's attached), and plug in/turn on the power supply.
4. Connect and flash the file using [web.esphome.io](https://web.esphome.io).
5. In Home Assistant, add the discovered ESPHome device and enter your API key if asked.

Later updates can be installed via Home Assistant.

If the S1 can't join your Wi-Fi, it starts a hotspot called **S1Plus Setup**. Connect to it and open `http://192.168.4.1` to enter your network details.

## 3. First-run checks

**Feeding enabled** is off on first boot. You must check/do these in order to enable functionality: 

1. **LEDs.** At power-up both LEDs run through red, green, blue and white once. If one stays dark, check its solder joints and the module pad for its data pin: GPIO1 for LED A, GPIO16 for LED B (see the [pin map](#pin-map)).
2. **Motor drivers.** Under Diagnostics, both driver versions need to read `33` (TMC2209) or `32` (TMC2208). If you receive a `0`, it means the driver isn't replying. **Stop here if that's the case and check your soldering!!** 
3. **Filament switches.** Trigger each one by hand and check that the matching entry under Status changes. See [Board revisions](#board-revisions) if the outlets don't match.
4. **Calibration.** Follow [Calibration](#calibration).
5. **Feeding.** Turn on **Feeding enabled**. It's remembered across power loss, so this is a one-time step.

## Calibration

1. Turn on **Calibration mode**. Motors stop and the LEDs turn white, even if you've switched the LEDs off.
2. Move each channel's **output** levers (not the inlet levers) fully both ways until its LED turns green.
3. Turn **Calibration mode** off. The four Hall min/max values are now saved.

*A channel does nothing until its lever is calibrated*

If the log shows `Lever A travel too small, not saved` (or the same for B) after you turn **Calibration mode** off, that lever's reading changed by less than 600. Watch **Lever A (folded)** and **Lever B (folded)** under Diagnostics while you move it, and make sure you're moving the output lever, not the inlet.

## Daily use

Open `http://s1plus-local.local` (or the S1's IP address) and log in as `admin` with your web password. The same controls appear in Home Assistant.

**Preload force** sets where the feeder holds the lever, as a percentage of its calibrated travel. The range is 25–95% and the default is 50%. The stock levels 1–4 were 25, 50, 75 and 95%. Change it in small steps and watch the extruder.

### LED status

Each channel has one status LED. Under **LEDs** on the web page, and in Home Assistant, **LED A** and **LED B** show what each one is doing right now, in words, such as `🔵 Blue (loaded)`. **LEDs enabled** turns both LEDs off, and the setting is remembered across power loss. Nothing blinks while they're off, so use **Status A** and **Status B** to see jams and driver faults.

| LED | Meaning |
|---|---|
| Red | Empty |
| Blue | Loading, loaded and waiting, or asleep (idle for about 10 seconds) |
| Green | Active |
| White | Needs calibration |
| Blinking red | Jam error, driver fault or driver not responding |
| Red, green, blue, white in turn | Power-up self-test, about 1.5 seconds. Both LEDs do this at every power-up, even when switched off, so an LED that stays dark points to a hardware problem |
| White, then green | Calibration mode: green once that lever has moved far enough. The LEDs light for this even when switched off |
| Off | Switched off with **LEDs enabled** |

**Jam error** means the lever stayed slack for 125 seconds. Fix the cause, then press **Clear jam faults** or hold the S1's button for 1 to 10 seconds.

**Driver fault** means a motor driver reported a short circuit and still did after three restarts within a minute. Unplug the S1 and check that motor and its wiring, then power it up again. **Clear jam faults** also resets the fault.

**Driver not responding** means a motor driver didn't answer at power-up, so that channel stays off and the other one keeps working. Check its wiring, then turn **Feeding enabled** off and press **Re-read motor drivers**. The button only works while feeding is off, because setting the drivers up again pauses both motors.

### Startup check

At power-up, filament already at an inlet counts as loaded. When feeding is switched on, including at power-up, the S1 may need to work out which filament is in the extruder. It uses the outlet switches first. If they can't tell, it pushes filament B forward 500 motor steps and watches the lever:

- **Lever backs up:** B is in the extruder and stays active.
- **Lever doesn't move:** the motor winds B back, and channel A is used.

The check runs only when filament is at inlet A and B's lever is calibrated.

## Board revisions

The stock firmware detects two board versions from the voltage on GPIO15 at boot. The default settings are for the newer board.

If GPIO15 sits at 1.5–1.8 V, you have the older board. Set these at the top of the YAML:

```yaml
substitutions:
  outlet_a_pin: GPIO6
  outlet_b_pin: GPIO7
  has_common_sensor: "false"
```

A likely sign of the older board is that the A and B outlet entries appear swapped and **Filament outlet** never responds.

## Pin map

| Function | Channel A | Channel B |
|---|---|---|
| Motor step | GPIO14 | GPIO10 |
| Motor direction (forward level) | GPIO21 (low) | GPIO11 (high) |
| Driver UART TX / RX | GPIO13 / GPIO12 | GPIO3 / GPIO46 |
| Lever Hall sensor | GPIO5 | GPIO4 |
| Inlet switch | GPIO47 | GPIO9 |
| Outlet switch (newer board) | GPIO7 | GPIO6 |
| Status LED | GPIO1 | GPIO16 |

Shared: GPIO15 is the common outlet switch and board detect, and GPIO8 is the button. Switches and button are active low. The motor drivers are TMC22xx stepper drivers at 115200 baud.

## Updating

Each build downloads the latest control logic from `main`. The YAML in Home Assistant does **not** update itself: when [`s1plus-local.yaml`](s1plus-local.yaml) changes here, copy it in again and keep your own edits.

## Repository layout

| Path | Contents |
|---|---|
| `s1plus-local.yaml` | ESPHome device configuration |
| `components/s1plus/` | Control logic, loaded as an external component |
| `secrets.yaml.example` | Template for your secrets |

> **This code was made with help from Claude**, Anthropic's AI assistant. Claude helped reverse engineer the stock firmware and wrote the replacement code and this documentation. Review it before you rely on it.

