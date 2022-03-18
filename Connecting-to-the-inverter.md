
**With Dongle**

![image](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)

* Port 6607 or 502 depends on your current firmware of the inverter.
* But If you can connect with the latested APP to the inverter, then it will be 6607.
* Update the Inverter AND Dongle to the latest firmware/software currently available
* Activate Unrestricted Modbus TCP mode in the settings for Dongle communication in the Inverter

**Without Dongle**

![image](https://user-images.githubusercontent.com/2150060/158995073-f50ce980-71d4-4c70-996d-1a7d82729442.png)

For Option A or without Dongle, HA needs to be connect to your Home Network (eg 192.168.1.X) AND Inverter AP (192.168.200.101).

So HA needs to run on a Host with 2 network interfaces
(eg RPI : LAN = Home Network / Wifi = Inverter AP)

Or you need to Bridge the 2 Networks together (eg router/AP), so HA can access both at the same time.