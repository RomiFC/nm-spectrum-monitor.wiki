## Contents

1. [Requirements](#Requirements)
2. [Installation](#Installation)
3. [Flow of Control](#Flow-of-Control)
4. [State Machines](#State-Machines)
   - [bearingDisplayLoop](#bearingdisplayloop)
   - [analyzerDisplayLoop](#analyzerdisplayloop)

## Requirements

See the [README.md](../blob/master/README.md#-Development-Requirements).

## Installation

This section will walk through how to setup a development environment at the most basic level. If you are an experienced developer, you can likely skip this section.

Firstly, install all of the necessary development requirements and clone the repository. For those completely unfamiliar with Git and how to clone/commit/track changes, see the user guide [here](https://github.com/git-guides). _It is strongly recommended not to ignore this repository and use filehost as a version control system_.

Once all requirements are downloaded, clone the repository and use Visual Studio Code to open it as a workspace. Then, create a [virtual environment](https://code.visualstudio.com/docs/python/environments) and install the Python packages necessary for development. When building a release for the program, all installed libraries will be packaged so unnecessary libraries should be uninstalled to prevent bloated executables.

## Flow of Control

Below is an image of the interface with different tkinter frames highlighted to denote what class they are generated in. The hierarchy from high-level to low-level is **_Front End Class > Back End Class > Back End Module_**. Front end classes generate the tkinter windows and widgets of note and utilize methods from their respective back end object. Back end classes contain methods used for IO with the different hardware components and will directly utilize objects and methods of their respective IO module. Communication with the P1AM-100 PLC is not separated into its own front end class because it cannot handle constant (Multiple times per second) IO queries and thus does not need its own loop thread. Instead, PLC communications are handled by the parent class `FrontEnd` which generates a thread as-needed to call methods from `SerialIO`.

| Color | Handles | Front End Class | Back End Class | Back End Module | Loop thread |
| --- | --- | --- | --- | --- | --- |
| $$\color{red}Red$$ | Root tkinter window, PLC IO, and connection statuses | `FrontEnd` | `SerialIO` | PySerial | `statusMonitor` |
| $$\color{lightgreen}Green$$ | Motor communication and interface | `AziElePlot(FrontEnd)` | `MotorIO` | PySerial | `bearingDisplayLoop` |
| $$\color{lightblue}Blue$$ | Spectrum analyzer communication and interface | `SpecAn(FrontEnd)` | `VisaIO` | PyVISA | `analyzerDisplayLoop` |

<img src="https://github.com/RomiFC/images/blob/main/RF-DFS/4guiwithboxes.png" width=100% height=100%>

The classes `AziElePlot` and `SpecAn` are child classes of `FrontEnd` and exist to facilitate I/O to the motor controller and spectrum analyzer, respectively. Each of these classes contain looped threads which constantly query their respective device for information that will be displayed in the widgets. This ensures synchronization between the device and the interface seen by the user and also allows errors to be caught as soon as possible. The PLC, however, does not have a loop thread and so the program will instead wait for a confirmation message after each command is issued. This means there is a greater chance of device/interface desynchronization with the PLC compared to the motor and spectrum analyzer. The `statusMonitor` thread is not actually part of a class and exists at a high level to monitor back end class attributes for connection status and some front end class attributes to keep track of what button the user may have selected.

## State Machines

Flow charts displaying the operation of the IO loop threads are shown below.

### `bearingDisplayLoop`

```mermaid
flowchart BT
    Idle --> |Manual mode selected|Init
    Init --> |Success|Loop
    Init --> |Exception caught|Idle
    Loop --> |Standby mode selected or exception caught|Idle

    subgraph Idle
        direction LR
        A --> B
        B --> C
        C --> A

        A([Start])
        B[Disable Inputs]
        C[Wait]
    end

    subgraph Init
        direction LR

        2A --> 2B
        2B --> 2C
        2C --> |Yes|2E
        2C --> |No|2D

        2A([Start])
        2B["`Issue *Prog 0*
        Issue *DRIVE ON X Y*
        Query program and drive states
        `"]
        2C{"`Prog 0 and
        drives on?
        `"}
        2E["`Success
        GOTO *Loop*
        `"]
        2D["`
        Raise exception
        GOTO *Idle*
        `"]
    end

    subgraph Loop
        direction LR

        3A --> 3B
        3B --> 3C
        3C --> |Yes|3D
        3C --> |No|3Idle
        3D -->
        3Wait --> 3A


        3A([Start])
        3B[Query bits P6144 and P6160 for encoder position]
        3C{"`Returned value in
        range and P00?
        `"}
        3D["`Calculate position in degrees
        Draw arrows on tkinter plot
        Set readout widgets
        `"]
        3Idle["`Raise exception
        GOTO *Idle*
        `"]
        3Wait[Wait]
    end
```

### `analyzerDisplayLoop`

```mermaid
flowchart BT
    Idle --> |Analyzer Connected|Init
    Init --> |Success|Loop
    Init --> |Exception caught|Idle
    Loop --> |Session closed or exception caught|Idle

    subgraph Idle
        direction LR
        A --> B
        B --> C
        C --> A

        A([Start])
        B[Disable Inputs]
        C[Wait]
    end

    subgraph Init
        direction LR

        2A --> 2B
        2B --> 2C
        2C --> |Yes|2E
        2C --> |No|2D

        2A([Start])
        2B["`Issue **RST*
        Query power-up errors
        Query analyzer parameters to set widgets
        `"]
        2C{"`Visa
        errors?
        `"}
        2D[Success]
        2E["`
        Raise exception
        GOTO *Idle*
        `"]
    end

    subgraph Loop
        direction LR

        3A --> 3B
        3B --> |Yes|3C
        3B --> |No|3Idle
        3C --> 3D
        3D --> |Active|3E
        3E --> |Not Busy|3F
        3F --> 3Wait
        3D --> |Not Active|3Wait
        3E --> |Busy|3Wait
        3Wait --> 3A


        3A([Start])
        3B{Is session open?}
        3C[Enable inputs]
        3D{"`Sweep
        flag issued?`"}
        3E{"`Check
        operation
        register`"}
        3F["`Clear plot
        Issue *:READ:SAN?*
        Plot response
        `"]
        3Idle[GOTO *Idle*]
        3Wait[Wait]
    end
```
