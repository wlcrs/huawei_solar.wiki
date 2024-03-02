# Confirmed firmware versions

_**Note:** Sorted model size, then sorted from oldest to newest firmware._


***
## Single Phase - L1 Hybrid
| Inverter series | Inverter model | Firmware | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000 | SUN2000-3.68KTL-L1 | V200R001C00SPC124 | No | No |  | |[Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | | | Built-in wifi to HA dongle |
| SUN2000 | SUN2000-3.68KTL-L1 | V200R001C00SPC130 | N/A | N/A | | |Option A | 6607 | 0 | Built-in Inverter WiFi to RPi 4 HA Wlan0 |
| SUN2000 | SUN2000-4KTL-L1 | V200R001C00SPC125 | No | No | | | Option A | 6607 | 0 | Inverter internal wifi connected to Raspberry |
| SUN2000 | SUN2000-4KTL-L1 | V200R001C00SPC127 | No | No | | | No dongle | 6607 | 0 | Inverter internal wifi connected to Raspberry |
| SUN2000 | SUN2000-4KTL-L1 | V200R001C00SPC130 | No | No | | | No Dongle | 6607 | 0 | WiFi via home network, without elevated permissions, DHCP reserved IP Address.|
| SUN2000 | SUN2000-4KTL-L1 | V200R001C00SPC130 | No | No | | | Option A | 6607 | 1 | Dongle WiFi via home network|
| SUN2000 | SUN2000-4.6KTL-L1 | V200R001C00SPC132| No | No | | | Option A | 6607 | 0 | Inverter internal wifi connected to rasp |
| SUN2000 | SUN2000-5KTL-L1 | V200R001C00SPC125 | No | No | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Battery and meter were also detected |
| SUN2000 | SUN2000-5KTL-L1 | V200R001C00SPC133 | SDongleA-05 | V100R001C00SPC130 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1,16 | Second Inverter SUN2000-3.68KTL-L1 (Slave 16), Dongle Ethernet via home network |
| SUN2000 | SUN2000-5KTL-L1 | V200R001C00SPC133 | No | No | | | No Dongle  | No | No | Modbus Serial Connection |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC107 | No | No | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 0 | Inverter's internal wifi connection. |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC124 | No | No | | | Option A | 6607 | 0 | Dongle WiFi connection|Over Openwrt SNAT rule |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC125 | No | No | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Update from SPC107 to SCP125 closed all ports on internal wifi. Hotspot works, bridged to that. |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC130 | No | No | | | Option B | 6607 | 0 |Built-in wifi |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC130 | No | No | | | Option B | 6607 | 0 | Inverter Wifi connected to home network. Hotspot disabled. Elevated login (installer) fully works allowing battery levels setup. Home assistant running on a VM. |
| SUN2000 | SUN2000-6KTL-L1 | V200R001C00SPC132 | N/A | N/A | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 |Built-in wifi |


***
## Three Phase - M0 Hybrid
| Inverter series | Inverter model | Firmware | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000 | SUN2000-6KTL-M0 | V100R001C00SPC148 | SDongleA-05 | V100R001C00SPC123 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) over FE | 502 | 1 | Tested on 1.2.0b7 |
| SUN2000 | SUN2000-10KTL-M0 | V100R001C00SPC141 | SDongleA-05 | V100R001C00SPC126 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 |  |
| SUN2000 | SUN2000-17KTL-M0| V100R001C00SPC146 |SDongleA-05 |V100R001C00SPC130 | | | Option B |502 |1|Dongle WiFi connection|

***
## Three Phase - M1 Hybrid
| Inverter series | Inverter model | Firmware | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000MA | SUN2000-3KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC133| | | Option B | 502 | 1 | Needed to downgrade to HA OS 11.4 |
| SUN2000MA | SUN2000-3KTL-M1 | V100R001C00SPC155 | SDongleA-05 | V200R022C10SPC107 | | | Option B | 502 | 1 | Ethernet connection to router, which limits and monitors inverter communications
| SUN2000 | SUN2000-5KTL-M1 | V100R001C00SPC141 | SDongleA | V100R001C00SPC126 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE Lan connection  |
| SUN2000 | SUN2000-5KTL-M1 | V100R001C00SPC145 | SDongleA-05 | V100R001C00SPC127 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) over Ethernet | 502 | 1 | Using it over routed networks
| SUN2000 | SUN2000-5KTL-M1 | V100R001C00SPC148 | SDongleA-05 | V100R001C00SPC130 | | | Option B | 502 | 1 | Dongle MAC added static in router |
| SUN2000 | SUN2000-5KTL-M1 | V100R001C00SPC148 | SDongleA-05 | V100R001C00SPC130 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Connected using FE. Inverter and HASS on different VLAN |
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC125 | | | Option B | 502 | 1 |Dongle WiFi via home network with restricted Modbus TCP|
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC125 | | | Option A | 6607 | 0 | HA with USB WiFi dongle connected to inverter internal wifi
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC155 | SDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 1 |Dongle WiFi via home network with restricted Modbus TCP|
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC155 | SDongleA-05 | V200R022C10SPC108 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 0 | Dongle WiFi via home network
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC155 | SDongleA-05 | V200R022C10SPC110 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 0 | Dongle WiFi via home network
| SUN2000 | SUN2000-6KTL-M1 | V100R001C00SPC160 | SDongleA-05 | V200R022C10SPC110 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 0 | Dongle WiFi via home network
| SUN2000 | SUN2000-8KTL-M1 | V100R001C00SPC146 | SDongleA-05 | V100R001C00SPC125 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle WiFi via home network |
| SUN2000 | SUN2000-8KTL-M1 | V100R001C00SPC148 | SDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 1 |Dongle WiFi via home network|
| SUN2000 | SUN2000-8KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 2 | Dongle on separated wifi |
| SUN2000 | SUN2000-10KTL-M1 | V100R001C00SPC141 | SDongleA-05 | V100R001C00SPC119 | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Built-in inverter-wifi to HA wifi USB-dongle |
| SUN2000 | SUN2000-10KTL-M1 | V100R001C00SPC146 | SDongleA | V100R001C00SPC127 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection |
| SUN2000 | SUN2000-10KTL-M1 | V100R001C00SPC147 | SDongleA-05 | V100R001C00SPC125 | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Built-in inverter-wifi to HA wifi USB-dongle |
| SUN200A | SUN2000-10KTL-M1 | V100R001C00SPC150 | SDongleA-05 | V100R001C00SPC133 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 2 | Replaced Inverter with old setting, SlaveID incremented, was 1 before |
| SUN2000 | SUN2000-10KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC133| | | Option B | 502 | 1 |needed to fix requirements in manifest.json (huawei-solar==2.2.6)|
| SUN2000 | SUN2000-10KTL-M1 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC125 | | | Option B | 502 | 1 | Dongle via LAN connected, elevated permissions, DHCP reserved IP Address|

***
## Three Phase - M2 
| Inverter series | Inverter model | Firmware | Smart Dongle | Firmware | Connection mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000 | SUN2000-8KTL-M2 | V100R001C00SPC147 | SDongleA | V100R001C00SPC130 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection |
| SUN2000 | SUN2000-12KTL-M2 | V100R001C00SPC150 | SDongleA-05 | V100R001C00SPC133 | Option B | 502 | 1 |Dongle WiFi via home network|
| SUN2000 | SUN2000-15KTL-M2 | V100R001C00SPC153 | SDongleA-05 | V100R001C00SPC125| Option A | 6607 | 0 |WIFI on remote instance of HA connected via www.github.com/custom-components/remote_homeassistant|
| SUN2000 | SUN2000-17KTL-M2 | V200R001C00SPC133 | SDongleA-05 | N/A | Option B  | 502 | 1 | Via FE, without elevated permissions, DHCP reserved IP Address.
| SUN2000 | SUN2000-17KTL-M2 | V100R001C00SPC141 | SDongleA-05 | V100R001C00SPC127 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle WiFi connection  |
| SUN2000 | SUN2000-20KTL-M2 | V100R001C00SPC156 | No | No | No Dongle  | No | No | Modbus Serial Connection

***
## Three Phase - M5 
| Inverter series | Inverter model | Firmware | Smart Dongle | Firmware | Connection mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000 | SUN2000-12KTL-M5 | V200R022C10SPC102 | SDongleA-05 | V100R001C00SPC125 | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 |Built-in wifi via OpenWRT bridge (Used SNAT instead of DNAT). The inverter IP was set to 192.168.8.1 rather than 192.168.200.1 |