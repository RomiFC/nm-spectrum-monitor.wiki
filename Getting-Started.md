## Contents

1. [Deployment](#Deployment)
2. [How to Use](#How-to-Use)
   - [Terminal](#Terminal)
   - [Debugging](#Debugging)

## Deployment

In order to use the front-end interface, download the [deployment requirements](../blob/master/README.md#-Deployment-Requirements) and [latest release](https://github.com/RomiFC/RF-DFS/releases), then run the executable. The computer must have the following connections:

- USB to the P1AM-100 PLC.
- RS-232/RS-485 to the ACR9000 Motor Controller.
- GPIB/LAN to the Keysight N9040B Spectrum Analyzer. Serial, USB, PCI/PXI, etc. will work but aren't recommended due to speed limitations.

## How to Use

<img src="https://github.com/RomiFC/images/blob/main/RF-DFS/3gui.png" width=90% height=90%>

After starting the program, navigate to ***Options>Configure*** at the top left banner to connect to the appropriate devices/COM ports. The ***Connection Status*** window will let you know if a device is connected, however, it is up to the user to ensure that the correct device has been selected in the ***Configure*** menu. The terminal will output any initialization errors (such as if the wrong device/port is selected).

From here, the user can issue SCPI commands to the spectrum analyzer using the control panel on the right, issue motor commands using the ***Antenna Position*** panel, or select RF chains using the ***PLC Operations*** panel on the left. Commands can be issued to the spectrum analyzer by either selecting a button or typing an entry and pressing *Enter*. All entries will be issued in base units for the given parameter (Hz, seconds, etc.), however, shorthand scientific notation is allowed (5e9 will be passed as 5 GHz).

### Terminal

The terminal at the bottom of the window will be the primary means of communicating information and exceptions to the user. Exceptions are not unconditionally fatal, but they should be noted to investigate if the problem lies in hardware or software. The user should consider saving a log of the terminal under ***File>Save log*** if necessary. Up and down arrow keys can be used to access previously issued commands to the terminal.

### Debugging

Python commands can also be [evaluated](https://docs.python.org/3/library/functions.html#eval) or [executed](https://docs.python.org/3/library/functions.html#exec) in the terminal, the difference between both commands is described in the linked python documentation. It is highly recommended to reference the source code when issuing terminal commands, as this has the potential for deadlock, race conditions, and other undefined scenarios if care is not taken. Instances, their attributes, and methods, can all be accessed using the terminal although all commands will be generated in the main thread. As a result, most IO calls will be blocking for the duration of their execution. This can be avoided by using a thread handler, if it exists in the appropriate scope, or generating a thread for the given IO call.

See:
- [SpecAn.setAnalyzerThreadHandler](https://github.com/RomiFC/RF-DFS/blob/a1d7c43ab1bee371f4e560fa6d16e3187c86949f/GUI/main.py#L817C4-L822C23)
- [SerialIO.threadHandler](https://github.com/RomiFC/RF-DFS/blob/a1d7c43ab1bee371f4e560fa6d16e3187c86949f/GUI/frontendio.py#L240)

Or, if generating a [thread](https://docs.python.org/3/library/threading.html#threading.Thread) using the ***Execute*** function, use semicolons to separate lines in code.

```python
thread=threading.Thread(target=Vi.openRsrc.write, args=(":SENS:FREQ:STOP 10e9",), daemon=True);thread.start()
```

Is equivalent to...

```python
thread=threading.Thread(target=Vi.openRsrc.write, args=(":SENS:FREQ:STOP 10e9",), daemon=True)
thread.start()
```

Note that the optional ***args*** takes an iterable for the target invocation and requires a comma even if there is only one argument.

Additionally, the logging level can be changed from the ***Options*** banner at the top left. Lower logging levels will provide more information but can slow the program during complicated tasks.