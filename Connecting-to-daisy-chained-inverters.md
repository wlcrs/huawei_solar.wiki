If you have more than 1 SUN2000 inverter in your installation, these will normally be daisy-chained together via the RS485A2 and RS485B2 pins of the COM-port of each inverter.

The integration supports querying these *slave* inverters through a connection to the *master* inverter.  

![Manual Excerpt multiple inverters](https://user-images.githubusercontent.com/2150060/180004753-a24eb079-b222-4df3-bc59-d6b89a80f4fb.png)

Note that the operation of the *slave* inverters does not influence the values being output by the *master* inverter. You need to add each inverter in the integration to get a complete overview of your installation.

Ask your installer which slave-id's he configured for each of the inverters, and enter them as a comma-separated list in the `Slave IDs` field when installing the integration. Always start with the slave-id of the *master* inverter (typically 0).

If a Dongle is present you should connect to the SDongleA-xxxxxxxx interface with port 502, an example of a value of Slave IDs is "0,1,2".  [Explanation](https://github.com/wlcrs/huawei_solar/discussions/208).

You can also retrieve the slave-id of each device as follows:
- Connect to the WiFi-network (SUN2000-xxxxxxxx) of each inverter.
- Use the "Device Commissioning" part of the FusionSolar App to login directly on the inverter
- Navigate to the RS485_1 page to find the slave id as the 'COM Address':

![Screenshot_20220329-222702_SUN2000](https://user-images.githubusercontent.com/2150060/162908582-b1c2ab2c-8482-4509-9e6a-913d028d25b4.jpg)



