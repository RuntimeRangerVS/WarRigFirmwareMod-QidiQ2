# Third-party notices

WarRig's own program is all rights reserved, and the parts listed in [LICENSE.md](LICENSE.md) that are based on
GPL-3.0 work stay under the [GNU General Public License, version 3](LICENSE).
The components and upstream material described below are subject to their respective terms.

## LVGL (graphics library, including its QR code generator)

Shipped in source form in the WarRig package (`lvgl/`) and built into the screen program.
Licence: MIT. The full text is in `lvgl/LICENCE.txt` in the package.
The small libraries that come inside LVGL (for example its QR code generator and TrueType reader)
keep their own licence files next to their code in `lvgl/src/libs/`.

```text
MIT licence
Copyright (c) 2025 LVGL Kft

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## Inter (typeface)

Shipped in `fonts/` as a Latin subset converted to TrueType outlines.
Copyright 2016-2023 The Inter Project Authors (https://github.com/rsms/inter).
Licence: SIL Open Font License 1.1. The full text is in `fonts/Inter-LICENSE.txt` in the package.
The fonts may be used, changed and shipped with other software, but may not be sold on their own.

## Red Hat Display (typeface)

Shipped in `fonts/` as `RedHat-SemiBold.ttf`, `RedHat-Bold.ttf` and `RedHat-ExtraBold.ttf`, used by the Studio 3D screen
style: cut down to the letters the screen uses, with a wider space.
Copyright 2024 The Red Hat Project Authors (https://github.com/RedHatOfficial/RedHatFont).
Licence: SIL Open Font License 1.1. The full text is in `fonts/RedHat-LICENSE.txt` in the package.
The fonts may be used, changed and shipped with other software, but may not be sold on their own.

## Noto Sans CJK (typeface)

Shipped in `fonts/` as `WarRig-ru.ttf`, `WarRig-zh.ttf`, `WarRig-ja.ttf` and `WarRig-ko.ttf`: the Bold weight cut down to
the letters the Russian, Chinese, Japanese and Korean screens use, converted to TrueType outlines.
Copyright 2014-2021 Adobe (http://www.adobe.com/).
Licence: SIL Open Font License 1.1. The full text is in `fonts/Noto-LICENSE.txt` in the package.
The fonts may be used, changed and shipped with other software, but may not be sold on their own.

## Barlow Condensed (typeface)

Shipped in `fonts/Barlow_Condensed/` next to WarRig Control, which uses it for its titles.
Copyright 2017 The Barlow Project Authors (https://github.com/jpt/barlow).
Licence: SIL Open Font License 1.1. The full text is in `fonts/Barlow_Condensed/OFL.txt` next to WarRig Control.
The fonts may be used, changed and shipped with other software, but may not be sold on their own.

## Print macros based on the printer's stock configuration

`macros/warrig_macros.cfg` and `macros/warrig_mesh.cfg` in the WarRig package adapt parts
of QIDI's stock `PRINT_START`, `G29` and related macros. QIDI publishes its
[stock macro configuration](https://github.com/QIDITECH/QIDI_Q2/blob/main/config/gcode_macro.cfg)
in the [GPLv3-licensed QIDI Q2 repository](https://github.com/QIDITECH/QIDI_Q2/blob/main/LICENSE).
WarRig's changes are licensed under GPLv3. When redistributing the adapted macros, retain
upstream notices and mark the changes and their dates as required by GPLv3. Check the
applicable upstream terms for any portions taken from a different firmware revision.

## Changes to Klipper on the printer

Since BUILD 58, `macros/kpatch.py` in the WarRig package makes two small changes to Klipper's own
`klippy/extras/save_variables.py` and `klippy/configfile.py` on the printer (safe saved-variable writes and a light
restart after SAVE_CONFIG). Klipper is licensed under the
[GNU General Public License, version 3](https://github.com/Klipper3d/klipper/blob/master/COPYING); the changed lines
in `kpatch.py` are under GPLv3. A copy of each original file is kept on the printer as
`<file>.warrig_orig`, and removing WarRig puts the originals back.

## Toolhead accelerometer fix

`thr/scripts/flash_thr_firmware.py`, `thr/scripts/thr_bootloaders.py` and
`thr/firmware/max4-thr-lis2dw-fifo-v1.json` come from
[Valve Oil](https://github.com/thelegendtubaguy/Valve-Oil) (formerly Qidi-Max-4-Optimized) by thelegendtubaguy, at commit
`ffb302997910b0a02ac8a18b6e23274109d208f2`, licensed under GPLv3 (`thr/LICENSE`). They read, write and check the
toolhead board's firmware. `thr_bootloaders.py` and the `.json` file are unchanged. `flash_thr_firmware.py` was changed
by WarRig in December 2026: it reads the board in batches, which is faster, and reports its progress. The fix itself is Klipper commit
[6269dda](https://github.com/Klipper3d/klipper/commit/6269dda56bb7c08263153b18715d08e2d964bcab) (GPLv3), applied to
the stock toolhead firmware read off the printer's own toolhead by `thr/thr_patch.py`; the Q2 procedure follows
[qidi-q2-accelerometer-fix](https://github.com/rayaanatif/qidi-q2-accelerometer-fix) (GPLv3). No QIDI firmware is
shipped with WarRig.

## Phase correction

`klippy/warrig_phase_sk.c` is `phase_sk.c` from
[klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction) by tetsu97 at commit `136ece2`,
licensed under GPLv3, unchanged apart from its first lines. `klippy/warrig_phase.py` and `klippy/warrig_phase_cal.py`
follow that project's method (step-timing correction and its accelerometer calibration), rewritten for the Q2's
Klipper; they are under GPLv3. The install builds the C part on the printer against the
printer's own Klipper.

## Fluidd box panel fix

`fluidd/` holds the QIDI Q2 Fluidd Box panel fix by Jonathall
([qidi-q2-fluidd-box-fix](https://github.com/Jonathall/qidi-q2-fluidd-box-fix), V1.1.1, GPL-3.0, licence in
`fluidd/LICENSE`): its two patchers (for the Fluidd page file of firmware 01.01.03.01-.03 and of 01.01.03.04) and its
filament table, unchanged. Toolbox > Tweaks > Fluidd box panel runs the patcher only on the exact stock Fluidd file
(checked by SHA-256), checks the result against the project's published patched file, and keeps the stock files to
put back. On a Fluidd page file it does not know (another firmware), WarRig's `fluidd/wr_fluidd_any.py` runs the same
patchers with their steps unchanged and only their exact-file check left out: the file is changed only when every step
fits, and the stock file is kept with its SHA-256 to put back. Fluidd itself (GPL-3.0) is already on the printer.

## Print watch

- TJpgDec (Tiny JPEG Decompressor) by ChaN, used by the Print watch helper to read camera pictures. Its own licence is in `watch/LICENSE.txt`: free to use, change and share, with the copyright notice kept.
- Print watch uses detection data derived from two image collections on Roboflow Universe, both under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/):
  - "Spaghetti 3D" by 3D Printing Failure
  - "3d printer fail detection" by biplob004
  The original pictures are not included in WarRig.

## Not shipped with WarRig

These are used by WarRig but are not part of it, and are not covered by its licence:

- Klipper and Moonraker (GPL-3.0) are already on the printer. WarRig talks to them and does not ship them.
- Tailscale is downloaded from Tailscale by the PC tool only when you set up remote access, under Tailscale's own terms.
- ntfy is a separate app and service you choose to use for phone alerts, under its own terms.
