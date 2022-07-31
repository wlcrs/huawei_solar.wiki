## Overview

This integration supports two connection modes to SUN2000 inverters:
- [direct serial connection to the RS485A1 and RS485B1 pins of the COM port (**Recommended**)](#serial-connection)
- [network connection](#network-connection)

## Serial connection

To use the direct serial connection, you need an "USB to RS485 converter". These can be obtained relatively inexpensively, for example on [AliExpress](https://s.click.aliexpress.com/e/_DddQ7Ib) or [Amazon.de](https://amzn.to/3yJ9pCu).

![usb-to-rs485](https://user-images.githubusercontent.com/2150060/179545465-9536045a-7fd8-4d2e-8678-ecd24f9eeb7c.jpg)

Connect the RS485A1 and RS485B1 pins from the COM-port of your inverter via a twisted pair cable to the two screw terminals of the USB-adapter. A possible cable is a CAT5e cable where you use a pair of wires that is twisted together (for example blue and blue/white).

In the case of SUN2000L-(2KTL-6KTL)-L1 inverters, these are pins 1 and 2 of the COM-port:

![sun2000l-com-port](https://user-images.githubusercontent.com/2150060/179545746-b598d637-ca14-4f7d-a4b7-297a897787e4.png)

Consult the manual of your inverter to verify where these pins are located.

Your Power meter and battery - if present - are normally connected to the RS485A2 and RS485B2 pins of the COM-port:

![Real World View](https://user-images.githubusercontent.com/2150060/179707431-99ceb077-7e92-41ac-8179-2d337c288bcd.png)

Use the 'Device Commissioning' function of the FusionSolar app to login on your inverter (default password for the `installer` account is `00000a`). Go to *Settings → Communication configuration → RS485_1* and make sure that the parameters are set as follows:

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

## Network connection

Depending on your inverter model, the presence of a dongle and the firmware version, there are one or more possible ways on which the Modbus-TCP port can be exposed by your inverter.

* **Preferred option**: Connect to the inverter AP (`SUN2000-<serial_no>` wifi). On 192.168.200.1 port 502 (for older firmware versions) or port 6607 (for firmware versions starting from December 2021). This is the way the "Device Commisioning" part of the FusionSolar app connects to the inverter and is the most reliable.

* **Deprecated option (does not work anymore in firmware versions starting from December 2021)**: Port 502 of the IP with which your inverter and/or dongle is connected to your home network. In the example diagrams below, this would be either port 192.168.1.195 or 192.168.1.196

  Important notes:

  - Activate Unrestricted Modbus TCP mode in the settings for Dongle communication in the Inverter (cfr. manual for [SDongleA-05](https://github.com/wlcrs/huawei_solar/files/9150658/sdonglea-05-modbus-tcp-guide.pdf) or [SDongle FE](https://github.com/wlcrs/huawei_solar/files/9150681/sdongle-fe-modbus-tcp-guide.pdf)
);
  - Huawei has disabled this port completely in recent firmware versions when you are not using a dongle (eg. 192.168.1.195 in the example *without dongle* below will not work anymore)

**With Dongle**

![image](https://user-images.githubusercontent.com/2150060/158995032-9ea75408-380e-482e-88e0-2c632d7539bb.png)

**Without Dongle**

![image](https://user-images.githubusercontent.com/2150060/158995073-f50ce980-71d4-4c70-996d-1a7d82729442.png)


### Getting connectivity between HA on your home network and the inverter AP

To get connectivity between your Home Assistant server on your home network and the `192.168.200.1` you need to setup a wireless network bridge to the inverter AP. This requires sufficient network knowledge with regards to routing, firewalling, etc!

#### Using a WiFi USB stick on your HA server

The most straightforward approach is to use an USB WiFi stick, or use the built-in WiFi or your Home Assistant server (for instance: the WiFi functionality of your Raspberry Pi 4). This must be a dedicated WiFi device: it is not possible to connect the same WiFi interface to both your home network and the invertwer WiFi at the same time (*).

You can configure this device in Hass.io via `Configuration` -> `Add-ons, Backups & Supervisor` -> `System` -> `Change` (next to IP address) -> `WLAN<x>`.

Before you scan for Access Points and establish a connection to your inverter's built-in WiFi, make sure that you enabled DHCP in the IPv4 section or else the inverter cannot assign an IP-address to your HA server.

![image](https://user-images.githubusercontent.com/2150060/160776959-a0c8d839-e9e9-4c8f-9dd4-9ea491b3f69b.png)

(*) Some WiFi dongles might support multiple connections by separating it into multiple VLAN's. This is considered an advanced use-case, and is not covered in this README.

#### Using a dedicated WLAN Bridge

This approach is recommended when your Home Assistant server is positioned too far from the inverter to connect to it's WiFi. It requires a good understanding of IP routing and suitable hardware.

Some devices marketed as WLAN Repeaters can also be configured in 'client mode', which creates a bridge between your home netwerk and inverter WiFi.

For example: [TP-link TL-WR802N: Configure the Router in Client Mode](https://www.tp-link.com/us/user-guides/tl-wr802n_v4/chapter-8-configure-the-router-in-client-mode#ug-sub-title-6)

After setting up your WLAN device in 'client mode', you need to add a static route on your home network router to `192.168.200.0/24` via that WLAN bridge. Otherwise the devices in your network won't know how to reach the inverter subnet.

**Note:** Not every home router allows you to add static routes. For example: the router provided by your ISP might not expose this advanced feature. You'll need to re-evalute your network setup in that case.

#### Using OpenWRT

Below you can find the relevant parts of some config files that create a bridge between your home network and the inverter AP. The latter is put into a separate `sun` firewall zone, and all traffic between `lan` and `sun` is allowed for the moment. You're welcome to contribute a more strict set of firewall rules to this guide.

This config can be achieved through the LUCI Web-GUI, but is spread across multiple pages and tabs.

`/etc/config/network`:

```
config interface 'wlan'
        option proto 'dhcp'
        option defaultroute '0'
```

Note that failing to set 'defaultroute' to 0 will result in loss of internet connectivity as the OpenWRT router will try to route all internet traffic over the inverter instead of your ISP!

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

config forwarding
        option dest 'sun'
        option src 'lan'

config forwarding
        option dest 'lan'
        option src 'sun'
```


**Note:** this guide assumes that you are using the OpenWRT-device as your home network router. If this is not the case, you'll need to add an extra route to the `192.168.200.0/24` subnet in your router. This may not be possible if you are using a locked-down device provided by your ISP. Alternatively, you can add some iptables-rules to work around this (please add these to this wiki-guide if you choose to use this solution!)


#### Using DD-WRT

The following guide explains how you can setup a network bridge and iptables-rules in DD-WRT: [How to connect to SUN2000 from DD-WRT](https://skyboo.net/2021/07/how-to-connect-to-sun2000-from-dd-wrt/)

### Verifying connectivity

Before continuing with the setup of the integration, you should test whether you can ping the inverter on `192.168.200.1`. You can use one of the SSH/Terminal add-ons of HA, or use a terminal in the VSCode add-on.

A successful test looks like this:

![image](https://user-images.githubusercontent.com/2150060/160777884-3c5171e2-7818-4870-b9de-240c20da9216.png)

