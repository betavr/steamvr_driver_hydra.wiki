# Welcome to the Steamvr Hydra Driver wiki! 

This project is a fork of Valve's Hydra driver. The main goal is to provide binary installers, make existing features configurable, and also add additional funcionality.

## Compatibility mode needed for UE4 games
The games in the following list are built with Unreal Engine 4, and currently need to be run in "Windows 7 Compatibility Mode" in order for the hydra to be detected ingame:

Title | Developer
----|----
[NVIDIA® VR Funhouse](http://store.steampowered.com/app/468700/) | Lightspeed Studios™
[The Nest](http://store.steampowered.com/app/473910/) | invrse studios
[Out of Ammo](http://store.steampowered.com/app/451840/) | RocketWerkz
[Lightblade VR](http://store.steampowered.com/app/477270/) | Andreas Hager Gaming
[Pool Nation VR](http://store.steampowered.com/app/269170/) | Cherry Pop Games, Perilous Orbit
[The Path of Greatest Resistance](http://store.steampowered.com/app/499400/) | RealityRig

### To enable compatibility mode for a particular game follow these steps:

1. Go to your game's install folder (C:\SteamLibrary\SteamApps\common\...)
2. Right click on the executable and select "Properties" from the drop down menu.
3. Click on the "Compatibility" tab
4. Click the box for "Run this game in compatibility mode for:
5. Choose "Windows 7" from the drop down.
6. Click OK


## List of unsupported games

Please don't open issues related to any of these games.

**If you've already purchased a game on this list only to play with the Hydra, then we recommend you to request a refund.**

Title | Developer | Reason
----|----|----
[The Gallery - Episode 1: Call of the Starseed](http://store.steampowered.com/app/270130) | Cloudhead Games | Generic VR (non-Vive) motion controllers are unusable in this game. The developers stated this is a decision made by them to disallow all Oculus headset owners to play until the Touch is publicly available. See [this thread](http://steamcommunity.com/app/270130/discussions/0/351660338732546659/) for more information. 
[Raw Data](http://store.steampowered.com/app/436320/) | Survios | Hands ingame don't move along with the hydras (rotation does work somewhat), left trigger activates right trigger

## Installation

Download and run the latest installer from https://github.com/betavr/steamvr_driver_hydra/releases/latest. 

For more information on how to use SteamVR with the Hydra, _including correctly setting up your play area orientation_, please visit this page (thanks to reddit user [/u/peterept](https://www.reddit.com/user/peterept)):

[Play Vive VR room-scale games with the Oculus Rift + Razer Hydra Motion Controllers](http://talesfromtherift.com/play-vive-vr-room-scale-games-with-the-oculus-rift-razer-hydra-motion-controllers/)

## Usage:
The Hydra is almost identical to the Vive wands in functionality, but there are 2 differences:

- **Touchpad vs Joystick.** Some of the games require the player to place a thumb on the touchpad without pressing it. Doing this gesture with the joystick isn't possible, so the **`Hold Thumbpad`** feature was added to the driver. You can press **`BUTTON3`** to use it.

- **IMU vs No IMU.** The hydra doesn't have an inertial measurement unit, so **`IMU emulation`** was needed to be added. This feature enables the user to throw things around in games that rely on this data (e.g. The Lab). Since this introduces a considerable amount of jitter - even when the controllers are stationary - it is not enabled by default. You can enable it by pressing **`BUTTON 1 + BUTTON 2 COMBINED`** on each controller.

## Button mapping

Vive wand | Hydra
----|----
System button | Middle button
Application menu button | Button 4
Grip button | Bumper
Touchpad button | Joystick button
Horizontal axis of the touchpad | Joystick x
Vertical axis of the touchpad | Joystick y
Hybrid analog-digital trigger | Analog trigger, with emulated button press at the bottom of the travel


## Known problems:

`Steam can't find the driver dll (Error 103):` Download and install the Visual C++ Redistributable for Visual Studio 2015 (x86 version): https://www.microsoft.com/en-us/download/details.aspx?id=48145

`The system button on the controller may not work when the joystick is not centered perfectly:` This is a problem with the deadzone settings of the joysticks. As a temporary fix, you can move the joystick around a little then release it. Retry until you find a position that works. Or if your joystick is particularly bad at centering, you can increase the deadzone by editing the steamvr.vrsettings key "joystickDeadzone".