<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://public.nrao.edu/wp-content/uploads/2023/02/logoGroupWhite.png">
  <source media="(prefers-color-scheme: light)" srcset="https://public.nrao.edu/wp-content/uploads/2023/02/logoGroupColor.png">
  <img alt="If previous images cannot be displayed" src="https://public.nrao.edu/wp-content/uploads/2023/02/logoGroupColor.png">
</picture>

## What is the RF-DFS/EMS?

The Radio Frequency - Direction Finding System and Environmental Monitoring System are tools utilized by the NRAO-NM Interference Protection Group to identify and locate RF interference at the Very Large Array. The front end interface in this repository allows a user to access the both the directional RF-DFS antenna and the omnidirectional RF-EMS antenna and log data. The RF-DFS dish antenna is controlled by a Parker Hannifin ACR9000 motor controller and 2 Aries AR-04AE servo drives; one each for azimuth and elevation.

Both RF chains utilize MiniCircuits PMA3-14LN+ 50-10000 MHz low noise amplifiers for the RF front end, however, it's possible to add higher frequency chains in the future with down-conversion.

More information about RFI at the VLA can be found [here](https://science.nrao.edu/facilities/vla/docs/manuals/obsguide/rfi).

<img src="https://github.com/RomiFC/images/blob/main/RF-DFS/1block.png" width=60% height=60%>

<img src="https://github.com/RomiFC/images/blob/main/RF-DFS/2rfblock.png" width=60% height=60%>