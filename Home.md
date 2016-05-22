# Welcome to the Steamvr Hydra Driver wiki! 

This project is a fork of Valve's Hydra driver. The main goal is to provide binary installers, make existing features configurable, and also add additional funcionality.

## Installation

Download and run the latest installer from https://github.com/betavr/steamvr_driver_hydra/releases/latest. 

For more information on how to use SteamVR with the Hydra, _including correctly setting up your play area orientation_, please visit this page (thanks to reddit user [/u/peterept](https://www.reddit.com/user/peterept)):

[Play Vive VR room-scale games with the Oculus Rift + Razer Hydra Motion Controllers](http://talesfromtherift.com/play-vive-vr-room-scale-games-with-the-oculus-rift-razer-hydra-motion-controllers/)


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

## Extra features:
- `IMU emulation`: this feature enables the user to throw things with the controller. Since this introduces a considerable amount of jitter - even when the controllers are stationary - it is not enabled by default. To enable it, you have to press `BUTTON 1` on each controller. When this mode is active, you can also toggle the calculation of angular velocity with `BUTTON 2` (enabled by default when IMU emulation is enabled).

## Known problems:

- Steam can't find the driver dll (Error 103).
  - Download and install the Visual C++ Redistributable for Visual Studio 2015 (x86 version): https://www.microsoft.com/en-us/download/details.aspx?id=48145

- The system button on the controller may not work when the joystick is not centered perfectly.
  - This is a problem with the deadzone settings of the joysticks. As a temporary fix, you can move the joystick around a little then release it. Retry until you find a position that works.