# Huawei FusionSolar alternative dashboard proposals

Under construction and to be verified ...

* Dashboards Ideas/Proposals only.
* Alpha version at this stage. Especially the persistant template sensors should be validated by the community.
* No support by "Huawei Solar" integration.
* Not for HA beginners ...

Already opened Discussion: [Wiki > Dashboard #355](https://github.com/wlcrs/huawei_solar/discussions/355)

# Level One

![image](https://user-images.githubusercontent.com/3251642/235343983-80434967-0f28-413a-9647-3362a853a454.png)

To be constructed by your own based on `Level Two - Row 2`.

# Level Two

![image](https://user-images.githubusercontent.com/3251642/235351541-3fe96a4b-1b24-4a92-8f77-63b6b9632f5f.png)

|Dashboard|Row|Cards             |Integration        |Custom Sensors                       |Cards                              |
|---------|---|------------------|-------------------|-------------------------------------|-----------------------------------|
|Level Two|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Weather (Hourly)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-hourly-weather-card.yaml)|Weather integration|TBD by your own                      |[custom:hourly-weather](#c6)       |
|Level Two|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Power Flows (Now)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-power-flow-card.yaml)<br>[Solar Power](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-power-gauge-card.yaml)<br>[Battery Capacity](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-battery-capacity-gauge-card.yaml)<br>[Battery Status](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-battery-status-card.yaml)<br>[Self Sufficiency](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-self-sufficiency-gauge-card.yaml)<br>[Inverter Temp.](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-temp-gauge-card.yaml)<br>[Misc. Status](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-misc-status-card.yaml)<br>[Energy Flows (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-energy-flow-card.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Battery Status](#S2)<br>[Battery Corrections](#S3)<br>[Power Flows](#S5)<br>[Energy Flows](#S6)|[custom:power-flow-card-plus](#c7)<br>[custom:energy-flow-card-plus](#c8)<br>[gauge](#c9)<br>[custom:vertical-stack-in-card](#c5)<br>[custom:mushroom-template-card](#c11)|
|Level Two|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Solar Forecast](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-forecast-chart-large-width.yaml)|[Solcast Solar](https://github.com/oziee/ha-solcast-solar)|[Power Flows](#S5)<br>[Remaining Solar Forecast](#S7)|[custom:apexcharts-card](#c10)|
|Level Two|[3](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Solar Yield - Self Use](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-self-use_radial_chart.yaml)<br>[Solar Yield - Self Sufficiency](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-self-sufficiency_radial_chart.yaml)<br>[Solar Yield - Usage (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-usage-today_donut_chart.yaml)<br>[House - Consumption (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-house-consumption-today_donut_chart.yaml)<br>[Inverter - Input/Output (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-input-output-today_donut_chart.yaml)<br>[Inverter - Loss (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-loss-today_donut_chart.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Energy Flows](#S6)<br>[Battery Corrections](#S3)|[custom:apexcharts-card](#c10)|

# Level Three

![image](https://user-images.githubusercontent.com/3251642/235344073-e843e209-4062-40bc-9829-44807bbb017c.png)

|Dashboard  |Column               |Integration |Custom Sensors                       |Cards                    |Background Image|Image Size|
|-----------|---------------------|------------|-------------------------------------|-------------------------|----------------|----------|
|Level Three|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/422-pv-col-1.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)<br>[custom:bar-card](#c13)|[sun2000-luna2000.png](https://github.com/heinemannj/home-assistant-config/blob/master/www/images/huawei-solar/sun2000-luna2000.png)|`800 x 628 px`|
|Level Three|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/422-pv-col-2.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[custom:apexcharts-card](#c10)||

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar` and ensure that the image size will not change.

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/ada735bd-be95-4cb6-b3a7-2c0c14f2f49b)

# Level Four

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/bcb981cb-a835-4781-9823-d4debc71357b)

|Dashboard |Column               |Integration |Custom Sensors                       |Cards                    |Background Image|Image Size|
|----------|---------------------|------------|-------------------------------------|-------------------------|----------------|----------|
|Level Four|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/423-pv-col-1.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)|[sun2000-luna2000-power-energy-flows.png](https://github.com/heinemannj/home-assistant-config/blob/master/www/images/huawei-solar/sun2000-luna2000-power-energy-flows.png)|`953 x 508 px`|
|Level Four|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/423-pv.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[custom:power-flow-card-plus](#c7)<br>[custom:energy-flow-card-plus](#c8)||

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar` and ensure that the image size will not change.

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/dd4f6e5a-c29e-4c1d-9d86-381c06865553)

# Requirements

## Huawei Solar integration Sensors

* **All Sensors shiped by** `Huawei Solar` Integration, **including the Diagnostic and the less popular** sensors which are disabled by default.
  - The less popular **to be enabled after installation** by going to the settings page of the relevant device, clicking on +XX entities not shown, clicking in the relevant sensor and then clicking Enable in the settings window.

* **All advandced Configuration sensors** by using the elevate permissions feature.
  - **To be activated during Integration installation**.
  - The advanced Configuration sensors are **extremely useful especially for battery management/control**.

![image](https://user-images.githubusercontent.com/3251642/235415608-761582c4-4d2f-4eeb-b6c8-52aaba3c2e1d.png)

### Overview

|Inverter|Power Meter|Battery|
|--------|-----------|-------|
|![image](https://github.com/wlcrs/huawei_solar/blob/main/images/inverter_sensors.png)|![image](https://github.com/wlcrs/huawei_solar/blob/main/images/power_meter_sensors.png)|![image](https://github.com/wlcrs/huawei_solar/blob/main/images/battery_sensors.png)|
|![image](https://user-images.githubusercontent.com/3251642/235419233-205d30bc-4b92-4e20-ba91-3219e466462e.png)|![image](https://user-images.githubusercontent.com/3251642/235419672-1d854d42-edc5-4e50-bff9-f57dfbc009d6.png)|![image](https://user-images.githubusercontent.com/3251642/235419814-d61153e8-dfe6-4476-9b46-7931ade03e9e.png)|
|![image](https://user-images.githubusercontent.com/3251642/235419395-89367a7f-b398-47b4-bbc2-e186ec972735.png)||![image](https://github.com/wlcrs/huawei_solar/blob/main/images/battery_configuration.png)|

## Custom Sensors

`Huawei Solar` integration only exposes the information and functions made available by Huawei Solar inverters firmware, directly via one of its Modbus interfaces in Home Assistant.

But under specific conditions Inverter, Battery and Power Meter figures do not fit together and/or are incomplete.

A couple of adaptations are required to archieve an reliable reporting and monitoring:

|Integration |Custom sensors                      |Subfolder|Package name                                                        |Description|
|------------|------------------------------------|---------|--------------------------------------------------------------------|-----------|
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s1">Solar Yield</a>        |packages |[huawei-solar-yield-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-yield-package.yaml)|[Yield of solar panels](https://github.com/wlcrs/huawei_solar/wiki/Daily-Solar-Yield) and required corrections for efficiency losses or overproduction by the inverter.|
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s2">Battery Status</a>     |packages |[huawei-solar-battery-card-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-battery-card-package.yaml)||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s3">Battery Corrections</a>|packages |[huawei-solar-battery-correction-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-battery-correction-package.yaml)||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s4">Diagnostics</a>        |packages |[huawei-solar-diagnostic-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-diagnostic-package.yaml)||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s5">Power Flows</a>        |packages |[huawei-solar-power-flow-card-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-power-flow-card-package.yaml)||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s6">Energy Flows</a>       |packages |[huawei-solar-energy-flow-card-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/huawei-solar-energy-flow-card-package.yaml)||
|[Solcast Solar](https://github.com/oziee/ha-solcast-solar)|<a name="s7">Remaining Solar Forecast</a>|packages |[solcast-solar-package.yaml](https://github.com/heinemannj/home-assistant-config/blob/master/packages/solcast-solar-package.yaml)|Improvements to archive the most accurate [remaining solar forecast actually (this minute)](https://community.home-assistant.io/t/solcast-global-solar-power-forecast-integration/334681/173)|

Include above [package](https://www.home-assistant.io/docs/configuration/packages/) files into [configuration.yaml](https://www.home-assistant.io/docs/configuration/):

    homeassistant:
      packages:
        huawei_solar_yield: !include packages/huawei-solar-yield-package.yaml
        huawei_solar_battery_card: !include packages/huawei-solar-battery-card-package.yaml
        huawei_solar_battery_correction: !include packages/huawei-solar-battery-correction-package.yaml
        huawei_solar_diagnostic: !include packages/huawei-solar-diagnostic-package.yaml
        huawei_solar_power_flow_card: !include packages/huawei-solar-power-flow-card-package.yaml
        huawei_solar_energy_flow_card: !include packages/huawei-solar-energy-flow-card-package.yaml
        solcast_solar: !include packages/solcast-solar-package.yaml

### Overview

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/227ac480-57c8-4ce5-8438-0b672f43bffa)

### Calculations

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/7ac177e4-62fa-45fc-9a23-159111a4e567)

## Lovelace Cards 

`Custom Cards` to be installed via `HACS` as recommended by the card developer.

* No support by "Huawei Solar" integration.

|Name|Installation|Description|
|----|------------|-----------|
|<a name="c1">[custom:card-mod 3](https://github.com/thomasloven/lovelace-card-mod)</a>|HACS|Allows you to apply CSS styles to various elements of the Home Assistant frontend.|
|<a name="c2">[custom:layout-card](https://github.com/thomasloven/lovelace-layout-card)</a>|HACS|Get more control over the placement of lovelace cards.
|<a name="c3">[vertical-stack](https://www.home-assistant.io/dashboards/vertical-stack/)</a>|N/A|Group multiple cards so they always sit in the same column.
|<a name="c4">[horizontal-stack](https://www.home-assistant.io/dashboards/horizontal-stack/)</a>|N/A|Group multiple cards, so they always sit in the same line.
|<a name="c5">[custom:vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card)</a>|HACS|Group multiple cards into a single sleek card.
|<a name="c6">[custom:hourly-weather](https://github.com/decompil3d/lovelace-hourly-weather)</a>|HACS|Hourly weather card for Home Assistant.
|<a name="c7">[custom:power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus)</a>|HACS|Display current `power`, gas, and water usage in a display that matches the official Energy Distribution card.
|<a name="c8">[custom:energy-flow-card-plus](https://github.com/flixlix/energy-flow-card-plus)</a>|HACS|Display current `energy`, gas, and water usage in a display that matches the official Energy Distribution card. 
|<a name="c9">[gauge](https://www.home-assistant.io/dashboards/gauge/)</a>|N/A|The Gauge card is a basic card that allows visually seeing sensor data.
|<a name="c10">[custom:apexcharts-card](https://github.com/RomRider/apexcharts-card)</a>|HACS|A higly customizable graph card.
|<a name="c11">[custom:mushroom](https://github.com/piitaya/lovelace-mushroom)</a>|HACS|Mushroom is a collection of cards for Home Assistant Dashboard UI.
|<a name="c12">[picture-elements](https://www.home-assistant.io/dashboards/picture-elements/)</a>|N/A|Position icons or text and even services on an image based on coordinates.
|<a name="c13">[custom:bar-card](https://github.com/custom-cards/bar-card)</a>|HACS|Customizable Animated Bar card.

Potentially a couple of Custom Cards are missing in above listing.
Please crosscheck and report in [Dashboard Discussion](https://github.com/wlcrs/huawei_solar/discussions/355).

## Colors for Entities within Dashboard Cards ##########

    Solar Forecast        :  Grey

    Batterie              : '#f06292'
    Batterie Capacity     : '#f06292'

    Battery-In            : '#f06292'
    Battery-Out           : '#4db6ac'

    Solar                 : '#ff9800'

    Inverter Active Power : Yellow

    Grid                  : '#488fc2'
    Grid In               : '#488fc2'
    Grid Out              : '#a280db'

    House / Load          :  MediumAquaMarine
    Non Fossil            : '#0f9d58'
    Individual One        : '#d0cc5b'
    Individual Two        : '#964cb5'

## Dashboard Cards

It is mandatory to create each Dashboard page by using the view type `Grid (layout-card)`.

![image](https://user-images.githubusercontent.com/3251642/235348111-7b9a6533-2f0e-4995-a4d9-44c7a61f6648.png)

To add a card (row) select the `Manual` option and `insert the YAML code as below`.

![image](https://user-images.githubusercontent.com/3251642/235348809-67b10e17-3201-426b-beb0-ac1b8b5cd35f.png)
