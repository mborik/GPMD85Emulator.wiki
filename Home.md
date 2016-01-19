# GPMD85Emulator

Multiplatform GNU/GPL emulator of the Tesla PMD 85, an 8-bit personal micro-computer and all its compatible models produced in eighties of 20th century in former Czechoslovakia.

## Required libraries
* SDL - Simple DirectMedia Library  `[ libSDL >= 1.2 < 2.0 ]`

## Authors
* **mborik** [Martin Bórik] - leader programmer of this *nix port based on SDL
* **rombor** [Roman Bórik] - original Windows code and emulation of CPU and chips
* **ub880d** - support developer, lead-tester and bug-finder

## Thanks:
* **ikon/SinDiKat** - translation of comments in classes from slovak language
* **mike/zeroteam** - quick-search in file-selector and beta-testing
* **Staon** - fixing compatibility bug in file-selector's ScanDir

## Hotkeys:
* function **`[f]`** keys are any of Alt|Win|Mac|Meta keys
* main menu appear with **`[f]+F1`** or with the "menu key"
* for start/stop of tape emulator use **`[f]+P`** hotkey

## Installation:
* run script `./configure`, then `make`
* you can install application to the system dirs with `make install` under root
* in case of auto-config problems, you can try to `autoreconf -vfi`, or `automake -af` _(but you will need autotools package)_.

## Configuration parameters:
* to enable/disable OpenGL functionality you need to run configuration with optional parameter: `./configure --with-opengl` or `--without-opengl`.
* to enable trace informations use `--enable-trace` parameter in configure.