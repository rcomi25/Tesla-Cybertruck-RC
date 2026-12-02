# V2 · Car, controller and charging dock

[Project overview](../README.md) · [Original V1 build](../v1/README.md)

I created the 3D models for this project and wrote the vehicle, controller and FPGA code without generative AI. The images on this page are renders of the V2 STEP assemblies. Select any model link to rotate the part on GitHub.

## Radio and vehicle control

I split the onboard electronics across two PCBs. The receiver board uses an integrated Arduino Nano-compatible microcontroller and an nRF24L01 radio. The second board uses a Lattice MachXO2 FPGA to control the steering servo and the brushless DC motors.

The handheld controller has its own PCB with an integrated ATmega microcontroller and an nRF24L01. Its speaker lets me hear when the motors are armed or switched off, and whether four-wheel or two-wheel drive is selected. I verified radio operation at distances up to **100 m** with this version.

| Receiver PCB | FPGA and motor-control PCB |
| --- | --- |
| [![Receiver PCB with radio module, antenna and displays](images/receiver-pcb.jpg)](models/receiver-pcb.stl) | [![Motor-control PCB with FPGA and power electronics](images/fpga-pcb.jpg)](models/fpga-pcb.stl) |
| [Rotate the receiver board](models/receiver-pcb.stl) | [Rotate the FPGA board](models/fpga-pcb.stl) |

## Charging dock

The dock accepts a **20 V / 5 A** supply through USB-C Power Delivery, a barrel connector or a terminal block. During charging, it provides feedback for an individual cell. The OLED displays battery data and charge status.

| Charger PCB | Handheld controller PCB |
| --- | --- |
| [![Charger PCB with power connectors and populated components](images/charger-pcb.jpg)](models/charger-pcb.stl) | [![Controller PCB showing the two joysticks and switches](images/controller-pcb.jpg)](models/controller-pcb.stl) |
| [Rotate the charger board](models/charger-pcb.stl) | [Rotate the controller board](models/controller-pcb.stl) |

## Mechanical assemblies

The car model places the battery, steering mechanism, four wheel assemblies and both onboard PCBs in the chassis. Open a lightweight STL to inspect the exterior or download the corresponding STEP archive to explore the component hierarchy in CAD. The STL files are simplified assembly previews in millimetres.

| Assembly | Interactive preview | Original STEP |
| --- | --- | --- |
| Vehicle | [Rotate the car](models/car.stl) | [Car.step · ZIP](cad/Car.zip) |
| Handheld controller | [Rotate the controller](models/controller.stl) | [RF_Controller.step · ZIP](cad/RF_Controller.zip) |
| Charging dock | [Rotate the dock](models/charger.stl) | [Charger.step · ZIP](cad/Charger.zip) |

## Prototype status

The current build drives and steers, supports motor arming and drive-mode selection, runs the NeoPixel light show and charges the battery at the dock. The car also has provision for a speaker and an SD card for future music or sound effects. The audible drive and arming cues already run on the handheld controller.

Two software features remain on my list:

- Display vehicle speed on the two seven-segment displays.
- Use accelerometer readings to stabilize the vehicle in turns.

[Ask a technical question about V2](https://github.com/rcomi25/Tesla-Cybertruck-RC/issues/new)
