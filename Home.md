![alt](url)## What is this?

This project is an open-source version of a control unit that emulates HomeLink functions
in VAG vehicles on MLB-evo and MQB-evo platforms.

## Risks?

None.

The unit is installed without any modifications to the vehicle's factory wiring and performs,
or where not needed - emulates the factory HomeLink system functions.
The unit also replicates all factory functions,

https://github.com/user-attachments/assets/8be62db6-3e06-48e6-9293-09cd5c4397e3

 such as sleep mode, diagnostics, and coding.

More details about how it was developed can be found here: https://hackaday.io/project/202595-opensource-homelink-ecu-for-vag

## How does it work?

To avoid dependency on a specific gate manufacturer or automation system,
the unit electronically simulates button presses on the gate remote.
On one "side" of the unit is the vehicle, which executes standard commands
when HomeLink system buttons are pressed. On the other side are regular outputs
that supply power signals to designated pins. Additionally, some gate remotes require
an extra wake-up signal to start transmitting data packets over the radio.


https://github.com/user-attachments/assets/8ab81dbb-9f56-4392-8f3c-a961b78c35bc


https://github.com/user-attachments/assets/5d13d5d4-f27a-4e45-8ccc-fefc353be145



## What do you need for this?

It's best to have a working cloned duplicate of the gate remote. It is integrated into the unit
as a whole and soldered to the corresponding connector outputs.
The remote is sent for soldering and returned as part of the control unit.
You can also have the unit made with an uncloned remote and perform the cloning later - yourself.

![Alt text for the image](./inside.jpg)


Email: skopik.stepan@gmail.com

Telegram: @stepan_skop