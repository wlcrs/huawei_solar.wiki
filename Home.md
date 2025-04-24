Welcome to the Wiki of the "Huawei Solar" integration for Home Assistant!

This integration aims to expose the information and functions made available by Huawei Solar inverters directly over Modbus in Home Assistant.
It was built with the information made available by Huawei in the [Solar Inverter Modbus Interface Definitions](https://github.com/wlcrs/huawei_solar/files/10920652/Solar.Inverter.Modbus.Interface.Definitions.v05.pdf) and  
[SmartHEMS Modbus Interface Definitions](https://github.com/user-attachments/files/19885627/SmartHEMS.V100R024C00.MODBUS.Interface.Definitions.pdf)
PDFs.


## Getting Started
If you're getting started, then have a look at [Connecting to the inverter](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter) to study the various ways this integration supports to communicate with the inverter. If you have an installation with multiple inverters, you'll want to have a look at [Connecting to daisy chained inverters](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-daisy-chained-inverters)

Once you've managed to get this integration running, we would appreciate it if you document your installation on the [Confirmed Firmware versions](https://github.com/wlcrs/huawei_solar/wiki/Confirmed-firmware-versions) page.

If you're interested in creating some fancy graphs of your power generation and consumption, you can draw some inspiration from [Visualisations](https://github.com/wlcrs/huawei_solar/wiki/Visualisations).

If you want to adapt the power output of your inverter (for example because you have a dynamically priced electricity contract), you can use the [Active Power Control services](https://github.com/wlcrs/huawei_solar/wiki/Changing-Active-Power-Control) of this integration.

## Extra information for installations with a battery
If your installation includes a battery, you'll want to read some more information on:

- [Daily Solar Yield](https://github.com/wlcrs/huawei_solar/wiki/Daily-Solar-Yield): how to create a template sensor with the Solar Yield which comes close to the numbers reported in FusionSolar.
- [Force Charge/Discharge Battery](https://github.com/wlcrs/huawei_solar/wiki/Force-charge-discharge-battery): information on the HA *services* made available by this integration to influence how your battery operates.
- [Capacity Control](https://github.com/wlcrs/huawei_solar/wiki/Capacity-control): information on how to enable and correctly set the Capacity control features of a LUNA2000 battery
- [Time of Use Control](https://github.com/wlcrs/huawei_solar/wiki/Time-of-Use-control): how to update the time-of-use periods of a battery
- [Battery Charge/Discharge separately sensor](https://github.com/wlcrs/huawei_solar/wiki/Separate-Battery-charge-&-discharge-sensors): how to setup individual sensors charge & discharge Sensors for LUNA2000 Battery


## Advanced subjects

- [Defining custom sensors](https://github.com/wlcrs/huawei_solar/wiki/Defining-custom-sensors)

## Related projects

* [Alternative HA Energy Dashboard](https://github.com/wlcrs/huawei_solar/wiki/Dashboards) is a collection of visualizations created by Joerg Heinemann. It gives a very detailed graphical overview of power flows and energy usage.
* [Power, Energy and Economy Sensors](https://github.com/JensenNick/huawei_solar_pees) is a collection of custom sensors created by Nick Jensen which showcase how data coming from two inverters, a battery and a power meter is combined and enriched to give you all the actual energy flows and actual cost of the electricity usage compared to a scenario where the PV installation is absent.