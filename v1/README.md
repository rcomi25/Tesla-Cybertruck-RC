# V1 · The original 1:18 prototype

[Project overview](../README.md) · [Current V2 hardware](../v2/README.md) · [Firmware and CAD](#firmware-and-cad)

The first build paired a 3D-printed Cybertruck with a steering-wheel-shaped radio controller and a charging station based on the Arduino GIGA R1. The chassis used carbon-reinforced nylon and polycarbonate. The original project report recorded radio communication at up to **200 m** for this prototype.

![V1 Cybertruck positioned at its charging station](https://github.com/user-attachments/assets/8096a00d-05a5-4c82-8fa4-6c7721bee505)

## Driving the prototype

| System | V1 functions |
| --- | --- |
| Driver controls | The left joystick sets throttle and the right joystick steers. The controller has a power switch, programmable buttons and LEDs for the Parking, Drive and Light Show states. The original control drawing assigns the multifunction buttons to rear lighting. |
| Radio link | The transmitter sends the mode, throttle and steering values together over nRF24L01. The Arduino Nano receiver decodes the packet and puts throttle and steering on two parallel outputs. After a sustained gap in reception, the sketch clears its stored commands. |
| Propulsion and steering | A logic-level adapter connects the Nano to the FPGA. The VHDL generates a PWM signal for the BLDC motor controller and a separate pulse train for the steering servo. |
| Vehicle lighting | The receiver drives ten NeoPixels. The strip starts white, sweeps amber indicators across the relevant half as the driver steers, and plays a rainbow animation when the effect is selected. |

![Original annotated V1 controller showing throttle, steering, power switch, buttons and mode LEDs](https://github.com/user-attachments/assets/ec3b96d5-747e-42eb-bc73-41369fe5e420)

## Charging station

The station's first screen offers **Eco, Normal and Fast** charging, a start/stop control and a battery charge indicator. Its second screen shows charging power, electricity tariff, session cost in CHF and charging time in seconds. The original display design credits Claudio Picco and Riccardo Comi.

| Charge controls | Session data |
| --- | --- |
| ![V1 display showing charge profiles, start/stop and battery level](https://github.com/user-attachments/assets/37732fca-63c4-4761-846b-8e509b9b5751) | ![V1 display layout for charging power, tariff, cost and time](https://github.com/user-attachments/assets/58743201-4ade-4a29-b34e-3736632b1ab2) |

## From CAD to the prototype

The drawings below follow the mechanical build from the body and steering linkage to the packaged electronics. The CFD view records the airflow study made for the body shape.

| Body and chassis | Steering and packaging |
| --- | --- |
| ![CAD view of the V1 body base](https://github.com/user-attachments/assets/93f8b6a1-253e-4fbc-81f9-b2aac579a38f) | ![V1 steering linkage](https://github.com/user-attachments/assets/2c2c91ff-6a4a-4361-9cef-74173e965216) |
| ![V1 body housing](https://github.com/user-attachments/assets/6c0aa803-be73-4ed2-b4a9-df7e6498c770) | ![V1 internal arrangement](https://github.com/user-attachments/assets/d3eb2ec6-d19b-429f-a796-86b86c52518b) |
| ![V1 steering-wheel controller exterior](https://github.com/user-attachments/assets/266e125c-214c-4661-be2f-1fede402c6d7) | ![V1 steering-wheel controller interior](https://github.com/user-attachments/assets/05d5914e-670c-4751-9ac7-0e34cc592271) |
| ![CFD visualization of airflow around the V1 body](https://github.com/user-attachments/assets/f38150b7-9c77-4f69-a048-2dfe445abbdd) | ![Rendered V1 car and charging station](https://github.com/user-attachments/assets/24a57e5c-9c75-4d84-a0f5-347cad3bf845) |

### Electrical architecture

![Block diagram connecting the V1 power supply, radio, Arduino Nano, FPGA, motors, servo and lights](https://github.com/user-attachments/assets/24961266-67ca-4d24-9576-1f86ac9fad50)

### Prototype photos and videos

| Prototype photo 1 | Prototype photo 2 | Prototype photo 3 |
| --- | --- | --- |
| ![Original V1 prototype photograph 1](https://github.com/user-attachments/assets/9e6787d7-70be-4250-920a-6dccedbcb69b) | ![Original V1 prototype photograph 2](https://github.com/user-attachments/assets/dbfe4920-4f43-440f-b62a-bd5eeca086ac) | ![Original V1 prototype photograph 3](https://github.com/user-attachments/assets/3a157aa7-b5bb-4132-8214-64b8828762a4) |

[Watch the first demonstration](https://github.com/user-attachments/assets/165a9261-d80f-4ecc-b4b2-d489e3054828) · [Watch the second demonstration](https://github.com/user-attachments/assets/cf03518d-6061-41ed-a8ee-916d5cae0c73)

## Firmware and CAD

| File | What to look for |
| --- | --- |
| [Transmitter sketch](transmitter.ino) | Joystick sampling, button states, controller LEDs and radio packets |
| [Receiver sketch](receiver.ino) | Radio decoding, parallel command outputs and NeoPixel animations |
| [FPGA source](car.vhdl) | Motor and servo pulse generators in VHDL |
| [Original STEP archive](3d_cad.zip) | Car, steering-wheel controller and charger assemblies |

[Ask a technical question about V1](https://github.com/rcomi25/Tesla-Cybertruck-RC/issues/new)
