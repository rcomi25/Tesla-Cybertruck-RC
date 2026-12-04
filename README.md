# Tesla Cybertruck RC

I designed the 3D models and wrote the code for this radio-controlled Cybertruck, its handheld controller and its charging dock. The project grew from a working prototype into a second-generation system with **four custom PCBs** that I designed in Altium Designer. The [V2 board breakdown](v2/README.md#pcb-design) covers the 6-layer FPGA board, the 4-layer charging board, and the two 2-layer boards. On the V2 car, an nRF24L01 receiver takes the driver’s commands and a Lattice MachXO2 FPGA controls four brushless motors and the steering servo.

**[Watch the V1 prototype](https://github.com/user-attachments/assets/165a9261-d80f-4ecc-b4b2-d489e3054828)** · **[Rotate the V2 car in 3D](v2/models/car.stl)** · **[Follow a V2 drive command](v2/README.md#from-joystick-to-wheel)** · **[See the PCB simulations](v2/README.md#electronics-simulations)** · **[Explore the charger UI](v2/README.md#charger-oled-interface)**

| The V2 Cybertruck | Inside the V2 chassis |
| --- | --- |
| [![Cybertruck body, wheels and roof antenna](v2/images/car.webp)](v2/models/car.stl) | [![V2 chassis with the body removed, showing the stacked electronics and suspension](v2/images/chassis.webp)](v2/images/chassis.webp) |

**V2 prototype · bench test**

![Silent 14-second bench test with a close-up of the spinning front wheel](https://raw.githubusercontent.com/rcomi25/Tesla-Cybertruck-RC/3ac782f56da70781e1c4e6b78433327eaf63ad7e/v2/media/v2-bench-preview.gif)

[Download the MP4](https://raw.githubusercontent.com/rcomi25/Tesla-Cybertruck-RC/3ac782f56da70781e1c4e6b78433327eaf63ad7e/v2/media/v2-bench-test.mp4)

## Driving and charging

The two joysticks control throttle and steering. From the handheld unit I can arm or disable the motors and select four-wheel or two-wheel drive. A speaker confirms the selection while I watch the car. I verified the V2 radio link at **100 m**. The front NeoPixel strip also runs a light show.

| Handheld controller | 4S charging dock |
| --- | --- |
| [![Two-stick controller with external antenna and speaker grille](v2/images/presentation/controller-assembly.webp)](v2/models/controller.stl) | [![Charging dock with OLED window and four control buttons](v2/images/presentation/dock-assembly.webp)](v2/models/charger.stl) |
| Custom ATmega-based transmitter with an nRF24L01 radio. [Explore the controls](v2/README.md#handheld-controller) | Accepts a 20 V, 5 A supply via USB-C PD, barrel jack or terminal block. The OLED shows charging state and electrical readings. [See the display screens](v2/README.md#charger-oled-interface) |

## Two generations of hardware

| | V1 · Original prototype | V2 · Current build |
| --- | --- | --- |
| Driver interface | Steering-wheel-shaped controller, two joysticks and mode LEDs | Handheld twin-stick controller with audible drive and arming cues |
| Vehicle electronics | Arduino Nano receiver, logic-level adapter, FPGA and motor controller | Stacked receiver and FPGA motor-control PCBs |
| Charging interface | Arduino GIGA R1 station with charging profiles and a two-page display | Custom 4S dock with OLED and individual-cell feedback |
| Project files | [Build photos, demo videos, CAD and firmware](v1/README.md) | [PCB renders, simulation snapshots, OLED screens and CAD](v2/README.md) |

To follow the implementation in code, start with the V1 [transmitter sketch](v1/transmitter.ino), then the [receiver sketch](v1/receiver.ino) and the [FPGA motor and servo outputs](v1/car.vhdl). For the current build, the [V2 CAD index](v2/README.md#explore-the-cad) includes the three assemblies and all four boards.

Questions about the electronics, firmware or mechanical design? [Ask me on GitHub](https://github.com/rcomi25/Tesla-Cybertruck-RC/issues/new).
