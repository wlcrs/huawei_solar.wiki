## Overview

This integration supports two connection modes to your Huawei Solar installation:
- direct serial connection to the RS485A1 and RS485B1 pins of the COM port on the SUN2000 inverters
  * [to an USB-port of your Home Assistant server](#serial-connection-to-usb-port)
  * [to a Modbus RTU-to-TCP bridge device](#serial-connection-to-a-modbus-rtu-to-tcp-bridge) 
- [network connection](#network-connection) to SUN2000 inverters, EMMA and SDongle devices

> [!WARNING]
> ⚠**Warnings for installations with SDongleA**⚠: 
>
> - If your installation contains multiple inverters *and* a battery, the SDongle seems to regulate a part of how the inverters and battery interact. Removing the SDongle will [degrade your installations performance](https://github.com/wlcrs/huawei_solar/issues/714). 
> - The SDongleA-05 and SDongleA-FE dongles interfere with devices connected to the RS485A1 and RS485B1 pins on the inverter.
>
> If your inverter has such a dongle installed you cannot use a serial connection option. We recommend connecting to the Modbus-TCP port exposed by that dongle instead.

## Serial connection to USB port

To use the direct serial connection, you need an "USB to RS485 converter". These can be obtained relatively inexpensively, for example on [AliExpress](https://s.click.aliexpress.com/e/_Dnp3DiX) or [Amazon.de](https://amzn.to/4djKE36).

![usb-to-rs485](https://user-images.githubusercontent.com/2150060/179545465-9536045a-7fd8-4d2e-8678-ecd24f9eeb7c.jpg)

Connect the RS485A1 and RS485B1 pins from the COM-port of your inverter via a twisted pair cable to the two screw terminals of the USB-adapter. A possible cable is a CAT5e cable where you use a pair of wires that is twisted together (for example blue and blue/white).

* ##  For SUN2000L-(2KTL-6KTL)-L1 inverters

In the case of SUN2000L-(2KTL-6KTL)-L1 inverters, these are pins 1 and 2 of the COM-port:

![sun2000l-com-port](https://user-images.githubusercontent.com/2150060/179545746-b598d637-ca14-4f7d-a4b7-297a897787e4.png)

Consult the manual of your inverter to verify where these pins are located.

Your Power meter and battery - if present - are normally connected to the RS485A2 and RS485B2 pins of the COM-port:

![Real World View](https://user-images.githubusercontent.com/2150060/179707431-99ceb077-7e92-41ac-8179-2d337c288bcd.png)

* ##  For SUN2000L-(3KTL-10KTL)-M1 inverters

In the case of SUN2000L-(3KTL-10KTL)-M1 inverters, these are pins 2 and 4 of the COM-port:

![image](https://github.com/wlcrs/huawei_solar/assets/108674933/e0524b03-ca09-4bd8-bab2-589eff53e234)

As per the following table:
* pins 1 & 3 are used to connect to 'downstream' devices in the chain, such as other inverters, whilst;
* pins 2 & 4 are used to connect to an 'upstream' device in the RS485 chain, such as a Huawei SmartLogger or Elfin EW/EE-11.

![image](https://github.com/wlcrs/huawei_solar/assets/108674933/8f7e8b71-68c6-40eb-af28-a0d11e5846a3)

This is illustrated in the following Huawei Smart Dongle wiring diagram, if an Elfin EW-11 type device was to be used instead of the USB Dongle, this would be connected to pins 2 & 4 of the 'Master Inverter' in the diagram.

![259302497-9fdf72c9-722c-40b0-9acd-f80a97855651](https://github.com/wlcrs/huawei_solar/assets/108674933/7d8d4821-1e15-4d7d-b626-1f2dd4e3ac3a)


##  Serial Port Configuration on the Inverter

Use the 'Device Commissioning' function of the FusionSolar app to login on your inverter (default password for the `installer` account is either `00000a`, `000000a`, or `0000000a`). Go to *Settings → Communication configuration → RS485_1* and make sure that the parameters are set as follows:

* Baud rate: `9600`
* Protocol type: `MODBUS`
* Com address: `1`
* RS485 Bus Frame capture: `1`


#### Testing the serial connection

If you are experiencing trouble with setting up the integration, you can test your serial connection by plugging the USB adapter in your laptop and using some software like [QModbus](https://sourceforge.net/projects/qmodmaster/) to verify that you can read some registers.

Some combinations to try: 
- register 30000, length 15
- register 40000, length 2
- register 43006, length 1

![image](https://user-images.githubusercontent.com/2150060/181775662-52a922be-ab49-4b92-b6b4-abe1ab911c60.png)

## Serial connection to a Modbus RTU-to-TCP bridge

If your inverter is too far away from your Home Assistant server, you can opt for a Modbus RTU-to-TCP bridge to convert the *Modbus RTU* signal on the RS485A1 and RS485B1 pins of your inverter to a *Modbus TCP* signal which can be sent over your home network. Some options:
- Via WiFi: the Elfin-EW11 (available via [AliExpress](https://s.click.aliexpress.com/e/_c37yS4hv) and [Amazon.de](https://www.amazon.de/Serielles-Ger%C3%A4teserver-RJ45-Schnittstelle-drahtloses-Kommunikationsmodul/dp/B08Q5H8DFY?linkCode=ll1&tag=asho0f-21&linkId=c0ea0b2f9442ff84d41ecc6dc963735d))
- Via Ethernet: the Elfin-EE11 (available via [AliExpress](https://s.click.aliexpress.com/e/_Dd3NZUV) and [Amazon.de](https://www.amazon.de/HF7121-Serial-Kommunikationsmodul-Ethernet-Kurznachricht/dp/B08BHQJ8WG?pd_rd_w=Gpqj2&content-id=amzn1.sym.6023e427-25bb-42e7-aaa9-a6e0a8bdcb7b&pf_rd_p=6023e427-25bb-42e7-aaa9-a6e0a8bdcb7b&pf_rd_r=2Y48NZC9GZM620BGGQQ9&pd_rd_wg=yD8CW&pd_rd_r=598cc224-5794-4b33-8015-ef564e6cd6d5&pd_rd_i=B08BHQJ8WG&psc=1&linkCode=ll1&tag=asho0f-21&linkId=fe45999f4ed5cd9aa6dfd2d858f3c81d&language=de_DE&ref_=as_li_ss_tl))
- Via Ethernet on DIN-rail: the Protoss-PE11 (available via [AliExpress](https://s.click.aliexpress.com/e/_DD0yTJx) and [Amazon.de](https://www.amazon.de/RS485-zu-Ethernet-Seriell-Server-Router-zur-Schienenmontage-100-240VAC-PE11-H/dp/B09JC8G1P6?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3LZ9XM59ZN22Q&keywords=protoss-pe11&qid=1680078876&sprefix=protoss-pe11%2Caps%2C78&sr=8-1&linkCode=ll1&tag=asho0f-21&linkId=b81c5bf233491e79a70d29bc07cc769e&language=de_DE&ref_=as_li_ss_tl))
- Via 2.4Ghz WiFi on DIN-rail: the Protoss-PW11 (available via [AliExpress](https://s.click.aliexpress.com/e/_DD0yTJx) and [Amazon.de](https://www.amazon.de/PW11-H-Ethernet-WebSocket-Protocol-SmartLink/dp/B095X1WKYT?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1RV8DOOSR2RRH&keywords=pw11&qid=1680079286&sprefix=pw11%2Caps%2C80&sr=8-4&linkCode=ll1&tag=asho0f-21&linkId=5109718e83d9a8b3cfa45fdb367cb229&language=de_DE&ref_=as_li_ss_tl))
- Via 2.4Ghz and 5Ghz WiFi on DIN-rail: the Protos-PW31B (available via [AliExpress](https://s.click.aliexpress.com/e/_DD0yTJx))

### Hardware installation

The instructions in these section are specific for the Elfin EW11 and the PIN 1 & 2 refer to those on the SUN2000L-(2KTL-6KTL)-L1 inverters, PIN 2 & 4 should be used for SUN2000L-(3KTL-10KTL)-M1 inverters. Refer to the manual of the Protoss devices for analog instructions.

The EW11 green connector has four screw terminals:

* A/B for RS485 communication (the two side inputs of the connector)
* +/- for power input (DC, the two central inputs of the connector)

Wire the `A`/`B` screw terminals to the RS485A1/RS485B1 terminals of your inverter.

For the power, you can leverage the USB-port on the inverter which is normally reserved for the optional SDongle. Take a spare USB-cable that you have lying around and cut it. Remove the shield protection (aluminium foil + braided copper wires + plastic film) over a length of 2-3 cm to reveal 4 wires: red, black, green and white. The black wire is the ground, the red wire is the +5V. Connect these to respectively the `-` (minus) and `+` (plus) screw terminals of the EW11. The green and white are for USB communication, which you do not need: you can cut these away, but make sure that no stray ends can contact each other (for example by not cutting them at the same position, but a few millimeters apart). To improve reliability and stability, it is advised to use solder/crimped terminal/thermoretractable protection on the cable ends that you feed into the screw terminals.

![EW11 Screw Terminals closeup](https://user-images.githubusercontent.com/2150060/184899107-0e71c6ab-6712-482a-b10f-0f7fda7295c5.jpeg)

Unscrew the dongle protection on the inverter, plug the USB A and this is it for the “wiring” side. The EW11A should boot (takes a few seconds) and advert an “EW11-xxxx” hotspot.

![USB Connection into the SDongle USB port](https://user-images.githubusercontent.com/2150060/184899495-48525060-3e11-4b4c-a0f6-619248a122dd.jpeg)

Affix the EW11 dongle somewhere to create a nice end result:

![Device Placement](https://user-images.githubusercontent.com/2150060/184902815-525e00a9-7764-48a8-839f-785c5ac66a86.jpeg)

### Elfin/Protoss software configuration

For WiFi devices: Connect to the hotspot with the device of your choice and go to [http://10.10.100.254](http://10.10.100.254/) on a web browser. 
For Ethernet devices: retrieve the IP address assigned to your device from your router.

Login and password are both `admin`.

Go to the *Serial port settings* and change the baud rate to 9600<sup>[†](#baudrate)</sup> (leave the rest unchanged: 8 bits, 1 stop bit, no parity). Change the protocol to `Modbus`. Press Submit.

Go to the *Communication settings* and check that you are using a `Tcp server` Protocol with a `Uart` Route (at the bottom). Submit.

Go to the *System settings*, change the password to a password of your choice. On the same page, for WiFi-devices: change the WiFi mode to STA, type the SSID of your WiFi router in *STA SSID* and the WiFi password as the *STA KEY*. For Ehternet-devices: set a fixed IP for your device in the *WAN settings*. Under *Network Information* you can switch of the DHCP to set a fixed IP-address to the device. Optionally change the WAN DNS to 1.1.1.1 to stop the device from using it's Chinese default DNS server (1.1.1.1 is CloudFlare DNS, 8.8.8.8 if you prefer Google). Press Submit.

Go to *Others* to reboot (reset) the device, so that it connects to your home WiFi. If you didn't set the IP-address to something static, you'll need to retrieve the IP-address assigned to the device from your network router. The device announces itself very clearly as “EW11” from “Shanghai High-Flying Electronics Technology Ltd”.

### Configuration of the Home Assistant Integration.

When installing the integration:
- Select *Network*
- Give the IP address you set (or found) above. The default port for the device is 8899, use 1 for the Slave ID (note: this is only true if one inverter is present and the ID hasn't been changed.  For me I had to use 6,2,3 as that is my IDs -- see the "connecting to daisy chained" document in the wiki for details).

This method allows you to use "Elevated Permissions" without needing to login.


## Network connection

Depending on your inverter model, the presence of a dongle or an EMMA-02 and the firmware version, there are one or more possible ways via which your Huawei Solar installation can be accessed over Modbus-TCP:

A. [Via the IP to which the SUN2000 inverter is connected to your home network](#via-the-ip-with-which-the-inverter-is-directly-connected-to-your-home-network)

B. [Via an EMMA](#via-the-ip-of-your-emma)

C. [Via an SDongle](#via-the-ip-of-your-sdongle) 

D. [Via the SUN2000 built-in AP](#connect-to-the-inverter-ap-sun2000-serial_no-wifi)

### Via the IP with which the inverter is directly connected to your home network

With firmware versions released in Q4 of 2022 for the SUN2000L it is once again possible to connect to the inverter on the IP with which your inverter is connected to your home network. This feature is seemingly not available for the SUN2000MA. This feature is working on the new SUN2000MAP.

You need to enable "Local O&M" in "Settings" -> "Router connection settings" in the "Device Commissioning" part of the FusionSolar App. This needs to be done using an Installer account. (Note that this toggle is somewhat buggy, and possibly needs multiple tries to effectively enable it. Make sure to use the latest version of the app). This will open port 6607 (for firmware versions starting from December 2021) or port 502. 

[Detailed 'Modbus TCP Guide'](https://forum.huawei.com/enterprise/en/modbus-tcp-guide/thread/667250677153415168-667213868771979264)

> [!TIP]
> Please make sure to assign your inverter a static IP in your router, as otherwise you will need to re-configure the integration every time the IP dynamically allocated IP-address changes. 


> [!TIP]
> In case it can't connect, feel free to try `0` and `1` instead of `AUTO` for the slave IDs.


### Via the IP of your EMMA

Activate Modbus TCP in the settings of your EMMA device. Make sure to turn TLS-encryption OFF and set the Client-IP either to the wildcard value '0.0.0.0' (=allow incoming connections from any source IP) or to the IP of your Home Assistant-device.

![emma-modbus](https://github.com/user-attachments/assets/2ada0f40-3bee-4c8e-83cf-22b05151dd4e)

Enabling this will open port 502 on your EMMA device for incoming Modbus TCP connections.

> [!NOTE]
> When the EMMA is [unable to ping the default gateway](https://github.com/wlcrs/huawei_solar/discussions/1035#discussioncomment-14338862) or connect to the Huawei FusionSolar cloud (for example due to a service or network outage), it will periodically restart in an attempt to restore connectivity. This will also interrupt the connection to this integration.

### Via the IP of your SDongle 

> [!IMPORTANT]
> Connections via a Huawei Dongle are noticeably more unreliable than other options. We therefore recommend AGAINST this option if possible.

Activate Unrestricted Modbus TCP mode in the settings for Dongle communication in the Inverter (cfr. manual for [SDongleA-05](https://github.com/wlcrs/huawei_solar/files/9150658/sdonglea-05-modbus-tcp-guide.pdf)<sup>[‡](#modbus-enable)</sup> or [SDongle FE](https://github.com/wlcrs/huawei_solar/files/9150681/sdongle-fe-modbus-tcp-guide.pdf)

> [!NOTE]
> When the dongle is [unable to ping the default gateway](https://github.com/wlcrs/huawei_solar/discussions/1035#discussioncomment-14338862) or connect to the Huawei FusionSolar cloud (for example due to a service or network outage), it will periodically restart in an attempt to restore connectivity. This will also interrupt the connection to this integration.


![connecting with a dongle](https://user-images.githubusercontent.com/2150060/186599647-0fccf22c-30d3-4510-a83c-b93ebeb65e3e.png)

### Connect to the inverter AP (`SUN2000-<serial_no>` wifi)

On 192.168.200.1 port 6607 (for firmware versions starting from December 2021) or port 502 (for older firmware versions). This is the way the "Device Commissioning" part of the FusionSolar app connects to the inverter and is the most reliable.

![connecting without a dongle](https://user-images.githubusercontent.com/2150060/158995073-f50ce980-71d4-4c70-996d-1a7d82729442.png)


### Getting connectivity between HA on your home network and the inverter AP

To get connectivity between your Home Assistant server on your home network and the `192.168.200.1` IP exposed via the `SUN2000-<serial_no>` wifi you need to setup a wireless network bridge to the inverter AP. This requires sufficient network knowledge with regards to routing, firewalling, etc!

#### Using a WiFi USB stick on your HA server

The most straightforward approach is to use an USB WiFi stick, or use the built-in WiFi or your Home Assistant server (for instance: the WiFi functionality of your Raspberry Pi 4). This must be a dedicated WiFi device: it is not possible to connect the same WiFi interface to both your home network and the invertwer WiFi at the same time (*).

You can configure this device in Hass.io via `Configuration` -> `Add-ons, Backups & Supervisor` -> `System` -> `Change` (next to IP address) -> `WLAN<x>`.

Before you scan for Access Points and establish a connection to your inverter's built-in WiFi, make sure that you enabled DHCP in the IPv4 section or else the inverter cannot assign an IP-address to your HA server.

![image](https://user-images.githubusercontent.com/2150060/160776959-a0c8d839-e9e9-4c8f-9dd4-9ea491b3f69b.png)

(*) Some WiFi dongles might support multiple connections by separating it into multiple VLAN's. This is considered an advanced use-case, and is not covered in this README.

#### Using a dedicated WLAN Bridge

This approach is recommended when your Home Assistant server is positioned too far from the inverter to connect to it's WiFi. It requires a good understanding of IP routing and suitable hardware.

Some devices marketed as WLAN Repeaters can also be configured in 'client mode', which creates a bridge between your home netwerk and inverter WiFi.

For example: [TP-link TL-WR802N: Configure the Router in Client Mode](https://www.tp-link.com/us/user-guides/tl-wr802n_v4/chapter-8-configure-the-router-in-client-mode#ug-sub-title-6) (available on [Amazon.de](https://amzn.to/3XJmxEU))

After setting up your WLAN device in 'client mode', you need to either add a DNAT firewall rule on the WLAN bridge to direct all incoming traffic on port 6607 to the inverter IP (192.168.200.1) on port 6607, or add a static route on your home network router to `192.168.200.0/24` via that WLAN bridge. Otherwise the devices in your network won't know how to reach the inverter subnet.

**Note:** Not every home router allows you to add static routes. For example: the router provided by your ISP might not expose this advanced feature. Use the DNAT approach in this case.

#### Using OpenWRT

Below you can find the relevant parts of some config files that create a bridge between your home network and the inverter AP. The latter is put into a separate `sun` firewall zone. We add a DNAT firewall rule that forwards all incoming traffic on the WLAN bridge to the Modbus TCP-port on the inverter.

This config can be achieved through the LUCI Web-GUI, but is spread across multiple pages and tabs.

`/etc/config/network`:

```
config interface 'wlan'
        option proto 'dhcp'
        option defaultroute '0'
```

Note that failing to set 'defaultroute' to 0 will result in loss of internet connectivity as the OpenWRT router will try to route all internet traffic over the inverter instead of your ISP! Additionally you may need to set manually the metric of your interfaces, since "option defaultroute '0'" does not prevent the 'wlan' interface to create a link-scope route that may be used if its metric is low enough.

`/etc/config/wireless`:

```
config wifi-iface 'wifinet0'
        option key 'Changeme'
        option ssid 'SUN2000-HV0123456789'
        option device 'radio0'
        option mode 'sta'
        option bssid '94:25:33:12:34:56'
        option encryption 'psk2'
        option network 'wlan'
```

`/etc/config/firewall`:

```
config zone
        option input 'ACCEPT'
        option name 'sun'
        option output 'ACCEPT'
        option forward 'ACCEPT'
        option masq '1'
        option network 'wlan'

config redirect
        option name 'SUN2000'
        option target 'DNAT'
        option src 'lan'
        option src_dport '6607'
        option dest 'sun'
        option dest_ip '192.168.200.1'
        option dest_port '6607'
        list proto 'tcp'

```

#### Using DD-WRT

The following guide explains how you can setup a network bridge and iptables-rules in DD-WRT: [How to connect to SUN2000 from DD-WRT](https://skyboo.net/2021/07/how-to-connect-to-sun2000-from-dd-wrt/)

### Verifying connectivity

Before continuing with the setup of the integration, you should test whether you can ping the inverter on `192.168.200.1`. You can use one of the SSH/Terminal add-ons of HA, or use a terminal in the VSCode add-on.

A successful test looks like this:

![image](https://user-images.githubusercontent.com/2150060/160777884-3c5171e2-7818-4870-b9de-240c20da9216.png)

## Troubleshooting sporadic Dongle-disconnects

If you are connecting to the inverter via the Dongle connected to your home network (option B) and have the problem of sporadic but somewhat regular disconnects of about 30 minutes: the solution is to completely restarting the inverter by first turning off DC power and then AC power.

## Footnotes

<a name="baudrate">†</a>: It is possible to use a different baud-rate, but this needs to be set both via the FusionSolar Device Commissioning settings and in the Elfin EW11 settings.

<a name="modbus-enable">‡</a>: When the setting in step 8 is not available, your installer needs to login onto FusionSolar Web and enable this in the settings ([screenshot of how to do this](https://user-images.githubusercontent.com/2150060/185344112-0ce90bae-46ca-49a3-a589-0d671e264961.jpg))