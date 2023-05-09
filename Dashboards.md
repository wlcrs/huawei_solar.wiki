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

|Dashboard|Row                  |Integration        |Custom Sensors                       |Cards                              |
|---------|---------------------|-------------------|-------------------------------------|-----------------------------------|
|Level Two|[1](#Level-2---Row-1)|Weather integration|TBD by your own                      |[custom:hourly-weather](#c6)       |
|Level Two|[2](#Level-2---Row-2)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Battery Status](#S2)<br>[Battery Corrections](#S3)<br>[Power Flows](#S5)<br>[Energy Flows](#S6)|[custom:power-flow-card-plus](#c7)<br>[custom:system-energy-flow-card](#c8)<br>[gauge](#c9)<br>[custom:vertical-stack-in-card](#c5)<br>[custom:mushroom-template-card](#c11)|
|Level Two|[2](#Level-2---Row-2)|[Solcast Solar](https://github.com/oziee/ha-solcast-solar)|[Power Flows](#S5)<br>[Remaining Solar Forecast](#S7)|[custom:apexcharts-card](#c10)|
|Level Two|[3](#Level-2---Row-3)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Energy Flows](#S6)<br>[Battery Corrections](#S3)|[custom:apexcharts-card](#c10)|

# Level Three

![image](https://user-images.githubusercontent.com/3251642/235344073-e843e209-4062-40bc-9829-44807bbb017c.png)

|Dashboard  |Row                  |Integration |Custom Sensors                       |Cards                    |
|-----------|---------------------|------------|-------------------------------------|-------------------------|
|Level Three|[1](#Level-3---Row-1)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)<br>[custom:bar-card](#c13)<br>[custom:apexcharts-card](#c10)|

# Level Four

![image](https://user-images.githubusercontent.com/3251642/235344168-5ecb3984-868b-4747-af4b-28ccc3f5b455.png)

|Dashboard |Row                  |Integration |Custom Sensors                       |Cards                    |
|----------|---------------------|------------|-------------------------------------|-------------------------|
|Level Four|[1](#Level-4---Row-1)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)<br>[custom:power-flow-card-plus](#c7)<br>[custom:system-energy-flow-card](#c8)|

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
|<a name="c8">[custom:system-energy-flow-card](https://github.com/Neuvidor/system-energy-flow-card)</a>|HACS|Display current `energy`, gas, and water usage in a display that matches the official Energy Distribution card. 
|<a name="c9">[gauge](https://www.home-assistant.io/dashboards/gauge/)</a>|N/A|The Gauge card is a basic card that allows visually seeing sensor data.
|<a name="c10">[custom:apexcharts-card](https://github.com/RomRider/apexcharts-card)</a>|HACS|A higly customizable graph card.
|<a name="c11">[custom:mushroom](https://github.com/piitaya/lovelace-mushroom)</a>|HACS|Mushroom is a collection of cards for Home Assistant Dashboard UI.
|<a name="c12">[picture-elements](https://www.home-assistant.io/dashboards/picture-elements/)</a>|N/A|Position icons or text and even services on an image based on coordinates.
|<a name="c13">[custom:bar-card](https://github.com/custom-cards/bar-card)</a>|HACS|Customizable Animated Bar card.

Potentially a couple of Custom Cards are missing in above listing.
Please crosscheck and report in [Dashboard Discussion](https://github.com/wlcrs/huawei_solar/discussions/355).

# Colors for Entities within Dashboard Cards ##########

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

# Building Blocks
## Dashboard Cards

It is mandatory to create each Dashboard page by using the view type `Grid (layout-card)`.

![image](https://user-images.githubusercontent.com/3251642/235348111-7b9a6533-2f0e-4995-a4d9-44c7a61f6648.png)

To add a card (row) select the `Manual` option and `insert the YAML code as below`.

![image](https://user-images.githubusercontent.com/3251642/235348809-67b10e17-3201-426b-beb0-ac1b8b5cd35f.png)

### Level 2 - Row 1

![image](https://user-images.githubusercontent.com/3251642/235348316-4d702691-8236-404f-8dfb-59655403087a.png)

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:hourly-weather
        entity: weather.dwd_weather_raesfeld_ka_1h
        num_segments: 60
        offset: 0
        label_spacing: 2
        icons: true
        show_date: boundary
        show_wind: false
        show_precipitation_amounts: false
        show_precipitation_probability: false
        name: ''
    layout:
      grid-template-columns: auto
      margin: 0px;
      padding: 0px;

### Level 2 - Row 2

![image](https://user-images.githubusercontent.com/3251642/235348335-c22cb736-ddb2-4f6c-874a-08834e18ec7c.png)

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:power-flow-card-plus
        title: Power Flows (Now)
        min_flow_rate: 3
        max_flow_rate: 10
        watt_threshold: 7800
        kw_decimals: 3
        w_decimals: 0
        clickable_entities: true
        entities:
          home:
            entity: sensor.house_consumption_power
          solar:
            entity: sensor.inverter_input_power
          battery:
            entity: sensor.battery_charge_discharge_power_with_loss
            state_of_charge: sensor.battery_state_of_capacity
            color_circle: true
          grid:
            entity: sensor.power_meter_active_power
          fossil_fuel_percentage:
            entity: sensor.co2_signal_grid_fossil_fuel_percentage
            icon: mdi:pine-tree
            color_icon: true
            display_zero: true
            name: Low-carbon
            state_type: power
        inverted_entities: grid,battery
        card_mod:
          style:
            $: |
              .card-header {
                line-height: 0px !important;
                padding-top: 18px !important;
                padding-bottom: 20px !important;
                color: var(--secondary-text-color) !important;
                font-size: 16px !important;
                font-weight: 500 !important;
                overflow: hidden !important;
                white-space: nowrap !important;
                text-overflow: ellipsis !important;
              }
            .: |
              ha-card {
                width: 360px !important;
                height: 380px;
              }
      - type: vertical-stack
        cards:
          - type: horizontal-stack
            cards:
              - type: gauge
                entity: sensor.inverter_input_power
                name: Solar Power
                min: 0
                max: 9000
                needle: true
                segments:
                  - from: 0
                    color: red
                  - from: 350
                    color: orange
                  - from: 700
                    color: yellow
                  - from: 2100
                    color: green
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 148px !important;
                        height: 100px !important;
                        }
                      .name {
                        font-size: 12px !important;
                        margin-top: 2px !important;
                        }
                      ha-gauge {
                        width: 120% !important;
                        }
                    ha-gauge$: |
                      svg text {
                        transform: scale(0.8) translateY(0px);
                      }
              - type: gauge
                entity: sensor.battery_state_of_capacity
                name: Battery Capacity
                min: 0
                max: 100
                needle: true
                segments:
                  - from: 0
                    color: red
                  - from: 3
                    color: orange
                  - from: 24
                    color: yellow
                  - from: 72
                    color: green
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 148px !important;
                        height: 100px !important;
                        }
                      .name {
                        font-size: 12px !important;
                        margin-top: 2px !important;
                      }
                      ha-gauge {
                        width: 120% !important;
                      }
                    ha-gauge$: |
                      svg text {
                        transform: scale(0.7) translateY(0px);
                      }
              - type: custom:vertical-stack-in-card
                cards:
                  - type: custom:mushroom-template-card
                    primary: >-
                      {{
                      states('sensor.battery_state_of_capacity_remaining_charge_time')
                      }}
                    icon: mdi:battery-arrow-up
                    entity: sensor.battery_state_of_capacity_remaining_charge_time
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#f06292'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          margin-top: 8px;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                  - type: custom:mushroom-template-card
                    primary: '{{ states(''number.battery_maximum_charging_power'') }} W'
                    icon: mdi:battery-arrow-up
                    entity: number.battery_maximum_charging_power
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#f06292'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                  - type: custom:mushroom-template-card
                    primary: >-
                      {{ states('sensor.battery_state_of_capacity_energy')|round(2)
                      }} kWh
                    icon: mdi:battery-high
                    entity: sensor.battery_state_of_capacity_energy
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#f06292'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                  - type: custom:mushroom-template-card
                    primary: >-
                      {{
                      states('sensor.battery_state_of_capacity_remaining_discharge_time')
                      }}
                    icon: mdi:battery-arrow-down
                    entity: sensor.battery_state_of_capacity_remaining_discharge_time
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#4db6ac'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                card_mod:
                  style: |
                    ha-card {
                      width: 148px !important;
                      height: 100px !important;
                    }
              - type: gauge
                entity: sensor.house_self_sufficiency_daily
                name: Self Sufficiency
                min: 0
                max: 100
                needle: true
                segments:
                  - from: 0
                    color: red
                  - from: 65
                    color: orange
                  - from: 75
                    color: yellow
                  - from: 85
                    color: green
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 148px !important;
                        height: 100px !important;
                        }
                      .name {
                        font-size: 12px !important;
                        margin-top: 2px !important;
                      }
                      ha-gauge {
                        width: 120% !important;
                      }
                    ha-gauge$: |
                      svg text {
                        transform: scale(0.7) translateY(0px);
                      }
              - type: gauge
                entity: sensor.inverter_internal_temperature
                name: Inverter Temp.
                min: 20
                max: 70
                needle: true
                segments:
                  - from: 20
                    color: green
                  - from: 45
                    color: yellow
                  - from: 60
                    color: orange
                  - from: 65
                    color: red
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 148px !important;
                        height: 100px !important;
                        }
                      .name {
                        font-size: 12px !important;
                        margin-top: 2px !important;
                        }
                      ha-gauge {
                        width: 120% !important;
                        }
                    ha-gauge$: |
                      svg text {
                        transform: scale(0.8) translateY(0px);
                      }
              - type: custom:vertical-stack-in-card
                cards:
                  - type: custom:mushroom-template-card
                    primary: >-
                      {{
                      states('sensor.house_consumption_energy_daily_control')|round(2)
                      }} kWh
                    icon: mdi:home-lightning-bolt
                    entity: sensor.house_consumption_energy_daily_control
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#66CDAA'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          margin-top: 8px;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                  - type: custom:mushroom-template-card
                    primary: '{{ states(''fan.xiaomi_smart_fan'') }}'
                    icon: mdi:fan
                    entity: fan.xiaomi_smart_fan
                    secondary: ''
                    tap_action:
                      action: more-info
                    icon_color: '#ff9800'
                    card_mod:
                      style: |
                        ha-card {
                          height: 1.5em !important;
                          padding: 0px 0px 0px 0px !important;
                          --card-primary-font-size: var(--mush-card-primary-font-size, 12px);
                          --card-primary-font-weight: var(--mush-card-primary-font-weight, none);
                          border-style: none !important;
                        }
                        mushroom-shape-icon {
                          --shape-color: none !important;
                        }
                card_mod:
                  style: |
                    ha-card {
                      width: 148px !important;
                      height: 100px !important;
                      }
            card_mod:
              style: |
                ha-card {
                  width: 915px !important;
                  height: 100px !important;
                  }
          - type: custom:apexcharts-card
            header:
              show: true
              standard_format: true
              show_states: true
              colorize_states: true
            apex_config:
              chart:
                height: 220px
              tooltip:
                enabled: true
                shared: true
                followCursor: true
            graph_span: 4d
            now:
              show: false
              color: grey
              label: Now
            span:
              start: day
              offset: '-1day'
            all_series_config:
              type: area
              opacity: 0.3
              stroke_width: 1
            series:
              - entity: sensor.battery_state_of_capacity
                name: Battery
                float_precision: 0
                type: line
                color: '#f06292'
                opacity: 0.6
                yaxis_id: capacity
                extend_to: now
                show:
                  legend_value: true
                  in_header: false
                group_by:
                  func: last
                  duration: 5m
              - entity: sensor.house_consumption_power
                name: House Power
                float_precision: 3
                type: line
                color: MediumAquaMarine
                opacity: 0.8
                yaxis_id: kWh
                unit: kW
                transform: return x/1000;
                extend_to: now
                show:
                  legend_value: true
                  in_header: false
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.inverter_input_power
                name: Solar Power
                float_precision: 3
                color: '#ff9800'
                yaxis_id: kWh
                unit: kW
                transform: return x/1000;
                extend_to: now
                show:
                  legend_value: true
                  in_header: false
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.solcast_forecast_today
                name: Solar Forecast (D1)
                extend_to: false
                color: grey
                opacity: 0.3
                stroke_width: 0
                yaxis_id: kWh
                show:
                  legend_value: false
                  in_header: false
                data_generator: |
                  return entity.attributes.forecast.map((entry) => {
                        return [new Date(entry.period_start), entry.pv_estimate];
                      });
              - entity: sensor.solcast_forecast_tomorrow
                name: Solar Forecast (D2)
                float_precision: 3
                extend_to: false
                color: grey
                opacity: 0.3
                stroke_width: 0
                yaxis_id: kWh
                show:
                  legend_value: false
                  in_header: false
                data_generator: |
                  return entity.attributes.forecast.map((entry) => {
                        return [new Date(entry.period_start), entry.pv_estimate];
                      });
              - entity: sensor.solcast_forecast_d3
                name: Solar Forecast (D3)
                float_precision: 3
                extend_to: false
                color: grey
                opacity: 0.3
                stroke_width: 0
                yaxis_id: kWh
                show:
                  legend_value: false
                  in_header: false
                data_generator: |
                  return entity.attributes.forecast.map((entry) => {
                        return [new Date(entry.period_start), entry.pv_estimate];
                      });
              - entity: sensor.solcast_forecast_today
                yaxis_id: header_only
                name: Solar Forecast (D1)
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_remaining_today_every_minute
                yaxis_id: header_only
                name: Forecast (D1 Remaining)
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_tomorrow
                yaxis_id: header_only
                name: Forecast (D2)
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_d3
                yaxis_id: header_only
                name: Solar Forecast (D3)
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_api_last_polled
                yaxis_id: header_only
                name: Forecast (Last Update)
                color: grey
                unit: ' min.'
                transform: return ((Date.now()) - (new Date(x).getTime())) / 60 / 60 / 24
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
            yaxis:
              - id: capacity
                show: true
                opposite: true
                decimals: 0
                max: 100
                min: 0
                apex_config:
                  tickAmount: 5
              - id: kWh
                show: true
                min: 0
                apex_config:
                  tickAmount: 5
              - id: header_only
                show: false
            card_mod:
              style: |
                ha-card {
                  width: 915px !important;
                  height: 270px !important;
                }
                #header {
                    padding-top: 10px !important;
                    line-height: 1.0em !important;
                }
                #state__value > #state {
                    font-size: 1.0em !important;
                }
                #state__value > #uom {
                    font-size: 0.6em !important;
                }
      - type: custom:system-energy-flow-card
        title: Energy Flows (Today)
        entities:
          battery:
            consumption: sensor.battery_day_discharge_with_loss
            production: sensor.battery_day_charge_with_loss
          battery_charge: sensor.battery_state_of_capacity
          grid:
            consumption: sensor.power_meter_consumption_energy_daily
            production: sensor.power_meter_exported_energy_daily
          solar: sensor.solar_yield_daily
          kwh_decimals: 3
        card_mod:
          style:
            $: |
              .card-header {
                line-height: 0px !important;
                padding-top: 18px !important;
                padding-bottom: 20px !important;
                color: var(--secondary-text-color) !important;
                font-size: 16px !important;
                font-weight: 500 !important;
                overflow: hidden !important;
                white-space: nowrap !important;
                text-overflow: ellipsis !important;
              }
            .: |
              ha-card {
                width: 360px;
                height: 380px;
              }
    layout:
      grid-template-columns: 365px 920px 365px
      margin: 0px;
      padding: 0px;

### Level 2 - Row 3

![image](https://user-images.githubusercontent.com/3251642/235348372-bf71f27a-84ed-420b-bb81-c662f51b85bc.png)

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:apexcharts-card
        chart_type: radialBar
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Solar Yield - Self Use
        apex_config:
          chart:
            height: 245px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.inverter_yield_self_use_total
            name: Total
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_total_yield'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_total'].state;

              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_yearly
            name: Year
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_yearly'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_yearly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_monthly
            name: Month
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_monthly'].state;
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_monthly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_weekly
            name: Week
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_weekly'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_weekly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_daily
            name: Today
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_daily_yield'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_daily'].state;
              return(inv_yield_self_use / inv_yield * 100);
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
      - type: custom:apexcharts-card
        chart_type: radialBar
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Solar Yield - Self Sufficiency
        apex_config:
          chart:
            height: 245px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.inverter_yield_self_use_total
            name: Total
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_total'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_total'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_yearly
            name: Year
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_yearly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_yearly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_monthly
            name: Month
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_monthly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_monthly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_weekly
            name: Week
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_weekly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_weekly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_daily
            name: Today
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_daily'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_daily'].state;
              return(inv_yield_self_use / house_consumption * 100);
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
      - type: custom:apexcharts-card
        chart_type: donut
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Solar Yield - Usage (Today)
        apex_config:
          chart:
            height: 230px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.solar_yield_daily
            name: Production
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.power_meter_exported_energy_daily
            name: Export
            color: '#488fc2'
            float_precision: 2
          - entity: sensor.house_consumption_solar_energy_daily
            name: House
            color: MediumAquaMarine
            float_precision: 2
          - entity: sensor.battery_day_charge_with_loss
            name: Bat-In
            color: '#f06292'
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
      - type: custom:apexcharts-card
        chart_type: donut
        header:
          show: true
          show_states: true
          colorize_states: true
          title: House - Consumption (Today)
        apex_config:
          chart:
            height: 230px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.house_consumption_energy_daily
            name: Load
            color: MediumAquaMarine
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.power_meter_consumption_energy_daily
            name: Import
            color: '#488fc2'
            float_precision: 2
          - entity: sensor.house_consumption_solar_energy_daily
            name: Solar
            color: '#ff9800'
            float_precision: 2
          - entity: sensor.battery_day_discharge_with_loss
            name: Bat-Out
            color: '#f06292'
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
      - type: custom:apexcharts-card
        chart_type: donut
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Inverter - Input/Output (Today)
        apex_config:
          chart:
            height: 230px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.solar_yield_daily
            name: Inv-In
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.battery_day_discharge
            name: Bat-Out
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.battery_day_charge
            name: Bat-In
            color: '#f06292'
            float_precision: 2
          - entity: sensor.inverter_daily_yield
            name: Inv-Out
            color: MediumAquaMarine
            float_precision: 2
          - entity: sensor.inverter_loss_daily
            name: Inv-Loss
            color: red
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 295px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
      - type: custom:apexcharts-card
        chart_type: donut
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Inverter - Loss (Today)
        apex_config:
          chart:
            height: 230px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.inverter_loss_daily
            name: Total
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: input_number.battery_charge_loss_daily
            name: Bat-In
            color: '#f06292'
            float_precision: 2
          - entity: input_number.battery_discharge_loss_daily
            name: Bat-Out
            color: MediumAquaMarine
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 300px !important;
              }
            #state__value > #state {
                font-size: 0.8em !important;
            }
            #state__value > #uom {
                font-size: 0.6em !important;
            }
    layout:
      grid-template-columns: 270px 270px 270px 270px 300px 270px
      margin: 0px;
      padding: 0px;

### Level 3 - Row 1

![image](https://user-images.githubusercontent.com/3251642/235344073-e843e209-4062-40bc-9829-44807bbb017c.png)

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image (`800 x 628 px`) with the file name `sun2000-luna2000.png` to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar`.

![image](https://user-images.githubusercontent.com/3251642/236136832-38a6f1e9-7a02-414a-9df3-25b6c92e38a8.png)

Ensure that the image size will not change!

![sun2000-luna2000](https://user-images.githubusercontent.com/3251642/236135482-be11b69e-7d5c-4fdb-a753-64111c62f73a.png)

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: picture-elements
        title: Huawei Sun2000-6KTL-M1
        image: /local/images/huawei-solar/sun2000-luna2000.png
        elements:
          - entity: switch.inverter_inverter_on_off
            prefix: 'Mode: '
            style:
              left: 1%
              top: '-4%'
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_inverter_state
            style:
              left: 1%
              top: 0%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.power_meter_status
            prefix: 'Status: '
            style:
              left: 1%
              top: 2%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_alarms
            prefix: 'Alarms: '
            style:
              left: 1%
              top: 4%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.power_meter_frequency
            prefix: 'Frequency: '
            style:
              left: 1%
              top: 8%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: sensor.power_meter_power_factor
            prefix: 'Power Factor: '
            style:
              left: 1%
              top: 10%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: sensor.power_meter_reactive_power
            prefix: 'Reactive Power: '
            style:
              left: 1%
              top: 12%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: switch.battery_charge_from_grid
            prefix: 'Battery Charge from grid: '
            style:
              left: 1%
              top: 16%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: number.battery_end_of_charge_soc
            prefix: 'Battery End-of-charge SOC: '
            style:
              left: 1%
              top: 18%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: number.battery_end_of_discharge_soc
            prefix: 'Battery End-of-discharge SOC: '
            style:
              left: 1%
              top: 20%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: number.battery_maximum_charging_power
            prefix: 'Battery Maximum charging power: '
            style:
              left: 1%
              top: 22%
              position: absolute
              transform: translate(0,0
            type: state-label
          - entity: number.battery_maximum_discharging_power
            prefix: 'Battery Maximum discharging power: '
            style:
              left: 1%
              top: 24%
              position: absolute
              transform: translate(0,0
            type: state-label
          - type: custom:bar-card
            style:
              left: 52%
              top: 3.8%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.power_meter_active_power
                name: Out
                min: '0'
                max: '7800'
                severity:
                  - color: '#a280db'
                    from: 0
                    to: 7800
                    hide: false
                  - color: grey
                    from: -7800
                    to: -1
                    hide: true
              - entity: sensor.power_meter_active_power
                name: In
                min: '0'
                max: '-7800'
                severity:
                  - color: grey
                    from: 0
                    to: 7800
                    hide: true
                  - color: '#488fc2'
                    from: -7800
                    to: -1
                    hide: false
            card_mod:
              style: |
                ha-card {
                  border-style: none !important;
                }
          - entity: sensor.power_meter_phase_a_active_power
            style:
              left: 54%
              top: 10%
            type: state-label
          - entity: sensor.power_meter_phase_a_voltage
            style:
              left: 62%
              top: 10%
            type: state-label
          - entity: sensor.power_meter_phase_a_current
            style:
              left: 70%
              top: 10%
            type: state-label
          - entity: sensor.power_meter_phase_b_active_power
            style:
              left: 54%
              top: 12%
            type: state-label
          - entity: sensor.power_meter_phase_b_voltage
            style:
              left: 62%
              top: 12%
            type: state-label
          - entity: sensor.power_meter_phase_b_current
            style:
              left: 70%
              top: 12%
            type: state-label
          - entity: sensor.power_meter_phase_c_active_power
            style:
              left: 54%
              top: 14%
            type: state-label
          - entity: sensor.power_meter_phase_c_voltage
            style:
              left: 62%
              top: 14%
            type: state-label
          - entity: sensor.power_meter_phase_c_current
            style:
              left: 70%
              top: 14%
            type: state-label
          - entity: sensor.power_meter_exported
            prefix: 'T: '
            style:
              left: 80.5%
              top: 0%
            type: state-label
          - entity: sensor.power_meter_exported_energy_daily
            prefix: 'D: '
            style:
              left: 93%
              top: 0%
            type: state-label
          - entity: sensor.power_meter_consumption
            prefix: 'T: '
            style:
              left: 80.5%
              top: 15.5%
            type: state-label
          - entity: sensor.power_meter_consumption_energy_daily
            prefix: 'D: '
            style:
              left: 93%
              top: 15.5%
            type: state-label
          - type: custom:bar-card
            style:
              left: 52%
              top: 37.6%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.house_consumption_power
                name: Load
                min: '0'
                max: '7800'
                severity:
                  - color: MediumAquaMarine
                    from: 0
                    to: 7800
                    hide: false
                  - color: grey
                    from: -7800
                    to: 0
                    hide: false
          - entity: sensor.house_consumption_energy_total
            prefix: 'T: '
            style:
              left: 80.5%
              top: 37.6%
            type: state-label
          - entity: sensor.house_consumption_energy_daily
            prefix: 'D: '
            style:
              left: 93%
              top: 37.6%
            type: state-label
          - entity: sensor.inverter_total_yield
            prefix: 'T: '
            style:
              left: 32%
              top: 41%
            type: state-label
          - entity: sensor.inverter_daily_yield
            prefix: 'D: '
            style:
              left: 18%
              top: 41%
            type: state-label
          - type: custom:bar-card
            style:
              left: 39.6%
              top: 48.3%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.inverter_active_power
                name: Out
                min: '0'
                max: '7800'
                severity:
                  - color: yellow
                    from: 0
                    to: 7800
                    hide: false
                  - color: red
                    from: -7800
                    to: 0
                    hide: false
          - entity: sensor.inverter_phase_a_voltage
            style:
              left: 62%
              top: 35.6%
            type: state-label
          - entity: sensor.inverter_phase_a_current
            style:
              left: 70%
              top: 35.6%
            type: state-label
          - entity: sensor.inverter_phase_b_voltage
            style:
              left: 62%
              top: 37.6%
            type: state-label
          - entity: sensor.inverter_phase_b_current
            style:
              left: 70%
              top: 37.6%
            type: state-label
          - entity: sensor.inverter_phase_c_voltage
            style:
              left: 62%
              top: 39.6%
            type: state-label
          - entity: sensor.inverter_phase_c_current
            style:
              left: 70%
              top: 39.6%
            type: state-label
          - entity: sensor.battery_total_discharge
            prefix: 'T: '
            style:
              left: 80.5%
              top: 50%
            type: state-label
          - entity: sensor.battery_day_discharge_with_loss
            prefix: 'D: '
            style:
              left: 93%
              top: 48%
            type: state-label
          - entity: sensor.battery_day_discharge
            prefix: 'D: '
            style:
              left: 93%
              top: 50%
            type: state-label
          - entity: sensor.battery_status
            prefix: 'Status: '
            style:
              left: 92%
              top: 53%
            type: state-label
          - type: custom:bar-card
            style:
              left: 92%
              top: 56.5%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.battery_state_of_capacity
                name: Capacity
                min: '0'
                max: '100'
                severity:
                  - color: '#f06292'
                    from: 0
                    to: 100
                    hide: false
          - entity: sensor.battery_state_of_capacity_energy
            style:
              left: 94.5%
              top: 60%
            type: state-label
          - entity: sensor.battery_state_of_capacity_remaining_discharge_time
            style:
              left: 94%
              top: 62%
            type: state-label
          - entity: sensor.battery_total_charge
            prefix: 'T: '
            style:
              left: 80.5%
              top: 65%
            type: state-label
          - entity: sensor.battery_day_charge
            prefix: 'D: '
            style:
              left: 93%
              top: 65%
            type: state-label
          - entity: sensor.battery_day_charge_with_loss
            prefix: 'D: '
            style:
              left: 93%
              top: 67%
            type: state-label
          - type: custom:bar-card
            style:
              left: 52%
              top: 54.3%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.battery_charge_discharge_power_with_loss
                name: In
                min: '0'
                max: '5050'
                severity:
                  - color: '#f06292'
                    from: 0
                    to: 5050
                    hide: false
                  - color: grey
                    from: -5050
                    to: -1
                    hide: true
              - entity: sensor.battery_charge_discharge_power
                name: Out
                min: '0'
                max: '-5050'
                severity:
                  - color: grey
                    from: 0
                    to: 5050
                    hide: true
                  - color: '#4db6ac'
                    from: -5050
                    to: -1
                    hide: false
          - entity: sensor.battery_bus_voltage
            style:
              left: 62%
              top: 54.3%
            type: state-label
          - entity: sensor.battery_bus_current
            style:
              left: 70%
              top: 54.3%
            type: state-label
          - entity: sensor.inverter_device_status
            prefix: 'Status: '
            style:
              left: 1%
              top: 44%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_off_grid_status
            prefix: 'Off-grid Status: '
            style:
              left: 1%
              top: 46%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_off_grid_switch
            prefix: 'Off-grid Switch: '
            style:
              left: 1%
              top: 48%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_locking_status
            prefix: 'Locking: '
            style:
              left: 1%
              top: 51%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_internal_temperature
            prefix: 'Internal Temperature: '
            style:
              left: 1%
              top: 53%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_dsp_data_collection
            prefix: 'Data Collection: '
            style:
              left: 1%
              top: 55%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_power_factor
            prefix: 'Power Factor: '
            style:
              left: 1%
              top: 57%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_reactive_power
            prefix: 'Reactive Power: '
            style:
              left: 1%
              top: 59%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_efficiency
            prefix: 'Efficiency: '
            style:
              left: 1%
              top: 61%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_loss_daily
            prefix: 'Loss D: '
            style:
              left: 1%
              top: 65%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - type: custom:bar-card
            style:
              left: 39.6%
              top: 67.8%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.inverter_input_power
                name: In
                min: '0'
                max: '9000'
                severity:
                  - color: '#ff9800'
                    from: 0
                    to: 9000
                    hide: false
          - entity: sensor.solar_yield
            prefix: 'T: '
            style:
              left: 31%
              top: 76%
            type: state-label
          - entity: sensor.solar_yield_daily
            prefix: 'D: '
            style:
              left: 17%
              top: 76%
            type: state-label
          - entity: sensor.solar_yield_without_correction_daily
            prefix: '    '
            style:
              left: 17%
              top: 78%
            type: state-label
          - type: custom:bar-card
            style:
              left: 52%
              top: 75%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.inverter_pv_power
                name: PV-Ʃ
                min: '0'
                max: '9000'
                severity:
                  - color: '#ff9800'
                    from: 0
                    to: 9000
                    hide: false
          - type: custom:bar-card
            style:
              left: 52%
              top: 83%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.inverter_pv_1_power
                name: PV-1
                min: '0'
                max: '4500'
                severity:
                  - color: '#ff9800'
                    from: 0
                    to: 4500
                    hide: false
          - entity: sensor.inverter_pv_1_voltage
            style:
              left: 62%
              top: 83%
            type: state-label
          - entity: sensor.inverter_pv_1_current
            style:
              left: 70%
              top: 83%
            type: state-label
          - entity: sensor.inverter_day_active_power_peak
            prefix: 'Power Peak: '
            style:
              left: 1%
              top: 82%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_pv_connection_status
            prefix: 'Status: '
            style:
              left: 1%
              top: 85%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - entity: sensor.inverter_startup_time
            prefix: 'Startup Time: '
            style:
              left: 1%
              top: 87%
              position: absolute
              transform: translate(0,0)
            type: state-label
          - type: custom:bar-card
            style:
              left: 52%
              top: 94.5%
              width: 12%
              opacity: 0.7
              filter: brightness(1)
              '--bar-card-border-radius': 12px
            height: 28px
            decimal: '0'
            entity_row: true
            positions:
              icon: 'off'
              indicator: 'off'
              value: inside
            entities:
              - entity: sensor.inverter_pv_2_power
                name: PV-2
                min: '0'
                max: '4500'
                severity:
                  - color: '#ff9800'
                    from: 0
                    to: 4500
                    hide: false
          - entity: sensor.inverter_pv_2_voltage
            style:
              left: 62%
              top: 94.5%
            type: state-label
          - entity: sensor.inverter_pv_2_current
            style:
              left: 70%
              top: 94.5%
            type: state-label
      - type: vertical-stack
        cards:
          - type: custom:apexcharts-card
            header:
              show: true
              title: Power Flows (24h)
              show_states: false
              colorize_states: true
            apex_config:
              chart:
                height: 220px
              tooltip:
                enabled: true
                shared: true
                followCursor: true
            all_series_config:
              type: area
              opacity: 0.1
              stroke_width: 1
            series:
              - entity: sensor.inverter_input_power
                name: Inv-In
                color: '#ff9800'
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.inverter_active_power
                name: Inv-Out
                color: grey
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.battery_charge_discharge_power
                name: Bat-In
                transform: return Math.max(0,x);
                color: '#f06292'
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.battery_charge_discharge_power
                name: Bat-Out
                transform: return -Math.min(0,x);
                color: '#4db6ac'
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.power_meter_active_power
                name: Grid-In
                transform: return -Math.min(0,x);
                color: '#488fc2'
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.power_meter_active_power
                name: Grid-Out
                transform: return Math.max(0,x);
                color: '#a280db'
                yaxis_id: watts
                group_by:
                  func: avg
                  duration: 5m
            yaxis:
              - id: watts
                show: true
                decimals: 0
                align_to: 250
          - type: custom:apexcharts-card
            header:
              show: true
              title: Inverter - Loss (24h)
              show_states: false
              colorize_states: true
            apex_config:
              chart:
                height: 220px;
              tooltip:
                enabled: true
                shared: true
                followCursor: true
            all_series_config:
              type: area
              opacity: 0.1
              stroke_width: 1
            graph_span: 24h
            series:
              - entity: sensor.inverter_loss_daily
                name: Inv-Total
                float_precision: 3
                type: line
                yaxis_id: kWh
                color: grey
                opacity: 1
                stroke_width: 1
                group_by:
                  func: last
                  duration: 5m
                  fill: last
              - entity: input_number.battery_charge_loss_daily
                name: Bat-In
                float_precision: 3
                type: line
                yaxis_id: kWh
                color: '#f06292'
                opacity: 1
                stroke_width: 1
                group_by:
                  func: last
                  duration: 5m
                  fill: last
              - entity: input_number.battery_discharge_loss_daily
                name: Bat-Out
                float_precision: 3
                type: line
                yaxis_id: kWh
                color: '#4db6ac'
                opacity: 1
                stroke_width: 1
                group_by:
                  func: last
                  duration: 5m
                  fill: last
            yaxis:
              - id: kWh
                show: true
                opposite: false
                decimals: 2
                min: 0
          - type: custom:apexcharts-card
            header:
              show: true
              title: PV Modules/Strings - Solar Production (24h)
              show_states: false
              colorize_states: true
            apex_config:
              chart:
                height: 220px;
              tooltip:
                enabled: true
                shared: true
                followCursor: true
            all_series_config:
              type: area
              opacity: 0.1
              stroke_width: 1
            series:
              - entity: sensor.inverter_pv_1_voltage
                name: PV-1
                float_precision: 1
                type: line
                yaxis_id: voltage
                color: orange
                opacity: 1
                stroke_width: 1
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.inverter_pv_2_voltage
                name: PV-2
                float_precision: 1
                type: line
                yaxis_id: voltage
                color: green
                opacity: 1
                stroke_width: 1
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.inverter_pv_1_current
                name: PV-1
                float_precision: 2
                type: line
                yaxis_id: current
                color: yellow
                opacity: 1
                stroke_width: 1
                group_by:
                  func: avg
                  duration: 5m
              - entity: sensor.inverter_pv_2_current
                name: PV-2
                float_precision: 2
                type: line
                yaxis_id: current
                color: blue
                opacity: 1
                stroke_width: 1
                group_by:
                  func: avg
                  duration: 5m
            yaxis:
              - id: voltage
                show: true
                opposite: true
                decimals: 0
                max: 450
                min: 0
              - id: current
                show: true
                decimals: 0
                max: 19
                min: 0
    layout:
      grid-template-columns: 900px auto
      margin: 0px;
      padding: 0px;

### Level 4 - Row 1

![image](https://user-images.githubusercontent.com/3251642/235344168-5ecb3984-868b-4747-af4b-28ccc3f5b455.png)

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image (`1600 x 784 px`) with the file name `huawei-sun2000-power-energy-flows.png` to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar`.

![image](https://user-images.githubusercontent.com/3251642/236138441-c54f3d4e-9282-4d9e-ae64-102ed840d076.png)

Ensure that the image size will not change!

![huawei-sun2000-power-energy-flows](https://user-images.githubusercontent.com/3251642/236138507-6ced38ff-156e-4bbf-a012-af4a4e904f51.png)

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: picture-elements
        title: Huawei Sun2000-6KTL-M1 (High Current Version)
        image: /local/images/huawei-solar/huawei-sun2000-power-energy-flows.png
        elements:
          - entity: sensor.solar_yield_without_correction_daily
            prefix: 'D: '
            style:
              left: 22%
              top: 10.5%
            type: state-label
          - entity: sensor.inverter_loss_daily
            prefix: 'D: '
            style:
              left: 48%
              top: 17%
            type: state-label
          - entity: sensor.inverter_input_power
            style:
              left: 30%
              top: 29.5%
            type: state-label
          - entity: sensor.inverter_input_power_with_correction
            style:
              left: 44%
              top: 28%
            type: state-label
          - entity: sensor.battery_charge_discharge_power
            style:
              left: 35%
              top: 42%
            type: state-label
          - entity: sensor.battery_charge_discharge_power_with_loss
            style:
              left: 35%
              top: 47%
            type: state-label
          - entity: sensor.inverter_internal_temperature
            style:
              left: 48%
              top: 49%
            type: state-label
          - entity: sensor.inverter_active_power
            style:
              left: 78%
              top: 36%
            type: state-label
          - entity: sensor.power_meter_active_power
            style:
              left: 81%
              top: 28%
            type: state-label
          - entity: sensor.house_consumption_power
            style:
              left: 90%
              top: 51.5%
            type: state-label
          - entity: sensor.battery_day_charge_with_loss
            style:
              left: 25%
              top: 61%
            type: state-label
          - entity: sensor.battery_day_charge
            prefix: 'D: '
            style:
              left: 25%
              top: 63%
            type: state-label
          - entity: sensor.battery_total_charge
            prefix: 'T: '
            style:
              left: 34%
              top: 63%
            type: state-label
          - entity: sensor.battery_day_discharge
            prefix: 'D: '
            style:
              left: 25%
              top: 72%
            type: state-label
          - entity: sensor.battery_day_discharge_with_loss
            style:
              left: 25%
              top: 74%
            type: state-label
          - entity: sensor.battery_total_discharge
            prefix: 'T: '
            style:
              left: 34%
              top: 72%
            type: state-label
          - entity: sensor.battery_state_of_capacity
            style:
              left: 16%
              top: 75%
            type: state-label
          - entity: sensor.inverter_efficiency
            style:
              left: 47%
              top: 66%
            type: state-label
          - entity: sensor.solar_yield_daily
            prefix: 'D: '
            style:
              left: 40%
              top: 83%
            type: state-label
          - entity: sensor.solar_yield
            prefix: 'T: '
            style:
              left: 49%
              top: 83%
            type: state-label
          - entity: sensor.power_meter_exported_energy_daily
            prefix: 'D: '
            style:
              left: 57%
              top: 13.5%
            type: state-label
          - entity: sensor.power_meter_consumption_energy_daily
            prefix: 'D: '
            style:
              left: 57%
              top: 17%
            type: state-label
          - entity: sensor.power_meter_exported
            prefix: 'T: '
            style:
              left: 65%
              top: 13.5%
            type: state-label
          - entity: sensor.power_meter_consumption
            prefix: 'T: '
            style:
              left: 65%
              top: 17%
            type: state-label
          - entity: sensor.inverter_total_yield
            prefix: 'T: '
            style:
              left: 76%
              top: 48%
            type: state-label
          - entity: sensor.inverter_daily_yield
            prefix: 'D: '
            style:
              left: 76%
              top: 50.4%
            type: state-label
          - entity: sensor.inverter_daily_solar_yield
            prefix: 'D: '
            style:
              left: 74%
              top: 79%
            type: state-label
          - entity: sensor.house_consumption_energy_total
            prefix: 'T: '
            style:
              left: 48%
              top: 87.7%
            type: state-label
          - entity: sensor.house_consumption_energy_daily
            prefix: 'D: '
            style:
              left: 41%
              top: 87.7%
            type: state-label
          - entity: sensor.house_self_sufficiency_total
            prefix: 'T: '
            style:
              left: 48%
              top: 94.2%
            type: state-label
          - entity: sensor.house_self_sufficiency_daily
            prefix: 'D: '
            style:
              left: 41%
              top: 94.2%
            type: state-label
      - type: vertical-stack
        cards:
          - type: custom:power-flow-card-plus
            title: Power Flows (Now)
            min_flow_rate: 3
            max_flow_rate: 10
            watt_threshold: 7800
            kw_decimals: 3
            w_decimals: 0
            clickable_entities: true
            entities:
              home:
                entity: sensor.house_consumption_power
              solar:
                entity: sensor.inverter_input_power
              battery:
                entity: sensor.battery_charge_discharge_power_with_loss
                state_of_charge: sensor.battery_state_of_capacity
                color_circle: true
              grid:
                entity: sensor.power_meter_active_power
              fossil_fuel_percentage:
                entity: sensor.co2_signal_grid_fossil_fuel_percentage
                icon: mdi:pine-tree
                color_icon: true
                display_zero: true
                name: Low-carbon
                state_type: power
            inverted_entities: grid,battery
            card_mod:
              style:
                $: |
                  .card-header {
                    line-height: 0px !important;
                    padding-top: 18px !important;
                    padding-bottom: 20px !important;
                    color: var(--secondary-text-color) !important;
                    font-size: 16px !important;
                    font-weight: 500 !important;
                    overflow: hidden !important;
                    white-space: nowrap !important;
                    text-overflow: ellipsis !important;
                  }
                .: |
                  ha-card {
                    width: 360px;
                    height: 380px;
                  }
          - type: custom:system-energy-flow-card
            title: Energy Flows (Today)
            entities:
              battery:
                consumption: sensor.battery_day_discharge_with_loss
                production: sensor.battery_day_charge_with_loss
              battery_charge: sensor.battery_state_of_capacity
              grid:
                consumption: sensor.power_meter_consumption_energy_daily
                production: sensor.power_meter_exported_energy_daily
              solar: sensor.solar_yield_daily
              kwh_decimals: 3
            card_mod:
              style:
                $: |
                  .card-header {
                    line-height: 0px !important;
                    padding-top: 18px !important;
                    padding-bottom: 20px !important;
                    color: var(--secondary-text-color) !important;
                    font-size: 16px !important;
                    font-weight: 500 !important;
                    overflow: hidden !important;
                    white-space: nowrap !important;
                    text-overflow: ellipsis !important;
                  }
                .: |
                  ha-card {
                    width: 360px;
                    height: 380px;
                  }
    layout:
      grid-template-columns: 1280px 365px
      margin: 0px;
      padding: 0px;
