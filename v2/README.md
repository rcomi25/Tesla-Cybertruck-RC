# V2 · Inside the Cybertruck RC

[Project overview](../README.md) · [V1 prototype](../v1/README.md) · [CAD downloads](#explore-the-cad)

I designed the car, controller and charging dock as three assemblies. I designed all four custom PCBs in Altium Designer. The boards share the work of radio communication, motor control and charging. I created the 3D models and wrote the project code without generative AI.

[![V2 chassis with body removed, showing the front light strip, steering gear, stacked electronics and suspension](images/chassis.webp)](images/chassis.webp)

## From joystick to wheel

Follow a steering command through three of the four boards. The handheld ATmega reads the joystick. The receiver on the car picks up the radio command and passes it to the FPGA board. At the front axle, the servo turns a pinion that slides the steering rack. Throttle commands follow the same radio path and reach the brushless motors through the power stages on the FPGA board.

```mermaid
flowchart TD
    TX["Handheld controller · ATmega"] -->|nRF24L01 radio| RX["Vehicle receiver · ATmega"]
    RX -->|Drive commands| FPGA["Motor-control board · MachXO2"]
    FPGA -->|Propulsion| MOT["Four BLDC motors"]
    FPGA -->|Steering| SERVO["Servo and steering rack"]
```

The fourth PCB sits in the [charging dock](#charging-dock). It monitors the battery during charging and shows its status on the OLED. During driving, feedback comes from the handheld speaker, so I can hear a drive-mode change while keeping my eyes on the car.

## PCB design

| Board | Copper layers | Role |
| --- | ---: | --- |
| [Main FPGA board](#vehicle-electronics) | 6 | Lattice MachXO2 motor and steering control board |
| [Charging board](#charging-dock) | 4 | 4S charging dock with USB-C Power Delivery input |
| [Vehicle receiver board](#vehicle-electronics) | 2 | Receives nRF24L01 radio commands and passes them to the FPGA |
| [Handheld controller board](#handheld-controller) | 2 | Reads the driver’s inputs and transmits the commands |

## System features

| Function | What it does |
| --- | --- |
| Throttle and steering | Two joysticks set propulsion and steering over the radio link. The FPGA controls the four BLDC motors and the steering servo. The servo turns a pinion that moves the front steering rack. |
| Selectable drive | The driver can select four-wheel drive or two-wheel drive and arm or disable the motors from the controller. |
| Audible feedback | The handheld speaker announces changes of drive mode and motor arming state with sound cues. |
| Radio range | The controller and vehicle communicate through nRF24L01 modules with external antennas. I verified operation at up to **100 m** on V2. |
| Lighting | A front-mounted NeoPixel strip runs the vehicle's light show. |
| Battery charging | The dock charges the 4S LiPo pack and provides charge feedback for an individual cell. It accepts USB-C Power Delivery, a barrel jack or a terminal-block supply. The specified input is **20 V at 5 A**. |
| Local charging display | The dock's OLED shows battery data and charging status. Four buttons sit next to the display. |

## Handheld controller

The controller PCB carries the Arduino Nano-compatible ATmega microcontroller, both joysticks, switches and pushbuttons. The external antenna and speaker are integrated into the enclosure so the driver can keep both hands on the controls.

| Control layout | Populated board |
| --- | --- |
| [![Top view with joystick axes, toggle switches and pushbuttons](images/controller-top.webp)](images/controller-top.webp) | [![Angled view of the controller PCB with joysticks and radio antenna](images/controller-angle.webp)](models/controller-pcb.stl) |

[Rotate the assembled controller](models/controller.stl) · [Rotate the controller PCB](models/controller-pcb.stl)

## Vehicle electronics

In the chassis view above, the easiest way to identify the upper receiver board is its pair of seven-segment displays beside the radio. The microSD interface sits behind them. Directly underneath, the MachXO2 board carries the motor power stages. In the board view below, the motor-phase terminals run along both edges.

| Receiver PCB · connector layout | Receiver PCB · assembled |
| --- | --- |
| [![Receiver from above with the two displays, microSD socket, radio and antenna connector](images/receiver-top.webp)](images/receiver-top.webp) | [![Assembled receiver in perspective, showing the radio daughterboard and power components](images/receiver-angle.webp)](models/receiver-pcb.stl) |

[![FPGA motor-control board with power devices along both edges, motor-phase terminals and JTAG header](images/fpga-board.webp)](models/fpga-pcb.stl)

[Inspect the receiver in 3D](models/receiver-pcb.stl) · [Inspect the FPGA board in 3D](models/fpga-pcb.stl)

## Charging dock

| Enclosure and controls | Charger PCB |
| --- | --- |
| [![Dock marked 100 W 4S with four buttons and an OLED window](images/dock.webp)](models/charger.stl) | [![Charger board with terminal blocks, USB-C connector and battery connections](images/charger-board.webp)](models/charger-pcb.stl) |

The **100 W** marking corresponds to the **20 V × 5 A input rating**. The OLED lets the operator check the battery at the dock while it charges.

## Expansion and planned software

| Hardware | Intended feature | Status |
| --- | --- | --- |
| Two seven-segment displays on the receiver | Show vehicle speed on the car | Hardware present. Speed readout is planned. |
| Onboard accelerometer | Use measured acceleration to stabilize the car in turns | Software integration is planned. |
| Vehicle speaker connection and microSD interface | Play music or sound effects from the car | Optional expansion. The handheld controller already provides its own audible status cues. |

## Explore the CAD

Select an STL to rotate the assembly directly on GitHub. The ZIP downloads contain the original STEP assemblies for inspecting individual components in CAD.

| Assembly | 3D preview | STEP download |
| --- | --- | --- |
| Vehicle | [Car](models/car.stl) · [Receiver PCB](models/receiver-pcb.stl) · [FPGA PCB](models/fpga-pcb.stl) | [Car.step](cad/Car.zip) |
| Handheld controller | [Controller](models/controller.stl) · [Controller PCB](models/controller-pcb.stl) | [RF_Controller.step](cad/RF_Controller.zip) |
| Charging dock | [Dock](models/charger.stl) · [Charger PCB](models/charger-pcb.stl) | [Charger.step](cad/Charger.zip) |

[Ask a technical question about V2](https://github.com/rcomi25/Tesla-Cybertruck-RC/issues/new)
