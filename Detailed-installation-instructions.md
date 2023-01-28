# Prerequisites

The Huawei SUN2000 inverters need to be set up correctly to connect to this home assistant (HA) integration. It supports two connection modes:
- direct serial connection to the RS485A1 and RS485B1 pins of the COM port
- network connection

Detailed information can be found on the ['Connecting to the inverter' Wiki-page](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter)

# Installation

There are two methods available to install this integration into HA:
 1. Using the addon _Home Assistant Community Store_ (HACS)
 2. Manual installation

Using HACS has the advantage that it can automatically update this integration in the future, while this needs to also be done manually for the second method.

On the other hand, manual installation is a bit faster and easier and does not require additional dependencies.

## Using Home Assistant Community Store
1. Install the _Home Assistant Community Store_ (HACS). Detailed instructions can be found on the [HACS website](https://hacs.xyz):
    * [Video instructions](https://www.youtube.com/watch?v=QPXxMSV3BUY)
    * [Written instructions](https://hacs.xyz/docs/setup/prerequisites)
1. Restart HA
1. Select HACS on the left side
1. Select "Integrations"
1. Click the button `+ EXPLORE & DOWNLOAD REPOSITORIES` in the bottom right corner
1. Search for `Huawei Solar`
1. Click download

## Manual installation
For this, you need to place the contents of this repository in the `custom_components/huawei_solar` folder.

To achieve this, first get an SSH connection to the server and go to the right location. Depending on you installation method, that can be achieved in different ways. Click on your case below for instructions:

<details><summary>OS/Supervised</summary>

1. Make sure you have a SSH add-on
   * Go to the [Add-on store](https://my.home-assistant.io/redirect/supervisor_store/)
   * Install one of the SSH add-ons (you need to enable advanced mode in your user profile to see them)
   * Configure the SSH add-on you chose by following the documentation for it
   * Start the SSH add-on
1. Connect to the SSH add-on
</details>
<details><summary>Container option 1</summary>

1. Open a terminal
1. Change directory to your Home Assistant configuration directory
</details>
<details><summary>Container option 2</summary>

1. Open a terminal
1. Go inside the container with `docker exec -it homeassistant bash`

</details>
<details><summary>Core</summary>

1. Open a terminal
1. Change to the user that is running Home Assistant

</details>

Once you connected to the right SSH, run the following lines:
```bash
cd custom_components
wget -qO- https://github.com/wlcrs/huawei_solar/archive/refs/heads/main.zip
unzip main.zip
rm main.zip
```
<details><summary>Click here if `CTRL+V` is not working for you</summary>

  - Try `CTRL+SHIFT+V` instead
  - Try `SHIFT+INS(insert)` instead
  - Try `Right-click` instead
</details>

# Add integration and inverter Setup
Now you have installed the integration. You can now set it up for your Huawei inverter(s). For that, refer to the [README](https://github.com/wlcrs/huawei_solar/blob/main/README.md), starting from step 2.