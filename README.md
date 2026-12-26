# Split-Flap Display Adaptation
This project features a new split-flap display codebase for, originally David Kingsman's Split-Flap project, adapted for changes in design

I just got a Bambu Lab P2S Combo for Christmas which has given me far more freedom in the creation of 3D printed projects, including... a split-flap display! This works perfectly with the recent premiere of the first two episodes of the new TV show: _Harry Potter and the Philosopher's Stone_.

![Harry Potter TV show split-flap display scene](./docs/hp_deptboard.png)

I just realised that this kind of sounds like a blog, but whatever.

## Features & Changes
It'd make sense to explain what changes have been made to the project and why. Trying to make this project as budget-friendly as possible, I didn't really want to buy/make custom PCBs or buy Arduino Nano microcontrollers for every unit added to the split-flap display. Instead, the project keeps all of the 3D-print models (for now - maybe forever), although I'm using these models from this [MakerWorld project](https://makerworld.com/en/models/1283609-legendary-split-flap-display-by-david-kingsman), thanks to Tim. I am also keeping the same 12V stepper motors, stepper motor drivers, hall effect sensors, and choice of hardware.

Once units are assembled, a Raspberry Pi Zero 2 W will be the entire brain of the split-flap display. The one codebase on the Pi will control all 10 units of the display which will be connected using 4 MCP23017 expansion boards, instead of 10 Arduino Nanos. 

More information will be given as progress on the project have been made, but so far I have printed one new unit housing and have started printing the flaps.