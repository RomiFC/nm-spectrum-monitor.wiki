## Contents

1. [Deployment](#Deployment)
2. [How to Use](#How-to-Use)
   - [Terminal](#Terminal)
   - [Debugging](#Debugging)

## 🚀 Deployment

In order to use the front-end interface, download the [deployment requirements](../blob/master/README.md#-Deployment-Requirements) and [latest release](https://github.com/RomiFC/RF-DFS/releases), then run the executable. The computer must have the following connections:

- USB to the P1AM-100 PLC.
- RS-232/RS-485 to the ACR9000 Motor Controller.
- GPIB/LAN to the Keysight N9040B Spectrum Analyzer. Serial, USB, PCI/PXI, etc. will work but aren't recommended due to speed limitations.

## How to Use

<img src="https://github.com/RomiFC/images/blob/main/RF-DFS/3gui.png" width=90% height=90%>

After starting the program, navigate to ***Options>Configure...*** at the top left banner to connect to the appropriate devices/COM ports. The ***Connection Status*** window will let you know if a device is connected, however, it is up to the user to ensure that the correct device has been selected in the ***Configure*** menu. The terminal will output any initialization errors (such as if the wrong device/port is selected).

From here, the user can issue SCPI commands to the spectrum analyzer using the control panel on the right, issue motor commands using the ***Antenna Position*** panel, or select RF chains using the ***PLC Operations*** panel on the left.

### Terminal

WIP

### Debugging

WIP