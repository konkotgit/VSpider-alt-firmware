# 🕷️ VSpider – Alternative Firmware and ROM

Alternative firmware and ROM for VSpider hardware.

---

## ⚙️ Features

**Supported machine modes:**
- ZX Spectrum 128K
- ZX Spectrum +3 with +3e support
- ZX Spectrum 48K
- Timex TC 2048
- Pentagon 128 (DivMMC or Z-Controller when DivMMC is disabled)
- Pentagon 512 with Gluk Reset Service and Z-Controller (requires a connected BetaDisk interface)

**Configuration options:**
- Machine mode selection
- DivMMC On/Off (ZX Spectrum 128K / ZX Spectrum 48K / Timex modes)
- DivMMC / +3e MMC selection (ZX Spectrum +3 mode)
- TurboSound On/Off
- Kempston joystick interface On/Off

Configuration changes are applied directly to the CPLD and remain active until the device is powered off.

**Default power-on configuration:**
- Machine mode: ZX Spectrum 128K
- DivMMC: On
- TurboSound: On
- Kempston: On

**ROM tools:**
- Hotkeys for booting any machine mode directly from the startup screen
- Built-in hardware diagnostic mode

---

## 🎮 How to Use

1. Power on the VSpider. The startup screen is displayed for approximately 1 second.
2. While it is displayed, hold one of the keys listed below, or press nothing to boot normally.

### Hotkeys

| Key | Action |
|-----|--------|
| **1** | Boot ZX Spectrum 128K |
| **2** | Boot Pentagon 128 |
| **3** | Boot Pentagon with Gluk Reset Service |
| **4** | Boot ZX Spectrum +3 |
| **5** | Boot ZX Spectrum 48K |
| **6** | Boot Timex TC 2048 |
| **0** | Enter the hardware diagnostic mode |
| **CAPS SHIFT** | Enter the setup menu |

The selected machine is highlighted on the screen and boots when you release the key. Hotkeys use the same default options as the setup menu: TurboSound and Kempston are On, +3 uses +3e MMC, Pentagon Gluk uses Z-Controller, and the other modes use DivMMC.

### Setup menu

1. Hold down **CAPS SHIFT** while the startup screen is displayed.
2. Use **Q / A** to navigate through the menu options.
3. Press **SPACE / ENTER** to change the selected option.
4. Select **BOOT WITH THESE SETTINGS** and press **SPACE / ENTER** to apply the configuration and boot the machine.

**Additional information:**
- If no key is held, the machine boots automatically using the current CPLD configuration.
- The setup menu always starts with the default configuration values.
- Selecting ZX Spectrum +3 automatically selects +3e MMC.
- In Pentagon mode, disabling DivMMC makes the full 512 KB of RAM available.
- Selecting ZX Spectrum 128K or ZX Spectrum 48K automatically enables DivMMC.
- Configuration changes are not saved permanently and remain active only until the device is powered off.
- Timex-specific graphics modes (Hi-Res and Hi-Color) are available exclusively in Timex TC 2048 mode.
- The BetaDisk interface is supported in all non-Timex machine modes.

---

## 🩺 Diagnostic Mode

Hold **0** on the startup screen to open the diagnostic menu, then press a number to run a test.

| Key | Test | Description |
|-----|------|-------------|
| **1** | Keyboard | Shows pressed and already tested keys |
| **2** | Kempston joystick | Shows the state of the directions and fire button |
| **3** | Tape input | Detects the input signal and shows it as border stripes |
| **4** | Beeper | Plays a test tone |
| **5** | AY chips | Plays channels A, B and C on the first chip, then on the second |
| **6** | RAM | Non-destructive test of 512 KB (128 KB in builds without Pentagon 512) |
| **7** | SD card | Shows card type, size, identification data and partition format (read-only) |
| **8** | Screen patterns | Colour bars, grid, checkerboard and solid colours |
| **0** | Exit | Goes to the setup menu |

**Leaving a test:**
- Keyboard test: **CAPS SHIFT + SPACE**
- All other tests: **SPACE**

In the beeper, AY, RAM and SD card tests, **ENTER** repeats the test once it has finished. In the screen pattern test, **ENTER** shows the next pattern.

---

## 📝 Changelog

- **Rev. 1.5+**
  - Added hotkeys to select the machine at boot.
  - Added a hardware diagnostic mode.
  - Redesigned the startup screen and shortened it to about 1 second.
  - DivMMC RAM is now cleared at power-up, which fixes DivMMC sometimes not starting after a quick power cycle.
  - No CPLD changes this time.

- **Rev. 1.5**
  - Added Gluk Reset Service (requires a connected BetaDisk interface).
  - Fixed several issues in Pentagon mode.
  - Z-Controller support has been restored.
  - Added the Pentagon 512 mode with Gluk Reset Service.

- **Rev. 1.4**
  - Fixed Pentagon timings.
  - In Pentagon mode, disabling DivMMC makes the full 512 KB of RAM available.
  - Fixed the BetaDisk interface. Again! ;-)
  - Partially implemented the floating bus.

- **Rev. 1.3**
  - Added Pentagon 128 machine mode.
  - Fixed a Kempston conflict with the BetaDisk interface.

- **Rev. 1.2**
  - Added Timex TC 2048 as a separate machine mode.
  - Timex-specific graphics modes (Hi-Res and Hi-Color) are now available exclusively in Timex TC 2048 mode and have been disabled in all other machine modes.
  - This change resolves a hardware conflict between Timex graphics modes and the BetaDisk interface, allowing BetaDisk to be used in all non-Timex machine modes.

- **Rev. 1.1**
  - Initial public release.

---

## 🔧 Hardware Configuration

The rightmost switch on the 3-position DIP switch forces ZX Spectrum 48K mode and disables the startup screen, including the setup menu, hotkeys and diagnostic mode. This ensures compatibility with external interfaces, particularly disk interfaces.

---

## ⚠️ Known Issues

- If the SD card is not detected in +3e mode, press **RESET**.

---

## 🎥 Demo Video

[![YouTube](https://img.youtube.com/vi/bjnyU8IcQSs/0.jpg)](https://www.youtube.com/watch?v=bjnyU8IcQSs)