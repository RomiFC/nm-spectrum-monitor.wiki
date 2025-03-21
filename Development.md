## Contents

1. [Requirements](#Requirements)
2. [Installation](#Installation)
3. [Flow of Control](#Flow-of-Control)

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
