If you have more than 1 SUN2000 inverter in your installation, these will normally be daisy-chained together via the RS485A1 and RS485B1 pins of the COM-port of each *slave* inverter to the RS485A2 and RS485B2 pins of the master inverter.

You can query the Modbus registers of each *slave* inverter through a connection to the *master* inverter via either:
- the Modbus TCP connection provided by the SDongleA attached to your master inverter (if any)
- the Modbus RTU connection provided by your master inverter via its RS485A1 and RS485B1 pins on the COM-port (*not verified in practice*)

Other options (like the Modbus TCP connection available when connecting to the `SUN2000-xxxxxxxxx` AP of the master inverter) do not allow to query slave inverters.

![Manual Excerpt multiple inverters](https://user-images.githubusercontent.com/2150060/180004753-a24eb079-b222-4df3-bc59-d6b89a80f4fb.png)

Note that the operation of the *slave* inverters does not influence the values being output by the *master* inverter. You need to add each inverter in the integration to get a complete overview of your installation.

## Finding the correct Slave-ID's to use

The slave ID's must be provided as a comma separated list. Always start with the slave-id of the *master* inverter. For instance: if you have 3 inverters with slave-id's 1, 2 and 6 - the latter being the slave-id of the master inverter - then the correct value to enter is `6,1,2`.

Ask your installer which slave-id's he configured for each of the inverters, and enter them as a comma-separated list in the `Slave IDs` field when installing the integration. 

You can also retrieve the slave-id of each device as follows:
- Connect to the WiFi-network (`SUN2000-xxxxxxxx`) of each inverter.
- Use the "Device Commissioning" part of the FusionSolar App to login directly on the inverter
- Navigate to the RS485_1 page to find the slave id as the 'COM Address':

![Screenshot_20220329-222702_SUN2000](https://user-images.githubusercontent.com/2150060/162908582-b1c2ab2c-8482-4509-9e6a-913d028d25b4.jpg)



