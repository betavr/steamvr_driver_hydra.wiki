# Welcome to the Steamvr Hydra Driver wiki! 

This project is a fork of Valve's legacy Hydra driver.

## Binary snapshots
- v1.0 (16.04.19)
  - Fixed support for latest OpenVR SDK
  - Download: 
    - With hydra rendermodel: https://mega.nz/#!UtgFXLaL!6NIarJ1kM9AjDH0ZXxR4-UTdO9FOLldqH2hRQDpchME
    - With vive wand rendermodel: https://mega.nz/#!xxhyAaIb!CdaGQrSTZwK-kKTvZGtCmOEjaG21B3Eg4zHMvFLCwqs

## Installation

1. Unzip the contents of the file. Copy the "hydra" directory to "c:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\".

2. Copy the included steamvr.vrsettings file to "c:\Program Files (x86)\Steam\config\". If you don't want to overwrite you current settings, just copy the allowMultipleDrivers line from the [steamvr] section.

## Known problems:

- The system button on the controller may not work when the joystick is not centered perfectly. To make it work, move the joystick around a little then release it. Retry until you find a position that works.