<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2 and Q2C" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2%20%7C%20Q2C-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.03.02%20%7C%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.5.8-ff9a3c">
  <img alt="WarRig Control" src="https://img.shields.io/badge/WarRig%20Control-2.8-ff9a3c">
  <img alt="Languages" src="https://img.shields.io/badge/languages-12-555">
  <img alt="License" src="https://img.shields.io/badge/licence-see%20LICENSE.md-555">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

> [!WARNING]
> WarRig is an unofficial Firmware Mod, not made, endorsed or supported by QIDI. It comes with no warranty and you
> use it at your own risk. Read [Good to know](#good-to-know) and the [Disclaimer](#disclaimer) first.

WarRig gives the QIDI Q2 and Q2C a new touchscreen and its own print macros. The stock firmware stays on the printer,
a full backup is made before the first install, and one button puts everything back to stock.

- **Two looks.** The new Studio 3D (day or night), or the Classic look from before. Switch any time in
  *Settings > Display > Screen style*; your settings stay the same.
- **Off by default.** Anything that changes how a print runs is off until you switch it on.
- **Made for the filament box.** Loading, drying, spool weight and the external spool, all on the screen.
- **More calibration.** Input shaper, phase correction, homing, PID, bed screws and pressure advance, with live graphs.
- **12 languages:** English, Deutsch, Français, Español, Italiano, Português, Nederlands, Polski, Русский, 中文,
  日本語, 한국어.

<p align="center"><img src="docs/images/looks.png" alt="Studio 3D by day, Studio 3D by night and the Classic look" width="100%"></p>

<p align="center"><img src="docs/images/gallery.png" alt="Pages of the WarRig Firmware Mod" width="100%"></p>

[What's new](#whats-new-in-v158) · [Compatibility](#compatibility) · [Install](#install) · [Virus warning](#virus-warning-on-the-download) · [Features](#features) ·
[Good to know](#good-to-know) · [FAQ](#faq) · [License](#license)

## What's new in V1.5.8

Everything since V1.4.20. After updating, also install the new print macros when the screen offers them.

**New**
- **Studio 3D**, a new look with 3D pictures on every page, day and night. It is now the default.
- **Prefer the old look?** Classic is still there: *Settings > Display > Screen style > Classic*. It switches at once.
- **Z offset per material**, next to the one per plate (Z offset > Plate offsets > Materials).
- **Printing page:** a big picture of your print that fills with colour as it goes on, on the sleep screen too.
- **Fan page:** tap a fan for its speed, rpm, a slider and quick keys. **Idle:** a full-width clock.
- **Job pages:** loading, homing, cleaning and tests show their steps and close by themselves when done.
- **WarRig Control 2.8:** finds your printer, shows the one next step and has a *Get help* page.

**Fixed**
- Q2C: the screen crashed on the Home page and went back to the stock screen.
- "Klipper not ready" / "Printer status restored" over and over on a printer that is slow to answer.
- Start print waits until the slot you picked is saved, so it can't start from an older one.
- Full factory reset no longer deletes print history and print hours.
- Search finds every print file, not only the newest 80. The 3D bed mesh is drawn clean and turns the right way.
- Texts and buttons that were cut off, too small or hard to read on several pages.
- Removing WarRig after a newer stock update could put older Klipper files back.

## Compatibility

| Printer | Stock firmware | Status |
|---|---|---|
| Q2 | 01.01.03.04, 01.01.03.02 | tested on a printer |
| Q2C | 01.01.03.04 | checked against its firmware, not yet confirmed on a printer |

On any other version the install stops and changes nothing: update the stock firmware first. Going back to stock and
removing WarRig work on any version.

## Install

You need a Windows 10 or 11 PC on the same network, and the printer idle with the screen set to never sleep.

1. Download **WarRig_V1.5.8.zip** from [Releases](https://github.com/RuntimeRangerVS/WarRigFirmwareMod-QidiQ2/releases),
   unzip it and open **WarRig Control** (`WarRigControl.exe`). Nothing to install.
2. Pick your printer on Home, or type its IP address (on the printer: Settings > Network). Your login is saved
   encrypted for your Windows account – still, **keep `WarRig_Printer.ini` private.**
3. Press **Install WarRig** and say yes to the backup. It takes about 15 minutes the first time.
4. Try the new screen for 3 minutes, or switch over straight away. If the screen offers a print macros update, tap it.
5. Press **Check my printer** and watch your first print.

**Update** on the printer (Settings > Updates) or with WarRig Control. Your settings and calibration stay, and
*Roll back* returns to the version before.

**Remove** with *More > Remove WarRig*: the stock screen and macros come back; prints and calibration are not touched.

### Virus warning on the download?

WarRig Control is a small Windows program that is **not signed** (a certificate costs money), and few people have run it
yet. Browsers and virus scanners often warn about such files, so this is most likely a false positive. V1.5.8 was checked
on [VirusTotal](https://www.virustotal.com/gui/file/e9324c422ba1e97b1b4eee914cb6796bee9e898dd8efa81683f3642668c46c8e):
1 of 66 scanners (Malwarebytes) flagged it, with a general "unusual file" label and no named virus.

Only download from the Releases page, and check that the file is the same one:

```
certutil -hashfile WarRig_V1.5.8.zip SHA256
e9324c422ba1e97b1b4eee914cb6796bee9e898dd8efa81683f3642668c46c8e
```

If yours is different, don't open it and tell us in an [issue](https://github.com/RuntimeRangerVS/WarRigFirmwareMod-QidiQ2/issues).

## Features

| Page | What it does |
|---|---|
| **Home** | Progress, time left, temperatures, Z offset, speed, fans, skip object, and a summary after each print |
| **Files** | Printer and USB files with pictures, search, history, *Print again*, plate and slot choice, pause at layer, power-loss resume |
| **Filament** | Box slots and external spool, load / unload / eject, drying, humidity, spool weight, materials, Spoolman |
| **Control** | Fans and air system, chamber heater, motion, temperatures with a live graph |
| **Levelling** | Full calibration, Z tilt, bed mesh in 3D, Z offset per plate and material, bed screws |
| **Tuning** | Input shaper, phase correction, homing, PID, pressure advance measured by the nozzle, flow rate, extruder |
| **Tweaks and Care** | Faster purge, quieter board fan and more, all optional; maintenance reminders and health |
| **Settings** | Network, phone alerts, theme colour, night mode, screen lock, backups, updates, logs and report |

The settings are shared with [WarRig Companion](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android) (Android)
and the [OrcaSlicer plugin](https://github.com/RuntimeRangerVS/WarRigOrcaslicerPlugin).

## Good to know

- **Warranty and support:** WarRig is unofficial and may affect both. Remove it before asking QIDI for help.
- **Stock updates are held back** while WarRig is the screen: remove WarRig, update, install again.
- **Not on the WarRig screen:** the QIDI cloud and app login, the camera view, camera print-failure detection, build
  plate detection, the network speed test and online stock updates.
- **One screen program at a time:** KlipperScreen and similar are switched off (you are asked first) until you remove WarRig.
- **Klipper's own files** get small changes for safe saving if you choose them at install. The originals are kept and
  put back on remove.
- **Nothing is flashed to the printer's boards** unless you choose the toolhead accelerometer fix. It keeps the stock
  copy, and *Put back stock* undoes it. Do not switch the printer off until it says *Done*.
- **Safety:** risky tools lock while printing, Stop asks twice, print macros and Klipper changes are undone if Klipper
  does not come back, and the stock screen takes over if WarRig keeps crashing.

## FAQ

<details><summary><b>Should I use the accelerometer fix?</b></summary>

Press *Check* first – it changes nothing. If the toolhead reports about 400 readings a second instead of about 1600,
input shaper results are off and the fix helps. Run input shaper again afterwards.
</details>

<details><summary><b>Why didn't my spool weight go down?</b></summary>

Only slots whose weight is set are counted: Edit slot > *Full* or *Set g*.
</details>

<details><summary><b>The printer won't start any more. What now?</b></summary>

The backup is on your PC in `C:\WarRig Backups` (settings, Klipper, Moonraker and the stock screen – not your print
files). Put the stock firmware back with QIDI's USB update, then put the backup back.
</details>

<details><summary><b>What is the difference between the two resets?</b></summary>

**WarRig settings** switches WarRig back to stock behaviour and deletes nothing. **Full factory reset** works like
the stock reset (print files, timelapses, history and saved settings go) but keeps `printer.cfg` and WarRig.
</details>

<details><summary><b>The screen went back to the stock screen by itself.</b></summary>

That is the crash fallback. Open *Get help* in WarRig Control, make the report and send it with an
[issue](https://github.com/RuntimeRangerVS/WarRigFirmwareMod-QidiQ2/issues).
</details>

## Credits

[LVGL](https://lvgl.io) (MIT) for the screen, [Inter](https://rsms.me/inter/) and
[Red Hat Display](https://github.com/RedHatOfficial/RedHatFont) (SIL OFL) for the type,
[Noto Sans](https://fonts.google.com/noto) (SIL OFL) for Russian, Chinese, Japanese and Korean,
[Klipper](https://www.klipper3d.org) and [Moonraker](https://github.com/Arksine/moonraker) already on the printer,
phase correction based on [klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction),
toolhead board tools for the accelerometer fix from [Valve Oil](https://github.com/thelegendtubaguy/Valve-Oil)
by thelegendtubaguy (with changes by WarRig),
the Fluidd box panel fix by Jonathall ([qidi-q2-fluidd-box-fix](https://github.com/Jonathall/qidi-q2-fluidd-box-fix)),
and optional [Tailscale](https://tailscale.com) and [ntfy](https://ntfy.sh). See the
[third-party notices](THIRD_PARTY_NOTICES.md).

WarRig is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/warrigdev).

## License

Copyright (c) 2026 RuntimeRangerVS. From V1.4.14 WarRig has two licences ([LICENSE.md](LICENSE.md)):

- **WarRig's own program** – the touchscreen program, WarRig Control, the name, logo, icons and pictures – is
  **all rights reserved**. You may install it on your own printers and share the unchanged release zip free of
  charge; copying or changing its code, publishing changed versions or selling it needs written permission.
- **The parts based on other people's GPL-3.0 work** – the print macros, the Klipper changes and modules (including
  phase correction), the Moonraker component, the toolhead fix and the Fluidd fix – stay under the
  [GNU General Public License, version 3](LICENSE). Their source is in every release zip.

Versions released before V1.4.14 were published under `GPL-3.0-only`, and that stays true for those copies.
LVGL, the fonts and the other parts made by others keep their own licences – see the
[third-party notices](THIRD_PARTY_NOTICES.md).

## Disclaimer

WarRig is an independent, unofficial Firmware Mod. QIDI, Q2 and QIDI Studio are names of their owners, used only to
say which printer WarRig is for. WarRig is provided "as is", without warranty of any kind. You install and use it
entirely at your own risk; the developer is not responsible for any damage or loss from installing, using,
updating or removing it – including damage to the printer, its boards or box, failed prints, fire or heat damage,
lost files, downtime, or a voided or refused warranty. Keep the backup, run the full test, don't leave the printer
printing unattended until you trust it, and remove WarRig before asking QIDI for support.
