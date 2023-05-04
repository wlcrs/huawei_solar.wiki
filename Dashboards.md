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
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s1">Solar Yield</a>        |packages |[huawei-solar-yield-package.yaml](#Solar-Yield)                     |[Yield of solar panels](https://github.com/wlcrs/huawei_solar/wiki/Daily-Solar-Yield) and required corrections for efficiency losses or overproduction by the inverter.|
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s2">Battery Status</a>     |packages |[huawei-solar-battery-card-package.yaml](#Battery-Status)           ||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s3">Battery Corrections</a>|packages |[huawei-solar-battery-correction-package.yaml](#Battery-Corrections)||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s4">Diagnostics</a>        |packages |[huawei-solar-diagnostic-package.yaml](#Diagnostics)                ||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s5">Power Flows</a>        |packages |[huawei-solar-power-flow-card-package.yaml](#Power-Flows)           ||
|[Huawei Solar](#Huawei-Solar-integration-Sensors)|<a name="s6">Energy Flows</a>       |packages |[huawei-solar-energy-flow-card-package.yaml](#Energy-Flows)         ||
|[Solcast Solar](https://github.com/oziee/ha-solcast-solar)|<a name="s7">Remaining Solar Forecast</a>|packages |[huawei-solar-energy-flow-card-package.yaml](#Remaining-Solar-Forecast)         |Improvements to archive the most accurate [remaining solar forecast actually (this minute)](https://community.home-assistant.io/t/solcast-global-solar-power-forecast-integration/334681/173)|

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
## Custom Sensors

### Solar Yield

|Integration |Custom sensors|Subfolder|Package name                   |
|------------|--------------|---------|-------------------------------|
|Huawei Solar|Solar Yield   |packages |huawei-solar-yield-package.yaml|

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-package.yaml
    #
    # - sensor.inverter_input_power_with_correction
    # - sensor.solar_yield
    # - sensor.solar_yield_daily
    #
    # - sensor.solar_yield_without_correction
    # - sensor.solar_yield_without_correction_daily
    #
    # - sensor.solar_yield_quarter_hourly
    # - sensor.inverter_yield_quarter_hourly
    #
    # - sensor.solar_yield_hourly
    # - sensor.inverter_yield_hourly
    #
    # ########## Setting for UPDATE_INTERVAL in const.py ##########
    #
    # UPDATE_INTERVAL = timedelta(seconds=15)
    #
    # ########## Start: Inverter Input Power with Correction ##########
    #
    # - for Riemann Integration:
    #   - for real Solar Input Energy (Solar Yield )
    #
    template:
      - sensor:
          - name: inverter_input_power_with_correction
            unique_id: inverter_input_power_with_correction
            #friendly_name: "Inverter input power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {# For SUN2000-3-10KTL-M1 (High Current Version) #}
              {# Check the Input Voltage of connected MPPTs #}
              {# Assuming an Input Voltage above 600 V #}

              {# Adjust this value to the rated power of your inverter #}
              {% set inv_rating = 6000 %}

              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}

              {% if inv_input_power < (inv_rating*0.05) %}
                {# inv_input_power < 300 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.00)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.1) %}
                {# inv_input_power < 600 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.00)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.15) %}
                {# inv_input_power < 900 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.00)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.2) %}
                {# inv_input_power < 1200 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.00)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.25) %}
                {# inv_input_power < 1500 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.00)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.3) %}
                {# inv_input_power < 1800 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.0038)|float(0) }}
              {% else %}
                {# inv_input_power >= 1800 W - For above rated power of 6000 W #}
                {{ (inv_input_power * 1.0064)|float(0) }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_input_power')|is_number) }}
    #
    # ########## End: Inverter Input Power with Correction ##########
    #
    #
    # ########## Start: Integration Sensors ##########
    #
    sensor:
      #
      # PV Panels Yield without Inverter Input Power Correction
      #
      # - Only for diagnostic and only used in the diagnostic cards
      #
      - platform: integration
        name: solar_yield_without_correction
        unique_id: solar_yield_without_correction
        source: sensor.inverter_input_power
        unit_prefix: k
        method: left
      #
      # Solar Yield with Inverter Input Power Correction
      #
      # - For Production and used in the cards
      #
      - platform: integration
        name: solar_yield
        unique_id: solar_yield
        source: sensor.inverter_input_power_with_correction
        unit_prefix: k
        method: left
    #
    # ########## End: Integration Sensors ##########
    #
    # ########## Start: Utility Meter Sensors ##########
    #
    utility_meter:
      #
      # Solar Yield with Inverter Input Correction
      #
      # - For Production and used in the Energy Cards
      #
      solar_yield_daily:
        unique_id: "solar_yield_daily"
        name: "solar_yield_daily"
        # friendly_name: 'solar_yield - Energy daily'
        source: sensor.solar_yield
        cycle: daily
      #
      # PV Panels Yield without Inverter Input Correction
      #
      # - Only for diagnostic and only used in the diagnostic cards
      #
      solar_yield_without_correction_daily:
        unique_id: "solar_yield_without_correction_daily"
        name: "solar_yield_without_correction_daily"
        # friendly_name: 'solar_yield without correction - Energy daily'
        source: sensor.solar_yield_without_correction
        cycle: daily
      #
      # Only for Calibration of sensor.solar_yield Correction
      #
      # - quarter-hourly
      #
      solar_yield_quarter_hourly:
        unique_id: "solar_yield_quarter_hourly"
        name: "solar_yield_quarter_hourly"
        # friendly_name: 'solar_yield - Energy quarter-hourly'
        source: sensor.solar_yield
        cycle: quarter-hourly
      inverter_yield_quarter_hourly:
        unique_id: inverter_yield_quarter_hourly
        name: "inverter_yield_quarter_hourly"
        # friendly_name: ' inverter_yield - Energy quarter-hourly'
        source: sensor.inverter_total_yield
        cycle: quarter-hourly
      #
      # - hourly
      #
      solar_yield_hourly:
        unique_id: "solar_yield_hourly"
        name: "solar_yield_hourly"
        # friendly_name: 'solar_yield - Energy hourly'
        source: sensor.solar_yield
        cycle: hourly
      inverter_yield_hourly:
        unique_id: inverter_yield_hourly
        name: "inverter_yield_hourly"
        # friendly_name: ' inverter_yield - Energy hourly'
        source: sensor.inverter_total_yield
        cycle: hourly
    #
    # ########## End: Utility Meter Sensors ##########

### Battery Status

|Integration |Custom sensors|Subfolder|Package name                          |
|------------|--------------|---------|--------------------------------------|
|Huawei Solar|Battery Status|packages |huawei-solar-battery-card-package.yaml|

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-battery-card-package.yaml
    #
    # - sensor.battery_discharge_power
    # - sensor.battery_charge_power
    # - sensor.battery_state_of_capacity_energy
    # - sensor.battery_state_of_capacity_remaining_discharge_time
    # - sensor.battery_state_of_capacity_remaining_charge_energy
    # - sensor.battery_state_of_capacity_remaining_charge_time
    # - sensor.battery_charge_power_average_last_30mins
    # - sensor.battery_discharge_power_average_last_24h
    #
    # ########## Start: Battery Card ##########
    #
    template:
      - sensor:
          #
          # Battery Discharge power for
          # - sensor.battery_discharge_power_average_last_24h
          # - sensor.battery_state_of_capacity_remaining_discharge_time
          #
          - name: battery_discharge_power
            unique_id: battery_discharge_power
            #friendly_name: "Battery Discharge power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set bat_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% if bat_power < 0 %}
                {{ (-1 * bat_power)|float(0) }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            attributes:
              hour_last_updated: "{{ now().hour }}"
            availability: >-
              {{ (states('sensor.battery_charge_discharge_power')|is_number) }}
          #
          # Battery Charge power for
          # - sensor.battery_charge_power_average_last_30mins
          # - sensor.battery_state_of_capacity_remaining_charge_time
          #
          - name: battery_charge_power
            unique_id: battery_charge_power
            #friendly_name: "Battery Discharge power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set bat_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% if bat_power > 0 %}
                {{ bat_power|float(0) }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            attributes:
              minute_last_updated: "{{ now().minute }}"
            availability: >-
              {{ (states('sensor.battery_charge_discharge_power')|is_number) }}
          #
          # For Battery Monitoring purpose only
          #
          - name: battery_state_of_capacity_energy
            unique_id: battery_state_of_capacity_energy
            #friendly_name: "Battery Remaining Energy"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_state = states('sensor.battery_state_of_capacity')|float(0) / 100 %}
              {% set bat_total = 8.53 %}
              {{ (bat_total * bat_state) }}
            availability: >-
              {{ (states('sensor.battery_state_of_capacity')|is_number) }}
          #
          # Estimation of remaining battery discharge time
          #
          - name: battery_state_of_capacity_remaining_discharge_time
            unique_id: battery_state_of_capacity_remaining_discharge_time
            state: >-
              {% set bat_charge = states('sensor.battery_state_of_capacity_energy')|float(0) * 1000 %}
              {% set bat_discharge_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% if bat_discharge_power < 0 %}
                {% set bat_discharge_power = (bat_discharge_power * -1) %}
              {% else %}
                {% set bat_discharge_power = states('sensor.battery_discharge_power_average_last_24h')|float(0) %}
              {% endif %}

              {% if bat_discharge_power > 0 %}
                {% set decimal_hours = bat_charge / bat_discharge_power %}
                {% set minutes = (decimal_hours % 1 * 60) | round(0) %}
                {{ decimal_hours | int(0) ~ 'h ' ~ minutes ~ 'min' }}
              {% else %}
                {{ 'empty' }}
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_charge_discharge_power')|is_number)
                  and (states('sensor.battery_discharge_power_average_last_24h')|is_number)
                  and (states('sensor.battery_state_of_capacity_energy')|is_number) }}
          #
          # Estimation of remaining battery charge energy
          #
          - name: battery_state_of_capacity_remaining_charge_energy
            unique_id: battery_state_of_capacity_remaining_charge_energy
            #friendly_name: "Battery Remaining Charge Energy"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_state = states('sensor.battery_state_of_capacity')|float(0) %}
              {{ 11500 * (1 - bat_state / 100) }}
            availability: >-
              {{ (states('sensor.battery_state_of_capacity')|is_number) }}
          #
          # Estimation of remaining battery charge time
          #
          - name: battery_state_of_capacity_remaining_charge_time
            unique_id: battery_state_of_capacity_remaining_charge_time
            state: >-
              {% set bat_state = states('sensor.battery_state_of_capacity')|float(0) %}
              {% set bat_charge_power = states('sensor.battery_charge_power_average_last_30mins')|float(0) %}
              {% set bat_charge = states('sensor.battery_state_of_capacity_remaining_charge_energy')|float(0) %}

              {% if bat_charge_power > 0 %}
                {% set decimal_hours = bat_charge / bat_charge_power %}
                {% set minutes = (decimal_hours % 1 * 60) | round(0) %}
                {{ decimal_hours | int(0) ~ 'h ' ~ minutes ~ 'min' }}
              {% else %}
                {{ bat_state }} %
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_state_of_capacity_remaining_charge_energy')|is_number)
                  and (states('sensor.battery_charge_power_average_last_30mins')|is_number)
                  and (states('sensor.battery_state_of_capacity')|is_number) }}
    #
    # ########## End: Battery Card ##########
    #
    # ########## Start: Statistics Sensors ##########
    #
    sensor:
      #
      # Average of Battery Discharge Power (W) in last 24h
      #
      - platform: statistics
        name: battery_discharge_power_average_last_24h
        unique_id: battery_discharge_power_average_last_24h
        entity_id: sensor.battery_discharge_power
        state_characteristic: mean
        max_age:
          hours: 24
      #
      # Average of Battery Charge Power (W) in last 30mins
      #
      - platform: statistics
        name: battery_charge_power_average_last_30mins
        unique_id: battery_charge_power_average_last_30mins
        entity_id: sensor.battery_charge_power
        state_characteristic: mean
        max_age:
          hours: 0.5
    #
    # ########## End: Statistics Sensors ##########

### Battery Corrections

|Integration |Custom sensors     |Subfolder|Package name                                |
|------------|-------------------|---------|--------------------------------------------|
|Huawei Solar|Battery Corrections|packages |huawei-solar-battery-correction-package.yaml|

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-battery-correction-package.yaml
    #
    # - input_number.battery_discharge_loss_daily
    # - input_number.battery_charge_loss_daily
    # - sensor.inverter_loss_daily
    # - sensor.battery_day_discharge_with_loss
    # - sensor.battery_day_charge_with_loss
    #
    # ########## Start: Persistent Input Numbers ##########
    #
    # - for Persistent Sensor states after HA or huawei_solar integration restart
    # - used by automation
    #
    input_number:
      #
      # Battery Charge/Discharge Loss (Energy)
      #
      battery_discharge_loss_daily:
        name: battery_discharge_loss_daily
        #unique_id: battery_discharge_loss_daily
        #friendly_name: "battery_discharge_loss_daily"
        initial: 0
        min: -10
        max: 100
        step: 1
        mode: box
        #state_class: "total"
        #device_class: energy
        unit_of_measurement: kWh
        icon: mdi:solar-power

      battery_charge_loss_daily:
        name: battery_charge_loss_daily
        #unique_id: battery_charge_loss_daily
        #friendly_name: "battery_charge_loss_daily"
        initial: 0
        min: -10
        max: 100
        step: 1
        mode: box
        #state_class: "total"
        #device_class: energy
        unit_of_measurement: kWh
        icon: mdi:solar-power
    #
    # ########## End: Persistent Input Numbers ##########
    #
    # ########## Start: Persistent Template Sensors ##########
    #
    # - for Persistent Template Sensor states after HA or huawei_solar integration restart
    # - for resetting sensor states at 00:00:00
    #
    template:
      #
      # Inverter Loss (Energy)
      #
      - trigger:
          - platform: state
            entity_id: sensor.inverter_daily_yield
            not_from:
              - "unknown"
              - "unavailable"
              - "none"
            not_to:
              - "unknown"
              - "unavailable"
              - "none"
          - platform: time
            at: "00:00:00"
        sensor:
          - name: inverter_loss_daily
            unique_id: inverter_loss_daily
            #friendly_name: "Inverter Loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% if trigger.platform == 'state' %}
                {% set inv_in = states('sensor.solar_yield_daily')|float(0) %}
                {% set inv_out = states('sensor.inverter_daily_yield')|float(0) %}
                {% set bat_in = states('sensor.battery_day_charge')|float(0) %}
                {% set bat_out = states('sensor.battery_day_discharge')|float(0) %}
                {% set bat_total_loss = (inv_in + bat_out - bat_in - inv_out)|float(0) %}

                {% if bat_total_loss > 0 %}
                  {{ bat_total_loss }}
                {% else %}
                  {{ states('sensor.inverter_loss_daily')|float(0) }}
                {% endif %}
              {% elif trigger.platform == 'time' %}
                {{ 0.0 }}
              {% endif %}
            attributes:
              last_update: "{{ now() }}"
            availability: >-
              {{ (states('sensor.solar_yield_daily')|is_number)
                  and (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.battery_day_charge')|is_number)
                  and (states('sensor.battery_day_discharge')|is_number)
                  and (states('sensor.battery_charge_discharge_power')|is_number) }}
      #
      # Battery Day Discharge with Loss
      #
      - trigger:
          - platform: state
            entity_id: input_number.battery_discharge_loss_daily
            not_from:
              - "unknown"
              - "unavailable"
              - "none"
            not_to:
              - "unknown"
              - "unavailable"
              - "none"
          - platform: time
            at: "00:00:00"
        sensor:
          - name: battery_day_discharge_with_loss
            unique_id: battery_day_discharge_with_loss
            #friendly_name: "Battery discharge with Loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% if trigger.platform == 'state' %}
                {% set bat_out = states('sensor.battery_day_discharge')|float(0) %}
                {% set bat_out_loss = states('input_number.battery_discharge_loss_daily')|float(0) %}
                {% set bat_out_with_loss = (bat_out - bat_out_loss)|float(0) %}
                {% if bat_out_with_loss > 0 %}
                  {{ bat_out_with_loss }}
                {% else %}
                  {{ states('sensor.battery_day_discharge_with_loss')|float(0) }}
                {% endif %}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            attributes:
              last_update: "{{ now() }}"
            availability: >-
              {{ (states('sensor.battery_day_discharge')|is_number)
                  and (states('input_number.battery_discharge_loss_daily')|is_number) }}
      #
      # Battery Day Charge with Loss
      #
      - trigger:
          - platform: state
            entity_id: input_number.battery_charge_loss_daily
            not_from:
              - "unknown"
              - "unavailable"
              - "none"
            not_to:
              - "unknown"
              - "unavailable"
              - "none"
          - platform: time
            at: "00:00:05"
        sensor:
          - name: battery_day_charge_with_loss
            unique_id: battery_day_charge_with_loss
            #friendly_name: "Battery Day Charge with Loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% if trigger.platform == 'state' %}
                {% set bat_in = states('sensor.battery_day_charge')|float(0) %}
                {% set bat_in_loss = states('input_number.battery_charge_loss_daily')|float(0) %}
                {% set bat_in_with_loss = (bat_in + bat_in_loss)|float(0) %}
                {% if bat_in_with_loss > 0 %}
                  {{ bat_in_with_loss }}
                {% else %}
                  {{ states('sensor.battery_day_charge_with_loss')|float(0) }}
                {% endif %}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            attributes:
              last_update: "{{ now() }}"
            availability: >-
              {{ (states('sensor.battery_day_charge')|is_number)
                  and (states('input_number.battery_charge_loss_daily')|is_number) }}

      #
      # ########## End: Persistent Template Sensors ##########
      #
      # ########## Start: Normal Template Sensors ##########
      # Optional
      #
      - sensor:
          #
          # Control if Solar Yield and Battery Correction is fitting to real House Load
          # (Solar Yield with Inverter Correction and Battery Loss)
          #
          - name: house_consumption_energy_daily_control
            unique_id: house_consumption_energy_daily_control
            #friendly_name: "Hausverbrauch Total Control"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:home
            state: >-
              {% set inv_in = states('sensor.solar_yield_daily')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {% set grid_in = states('sensor.power_meter_consumption_energy_daily')|float(0) %}
              {% set bat_in = states('sensor.battery_day_charge_with_loss')|float(0) %}
              {% set bat_out = states('sensor.battery_day_discharge_with_loss')|float(0) %}
              {{ inv_in - bat_in - grid_out + grid_in + bat_out }}
            availability: >-
              {{ (states('sensor.solar_yield_daily')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number)
                  and (states('sensor.power_meter_consumption_energy_daily')|is_number)
                  and (states('sensor.battery_day_charge_with_loss')|is_number)
                  and (states('sensor.battery_day_discharge_with_loss')|is_number) }}

    #
    # ########## End: Normal Template Sensors ##########

### Diagnostics

|Integration |Custom sensors|Subfolder|Package name                                |
|------------|--------------|---------|--------------------------------------------|
|Huawei Solar|Diagnostics   |packages |huawei-solar-diagnostic-package.yaml        |

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-diagnostic-package.yaml
    #
    # - sensor.inverter_pv_1_power
    # - sensor.inverter_pv_2_power
    # - sensor.inverter_pv_power
    # - sensor.inverter_daily_solar_yield
    #
    template:
      - sensor:
          # ########## Start: PV Strings - Power ##########
          #
          - name: inverter_pv_1_power
            unique_id: inverter_pv_1_power
            #friendly_name: 'Inverter PV 1 Power'
            state_class: "measurement"
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set pv_current = states('sensor.inverter_pv_1_current')|float(0) %}
              {% set pv_voltage = states('sensor.inverter_pv_1_voltage')|float(0) %}
              {{ (pv_current * pv_voltage)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_pv_1_current')|is_number)
                  and (states('sensor.inverter_pv_1_voltage')|is_number) }}

          - name: inverter_pv_2_power
            unique_id: inverter_pv_2_power
            #friendly_name: "Inverter PV 2 Power"
            state_class: "measurement"
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set pv_current = states('sensor.inverter_pv_2_current')|float(0) %}
              {% set pv_voltage = states('sensor.inverter_pv_2_voltage')|float(0) %}
              {{ (pv_current * pv_voltage)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_pv_2_current')|is_number)
                  and (states('sensor.inverter_pv_2_voltage')|is_number) }}

          - name: inverter_pv_power
            unique_id: inverter_pv_power
            #friendly_name: "Inverter PV Sum Power"
            state_class: "measurement"
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set pv1_power = states('sensor.inverter_pv_1_power')|float(0) %}
              {% set pv2_power = states('sensor.inverter_pv_2_power')|float(0) %}

              {{ (pv1_power + pv2_power)|float(0)|round(0) }}
            availability: >-
              {{ (states('sensor.inverter_pv_1_power')|is_number)
                  and (states('sensor.inverter_pv_2_power')|is_number) }}
          #
          # ########## End: PV Strings - Power ##########
          #
          # ########## Start: FusionSolar: PV Yield Today ##########
          #
          # - only for monitoring purpose and as an evidence about the poor quality of FusionSolar Portal ...
          #
          # Log Errors: state class total_increasing, but its state is negative
          #
          # - Energy consumed by the inverter is missing
          # - Includes also battery charge from the grid
          # - Energy left in the battery from yesterday
          #
          - name: inverter_daily_solar_yield
            unique_id: inverter_daily_solar_yield
            #friendly_name: "FusionSolar Tagesertrag Solar excl. Batterie"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_out = states('sensor.inverter_daily_yield')|float(0) %}
              {% set bat_in = states('sensor.battery_day_charge')|float(0) %}
              {% set bat_out = states('sensor.battery_day_discharge')|float(0) %}
              {% set solar_yield = (inv_out - bat_out + bat_in)|float(0) %}
              {% if solar_yield > 0 %}
                {{ solar_yield }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.battery_day_discharge')|is_number)
                  and (states('sensor.battery_day_charge')|is_number) }}
          #
          # ########## Start: FusionSolar: PV Yield Today ##########

### Power Flows

|Integration |Custom sensors|Subfolder|Package name                             |
|------------|--------------|---------|-----------------------------------------|
|Huawei Solar|Power Flows   |packages |huawei-solar-power-flow-card-package.yaml|

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-power-flow-card-package.yaml
    #
    # - sensor.house_consumption_power
    # - sensor.battery_charge_discharge_power_with_loss
    #
    template:
      - sensor:
          # ########## Start: Power Flow Card ##########
          #
          # custom:power-flow-card
          # https://github.com/ulic75/power-flow-card
          #
          # or with some improvements
          # custom:system-energy-flow-card-plus
          # https://github.com/flixlix/power-flow-card-plus
          #
          # solar               : sensor.inverter_input_power
          # battery             : sensor.battery_charge_discharge_power_with_loss
          # grid                : sensor.power_meter_active_power
          # house               : sensor.house_consumption_power
          # load (FusionSolar)  : sensor.house_consumption_power
          #
          # Real house load
          #
          - name: house_consumption_power
            unique_id: house_consumption_power
            #friendly_name: "Power meter House power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set inv_active_power = states('sensor.inverter_active_power')|float(0) %}
              {% set pm_active_power = states('sensor.power_meter_active_power')|float(0) %}
              {% set house_power =  (inv_active_power - pm_active_power)|float(0)|round(0) %}
              {% if house_power > 0 %}
                {{ house_power }}
              {% else %}
                {{ states('sensor.house_consumption_power')|float(0) }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_active_power')|is_number)
                  and (states('sensor.power_meter_active_power')|is_number) }}
          #
          # Correction for Battery Charge/Discharge power (with loss)
          #
          - name: battery_charge_discharge_power_with_loss
            unique_id: battery_charge_discharge_power_with_loss
            #friendly_name: "Battery Charge/Discharge power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}
              {% set inv_active_power = states('sensor.inverter_active_power')|float(0) %}
              {{ (inv_input_power - inv_active_power)|float(0)|round(0) }}
            availability: >-
              {{ (states('sensor.inverter_input_power')|is_number)
                  and (states('sensor.inverter_active_power')|is_number) }}
          #
          # ########## End: Power Flow Card ##########

### Energy Flows

|Integration |Custom sensors|Subfolder|Package name                              |
|------------|--------------|---------|------------------------------------------|
|Huawei Solar|Energy Flows  |packages |huawei-solar-energy-flow-card-package.yaml|

    # ########## Huawei Solar Integration ##########
    #
    # huawei-solar-energy-flow-card-package.yaml
    #
    # ########## Abbreviations ##########
    #
    # PV modules/strings    : pv
    # inverter              : inv
    # battery               : bat
    # power meter           : pm
    # house                 : house
    # grid                  : grid
    #
    # ########## Colors for Entities within Dashboard Cards ##########
    #
    # Solar Forecast        :  Grey
    #
    # Batterie              : '#f06292'
    # Batterie Capacity     : '#f06292'
    #
    # Battery-In            : '#f06292'
    # Battery-Out           : '#4db6ac'
    #
    # Solar                 : '#ff9800'
    #
    # Inverter Active Power : Yellow
    #
    # Grid                  : '#488fc2'
    # Grid In               : '#488fc2'
    # Grid Out              : '#a280db'
    #
    # House / Load          :  MediumAquaMarine
    # Non Fossil            : '#0f9d58'
    #
    # Individual One        : '#d0cc5b'
    # Individual Two        : '#964cb5'
    #
    # ######### FusionSolar Portal figures ##########
    #
    # PV Yield Today (FusionSolar)                  : sensor.inverter_daily_solar_yield
    # PV Yield Total (FusionSolar)                  : sensor.inverter_total_yield
    # House Consumption Total (FusionSolar)         : sensor.house_consumption_energy_total
    # House Consumption Today (FusionSolar)         : sensor.house_consumption_energy_daily
    # House Consumption from PV Today (FusionSolar) :
    #
    # ######### Dashboard sensors ##########
    #
    # - sensor.house_consumption_energy_total
    # - sensor.house_consumption_energy_daily
    # - sensor.house_consumption_solar_energy_daily
    # - sensor.inverter_yield_self_use_total
    # - sensor.inverter_yield_self_use_daily
    # - sensor.inverter_yield_self_use_weekly
    # - sensor.inverter_yield_self_use_monthly
    # - sensor.inverter_yield_self_use_yearly
    # - sensor.house_self_sufficiency_daily
    # - sensor.power_meter_consumption_energy_daily
    # - sensor.power_meter_consumption_energy_weekly
    # - sensor.power_meter_consumption_energy_monthly
    # - sensor.power_meter_consumption_energy_yearly
    # - sensor.power_meter_exported_energy_daily
    # - sensor.power_meter_exported_energy_weekly
    # - sensor.power_meter_exported_energy_monthly
    # - sensor.power_meter_exported_energy_yearly
    # - sensor.house_consumption_energy_weekly
    # - sensor.house_consumption_energy_monthly
    # - sensor.house_consumption_energy_yearly
    # - sensor.inverter_yield_weekly
    # - sensor.inverter_yield_monthly
    # - sensor.inverter_yield_yearly
    #
    # ########## Start: Energy Cards ##########
    #
    # custom:system-energy-flow-card
    # https://github.com/Neuvidor/system-energy-flow-card
    #
    # solar                                         : sensor.solar_yield_daily
    # battery_consumption                           : sensor.battery_day_discharge_with_loss
    # battery_production                            : sensor.battery_day_charge_with_loss
    # battery_charge                                : sensor.battery_state_of_capacity
    # grid_consumption                              : sensor.power_meter_consumption_energy_daily
    # grid_production                               : sensor.power_meter_exported_energy_daily
    # house                                         : sensor.house_consumption_energy_daily
    # house_solar                                   : sensor.house_consumption_solar_energy_daily
    #
    template:
      - sensor:
          #
          # For Solar Yield - Self use
          # For Solar Yield - Self-Sufficiency
          #
          - name: house_consumption_energy_total
            unique_id: house_consumption_energy_total
            #friendly_name: "Hausverbrauch Total"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_out = states('sensor.inverter_total_yield')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported')|float(0) %}
              {% set grid_in = states('sensor.power_meter_consumption')|float(0) %}
              {{ (inv_out - grid_out + grid_in)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_total_yield')|is_number)
                  and (states('sensor.power_meter_exported')|is_number)
                  and (states('sensor.power_meter_consumption')|is_number) }}
          #
          # For Solar Yield - Self use
          # For Solar Yield - Self-Sufficiency
          #
          - name: house_consumption_energy_daily
            unique_id: house_consumption_energy_daily
            #friendly_name: "Hausverbrauch daily"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_out = states('sensor.inverter_daily_yield')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {% set grid_in = states('sensor.power_meter_consumption_energy_daily')|float(0) %}
              {{ (inv_out - grid_out + grid_in)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number)
                  and (states('sensor.power_meter_consumption_energy_daily')|is_number) }}
          #
          # house_consumption_solar_energy_daily
          #
          - name: house_consumption_solar_energy_daily
            unique_id: house_consumption_solar_energy_daily
            #friendly_name: "Hausverbrauch PV ohne Speicher und ohne Einspeisung"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_in = states('sensor.solar_yield_daily')|float(0) %}
              {% set bat_in = states('sensor.battery_day_charge_with_loss')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {% set house_consumption = (inv_in - bat_in - grid_out)|float(0) %}
              {% if house_consumption > 0 %}
                {{ house_consumption }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.solar_yield_daily')|is_number)
                  and (states('sensor.battery_day_charge_with_loss')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number) }}
          #
          # For Solar Yield - Self use
          # For Solar Yield - Self-Sufficiency
          #
          - name: inverter_yield_self_use_total
            unique_id: inverter_yield_self_use_total
            #friendly_name: "Eigenverbrauch - Total"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_out = states('sensor.inverter_total_yield')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported')|float(0) %}
              {{ (inv_out - grid_out)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_total_yield')|is_number)
                  and (states('sensor.power_meter_exported')|is_number) }}

          - name: inverter_yield_self_use_daily
            unique_id: inverter_yield_self_use_daily
            #friendly_name: "Eigenverbrauch - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_out = states('sensor.inverter_daily_yield')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {{ (inv_out - grid_out)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number) }}

          - name: inverter_yield_self_use_weekly
            unique_id: inverter_yield_self_use_weekly
            #friendly_name: "Eigenverbrauch - Weekly"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_out = states('sensor.inverter_yield_weekly')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_weekly')|float(0) %}
              {{ (inv_out - grid_out)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_weekly')|is_number)
                  and (states('sensor.power_meter_exported_energy_weekly')|is_number) }}

          - name: inverter_yield_self_use_monthly
            unique_id: inverter_yield_self_use_monthly
            #friendly_name: "Eigenverbrauch - Monthly"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_out = states('sensor.inverter_yield_monthly')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_monthly')|float(0) %}
              {{ (inv_out - grid_out)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_monthly')|is_number)
                  and (states('sensor.power_meter_exported_energy_monthly')|is_number) }}

          - name: inverter_yield_self_use_yearly
            unique_id: inverter_yield_self_use_yearly
            #friendly_name: "Eigenverbrauch - Yearly"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_out = states('sensor.inverter_yield_yearly')|float(0) %}
              {% set grid_out = states('sensor.power_meter_exported_energy_yearly')|float(0) %}
              {{ (inv_out - grid_out)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_yearly')|is_number)
                  and (states('sensor.power_meter_exported_energy_yearly')|is_number) }}
          #
          # For Solar Yield - Self-Sufficiency
          # For Gauge card
          #
          - name: house_self_sufficiency_daily
            unique_id: house_self_sufficiency_daily
            #friendly_name: "House Self-Sufficiency - Daily"
            state_class: "measurement"
            unit_of_measurement: "%"
            icon: mdi:solar-power
            state: >-
              {% set inv_out_self_use = states('sensor.inverter_yield_self_use_daily')|float(0) %}
              {% set house_consumption = states('sensor.house_consumption_energy_daily')|float(0) %}
              {% if house_consumption > 0 and inv_out_self_use > 0 %}
                {{ (inv_out_self_use / house_consumption * 100)|float(0) }}
              {% else %}
                {{ states('sensor.house_self_sufficiency_daily')|float(0) }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_yield_self_use_daily')|is_number)
                  and (states('sensor.house_consumption_energy_daily')|is_number) }}
    #
    # ########## End: Energy Cards ##########
    #
    # ########## Start: Utility Meter Sensors ##########
    #
    utility_meter:
      #
      # For Energy Cards
      # For Solar Yield - Self use
      # For Solar Yield - Self-Sufficiency
      #
      power_meter_consumption_energy_daily:
        unique_id: power_meter_consumption_energy_daily
        name: "power_meter_consumption_energy_daily"
        # friendly_name: 'power_meter_consumption - Energy daily'
        source: sensor.power_meter_consumption
        cycle: daily
      power_meter_consumption_energy_weekly:
        unique_id: power_meter_consumption_energy_weekly
        name: "power_meter_consumption_energy_weekly"
        # friendly_name: 'power_meter_consumption - Energy weekly'
        source: sensor.power_meter_consumption
        cycle: weekly
      power_meter_consumption_energy_monthly:
        unique_id: power_meter_consumption_energy_monthly
        name: "power_meter_consumption_energy_monthly"
        # friendly_name: 'power_meter_consumption - Energy monthly'
        source: sensor.power_meter_consumption
        cycle: monthly
      power_meter_consumption_energy_yearly:
        unique_id: power_meter_consumption_energy_yearly
        name: "power_meter_consumption_energy_yearly"
        # friendly_name: 'power_meter_consumption - Energy yearly'
        source: sensor.power_meter_consumption
        cycle: yearly
      #
      # For Energy Cards
      # For Solar Yield - Self use
      # For Solar Yield - Self-Sufficiency
      #
      power_meter_exported_energy_daily:
        unique_id: power_meter_exported_energy_daily
        name: "power_meter_exported_energy_daily"
        # friendly_name: 'power_meter_exported - Energy daily'
        source: sensor.power_meter_exported
        cycle: daily
      power_meter_exported_energy_weekly:
        unique_id: power_meter_exported_energy_weekly
        name: "power_meter_exported_energy_weekly"
        # friendly_name: 'power_meter_exported - Energy weekly'
        source: sensor.power_meter_exported
        cycle: weekly
      power_meter_exported_energy_monthly:
        unique_id: power_meter_exported_energy_monthly
        name: "power_meter_exported_energy_monthly"
        # friendly_name: 'power_meter_exported - Energy monthly'
        source: sensor.power_meter_exported
        cycle: monthly
      power_meter_exported_energy_yearly:
        unique_id: power_meter_exported_energy_yearly
        name: "power_meter_exported_energy_yearly"
        # friendly_name: 'power_meter_exported - Energy yearly'
        source: sensor.power_meter_exported
        cycle: yearly
      #
      # For Solar Yield - Self use
      # For Solar Yield - Self-Sufficiency
      #
      inverter_yield_weekly:
        unique_id: inverter_yield_weekly
        name: "inverter_yield_weekly"
        # friendly_name: ' inverter_yield - Energy weekly'
        source: sensor.inverter_total_yield
        cycle: weekly
      inverter_yield_monthly:
        unique_id: inverter_yield_monthly
        name: "inverter_yield_monthly"
        # friendly_name: ' inverter_yield - Energy monthly'
        source: sensor.inverter_total_yield
        cycle: monthly
      inverter_yield_yearly:
        unique_id: inverter_yield_yearly
        name: "inverter_yield_yearly"
        # friendly_name: ' inverter_yield - Energy yearly'
        source: sensor.inverter_total_yield
        cycle: yearly
      #
      # For Solar Yield - Self use
      # For Solar Yield - Self-Sufficiency
      #
      house_consumption_energy_weekly:
        unique_id: house_consumption_energy_weekly
        name: "house_consumption_energy_weekly"
        # friendly_name: 'house_consumption - Energy weekly'
        source: sensor.house_consumption_energy_total
        cycle: weekly
      house_consumption_energy_monthly:
        unique_id: house_consumption_energy_monthly
        name: "house_consumption_energy_monthly"
        # friendly_name: 'house_consumption - Energy monthly'
        source: sensor.house_consumption_energy_total
        cycle: monthly
      house_consumption_energy_yearly:
        unique_id: house_consumption_energy_yearly
        name: "house_consumption_energy_yearly"
        # friendly_name: 'house_consumption - Energy yearly'
        source: sensor.house_consumption_energy_total
        cycle: yearly
    #
    # ########## End: Utility Meter Sensors ##########

### Remaining Solar Forecast

    # ########## SolCast PV Forecast Integration ##########
    #
    # solcast-solar-package.yaml
    #
    # - automation.solcast_pv_forecast_api_update
    # - sensor.solcast-solar-package.yaml
    #
    # API Update
    #
    automation:
      - id: solcast_pv_forecast_api_update
        alias: "SolCast PV Forecast - API Update"
        description: >-
          Update the SolCast PV Forecast data every 90 minutes while the sun is at least 10 degrees above the horizon.
        trigger:
          - platform: time
            at:
              - "05:46"
              - "07:16"
              - "08:46"
              - "10:16"
              - "11:46"
              - "13:16"
              - "14:46"
              - "16:16"
              - "17:46"
              - "19:16"
        condition:
          - condition: numeric_state
            entity_id: sun.sun
            value_template: "{{ state.attributes.elevation }}"
            above: 10
        action:
          - service: solcast_solar.update_forecasts
            data: {}
        mode: single
    #
    # Estimation of actual remaining Solcast Forecast (Every Minute)
    #
    # - Attributes for expected_battery_charge_end_time
    # - Attributes for expected_battery_charge_end_energy
    #
    template:
      - trigger:
          - platform: state
            entity_id: sensor.solcast_forecast_today
            not_from:
              - "unknown"
              - "unavailable"
              - "none"
            not_to:
              - "unknown"
              - "unavailable"
              - "none"
          - platform: time_pattern
            minutes: "/1"
        sensor:
          - name: solcast_forecast_remaining_today_every_minute
            unique_id: solcast_forecast_remaining_today_every_minute
            #friendly_name: "Solcast Forecast Remaining Today (Every Minute)"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {%- set forecast_today = state_attr('sensor.solcast_forecast_today', 'detailedForecast') %}

              {%- set var = namespace(total = 0) %}
              {%- set ts_now = ((as_timestamp(now())/1800)|round(0,'floor')|int * 1800) %}

              {%- if now().minute < 30 %}
                {%- set var.ts_actual_period = today_at(now().hour ~ ':00').timestamp() %}
                {%- set var.remaining_minutes_actual_period = 30 - now().minute %}
              {% else %}
                {%- set var.ts_actual_period = today_at(now().hour ~ ':30').timestamp() %}
                {%- set var.remaining_minutes_actual_period = 60 - now().minute %}
              {%- endif %}

              {%- for record in forecast_today %}
                {%- set ts = as_timestamp(record.period_start) %}      
                {%- if ts == var.ts_actual_period %}
                  {%- set var.total = var.total + (record.pv_estimate / 30 * var.remaining_minutes_actual_period) %}
                {%- endif %}
                {%- if ts > ts_now %}
                  {%- set var.total = var.total + record.pv_estimate %}
                {%- endif %}
              {%- endfor %}
              {{ var.total }}
            attributes:
              expected_battery_charge_end_time: "14:00"
              expected_battery_charge_end_energy: >-
                {%- set forecast_today = state_attr('sensor.solcast_forecast_today', 'detailedForecast') %}
                {%- set ts_expected_charge_end_time = today_at(this.attributes.expected_battery_charge_end_time).timestamp() %}

                {%- set var = namespace(total = 0) %}
                {%- set ts_now = ((as_timestamp(now())/1800)|round(0,'floor')|int * 1800) %}

                {%- if now().minute < 30 %}
                  {%- set var.ts_actual_period = today_at(now().hour ~ ':00').timestamp() %}
                  {%- set var.remaining_minutes_actual_period = 30 - now().minute %}
                {% else %}
                  {%- set var.ts_actual_period = today_at(now().hour ~ ':30').timestamp() %}
                  {%- set var.remaining_minutes_actual_period = 60 - now().minute %}
                {%- endif %}

                {%- for record in forecast_today %}
                  {%- set ts = as_timestamp(record.period_start) %}      
                  {%- if ts == var.ts_actual_period and ts < ts_expected_charge_end_time %}
                    {%- set var.total = var.total + (record.pv_estimate / 30 * var.remaining_minutes_actual_period) %}
                  {%- endif %}
                  {%- if ts > ts_now and ts < ts_expected_charge_end_time %}
                    {%- set var.total = var.total + record.pv_estimate %}
                  {%- endif %}
                {%- endfor %}
                {{ var.total }}
            availability: >-
              {{ (states('sensor.solcast_forecast_today')|is_number) }}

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
