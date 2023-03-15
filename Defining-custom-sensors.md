This integration ships with already a lot of sensors by default. Some of the less popular sensors are disabled by default, but can be enabled by going to the settings page of the relevant device, clicking on `+XX entities not shown`, clicking in the relevant sensor and then clicking `Enable` in the settings window.

The sensors made available by this integration were chosen because of their relevance and because of technical feasibility (limiting the number of requests sent to  the inverter on each update). We are on the limit of the number of registers that we can reliably read without overloading the inverter, and will thus not be adding any new registers to the default selection.

If the sensor you want is not listed, but you found a relevant register in the "Huawei Solar Modbus Definitions" PDF file, you can choose to add the sensor yourself by editing the `sensor.py` file from this integration.

## Warning

**This is an advanced subject which comes with NO SUPPORT whatsoever.**

**You should only proceed if you have sufficient knowledge and understanding of Python code.**

**Any bug report or feature request will be closed without any answer.**

**You will need to reapply the changes to `sensor.py` after each update.**

## Steps for creating your own custom sensors

1. Check [register_names.py](https://gitlab.com/Emilv2/huawei-solar/-/blob/master/src/huawei_solar/register_names.py) and/or [registers.py](https://gitlab.com/Emilv2/huawei-solar/-/blob/master/src/huawei_solar/registers.py) to see if the register you want to read is supported by the underlying `huawei-solar` library. Is the register you want missing? Then please submit a PR against the library (cfr. [example commit with new register definitions](https://gitlab.com/Emilv2/huawei-solar/-/commit/86f08cbbb5d055e6e59035524a120746459c8b05))

1. Apply the changes found in the branch [`user-defined-extra-sensors`](https://github.com/wlcrs/huawei_solar/tree/user-defined-extra-sensors) to the file `sensor.py`: [diff of changes in `user-defined-extra-sensors`](https://github.com/wlcrs/huawei_solar/compare/c023168..user-defined-extra-sensors)

1. Edit the `EXTRA_SENSORS_DESCRIPTIONS` variable to match the extra registers that you want to read. A few example registers have been given to get you on your way. Only registers defined in the underlying `huawei-solar` library are supported. 

1. Restart your HA to apply your code changes.

## Support

Please resolve any questions you have or problems you encounter yourself. **NO SUPPORT WHATSOEVER IS PROVIDED BY THE MAINTAINER OF THIS LIBRARY**. 

I do invite you to edit this page to add extra information you found to be missing, or to submit a PR against the `user-defined-extra-sensors` branch if it becomes outdated.