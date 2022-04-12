If you have more than 1 SUN2000 inverter in your installation, these will normally be daisy-chained together:  the RS485_1 pins of the *slave* inverter(s) will be connected to the RS485_2 pins of your *master* inverter.

The integration supports querying these *slave* inverters through a connection to the *master* inverter.

Ask your installer which slave-id's he configured for each of the inverters, and enter them as a comma-separated list in the `Slave IDs` field when installing the integration. Always start with the slave-id of the *master* inverter (typically 0).

You can also retrieve the slave-id of each device as follows:
- Connect to the WiFi-network (SUN2000-xxxxxxxx) of each inverter
- Use the "Device Commissioning" part of the FusionSolar App to login directly on the inverter
- Navigate to the RS485_1 page to find the slave id as the 'COM Address':

![Screenshot_20220329-222702_SUN2000](https://user-images.githubusercontent.com/2150060/162908582-b1c2ab2c-8482-4509-9e6a-913d028d25b4.jpg)




