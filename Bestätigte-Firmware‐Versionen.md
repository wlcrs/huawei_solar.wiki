_**Note:** Sorted model size, then sorted from oldest to newest firmware._


***
## Single Phase - SUN2000 L1 Hybrid
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-2KTL-L1 | V200R001C00SPC146 | | No | n/a | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Internal WiFi connected to home network with WiFi Bridge on seperate VLAN to HA |
| SUN2000-3KTL-L1 | V200R001C00SPC146 |  | No | n/a | Yes | V100R002C00SPC629 | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | | 0 | 2x5kWh, Internal WiFi connected to home network |
| SUN2000-3KTL-L1 | V200R001C00SPC146 |  | No | n/a | No | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | | 0 | Internal WiFi connected to home network |
| SUN2000-3.68KTL-L1 | V200R001C00SPC146 |  | No | N/A |  | |[Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | | | Built-in WiFi to HA dongle |
| SUN2000-3.68KTL-L1 | V200R001C00SPC146 |  | No | N/A | | |Option A | 6607 | 0 | Built-in Inverter WiFi to RPi 4 HA WLAN0 |
| SUN2000-4KTL-L1 | V200R001C00SPC146 |  | No | N/A |Yes |V100R002C00SPC629| Option A | 6607 | 0 | Inverter internal WiFi connected to Raspberry |
| SUN2000-4KTL-L1 | V200R001C00SPC146 |  | No | N/A | | | Option A | 6607 | 0 | Inverter internal WiFi connected to Raspberry |
| SUN2000-4KTL-L1 | V200R001C00SPC146 |  | No | N/A | | | Option A | 6607 | 0 | Inverter internal WiFi connected to Raspberry |
| SUN2000-4KTL-L1 | V200R001C00SPC146 |  | No | N/A | | | Option A | 6607 | 0 | WiFi via home network, without elevated permissions, DHCP reserved IP Address.|
| SUN2000-4KTL-L1 | V200R001C00SPC146 |  | No | N/A | | | Option A | 6607 | 1 | Dongle WiFi via home network|
| SUN2000-4.6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A | 6607 | 0 | Inverter internal WiFi connected to rasp |
| SUN2000-4.6KTL-L1 | V200R001C00SPC146 | | sDongleA-05 | V200R022C10SPC108 | Yes | V100R002C00SPC629 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | direct LAN connection via FE or WiFi dongle connection; previously also worked via inverter internal wifi; rock solid |
| SUN2000-4.6KTL-L1 | V200R001C00SPC148 | SPC335 | No | N/A | Yes | V100R002C00SPC632 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 1 | Inverter WiFi via home network; Very stable if AP connected to uses **channel 6** for its 2,4Ghz WiFi |
| SUN2000-5KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A | 6607 | 0 | Battery and meter were also detected |
| SUN2000-5KTL-L1 | V200R001C00SPC146 | | sDongleA-05 | V200R022C10SPC108 | Yes | V100R002C00SPC629 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 6607 | | 2 X 5kW inverters. Intermittent connection drop outs |
| SUN2000-5KTL-L1 | V200R001C00SPC146 | | sDongleA-05 | V100R001C00SPC130 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1,16 | Second Inverter SUN2000-3.68KTL-L1 (Slave 16), Dongle Ethernet via home network |
| SUN2000-5KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A  | No | No | Modbus Serial Connection |
| SUN2000-5KTL-L1 | V200R001C00SPC146 | | sDongleA-05 | V200R022C10SPC108 | Yes | V100R002C00SPC629 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 6607 | | 2 X 5kW inverters. |
| SUN2000-5KTL-L1 | V200R001C00SPC149| | sDongleA-05 | V200R022C10SPC210 | | | Option A | 6607 | 0 | Dongle connected to V2C Trydan charger and Inverter AP connected to HA|
| SUN2000-6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A | 502 | 0 | Inverter's internal WiFi connection. |
| SUN2000-6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A | 6607 | 0 | Dongle WiFi connection|Over OpenWRT SNAT rule |
| SUN2000-6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Update from SPC107 to SCP125 closed all ports on internal WiFi. Hotspot works, bridged to that. |
| SUN2000-6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | Option A | 6607 | 0 |Built-in WiFi |
| SUN2000-6KTL-L1 | V200R001C00SPC146| | No | N/A | | | Option A | 6607 | 0 | Inverter Wifi connected to home network. Hotspot disabled. Elevated login (installer) fully works allowing battery levels setup. Home assistant running on a VM. |
| SUN2000-6KTL-L1 | V200R001C00SPC146 | | No | N/A | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 |Built-in WiFi |
| SUN2000-6KTL-L1 | V200R001C00SPC148 | | sDongleA-05 | V200R022C10SPC200 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 0 | Dongle Ethernet via home network |
| SUN2000-6KTL-L1 | V200R001C00SPC139| | No | N/A | Yes | V100R002C00SPC629 | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Inverter Wifi connected to home network |

***
## Three Phase - SUN2000 M0 Hybrid
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-3KTL-M0 | V100R001C00SPC168 | | sDongleA-05 | V200R022C10SPC201 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection. Tested on v1.5.4 |
| SUN2000-6KTL-M0 | V100R001C00SPC148 | | sDongleA-05 | V100R001C00SPC123 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection. Tested on v1.2.0b7 |
| SUN2000-10KTL-M0 | V100R001C00SPC141 | | sDongleA-05 | V100R001C00SPC126 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 |  |
| SUN2000-17KTL-M0| V100R001C00SPC146 | |sDongleA-05 |V100R001C00SPC130 | | | Option B |502 |1|Dongle WiFi connection|
| SUN2000-17KTL-M0| V100R001C00SPC153 | |sDongleA-05 |V100R001C00SPC127 | Yes | V100R002C00SPC629 | Option B |502 |1|Dongle WiFi connection|


***
## Three Phase - SUN2000 M1 Hybrid
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-3KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC133| | | Option B | 502 | 1 | Needed to downgrade to HA OS 11.4 |
| SUN2000-3KTL-M1 | V100R001C00SPC155 | | sDongleA-05 | V200R022C10SPC107 | | | Option B | 502 | 1 | Ethernet connection to router, which limits and monitors inverter communications
| SUN2000-5KTL-M1 | V100R001C00SPC141 | | sDongleA-05| V100R001C00SPC126 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE Lan connection  |
| SUN2000-5KTL-M1 | V100R001C00SPC145 | | sDongleA-05 | V100R001C00SPC127 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN Connection, over routed networks|
| SUN2000-5KTL-M1 | V100R001C00SPC148 | | sDongleA-05 | V100R001C00SPC130 | | | Option B | 502 | 1 | Dongle MAC added static in router |
| SUN2000-5KTL-M1 | V100R001C00SPC148 | | sDongleA-05 | V100R001C00SPC130 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Connected using FE. Inverter and HASS on different VLAN |
| SUN2000-5KTL-M1 | V100R001C00SPC161 | | sDongleA-05 | V100R001C00SPC125 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | WLAN, [Local O&M Setting](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter#via-the-ip-with-which-the-inverter-is-directly-connected-to-your-home-network) not readily visible in installer app. However, enabled [Modbus TCP restricted with HA device IP](https://forum.huawei.com/enterprise/en/modbus-tcp-guide/thread/667250677153415168-667213868771979264) and the integration began connecting the next day. |
| SUN2000-6KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC125 | | | Option B | 502 | 1 |Dongle WiFi via home network with restricted Modbus TCP|
| SUN2000-6KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC125 | | | Option A | 6607 | 0 | HA with USB WiFi dongle connected to inverter internal WiFi
| SUN2000-6KTL-M1 | V100R001C00SPC155 | | sDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 1 |Dongle WiFi via home network with restricted Modbus TCP|
| SUN2000-6KTL-M1 | V100R001C00SPC155 | SPC330 | sDongleA-05 | V200R022C10SPC108 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 0 | Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC155 | SPC330 | sDongleA-05 | V200R022C10SPC110 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC160 | SPC330 | sDongleA-05 | V200R022C10SPC110 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC165 | SPC330 | sDongleA-05 | V200R022C10SPC110 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC165 | SPC330 | sDongleA-05 | V200R022C10SPC118 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC165 | SPC330 | sDongleA-05 | V200R022C10SPC121 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | AVOID - Intermittent Dropouts. Dongle WiFi via home network
| SUN2000-6KTL-M1 | V100R001C00SPC168 | SPC335 | sDongleA-05 | V200R022C10SPC126 | No | N/A | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)  | 502 | 2,1 | Dongle WiFi via home network
| SUN2000-8KTL-M1 | V100R001C00SPC146 | | sDongleA-05 | V100R001C00SPC125 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-
9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle WiFi via home network |
| SUN2000-8KTL-M1 | V100R001C00SPC148 | | sDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 1 |Dongle WiFi via home network|
| SUN2000-8KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC133 | | | Option B | 502 | 2 | Dongle on separated WiFi |
| SUN2000-8KTL-M1 | V100R001C00SPC162 | | sDongleA-05 | V200R022C10SPC114 | | | Option B | 502 | 2 | Dongle on LAN /FE |
| SUN2000-8KTL-M1 | V100R001C00SPC165 | SPC 335 | sDongleA-05 | V200R022C10SPC118 | 5 kWh | V100R002C00SPC621 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle on home WiFi |
| SUN2000-8KTL-M1 | V100R001C00SPC168 | SPC 335 | sDongleA-05 | V200R022C10SPC200| 10 kWh | V100R002C00SPC632 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle on home WiFi |
| SUN2000-10KTL-M1 | V100R001C00SPC141 | | sDongleA-05 | V100R001C00SPC119 | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Built-in inverter-WiFi to HA WiFi USB-dongle |
| SUN2000-10KTL-M1 | V100R001C00SPC146 | | sDongleA-05| V100R001C00SPC127 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection |
| SUN2000-10KTL-M1 | V100R001C00SPC147 | | sDongleA-05 | V100R001C00SPC125 | | | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 | Built-in inverter-WiFi to HA WiFi USB-dongle |
| SUN2000-10KTL-M1 | V100R001C00SPC150 | | sDongleA-05 | V100R001C00SPC133 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 2 | Replaced Inverter with old setting, SlaveID incremented, was 1 before |
| SUN2000-10KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC133| | | Option B | 502 | 1 |needed to fix requirements in manifest.json (huawei-solar==2.2.6)|
| SUN2000-10KTL-M1 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC125 | | | Option B | 502 | 1 | Dongle via LAN connected, elevated permissions, DHCP reserved IP Address|
| SUN2000-10KTL-M1 | V100R001C00SPC161 | | sDongleA-05 | V100R001C00SPC125 |  |  | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 16 | Dongle via LAN connected, elevated permissions |
| SUN2000-10KTL-M1 | V100R001C00SPC165 | | sDongleA-05 | V200R022C10SPC118 | 10 kWh | V100R002C00SPC624 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 0 or 1 | several tries did not work, reopening of the setup popup solved the issue |
| SUN2000-10KTL-M1 | V100R001C00SPC167 | | EMMA-A02 | V100R024C00SPC102 | LUNA 2000 S0 10 kWh | V100R002C00SPC629 |  | 502 | 16 | EMMA connected with FE (WAN port) | V100R001C00SPC168 | | EMMA-A02 | V100R024C10SPC100 | LUNA 2000 S1 7 kWh |
| SUN2000-10KTL-M1 | V100R001C00SPC168 | | sDongleA-05 | V200R022C10SPC201 | LUNA 2000 S0 10 kWh | V100R002C00SPC632 | Option B | 502 | 1 | Dongle via LAN connected, elevated permissions, DHCP reserved IP Address |
| 2x SUN2000-10KTL-M1 | V100R001C00SPC168 | | EMMA-A02 | V100R024C10SPC100 | LUNA 2000 S1 7 kWh | V200R023C10SPC117 |  | 502 |   | EMMA connected with WiFi
***
## Three Phase - SUN2000 MB0 Hybrid
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-15K-MB0 | V200R023C10SPC200 | | sDongleA-05| V100R001COQSPC125 | | | Option B | 502 | 1 | Dongle on LAN /FE |
| SUN2000-17K-MB0 | V200R023C10SPC206 | | | | | | Modbus | 502 | 1 | Modbus-to-WiFi via EW-11 |
| SUN2000-20K-MB0 | V200R023C10SPC201 | | sDongleA-05| V200R022C10SPC114 | | | Option B | 502 | 1 | Dongle on LAN /FE |
| SUN2000-20K-MB0 | V200R023C10SPC201 | | EMMA| V200R023C10SPC206 | | | Option B | 502 | 1 | EMMA Modbus TCP |
| SUN2000-25K-MB0 | V200R023C10SPC111 | | SDongleA-05 | V200R022C10SPC108 | | | Option B | 502 | 2 | FE LAN connection |

***
## Three Phase - SUN2000 MAP0 Hybrid
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | LUNA ESS | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-5K-MAP0 | No | Reported | Installs | | | | | | | |
| SUN2000-6K-MAP0 | No | Reported | Installs | | | | | | | |
| SUN2000-8K-MAP0 | No | Reported | Installs | | | | | | | |
| SUN2000-8K-MAP0 | SUN2000MA V200R024C00SPC102 | | EMMA-A02 | SmartHEMS V100R024C10SPC1002 | LUNA2000-10KW-C1 | V200R023C10SPC110 | [Via EMMA](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter#via-the-ip-of-your-emma) | 502 | 1 | EMMA via ModBus over TCP |
| SUN2000-10K-MAP0 | V200R024C00SPC100 | | SDongleA-05 | V200R022C10SPC110 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle Ethernet via home network |
| SUN2000-10K-MAP0 | V200R024C00SPC100 | SPC335 | SDongleA-05 | V200R022C10SPC121 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle Ethernet via home network |
| SUN2000-10K-MAP0 | V200R024C00SPC100 | | EMMA-02 | SmartHEMS V100R024C00SPC102 | | | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 3 | EMMA Ethernet via home network |
| SUN2000-12K-MAP0 | V200R024C00SPC100 | Reported | Installs | | | | |EMMA-02 | |via Modbus-proxy|


***
## Three Phase - SUN2000 M2 
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-8KTL-M2 | V100R001C00SPC147 | | sDongleA-05| V100R001C00SPC130 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | FE LAN connection |
| SUN2000-12KTL-M2 | V100R001C00SPC150 | | sDongleA-05 | V100R001C00SPC133 | Option B | 502 | 1 |Dongle WiFi via home network|
| SUN2000-12KTL-M2 | V100R001C00SPC159 | | sDongleA-05 | V200R022C10SPC108 | Option B | 502 | 3 |FE LAN connection|
| SUN2000-15KTL-M2 | V100R001C00SPC153 | | sDongleA-05 | V100R001C00SPC125| Option A | 6607 | 0 |WIFI on remote instance of HA connected via www.github.com/custom-components/remote_homeassistant|
| SUN2000-17KTL-M2 | V200R001C00SPC133 | | sDongleA-05 | N/A | Option B  | 502 | 1 | Via FE, without elevated permissions, DHCP reserved IP Address.
| SUN2000-17KTL-M2 | V100R001C00SPC141 | | sDongleA-05 | V100R001C00SPC127 | [Option B](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 502 | 1 | Dongle WiFi connection  |
| SUN2000-20KTL-M2 | V100R001C00SPC156 | | No | N/A | Serial  | No | No | Modbus Serial Connection
| SUN2000-20KTL-M2 | V100R001C00SPC168 | | No | N/A | Serial  | No | No | Modbus Serial Connection

***
## Three Phase - SUN2000 M2 
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-40KTL-M3 | V100R001C20SPC144 | | No | N/A | Serial  | No | No | Modbus Serial Connection

***
## Three Phase - SUN2000 M5 
| Inverter model | Firmware | MBUS | Smart Dongle | Firmware | Connection Mode | Port | Slave | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUN2000-12KTL-M5 | V200R022C10SPC102 | | sDongleA-05 | V100R001C00SPC125 | [Option A](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png) | 6607 | 0 |Built-in WiFi via OpenWRT bridge (Used SNAT instead of DNAT). The inverter IP was set to 192.168.8.1 rather than 192.168.200.1 |