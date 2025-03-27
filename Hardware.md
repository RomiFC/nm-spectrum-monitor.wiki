## Contents

1. [Python Front End](#python-front-end)
2. [P1AM-100 PLC](#p1am-100-plc)
3. [ACR9000 Motor Controller](#acr9000-motor-controller)

## Python Front End

The heart of this system is the Python interface which facilitates communication between the PLC, spectrum analyzer, ACR9000, and datalogging to a given destination (local, filehost, database, etc.). The front end is built using [tkinter](https://docs.python.org/3/library/tkinter.html#module-tkinter), a python interface to the Tcl/tk toolkit. The plots are generated with Matplotlib using a [TkAgg](https://matplotlib.org/stable/users/explain/figure/backends.html#interactive-backends) backend in order to render on a Tk canvas.

The Python front end uses [PyVISA](https://pyvisa.readthedocs.io/en/latest/) to interface with the spectrum analyzer and will operate best with an NI-VISA backend. If there are issues connecting to VISA devices, troubleshoot using NI-VISA and NI MAX as they have better tools for determining if a resource is connected. NI-VISA can also be used to test SCPI commands and functionality in a more lightweight manner than using the terminal. Note that when using both NI-VISA and the Python interface there will be no resource lock between the two, this means that it is possible to generate race conditions (most commonly `Query Unterminated` errors).

See the Keysight N9040B [User's Reference](https://www.keysight.com/us/en/assets/9018-04666/user-manuals/9018-04666.pdf) for more information about the spectrum analyzer's functions and supported SCPI commands.

## P1AM-100 PLC

The P1AM-100 uses a SAMD21G18 microcontroller and is programmed with the Arduino Framework. The IDE of choice in this repository is [PlatformIO](https://platformio.org/) in VSCode. The P1AM family library can be found [here](https://facts-engineering.github.io/) and should be referenced when making changes to the firmware. Additionally, care should be taken when updating [opcodes](<../blob/master/P1AM-100 PLC/include/opcodes.h>) to also make changes in the [Python declaration](../blob/gui-dev/GUI/opcodes.py).

The basic flow of control in the PLC firmware is to wait for information in the serial buffer, then parse it as it arrives. Opcodes will be expected as a string of binary ASCII characters terminated by a newline character. If the opcode is recognized, the PLC will perform the expected operation and write a response to the serial buffer if necessary.

## ACR9000 Motor Controller

No custom programs are loaded or run on the ACR9000, rather serial commands over RS-232/RS-485 are used to communicate with the motor controller from the Python interface. Due to the relatively long 180ft run between the computer and ACR9000, the RS-485 protocol should be used or the system should be adapted for a different connection such as CANopen or Ethernet.

When wiring the COM1 port on the ACR9000 to the serial lightning protection system, use the DB9 connector pinout table below (also found in the Hardware Installation Guide).

| Signal | Pin |
| --- | --- |
| RX485- | 1 |
| RX232/RX485 | 2 |
| TX232/TX485- | 3 |
| TX485+ | 4 |
| GND | 5 |
| N/C | 6 |
| See below | 7 |
| N/C | 8 |
| See below | 9 |

| Interface | Pin 9 | Pin 7 |
| --- | --- | --- |
| RS-232 | Open | Open|
| RS-485 full-duplex | GND | GND |

For more information about communication with relevant Parker Hannifin products, see the following resources:

- [ACR Command Language Reference](https://divapps.parker.com/divapps/emn/pdf/ACR/ACR_UG1_Command_Ref.pdf)
- [ACR Programmer's Guide](https://divapps.parker.com/divapps/emn/pdf/ACR/ACR_Programmer_Guide.pdf)
- [ACR Parameter and Bit Reference](https://divapps.parker.com/divapps/emn/pdf/ACR/ACR_UG2_Parameter_Bit_Ref.pdf)
- [ACR9000 Hardware Installation Guide](https://divapps.parker.com/divapps/emn/pdf/ACR/ACR9000_HIG.pdf)
- [Aries User Guide](https://divapps.parker.com/divapps/emn/pdf/Aries/Aries_UG_RevG.pdf)
