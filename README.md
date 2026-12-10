# TSDZ2 / EKD01 N22: 1% Battery SOC and BLE Power

This repository contains an experimental patch for one Tongsheng EKD01 display firmware: `EKD01_TB_N22` on the MT2502 platform. It changes how the N22 application interprets the battery value received from a compatible TSDZ2 controller, allowing the display and its BLE telemetry to report integer percentages instead of the stock 0-12 scale. It also forwards the display's filtered electrical power to compatible BLE clients in whole watts.

This is a paired modification. It requires both the patched N22 display application in this repository and the [custom TSDZ2 motor firmware](https://github.com/j4ckp0t85/TSDZ2-Smart-EBike-EKD01), built with `EKD01_SOC_PERCENT_MODE` enabled. Neither side alone provides the intended 1% SOC result. For the BLE power extension, use [ApexDrive 2.3 or greater](https://github.com/j4ckp0t85/apex-drive) with a build that includes the N22 power-extension decoder; the version number alone does not identify whether an older 2.3 build includes it.

> **Experimental firmware: use at your own risk.** Read the compatibility, backup, flashing, and disclaimer sections before using these files. This is not an official Tongsheng update or a universal EKD01 firmware.

---

## ☕ Support the Project

This project and firmware patch are provided **free of charge** for the e-bike community.

If you find this patch useful and want to support ongoing reverse-engineering, research, and development, tips and donations are greatly appreciated!

| Platform | Link | Description |
| :--- | :--- | :--- |
| ☕ **Ko-fi** | [![Ko-fi](https://img.shields.io/badge/Support_via-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/j4ckp0t85) | Send a one-time tip or buy a coffee via [ko-fi.com/j4ckp0t85](https://ko-fi.com/j4ckp0t85) |
| 💳 **PayPal** | [![PayPal](https://img.shields.io/badge/Donate_with-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR) | Direct donation via [PayPal (EUR)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR) |

---

## What Was Changed

The stock N22 application handles the battery value as a 0-12 value and scales it for display/telemetry as approximately 8.33 percentage points per step. The patch changes both battery callback paths: the custom callback used by the tested setup and the default callback. Both accept values up to 100 and retain direct integer percentages rather than scaling by approximately 8.33333.

The offsets below are relative to the 4,403,404-byte N22 application file `EKD01_TB_PCB01_gsm_MT2502_S00.EKD01_TB_N22.bin`. Byte sequences are shown in file order. They are not offsets into the separate 8 MiB raw flash image. In the verified full-flash layout, add `0x50000` to an application offset to obtain its raw-flash offset. The application runtime base used during analysis was `0x10050000`.

| Callback path | Application offset | Original bytes | Included bytes | Effect |
| --- | ---: | --- | --- | --- |
| Custom | `0x10DF0E` | `0C 28` | `64 28` | Change the compare limit from 12 to 100 |
| Custom | `0x10DF12` | `0C 20` | `64 20` | Change the clamp value from 12 to 100 |
| Default | `0x110FBA` | `0C 28` | `64 28` | Change the compare limit from 12 to 100 |
| Default | `0x110FBE` | `0C 20` | `64 20` | Change the clamp value from 12 to 100 |
| Default | `0x110FF8` | `55 55 05 41` | `00 00 80 3F` | Change the float scale from about 8.33333 to 1.0 |

The earlier SOC-only intermediate also replaced the custom float constant at `0x10DF50` with `00 00 80 3F` (1.0), for six sites and 12 changed byte positions overall. The included SOC + power image instead uses the already filtered integer directly in the custom callback, freeing its conversion code and constant for the power extension. The default callback retains its 1.0 scale. The included image differs by 50 byte positions from the SOC-only intermediate. These checks are not a substitute for testing other display revisions.

## BLE Electrical Power

The compatible controller sends filtered battery electrical power over UART in 10 W units. The N22 scales and smooths that input; the patch forwards the resulting display-side value, not mechanical output or rider power. The 21-byte primary BLE payload carries a marked seven-bit sample counter in payload byte 1 and unsigned little-endian whole watts in payload bytes 19-20. A compatible ApexDrive build reads the extension, including zero, and marks data unavailable if the sample counter remains unchanged for over three seconds. Stock and SOC-only displays do not provide this whole-watt extension.

### Technical Insight

The existing controller-to-display UART frame starts with `0x43`: byte 1 carries direct SOC (0-100 when enabled), byte 4 carries electrical power in 10 W units, and byte 8 is the additive checksum. The original custom N22 path scales the power byte and applies a rounded ten-sample moving average. The patch captures that resulting 16-bit value after the filter and preserves the original store to the display's state.

The BLE primary frame keeps its existing 21-byte payload and checksum. The extension repurposes three bytes that the original builder set to zero; all offsets are zero-based:

| Payload offset | Full frame offset | Extension value |
| ---: | ---: | --- |
| 1 | 8 | `0x80 \| (sequence & 0x7F)`; the counter advances on each processed power sample, including unchanged or zero power |
| 19 | 26 | Low byte of filtered whole watts |
| 20 | 27 | High byte of filtered whole watts |

For example, 251 W is encoded as `FB 00` at payload bytes 19-20. The high bit of byte 1 marks a valid sample, distinguishing it from the initial zeroed payload. The counter wraps after 128 values; ApexDrive uses changes to track freshness, rather than treating a steady power value as stale. No speed, SOC, assist or existing distance field is repurposed.

The following byte sequences are relative to the **SOC-only intermediate**, not the original vendor image. They describe the included application; bytes are in file order. The runtime address is the application offset plus `0x10050000`.

| Application offset | SOC-only bytes | Included bytes | Purpose |
| ---: | --- | --- | --- |
| `0x10DF20` | `13 D1` | `06 D1` | Retarget suppressed-SOC early return |
| `0x10DF26` | `10 D0` | `03 D0` | Retarget unchanged-SOC early return |
| `0x10DF2A` | `C9 F0 AA EE 08 49 5F F0` | `20 70 7C F0 72 FB 10 BD` | Store and publish direct SOC, then return |
| `0x10DF32` | `E2 EE 3F 21 09 06 5F F0 24 EE C8 F0 DC ED 00 06 00 0E 20 70 7C F0 65 FB` | `E1 6A 08 81 06 49 C8 74 02 0A 0A 75 4A 78 01 32 80 23 1A 43 4A 70 70 47` | Capture filtered power, preserve display-state store, and update payload bytes and sequence |
| `0x10DF50` | `00 00 80 3F` | `6E 94 20 F0` | Replace custom SOC float constant with little-endian payload address `0xF020946E` |
| `0x110DB8` | `E1 6A 08 81` | `FD F7 BB F8` | Call the capture helper immediately after the power filter |
| `0x147B54` | `4D 70` | `C0 46` | Stop clearing the sequence byte when building the BLE payload |
| `0x147BDC` | `28 0A F5 74 30 75` | `C0 46 C0 46 C0 46` | Stop clearing the two power bytes when building the BLE payload |

`C0 46` is a classic Thumb `MOV r8, r8` NOP supported by the MT2502's ARM926 core. `BF 00`, a newer Thumb NOP encoding, is not valid for this core and must not be substituted. An earlier experimental candidate using it failed on BLE pairing; the precise cause was not confirmed by a fault trace. The included bytes were checked against an independent ARM926 assembler and exercised in offline tests, which do not replace hardware validation.

One-watt display steps arise from the display's moving average of coarse 10 W input samples. They do not imply 1 W instantaneous sensor resolution or measurement accuracy. The packet format is experimental and may not be understood by other BLE applications.

## Extended BLE Telemetry (`0x060A`, Experimental)

An extended N22 patch (`tools/patch_ekd01_extended.py` in the motor firmware repo, built from the Power-v2 baseline) adds a dedicated 33-byte BLE notification (`55 AA 18 10 11 06 0A ...`, payload length 24, magic `0xE1`) pushed at 1 Hz on idle 250 ms timer ticks once the motor sends `0x44`/`0x45`/`0x46` UART frames (`EKD01_EXTENDED_TELEMETRY=1`):

- **0x44 (5 Hz):** Hardware Pedal Cadence (RPM), Rider Power (W), Live Load Battery Voltage (0.1 V), Measured Battery Current (0.1 A), and `flags_0` (active OSF riding mode, street mode, startup boost, torque adv, brake).
- **0x45 (2.5 Hz):** PWM Duty (`0..255`), Motor ERPS, Pedal Torque Delta, Optional Motor Temp (°C or `0xFF` = N/A), `flags_1` (startup assist, w/o pedal, err override, FW, walk, cruise, L5, LVC), and battery gauge/caps.
- **0x46 (2.5 Hz):** Session Consumed Wh (`0.1 Wh`), Total Wh (`0.1 Wh`), Controller 0.1% SOC, and System State.

If paired with a motor firmware without `EKD01_EXTENDED_TELEMETRY`, N22 suppresses `0x060A` and behaves identically to the Power-v2 + 1% SOC image.

## Required Motor Firmware

Build the matching TSDZ2 firmware from [TSDZ2-Smart-EBike-EKD01](https://github.com/j4ckp0t85/TSDZ2-Smart-EBike-EKD01) with:

```c
#define EKD01_SOC_PERCENT_MODE 1
```

In JavaConfigurator, this is the **Direct 1% SOC (patched N22 only)** option under **Basic settings > Display settings** for TSDZ2 + EKD01. `Compile & Flash` builds/updates the motor firmware; it does not patch or update the display. This option is off by default for stock displays. Load the intended preset before enabling it and confirm the generated setting afterwards.

The motor sends the existing 9-byte UART packet with the battery field encoded as an integer percentage from 0 to 100. The patched N22 consumes that value. The retired 24-byte extension is not used. Do not enable direct-percentage mode with an unmodified N22 display: it may interpret the value using the old scale and show an incorrect reading. Likewise, the patched display paired with the old motor format may still show only 0-12%.

This repository contains the display package, not the matching motor firmware source or a ready-to-flash motor image. Obtain and build that firmware separately from the linked custom motor firmware project. Install a compatible [ApexDrive 2.3 or greater](https://github.com/j4ckp0t85/apex-drive) build containing the power-extension decoder to view the BLE power value.

## Included Display Package

The `EKD01_UART_TSE_N22_PERCENT/` directory contains the N22 package configuration, the required boot components, an auxiliary platform data file, and the patched main application. The configuration references the main application and boot components by the filenames present in that directory.

The patched main application has SHA-256:

```text
a9a3c8093e29b21795ad8e41bd0d5fc59e73f0d8a0635744b7ff6ab1d287675b
```

For comparison, the unmodified application used as the patch baseline had SHA-256:

```text
36dc7fe8716e30dd95f787aa2d96559643768679867bae9d0ffc290db02b3eb4
```

The tested application is specific to the `EKD01_TB_N22` build. Do not assume it is compatible with other EKD01 models, display hardware revisions, or firmware versions.

## Display Programming

Programming the display is separate from building/flashing the TSDZ2 motor firmware. The included Varstrom/Mtk tool package is third-party software. Follow its supplier's instructions and use it only if you are authorized to do so.

![FlashTool component selection used for the application-only update](images/flashtool-primary-maui.png)

In the tested setup, only `PRIMARY_MAUI` was selected. Both bootloader entries were unchecked, `OTP` was unchecked, and no `Format` operation was performed. Do not select `Format`. The screenshot documents that tested selection; it is not a complete or universal flashing procedure.

Before any programming:

- Confirm the exact display model and firmware package. This patch is for the tested N22 application only.
- Preserve the original vendor package and make two matching, full flash readbacks using a method appropriate for the device. Verify that the readbacks match before proceeding.
- Do not overwrite or discard the original firmware or readbacks. A backup does not guarantee recovery from a failed write.
- Do not flash the bootloader entries or OTP for this application patch.
- After programming, verify startup and error status, then check that the physical display and the ApexDrive battery reading agree while stationary before riding.
- When restoring an unmodified display, also disable `EKD01_SOC_PERCENT_MODE` in the motor firmware.

The original vendor firmware and the Varstrom flashing utility are third-party materials.

## AI Assistance

AI tools assisted with reverse-engineering research, disassembly interpretation, patch/test development, and documentation. The results were reviewed and the patch was tested on the hardware described above by the project maintainer. AI assistance is not an independent certification, guarantee of correctness, or substitute for the user's own review and risk assessment.

## Disclaimer

This firmware and all accompanying instructions are provided **"AS IS"**, without warranties of any kind. Use, modification, and programming are entirely at your own risk. Incorrect firmware or a failed programming operation may make a display or motor unusable and may cause property damage or personal injury.

Michele Granato, the author/maintainer of this project, accepts no responsibility or liability for damage, loss, injury, or other consequences arising from the possession, use, modification, or programming of these files, to the maximum extent permitted by applicable law. Nothing in this notice excludes or limits liability where applicable law does not allow that exclusion or limitation. This is not a safety certification or a substitute for applicable laws, manufacturer instructions, or qualified technical support.

Tongsheng, EKD01, ApexDrive, Varstrom, and MediaTek are referenced only to identify relevant products and third-party materials. This project is not affiliated with or endorsed by those companies or product owners.