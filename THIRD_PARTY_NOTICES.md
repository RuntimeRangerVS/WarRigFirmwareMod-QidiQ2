# Third-party notices

The [GNU General Public License, version 3](LICENSE) applies to material owned by RuntimeRangerVS.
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

## Noto Sans CJK (typeface)

Shipped in `fonts/` as `WarRig-ru.ttf`, `WarRig-zh.ttf`, `WarRig-ja.ttf` and `WarRig-ko.ttf`: the Bold weight cut down to
the letters the Russian, Chinese, Japanese and Korean screens use, converted to TrueType outlines.
Copyright 2014-2021 Adobe (http://www.adobe.com/).
Licence: SIL Open Font License 1.1. The full text is in `fonts/Noto-LICENSE.txt` in the package.
The fonts may be used, changed and shipped with other software, but may not be sold on their own.

## Barlow Condensed (typeface)

Shipped in `fonts/Barlow_Condensed/` next to WarRig Control, which uses it for its titles.
Copyright 2017 The Barlow Project Authors (https://github.com/jpt/barlow).
Licence: SIL Open Font License 1.1. The full text is in `fonts/Barlow_Condensed/OFL.txt`.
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

`macros/kpatch.py` in the WarRig package makes two small changes to Klipper's own
`klippy/extras/save_variables.py` and `klippy/configfile.py` on the printer (safe saved-variable writes and a light
restart after SAVE_CONFIG). Klipper is licensed under the
[GNU General Public License, version 3](https://github.com/Klipper3d/klipper/blob/master/COPYING); the changed lines
in `kpatch.py` are under GPLv3 like the rest of WarRig. A copy of each original file is kept on the printer as
`<file>.warrig_orig`, and removing WarRig puts the originals back.

## Not shipped with WarRig

These are used by WarRig but are not part of it, and are not covered by its licence:

- Klipper and Moonraker (GPL-3.0) are already on the printer. WarRig talks to them and does not ship them.
- Tailscale is downloaded from Tailscale by the PC tool only when you set up remote access, under Tailscale's own terms.
- ntfy is a separate app and service you choose to use for phone alerts, under its own terms.

## Fluidd box panel fix

`fluidd/` holds the QIDI Q2 Fluidd Box panel fix by Jonathall
([qidi-q2-fluidd-box-fix](https://github.com/Jonathall/qidi-q2-fluidd-box-fix), V1.1.1, GPL-3.0, licence in
`fluidd/LICENSE`): its two patchers (for the Fluidd page file of firmware 01.01.03.01-.03 and of 01.01.03.04) and its
filament table, unchanged. Toolbox > Tweaks > Fluidd box panel runs the patcher only on the exact stock Fluidd file
(checked by SHA-256), checks the result against the project's published patched file, and keeps the stock files to
put back. Fluidd itself (GPL-3.0) is already on the printer.
