<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.02.01%20to%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.3.56-ff9a3c">
  <img alt="WarRig Control" src="https://img.shields.io/badge/WarRig%20Control-2.6.0-ff9a3c">
  <img alt="Languages" src="https://img.shields.io/badge/languages-12-555">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--only-555">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

> [!WARNING]
> WarRig is an unofficial Firmware Mod, not made, endorsed or supported by QIDI. It comes with no warranty and you
> use it at your own risk. Read [Pros and cons](#pros-and-cons) and the [Disclaimer](#disclaimer) first.

## Contents

[What WarRig is](#what-warrig-is) · [What's new](#whats-new-in-v1356) · [The pages](#the-pages) ·
[Install](#install) · [WarRig Control](#warrig-control) · [Compatibility](#compatibility) ·
[Pros and cons](#pros-and-cons) · [Safety](#safety) · [Ecosystem](#the-warrig-ecosystem) · [FAQ](#faq) ·
[License](#license)

## What WarRig is

WarRig gives the QIDI Q2 a new touchscreen and its own print macros ("V1"). It runs next to the stock Klipper and
Moonraker – the stock firmware stays on the printer. A full backup is made before the first install, and one
button puts the printer back to stock.

- **Off by default.** Everything that changes how a print runs is switched off until you turn it on, so prints run
  like stock. An orange dot marks every setting that is different from stock.
- **One set of settings.** The printer screen, the WarRig Companion app and the OrcaSlicer plugin share the same
  settings through the printer, so a change in one shows up in the others.
- **Made for the Q2 and its filament box.** Box loading, drying, spool weight, the external spool and the box's own
  sensors are all handled on the screen, with fixes for the stock problems that stop the printer.
- **12 languages:** English, Deutsch, Français, Español, Italiano, Português, Nederlands, Polski, Русский, 中文,
  日本語, 한국어.

<p align="center"><img src="docs/images/gallery.png" alt="Pages of the WarRig Firmware Mod" width="100%"></p>

## What's new in V1.3.56

Everything since V1.3.40. Install the whole update (screen and print macros together), check the chute and the
wiper are clear, and watch the first print.

**Synced with the slicer**

| | |
|---|---|
| **Build plate from the slicer** | Every print uses the plate it was sliced for – also from QIDI Studio and OrcaSlicer profiles that do not send it, because the printer reads it from the print file when it is opened. A plate picked on the Start print page is for that print only. |
| **Nozzle from the slicer** | The nozzle size in Settings > Printer is set from each print file, without a question; the top bar says when it changes. |
| **Slots from the slicer** | The slots you pick in OrcaSlicer or QIDI Studio are the slots the box prints from. *Slicer slots* (Box options) switches between *As picked* and a fixed slot. |
| **Right filament check** | The check before a print only looks at the filaments the file really uses (from its own grams per filament), so an unused filament in the project no longer gives a warning. Prints started from the slicer or Fluidd are checked once their start is over. |
| **Right material on Files** | A file shows the material it prints with – a project with PETG as filament 1 that prints only in PLA shows PLA, and a print with two materials shows both (PLA/ABS). |
| **Spool weight on multicolour prints** | The grams of each colour come off the slot it printed from, also for OrcaSlicer files that keep the grams at the end of the file. |

**Screen**

| | |
|---|---|
| **Top bar instead of pop-ups** | A running job (bed mesh, PID, saving logs …) is one line in the top bar with its step and time; tap it for the steps and Abort. A job that finishes fine says *Done* there and goes by itself – the job screen only opens when a job stops or fails. Messages show in the same place, one at a time, so nothing lands on top of anything else. Questions that need an answer (Stop, installs, deleting) still ask. |
| **Toolbox as six cards** | Print, Tools, Levelling, Tuning, Tweaks and Care, each with its own page. The print options moved from Settings to Toolbox > Print. |
| **New Files page** | Printer and USB tabs, newest first or A–Z (remembered), search, the last print on top with *Print again*, and a panel for the picked file with its time, filament, layers and a slot check. A file the spool is too low for is marked in amber. |
| **Print summary** | When a print ends, Home shows its time against the estimate, the filament used and what the spool has left. |
| **Fluidd and phone app pictures** | The printer's file service tells Fluidd where a file's picture is but never saves it there – the stock screen did that. WarRig now saves the picture as soon as a file arrives (also *upload and print*), where Fluidd, Mobileraker and Home Assistant look for it, and fills in missing ones at start-up. |
| **System page** | Restart Klipper, restart Moonraker, logs and power as four big buttons, the printer's CPU, RAM, storage, CPU temperature and time since start, and a *Printer status* row that opens Care > Health. |
| **Care > Health** | What happened over the last 7 days – prints, Klipper stops, fan warnings, board temperature, storage, box and printer codes – with *Reset* to start it fresh. |
| **After an update** | One line in the top bar, once; tap it to see what is new. |
| **Text that fits** | Text keeps its size – no more growing, shrinking or flashing. Text that does not fit goes onto a second line and its card grows. |
| **Edit slot** | Three tabs – Material, Colour, Spool. A weight you type shows at once and is sent to Spoolman for a linked slot. Spoolman rows only show when a Spoolman server is found. |
| **More than one box** | Each box shows its own temperature and humidity and has its own drying timer. Stop heat switches a box off with one press. |
| **Icon colour** | Display & sound: icons in the theme colour (default), coloured by topic, or white. |
| **Care hours** | Maintenance reminders count print hours, not days. |
| **New start screen** | A cleaner boot screen with a thin progress bar and one status line. |

**Printing**

| | |
|---|---|
| **"Fan problem" (QDE_002_001) fixed** | The printer's own fan check added up the short part-fan bursts of every colour change over a print and then said the fan had failed. Its count now starts again whenever the fan switches off. A fan that really does not turn is still reported. |
| **Filament & movement** | Toolbox > Tweaks: *Faster purge*, *Short purge wait*, *Purge by colour*, *Skip extra Z lift* and *Park at chute when idle*, with *All off (stock)*. All off by default. |
| **Faster print start** | Quick and Fastest heat the bed and nozzle earlier. Smart mesh probes the whole bed if any object outline is missing. |
| **Anti-ooze start** | Optional (off by default): the head waits high while the nozzle heats, then on the prime line for the last few degrees. |
| **Pause at layer** | Set on the Start print page: the print pauses at the layers you pick. |
| **After print** | Clean air (chamber and side fans for a few minutes), Auto power off through a Shelly or Tasmota smart plug, and a *Part ready* phone alert. |
| **Box heater at print start** | If a box is drying when a print starts, the screen asks whether to keep drying during the print. |
| **External spool** | The load keeps the nozzle hot, purges at full temperature, wipes the nozzle and drops the purge down the chute. After an unload the spool shows empty. M603 unloads the toolhead only. |
| **Parking** | The head lifts 10 mm before moving sideways after a cancel or a finished print; a cancelled print parks front right like stock. |
| **Purge per material** | A purge amount for each material. |

**Network and system**

| | |
|---|---|
| **LAN only** | Settings > Network: switches the printer's own cloud connection off or on. The WarRig app and Tailscale keep working. Replaces *Maker's cloud link off* in Tweaks (moved over by itself). The System page shows *Cloud sign-in refused* when the maker's cloud turns the printer down. |
| **Logs without secrets** | The logs zip says what goes in and what is left out; passwords, keys and logins are taken out of every file, and the last five prints are added. |
| **Toolhead accelerometer fix** | Checked against every Q2 firmware from 01.01.02.01 to 01.01.03.04 – all of them carry the same toolhead firmware (02.02.01.08), so the fix works on all of them. On older firmware the screen says to update the printer firmware first. When the fix does not start, the screen says why. |
| **Fluidd box panel** | Now also tries on firmware it was not made for, with the fix's own steps; the page file is only changed when every step fits, and the stock file is kept. |
| **Older firmware** | Box slots on 01.01.02 and 01.01.03.02 (which keep the filament as a number) show the right material. |

**WarRig Control 2.6**

| | |
|---|---|
| **Control Centre** | Log review, cloud and LAN state and a camera picture for each printer. |
| **Colour themes** | Pick the program's colours. |
| **Update check** | Compares the build too, so a newer build of the same version is offered. |

**Removed:** the setup wizard (the first start asks for the language only), Print assist, the print queue, the
tuning tower, firmware retraction, skew correction (saved skew settings are cleared on install) and the orange
stripe under page titles. Print watch (camera failure detection) is on the screen but locked for now.

<p align="center"><img src="docs/images/screens2/09_toolbox_tools.png" width="49%"> <img src="docs/images/screens2/32_files.png" width="49%"></p>
<p align="center"><img src="docs/images/screens2/31_print_done.png" width="49%"> <img src="docs/images/screens2/35_system.png" width="49%"></p>

---

## The pages

### Home

<img src="docs/images/screens2/01_home_printing.png" width="49%"> <img src="docs/images/screens2/02_home_ready.png" width="49%">

**While printing:** the file, progress, layer, time left and finish time, flow and pressure advance, nozzle, bed,
chamber and Z offset – each one tap away – and Stop, Pause, Skip object, Speed and Fans.
**When idle:** nozzle, bed and chamber, what is loaded, Z offset, the light, Preheat and Cool down – and after a
print, its summary (time against the estimate, filament used, what the spool has left) with *Print again*.
The top bar shows what the printer is doing (heating, filament swap, bed cooling, heat soak, offline, a running
job) instead of pop-ups, one thing at a time, and the Wi-Fi signal at the right.

### Files, history and print start

<img src="docs/images/screens2/32_files.png" width="49%"> <img src="docs/images/screens2/27_history.png" width="49%">

Printer and USB files, newest first or A–Z, search, and the last print on top with *Print again*. Each row shows
the material it prints with, and turns amber when the spool is too low. The picked file shows its picture (or a
3D layer preview), time, filament, layers and which slots it will print from. History has totals and *Print
again*. At the start of a print the plate, nozzle and slots come from the slicer; you can still change the plate
or a slot for this print only, set *Pause at layer* and options for this print. Power-loss resume picks up where
the print stopped.

<img src="docs/images/screens2/31_print_done.png" width="49%"> <img src="docs/images/screens2/26_job_running.png" width="49%">

### Filament

<img src="docs/images/screens2/03_filament.png" width="49%"> <img src="docs/images/screens2/04_filament_box.png" width="49%">

The four box slots and the external spool, what is loaded and what is in the head. Load, unload and eject; box
humidity and temperature; drying in the box (spools can turn while drying) or on the bed; dry while printing.

<img src="docs/images/screens2/33_edit_slot.png" width="49%"> <img src="docs/images/screens2/05_materials.png" width="49%">

**Edit slot:** colour, material and the spool – *Full* for a new spool, *Set g* to type what is left, or link it
to a Spoolman spool. **Materials:** the box-safe list with nozzle, drying and box temperatures.

**Keep filament in head** (Print options): the filament stays in the head after a print, and the next print from
the same slot starts without unloading, reloading or flushing. Off is stock: back to the tube and reload every print.

### Control, air system and motion

<img src="docs/images/screens2/06_control.png" width="49%"> <img src="docs/images/screens2/07_air_system.png" width="49%">
<img src="docs/images/screens2/06b_motion.png" width="49%"> <img src="docs/images/screens2/08_temperature.png" width="49%">

Every tile shows its live value. The air system works like stock (Auto, Cooling, Heating, Off) with a slider and
live rpm for the part, side, circulation and exhaust fans, the board fan, the polar cooler and the chamber heater.
Motion moves the head and bed, homes, lowers the bed and switches the motors off; its *Extruder* tab feeds filament
by hand once the nozzle is hot. Temperatures have a live graph and material presets.

### Toolbox

<img src="docs/images/screens2/09_toolbox_tools.png" width="49%"> <img src="docs/images/screens2/10_levelling.png" width="49%">

| Card | What is in it |
|---|---|
| **Print** | The print options – before, during and after a print (see below) |
| **Tools** | Clean nozzle, cut filament, park head, self test, cold pull, home all, lower bed, motors off |
| **Levelling** | Full calibration (Z tilt, bed mesh and resonance in one go – pick the parts), Z tilt, bed mesh, Z offset per plate, bed screws |
| **Tuning** | Input shaper, phase correction, homing, PID nozzle, PID bed, pressure advance, flow rate, extruder, chamber Z |
| **Tweaks** | *Printer*: small system log, Wi-Fi always awake, Klipper priority, safe saving, Fluidd box panel (beta), board fan. *Filament & movement*: faster purge, short purge wait, purge by colour, skip extra Z lift, park at chute when idle |
| **Care** | Maintenance schedule with reminders counted in print hours – shafts, lead screws, desiccant, PTFE tubes, fans – and your own items; *Health* for the last 7 days |

Tools that could hurt a running print are dimmed with a lock while printing; tapping one says why.

#### Bed mesh and bed screws

<img src="docs/images/screens2/11_bed_mesh_3d.png" width="49%"> <img src="docs/images/screens2/12_bed_screws.png" width="49%">

The bed mesh as a heat map, numbers or a 3D view you can turn, with range, highest and lowest point. After a new
mesh the screen compares it with the last one at the same bed temperature and warns when the bed has moved.
Bed screws are measured by the nozzle at the four corners and shown with the turn for each screw – or use the
paper test.

#### Tuning

<img src="docs/images/screens2/13_tuning.png" width="49%"> <img src="docs/images/screens2/14_input_shaper.png" width="49%">
<img src="docs/images/screens2/15_phase_correction.png" width="49%"> <img src="docs/images/screens2/16_homing.png" width="49%">

- **Input shaper:** a gentle sweep of X and Y; the result shows the best shaper and frequency for each axis and the
  vibration left. *Keep* saves it (Klipper restarts), *Close* changes nothing.
- **Phase correction:** the wobble at each speed before (grey) and after (green) the correction, for each motor.
  Off until you keep a result.
- **Homing:** every sensitivity level tested – red stops early, green stops at the frame, grey stops late – with the
  middle green level offered for each motor.
- **PID, pressure advance, flow rate, extruder and chamber Z** each have their own guided page, and their saved
  values show on the cards.

#### Board fan

Stock runs the mainboard fan at full speed whenever the Z motors are on – and the Q2 keeps them on, so it never
slows down. With a level chosen in Toolbox > Tweaks:

| Printer | Board fan |
|---|---|
| Printing, heating or extruder motor on | 100 %, and for 60 s after |
| Idle | your level – 60, 40 or 25 % |
| Idle and warm (50 °C and up) | speeds up, 100 % at 65 °C |
| Klipper shut down | 100 % |

The fan never stops. *Stock* puts the original setting back exactly.

### Print options (Toolbox > Print)

<img src="docs/images/screens2/17_print_options.png" width="60%">

**Start mode:** Stock (default), Quick, Fastest or Custom – one choice instead of a page of switches.

| Before print | During print | After print |
|---|---|---|
| Bed mesh | Runout sensor | Light off after print |
| Reuse bed mesh | Power-loss resume | Clean air |
| Keep filament in head | Quiet mode | Auto power off (smart plug) |
| Z tilt | TPU speed | Part ready alert |
| Faster print start | Timelapse | |
| Faster probing moves | Chamber pre-heat | |
| Preheat early | | |
| Heat soak | | |
| Anti-ooze start | | |
| Polar cooler | | |

### Settings

<img src="docs/images/screens2/18_settings.png" width="49%"> <img src="docs/images/screens2/35_system.png" width="49%">
<img src="docs/images/screens2/25_network.png" width="49%"> <img src="docs/images/screens2/28_printer.png" width="49%">

| | |
|---|---|
| **Network** | Wi-Fi networks and password, network test, LAN only, remote access and phone alerts with an access code |
| **Display & sound** | Brightness, theme colour, icon colour, screen sleep and sleep screen, screen lock PIN, night mode, touch check, printer sounds |
| **Language** | 12 languages |
| **Printer** | Name, nozzle size and type, time zone |
| **Updates** | Check for updates, install, roll back, re-install the print macros, board firmware |
| **Backups** | Settings backups on the printer and on a USB stick (with USB stick format) |
| **System** | Restart Klipper or Moonraker, logs and printer report, power, reset, live CPU / RAM / storage / CPU temperature, printer status |

#### Updates and board firmware

<img src="docs/images/screens2/20_updates.png" width="49%"> <img src="docs/images/screens2/21_board_firmware.png" width="49%">

*Board firmware* shows the toolhead board's firmware, how many accelerometer readings it gives a second and whether a
stock copy is kept. *Fix* takes a few minutes: the screen stays on and shows each step with how far it has got – do
not switch the printer off until it says *Done*. It only runs with the printer idle and the heaters off, and only on the toolhead
firmware it was made for.

<img src="docs/images/screens2/22_board_firmware_done.png" width="49%"> <img src="docs/images/screens2/23_backups.png" width="49%">

### When something goes wrong

<img src="docs/images/screens2/30_box_stopped.png" width="49%"> <img src="docs/images/screens2/29_logs_report.png" width="49%">

When Klipper stops, the screen says why in plain words and offers the fix – restart the board, put the print
macros back, restore the newest settings backup or reset. *Logs and report* saves one file that says what went
wrong (versions, settings and the last errors, no passwords), on the printer and on a USB stick.

<details>
<summary><b>More screens</b></summary>
<br>

<img src="docs/images/screens2/24_languages.png" width="49%">
</details>

---

## Install

You need a QIDI Q2 on a firmware from the [compatibility](#compatibility) table, a Windows 10 or 11 PC on the same
network, and the printer idle with the screen set to never sleep. Download **WarRig_V1.3.56.zip** from the
[Releases](https://github.com/RuntimeRangerVS/WarRigFirmwareMod-QidiQ2/releases) page and unzip it.

1. Open **WarRig Control** (`WarRigControl.exe`, in the zip).
2. Add the printer with its IP address (the printer shows it under Settings > Network), or press *Find*. Keep the
   factory login unless you changed the printer's SSH password. The password is saved encrypted for your Windows
   account – still, **keep `WarRig_Printer.ini` private.**
3. Click **Package** (top right), then **Install or update**. If the printer has another screen program
   (KlipperScreen, HelixScreen ...), it asks first. It backs up the printer (a few minutes), then builds WarRig on
   the printer (about 10–20 minutes the first time, faster after that).
4. Try the new screen for 3 minutes, or switch over straight away. You choose whether to add the Klipper fixes.
   If the printer screen offers a print macros update, tap it.
5. Press **Full test** in WarRig Control and watch your first print.

**Update** on the printer screen when the update card shows (or Settings > Updates > Check now), or with WarRig
Control (tick the printers on *Printers* and press *Update* – three are done at a time). Your settings and
calibration are kept, and the version before is kept for *Roll back*.

**Remove** with *Package > Remove the Firmware Mod*: the stock screen and stock print macros come back; prints and
calibration are not touched.

After an update that brings new print macros, Klipper restarts once.

---

## WarRig Control

<p align="center"><img src="docs/images/pctool.png" alt="WarRig Control" width="90%"></p>

WarRig Control is the Windows program in the WarRig zip. It installs, updates, backs up, tests and removes WarRig
on one printer or many.

| Page | What it does |
|---|---|
| **Printers** | Your printers in a list, each with its version, state and temperatures. The picked printer: package, back up, full test, report, remote access and phone alerts, and the job that is running (Send, Build, Screen, Check). Install on several printers at once – three at a time; a printer that is printing or off is left alone, and *Update when idle* installs as soon as its print has finished. |
| **Backups** | Full printer backup (a few minutes), quick backup of the important files, back up every ready printer. Saved in `C:\WarRig Backups`, with *Put back*, *Check* and *Folder* for each. |
| **Reports** | Report, full test and the printer's logs, with every saved file listed by printer. |
| **Help** | What a printer message means and what to do, the step-by-step install guide and About. |
| **Tools** | Clear the screen PIN, change the printer password, clean up old files, open your WarRig folder. |
| **Firmware** | The toolhead, main board and box with their firmware, the toolhead accelerometer fix with *Check*, *Fix*, *Put back stock* and the folder of saved copies, and the Fluidd box panel fix (beta). Long jobs show a progress bar. |
| **Package** (top right) | New builds from GitHub (looked up at the start and every hour, the build compared too) or from a zip you were sent; install, the 3-minute try, remove. |
| **Control Centre** | Log review, cloud and LAN state and a camera picture for each printer. |

Everything that changes the printer asks first and only runs while the printer is idle.

<p align="center"><img src="docs/images/pctool_reports.png" alt="WarRig Control – Reports" width="80%"></p>

---

## Compatibility

| Stock firmware | Status |
|---|---|
| 01.01.03.04, 01.01.03.02 | tested on a printer |
| 01.01.03.01, 01.01.02.01 – 01.01.02.04 | checked against its configuration |
| newer than 01.01.03.04 | the installer stops and changes nothing |
| 01.01.01.xx | not supported |

The installer reads the firmware version first and fits the print macros to that firmware's box commands. The
toolhead accelerometer fix runs on toolhead firmware 02.02.01.08, which every stock firmware from 01.01.02.01 to
01.01.03.04 puts on the toolhead.

---

## Pros and cons

<details>
<summary><b>Pros</b></summary>
<br>

- A clearer touchscreen in 12 languages, with messages in the top bar instead of pop-ups.
- Shorter print starts – every change is a switch that is off by default.
- More calibration: input shaper with Keep or Close, phase correction, homing sensitivity, bed screws by probe,
  chamber Z, mesh settings.
- Plate, nozzle and slots follow the slicer, and file pictures show in Fluidd and phone apps.
- Better box handling: loads that finish properly, spool weight that counts every print, drying, and fixes for
  the box sensor and tag reading that stop the stock printer.
- A quieter board fan with heat safety.
- A backup first, a one-step remove, updates from the touchscreen.
- Your calibration and macros are put back if a stock update replaces them (on tested firmware).
</details>

<details>
<summary><b>Cons</b></summary>
<br>

- **Unofficial.** It may affect your warranty and support. Remove WarRig before asking QIDI for help.
- **Stock updates are held back** while WarRig is the screen: remove WarRig, update, install again.
- **Not on the WarRig screen:** the QIDI cloud and app login, the camera view, camera print-failure detection,
  build plate detection, the network speed test and online stock updates. Use the Companion app or the web
  interface for the camera.
- **Needs a Windows PC** to install, and the first install takes a while.
- **Small changes in Klipper's own files** for safe saving, if you choose them at install (originals kept and put
  back on remove).
- **The accelerometer fix writes to the toolhead board** – only if you choose it. The stock copy is kept and *Put
  back stock* undoes it.
- **One screen program at a time:** KlipperScreen, HelixScreen and similar are switched off while WarRig is the
  screen (you are asked first; *Remove* switches them back on).
- **Small screen** (480 × 272), and translations may have rough spots.
- **QIDI Q2 only.**
</details>

---

## Safety

- Risky tools lock while printing, and temperatures follow the printer's own limits.
- Stop asks twice. The full factory reset needs the button held for 3 seconds and makes a config backup first.
- The nozzle is kept clear of the bed: X and Y are homed again at every print start, parking lowers the bed
  first, and only the paper tests bring the nozzle down.
- Load, unload and eject can't be started twice, and a job only says *Finished* when the printer says so.
- A box sensor that stops answering switches the box heater off instead of leaving it running blind.
- Phase correction, homing and input shaper change nothing until you keep a result; homing tests stop at once and
  put the stock setting back if you press Stop.
- Board firmware: the stock copy is read and checked before anything is written, the new firmware is read back and
  checked, and a failed write puts the stock firmware back. Idle printer and heaters off only.
- If the screen crashes three times in two minutes the stock screen takes over; a frozen screen restarts after 60 s.
- Print macros and Klipper changes are undone at once if Klipper does not come back ready.
- The board fan goes to full speed if Klipper shuts down or the printer gets hot.
- Moving filament by hand only works with the nozzle at 170 °C or more and never during a print.

---

## The WarRig ecosystem

<p align="center"><img src="docs/images/ecosystem.png" alt="WarRig ecosystem" width="100%"></p>

The printer is the hub. Settings, the box and next-print options are shared through Moonraker's own database with
[WarRig Companion](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android) (Android),
the [OrcaSlicer plugin](https://github.com/RuntimeRangerVS/WarRigOrcaslicerPlugin) and WarRig Control.

---

## FAQ

<details><summary><b>How do I update WarRig?</b></summary>

When a new version is out, the printer screen shows a card – tap *Install now*. You can also check by hand in
Settings > Updates, or use *Update* in WarRig Control. The version before is kept, so *Roll back* puts it back.
</details>

<details><summary><b>Is anything flashed to the printer's boards?</b></summary>

Not unless you choose it. WarRig itself is a program and a set of macros next to the stock firmware. The only
board write is the optional toolhead accelerometer fix (Board firmware), which keeps the stock copy and can be
undone with *Put back stock*.
</details>

<details><summary><b>Should I use the accelerometer fix?</b></summary>

Press *Check* first – it changes nothing. If the toolhead reports about 400 readings a second instead of about 1600,
input shaper results are off and the fix helps. Run input shaper again afterwards; old results were measured at
the slow rate.
</details>

<details><summary><b>Why didn't my spool weight go down?</b></summary>

The weight only counts for a slot whose weight is set (Edit slot > *Full* or *Set g*). Prints from before the
update to V1.3.37 are not counted – set the weight once after updating, and every print from then on comes off,
including ones stopped by a power cut.
</details>

<details><summary><b>What does the backup keep, and where?</b></summary>

Everything needed to bring the printer back: the boot area, Klipper with the stock parts, Moonraker and its
database, all settings and calibration, the stock screen and services – not your print files. It is saved on your
PC in `C:\WarRig Backups`. If the printer ever stops starting, put the stock firmware back with QIDI's USB update,
then put the backup back.
</details>

<details><summary><b>A tool says it needs the newest print macros.</b></summary>

Accept the update the screen offers, or use Settings > Updates > Re-install print macros.
</details>

<details><summary><b>What is the difference between the two resets?</b></summary>

**WarRig settings** switches WarRig back to stock behaviour and deletes nothing. **Full factory reset** works like
the stock reset (print files, timelapses, history and saved settings go) but keeps `printer.cfg` and WarRig.
</details>

<details><summary><b>The screen went back to the stock screen by itself.</b></summary>

That is the crash fallback. Run the full test in WarRig Control and make a report.
</details>

<details><summary><b>I use KlipperScreen (or HelixScreen). Can I keep it?</b></summary>

Only one screen program can run on the printer. WarRig Control asks before it installs anything; if you go ahead,
the other program is switched off while WarRig is the screen, and *Remove the Firmware Mod* switches it back on.
</details>

<details><summary><b>Does WarRig need the internet or an account?</b></summary>

No. Update checks, Tailscale and ntfy are optional.
</details>

---

## Credits

[LVGL](https://lvgl.io) (MIT) for the screen, [Inter](https://rsms.me/inter/) (SIL OFL) for the type,
[Noto Sans](https://fonts.google.com/noto) (SIL OFL) for Russian, Chinese, Japanese and Korean,
[Klipper](https://www.klipper3d.org) and [Moonraker](https://github.com/Arksine/moonraker) already on the printer,
phase correction based on [klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction),
the Fluidd box panel fix by Jonathall ([qidi-q2-fluidd-box-fix](https://github.com/Jonathall/qidi-q2-fluidd-box-fix)),
and optional [Tailscale](https://tailscale.com) and [ntfy](https://ntfy.sh). See the
[third-party notices](THIRD_PARTY_NOTICES.md).

WarRig is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/warrigdev) – optional, and
bug reports and ideas are just as welcome.

## License

Copyright (c) 2026 RuntimeRangerVS. Licensed under the [GNU General Public License, version 3](LICENSE)
(`GPL-3.0-only`). If you redistribute a WarRig binary, provide the corresponding source for that exact build,
including the scripts needed to build and install it.

## Disclaimer

WarRig is an independent, unofficial Firmware Mod. QIDI, Q2 and QIDI Studio are names of their owners, used only to
say which printer WarRig is for. WarRig is provided "as is", without warranty of any kind. You install and use it
entirely at your own risk; the developer is not responsible for any damage or loss from installing, using,
updating or removing it – including damage to the printer, its boards or box, failed prints, fire or heat damage,
lost files, downtime, or a voided or refused warranty. Keep the backup, run the full test, don't leave the printer
printing unattended until you trust it, and remove WarRig before asking QIDI for support.
