# V2 · Inside the Cybertruck RC

[Project overview](../README.md) · [V1 prototype](../v1/README.md) · [CAD downloads](#explore-the-cad) · [PCB simulations](#electronics-simulations) · [Charger OLED](#charger-oled-interface)

I designed the car, controller and charging dock as three assemblies. I designed all four custom PCBs in Altium Designer. The boards share the work of radio communication, motor control and charging. I created the 3D models and wrote the project code without generative AI.

[![V2 chassis with body removed, showing the front light strip, steering gear, stacked electronics and suspension](images/chassis.webp)](images/chassis.webp)

## Mechanical design

| Front axle and steering | Rear suspension |
| --- | --- |
| [![Front axle CAD render with steering servo and wheels](images/presentation/front-axle.webp)](images/presentation/front-axle.webp) | [![Rear axle CAD render with paired suspension dampers](images/presentation/rear-suspension.webp)](images/presentation/rear-suspension.webp) |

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
| [Main FPGA board](#vehicle-electronics) | 6 | Lattice MachXO2-7000HE with a 50 MHz oscillator; motor and steering control |
| [Charging board](#charging-dock) | 4 | ATmega328PB-based 4S charging dock with USB-C Power Delivery input |
| [Vehicle receiver board](#vehicle-electronics) | 2 | ATmega328PB receives nRF24L01 commands and passes them to the FPGA |
| [Handheld controller board](#handheld-controller) | 2 | ATmega328PB reads the driver’s inputs and transmits the commands |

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

| Controller face | Battery compartment | Controller PCB |
| --- | --- | --- |
| [![Controller front view with two sticks and antenna](images/presentation/controller-front.webp)](models/controller.stl) | [![Rear CAD view of the controller battery compartment](images/presentation/controller-battery-bay.webp)](images/presentation/controller-battery-bay.webp) | [![Controller PCB showing the local inputs and connectors](images/presentation/controller-pcb.webp)](models/controller-pcb.stl) |

[![Perspective CAD view of the controller enclosure](images/presentation/controller-assembly.webp)](models/controller.stl)

[Rotate the assembled controller](models/controller.stl) · [Rotate the controller PCB](models/controller-pcb.stl)

## Vehicle electronics

In the chassis view above, the easiest way to identify the upper receiver board is its pair of seven-segment displays beside the radio. The microSD interface sits behind them. Directly underneath, the MachXO2 board carries the motor power stages. In the board view below, the motor-phase terminals run along both edges.

| Receiver PCB · front | Receiver PCB · back |
| --- | --- |
| [![Receiver PCB front with two seven-segment displays and microSD socket](images/presentation/receiver-pcb-front.webp)](models/receiver-pcb.stl) | [![Receiver PCB back showing connectors and routing](images/presentation/receiver-pcb-back.webp)](images/presentation/receiver-pcb-back.webp) |

| FPGA PCB · front | FPGA PCB · back |
| --- | --- |
| [![Front of the FPGA motor-control PCB with power stages along the edges](images/presentation/fpga-pcb-top.webp)](models/fpga-pcb.stl) | [![Back of the FPGA motor-control PCB showing routing and pads](images/presentation/fpga-pcb-bottom.webp)](images/presentation/fpga-pcb-bottom.webp) |

[Inspect the receiver in 3D](models/receiver-pcb.stl) · [Inspect the FPGA board in 3D](models/fpga-pcb.stl)

## Electronics simulations

These images come from the project presentation. The **10 A** and **5 A** labels identify the scenarios shown there. They are **simulation conditions, not measured currents or hardware qualification results**. The repository includes the screenshots, not the original simulation projects.

| FPGA motor-control PCB · 10 A scenario | Alternate view of the same scenario |
| --- | --- |
| [![FPGA motor-control PCB simulation, first view, from the 10 A slide](images/presentation/fpga-power-simulation-front.webp)](images/presentation/fpga-power-simulation-front.webp) | [![FPGA motor-control PCB simulation, second view, from the 10 A slide](images/presentation/fpga-power-simulation-back.webp)](images/presentation/fpga-power-simulation-back.webp) |

**Charging PCB · 5 A scenario in the presentation**

[![Charger PCB simulation screenshot from the 5 A slide](images/presentation/charger-power-simulation.webp)](images/presentation/charger-power-simulation.webp)

## Charging dock

| Dock enclosure | Dock interior | Charging PCB |
| --- | --- | --- |
| [![4S charging dock with four buttons and display window](images/presentation/dock-assembly.webp)](models/charger.stl) | [![Charging dock CAD render with the enclosure open](images/presentation/dock-interior.webp)](images/presentation/dock-interior.webp) | [![Charging PCB showing USB-C and the terminal blocks](images/presentation/charger-pcb.webp)](models/charger-pcb.stl) |

The **100 W** marking corresponds to the **20 V × 5 A input rating**. The OLED lets the operator check the battery at the dock while it charges.

## Charger OLED interface

The presentation shows the welcome screen, the menu with charging off, and the menu with charging controls available. The **Data** pages show input voltage (VBUS), battery voltage, and current. A separate screen shows the charging-speed setting.

| Welcome | Charging off | Charging menu |
| --- | --- | --- |
| [![OLED welcome screen displaying Benvenuti and Welcome](images/presentation/oled-welcome.webp)](images/presentation/oled-welcome.webp) | [![OLED menu showing Data and State OFF](images/presentation/oled-output-off.webp)](images/presentation/oled-output-off.webp) | [![OLED menu showing charging speed and Data](images/presentation/oled-charging-menu.webp)](images/presentation/oled-charging-menu.webp) |

| Voltage data | Current and input voltage | Charge-speed setting | Summary |
| --- | --- | --- | --- |
| [![OLED showing VBUS and battery voltage](images/presentation/oled-voltage-data.webp)](images/presentation/oled-voltage-data.webp) | [![OLED showing current and VBUS voltage](images/presentation/oled-current-data.webp)](images/presentation/oled-current-data.webp) | [![OLED showing a charge-speed setting of 60 percent](images/presentation/oled-speed-setting.webp)](images/presentation/oled-speed-setting.webp) | [![OLED summary with VBUS, current, charging state and battery voltage](images/presentation/oled-summary.webp)](images/presentation/oled-summary.webp) |

Values shown on the screens are examples from the presentation.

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
