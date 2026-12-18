# License

Copyright (c) 2026 RuntimeRangerVS.

WarRig has two licences: WarRig's own program is all rights reserved, and the parts based on other people's
GPL-3.0 work stay under the GNU General Public License, version 3.

## WarRig's own program: all rights reserved

These parts are owned by RuntimeRangerVS. All rights reserved.

- the WarRig touchscreen program and its helpers (`src/`, `watch/`, `lang/`, `warrig_ctl.sh`, `Makefile`, `build.sh`)
- WarRig Control (the PC tool) and `warrig_remote.sh`
- the WarRig name, logo, icons, pictures and documents

You may:

- download WarRig from its official release and install it on your own printers
- share the unchanged release zip free of charge, with this file and the credits kept

You may not, without written permission from RuntimeRangerVS:

- copy, change or reuse the code of these parts, or publish changed versions of them
- sell WarRig or any part of it, or include it in a paid product or service
- remove or change the credits, the licence files or the notices

The source code of these parts is in `warrig_src.tar.gz` only so that the printer can build WarRig when it is
installed. Building it on your own printer as part of installing WarRig is allowed; any other use needs permission.

## Parts under the GNU General Public License, version 3

These parts are based on GPL-3.0 work by others, or run inside GPL-3.0 programs, and stay under `GPL-3.0-only`
(the full text is in `LICENSE`). You may use, change and share them under that licence:

- the print macros (`macros/`), based on the printer's stock configuration
- the changes to Klipper (`macros/kpatch.py`) and the Klipper modules (`klippy/`, including phase correction)
- the Moonraker component (`moonraker/`)
- the toolhead accelerometer fix (`thr/`)
- the Fluidd box panel fix (`fluidd/`)

Their source is included in every release (`warrig_src.tar.gz`).

## Parts made by others

LVGL, the fonts and the other parts made by others keep their own licences - see `THIRD_PARTY_NOTICES.md`.

## Earlier versions

WarRig versions released before V1.4.14 were published under `GPL-3.0-only`, and that stays true for those copies.

## No warranty

WarRig comes with no warranty of any kind. You install and use it entirely at your own risk.
