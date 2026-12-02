# Tesla Cybertruck RC

A radio-controlled Cybertruck built by Riccardo Comi. The second version brings together four custom PCBs, a handheld radio controller, a charging dock and an FPGA that drives the brushless motors and steering servo.

[![CAD rendering of the V2 car with the wheels, body and radio antenna visible](v2/images/car.jpg)](v2/models/car.stl)

**[Explore V2 and its four PCBs](v2/README.md)** · **[Rotate the car in 3D](v2/models/car.stl)** · **[See the original V1 build and videos](v1/README.md)**

## From the joystick to the wheels

The handheld controller sends steering and drive commands over an nRF24L01 radio link. The receiver lives on one board inside the car. A second board carries a Lattice MachXO2 FPGA that controls the steering servo and BLDC motors. In a range test with the V2 hardware, I verified communication at up to **100 m**.

| Handheld RF controller | Charging dock |
| --- | --- |
| [![V2 handheld controller with its antenna and joysticks](v2/images/controller.jpg)](v2/models/controller.stl) | [![V2 charging dock with OLED and push buttons](v2/images/charger.jpg)](v2/models/charger.stl) |
| A speaker confirms drive mode and motor arming. [Inspect the controller PCB](v2/models/controller-pcb.stl) | The OLED shows battery data and charging status. [Inspect the charger PCB](v2/models/charger-pcb.stl) |

## Project history

| Version | Explore |
| --- | --- |
| [V1 · Original prototype](v1/README.md) | Original project notes, CFD and CAD views, hardware photos, demo videos, STEP archive, Arduino sketches and VHDL source. |
| [V2 · Current car](v2/README.md) | Three CAD assemblies, four board views, the working prototype and its two planned software features. |

## Contact

Questions about the board design, FPGA or mechanical assembly? [Open a project question on GitHub](https://github.com/rcomi25/Tesla-Cybertruck-RC/issues/new).
