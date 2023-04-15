# Huawei FusionSolar alternative dashboard proposals

Under construction and to be verified ...

# Level One

![image](https://user-images.githubusercontent.com/3251642/232115938-6e1f7035-8b34-4efd-83c8-00840dcabb5b.png)

# Level Two

![image](https://user-images.githubusercontent.com/3251642/232116349-c414ab31-9318-4e57-a374-277a9724cb2a.png)


# Level Three

![image](https://user-images.githubusercontent.com/3251642/232117602-7d2249c1-e970-4d73-abe5-9e907b5049ce.png)

# Level Four

![image](https://user-images.githubusercontent.com/3251642/232118023-f8710e13-73e8-4e24-bf7b-0fac4d93b29a.png)

# Template Sensors

    # ########## Huawei Solar Integration ##########
    #
    # PV modules/strings    : pv
    # inverter              : inv
    # battery               : bat
    # power meter           : pm
    # house                 : house
    # grid                  : grid
    #
    template:
      # ########## For Persistent Template Sensor states after HA restart ##########
      #
      - trigger:
          - above: 0
            entity_id: sensor.inverter_battery_discharge_efficiency_loss_daily
            platform: numeric_state
        sensor:
          - name: inverter_battery_discharge_efficiency_loss_daily_persistent
            unique_id: inverter_battery_discharge_efficiency_loss_daily_persistent
            #friendly_name: "Inverter Battery Discharge Efficieny loss - Daily Persistent"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {{ states('sensor.inverter_battery_discharge_efficiency_loss_daily')|float(0) }}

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
              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}
              {% set pv_current = states('sensor.inverter_pv_1_current')|float(0) %}
              {% set pv_voltage = states('sensor.inverter_pv_1_voltage')|float(0) %}

              {# adjust this value to the rated power of your inverter #}
              {% set inv_rating = 6000 %}

              {% set pv_power = (pv_current * pv_voltage)|float(0) %}

              {% if inv_input_power < (inv_rating*0.07) %}
                {{ (pv_power * 0.90)|float(0)|round(0) }}
              {% elif inv_input_power < (inv_rating*0.2) %}
                {{ (pv_power * 0.95)|float(0)|round(0) }}
              {% elif inv_input_power < (inv_rating*0.3) %}
                {{ (pv_power * 0.98)|float(0)|round(0) }}
              {% else %}
                {{ (pv_power * 0.986)|float(0)|round(0) }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_input_power')|is_number)
                  and (states('sensor.inverter_pv_1_current')|is_number)
                  and (states('sensor.inverter_pv_1_voltage')|is_number) }}

          - name: inverter_pv_2_power
            unique_id: inverter_pv_2_power
            #friendly_name: "Inverter PV 2 Power"
            state_class: "measurement"
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}
              {% set pv_current = states('sensor.inverter_pv_2_current')|float(0) %}
              {% set pv_voltage = states('sensor.inverter_pv_2_voltage')|float(0) %}

              {# adjust this value to the rated power of your inverter #}
              {% set inv_rating = 6000 %}

              {% set pv_power = (pv_current * pv_voltage)|float(0) %}

              {% if inv_input_power < (inv_rating*0.07) %}
                {{ (pv_power * 0.90)|float(0)|round(0) }}
              {% elif inv_input_power < (inv_rating*0.2) %}
                {{ (pv_power * 0.95)|float(0)|round(0) }}
              {% elif inv_input_power < (inv_rating*0.3) %}
                {{ (pv_power * 0.98)|float(0)|round(0) }}
              {% else %}
                {{ (pv_power * 0.986)|float(0)|round(0) }}
              {% endif %}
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
          # ########## Start: Power Flow Card ##########
          # custom:power-flow-card
          # https://github.com/ulic75/power-flow-card
          #
          # or with some improvements
          # custom:system-energy-flow-card-plus
          # https://github.com/flixlix/power-flow-card-plus
          #
          # solar               : sensor.inverter_input_power
          # battery             : sensor.battery_charge_discharge_power
          # grid                : sensor.power_meter_active_power
          # house               : house_consumption_power
          # load (FusionSolar)  : house_consumption_power
          #
          - name: house_consumption_power
            unique_id: house_consumption_power
            #friendly_name: "Power meter House power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}
              {% set bat_charge_discharge_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% set pm_active_power = states('sensor.power_meter_active_power')|float(0) %}
              {{ (inv_input_power - bat_charge_discharge_power - pm_active_power)|float(0)|round(0) }}
            availability: >-
              {{ (states('sensor.inverter_input_power')|is_number)
                  and (states('sensor.battery_charge_discharge_power')|is_number)
                  and (states('sensor.power_meter_active_power')|is_number) }}
          #
          # ########## End: Power Flow Card ##########
          #
          # ########## Start: Solar Yield with Efficiency Loss ##########
          #
          # For Riemann Integration:
          #     Solar Yield with Inverter Efficiency loss
          #
          - name: inverter_input_power_with_efficiency_loss
            unique_id: inverter_input_power_with_efficiency_loss
            #friendly_name: "Inverter input power"
            state_class: measurement
            device_class: power
            unit_of_measurement: "W"
            icon: mdi:solar-power
            state: >-
              {# adjust this value to the rated power of your inverter #}
              {% set inv_rating = 6000 %}

              {% set inv_input_power = states('sensor.inverter_input_power')|float(0) %}

              {% if inv_input_power < (inv_rating*0.07) %}
                {{ (inv_input_power * 0.90)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.2) %}
                {{ (inv_input_power * 0.95)|float(0) }}
              {% elif inv_input_power < (inv_rating*0.3) %}
                {{ (inv_input_power * 0.98)|float(0) }}
              {% else %}
                {{ (inv_input_power * 0.986)|float(0) }}
              {% endif %}

            availability: >-
              {{ (states('sensor.inverter_input_power')|is_number) }}

          - name: inverter_efficiency_loss_daily
            unique_id: inverter_efficiency_loss_daily
            #friendly_name: "Inverter Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_in = states('sensor.inverter_input_energy_daily')|float(0) %}
              {% set inv_out = states('sensor.inverter_daily_yield')|float(0) %}
              {% set bat_in = states('sensor.battery_day_charge')|float(0) %}
              {% set bat_out = states('sensor.battery_day_discharge')|float(0) %}
              {% set inv_total_loss = (inv_in + bat_out - bat_in - inv_out)|float(0) %}
              {% if inv_total_loss > 0 %}
                {{ inv_total_loss }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_input_energy_daily')|is_number)
                  and (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.battery_day_charge')|is_number)
                  and (states('sensor.battery_day_discharge')|is_number) }}

          - name: inverter_input_efficiency_loss_daily
            unique_id: inverter_input_efficiency_loss_daily
            #friendly_name: "Inverter Input Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_in = states('sensor.inverter_input_energy_daily')|float(0) %}
              {% set inv_in_with_loss = states('sensor.solar_energy_riemann_daily')|float(0) %}
              {{ inv_in - inv_in_with_loss }}
            availability: >-
              {{ (states('sensor.inverter_input_energy_daily')|is_number)
                  and (states('sensor.solar_energy_riemann_daily')|is_number) }}

          - name: inverter_battery_total_efficiency_loss_daily
            unique_id: inverter_battery_total_efficiency_loss_daily
            #friendly_name: "Inverter Battery Total Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_total_loss = states('sensor.inverter_efficiency_loss_daily')|float(0) %}
              {% set inv_in_loss = states('sensor.inverter_input_efficiency_loss_daily')|float(0) %}
              {{ inv_total_loss - inv_in_loss }}
            availability: >-
              {{ (states('sensor.inverter_efficiency_loss_daily')|is_number)
                  and (states('sensor.inverter_input_efficiency_loss_daily')|is_number) }}

          - name: inverter_battery_discharge_efficiency_loss_daily
            unique_id: inverter_battery_discharge_efficiency_loss_daily
            #friendly_name: "Inverter Battery Discharge Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% set status = states('sensor.inverter_battery_discharge_efficiency_loss_daily_persistent')|float(0) %}
              {% if bat_power < 0 %}
                {% set bat_total_loss = states('sensor.inverter_battery_total_efficiency_loss_daily')|float(0) %}
                {% set bat_in_loss = states('sensor.inverter_battery_charge_efficiency_loss_daily')|float(0) %}
                {% set bat_out_loss = (bat_total_loss - bat_in_loss)|float(0) %}
                {% if bat_out_loss > 0 %}
                  {{ bat_out_loss }}
                {% else %}
                  {{ status }}
                {% endif %}
              {% else %}
                {{ status }}
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_charge_discharge_power')|is_number)
                  and (states('sensor.inverter_battery_total_efficiency_loss_daily')|is_number)
                  and (states('sensor.inverter_battery_discharge_efficiency_loss_daily_persistent')|is_number) }}

          - name: inverter_battery_charge_efficiency_loss_daily
            unique_id: inverter_battery_charge_efficiency_loss_daily
            #friendly_name: "Inverter Battery Charge Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_power = states('sensor.battery_charge_discharge_power')|float(0) %}
              {% set status = states('sensor.inverter_battery_charge_efficiency_loss_daily')|float(0) %}
              {% set bat_out_loss = states('sensor.inverter_battery_discharge_efficiency_loss_daily')|float(0) %}
              {% if bat_power > 0 and bat_out_loss > 0 %}
                {% set bat_total_loss = states('sensor.inverter_battery_total_efficiency_loss_daily')|float(0) %}
                {% set bat_in_loss = (bat_total_loss - bat_out_loss)|float(0) %}
                {% if bat_in_loss > 0 %}
                  {{ bat_in_loss }}
                {% else %}
                  {{ status }}
                {% endif %}
              {% else %}
                {{ status }}
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_charge_discharge_power')|is_number)
                  and (states('sensor.inverter_battery_total_efficiency_loss_daily')|is_number)
                  and (states('sensor.inverter_battery_discharge_efficiency_loss_daily')|is_number) }}

          - name: battery_day_discharge_with_efficiency_loss
            unique_id: battery_day_discharge_with_efficiency_loss
            #friendly_name: "Battery discharge with Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_out = states('sensor.battery_day_discharge')|float(0) %}
              {% set bat_out_loss = states('sensor.inverter_battery_discharge_efficiency_loss_daily')|float(0) %}
              {% set bat_out_with_loss = (bat_out - bat_out_loss)|float(0) %}
              {% if bat_out_with_loss > 0 %}
                {{ bat_out_with_loss }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_day_discharge')|is_number)
                  and (states('sensor.inverter_battery_discharge_efficiency_loss_daily')|is_number) }}

          - name: battery_day_charge_with_efficiency_loss
            unique_id: battery_day_charge_with_efficiency_loss
            #friendly_name: "Battery charge with Efficieny loss - Daily"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_in = states('sensor.battery_day_charge')|float(0) %}
              {% set bat_in_loss = states('sensor.inverter_battery_charge_efficiency_loss_daily')|float(0) %}
              {% set bat_in_with_loss = (bat_in + bat_in_loss)|float(0) %}
              {% if bat_in_with_loss > 0 %}
                {{ bat_in_with_loss }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.battery_day_charge')|is_number)
                  and (states('sensor.inverter_battery_charge_efficiency_loss_daily')|is_number) }}
          #
          # ########## End: Solar Yield with Efficiency Loss ##########
          #
          # ########## Start: Energy Flows ##########
          # PV Yield Today (FusionSolar)                  : sensor.inverter_daily_solar_yield
          # PV Yield Total (FusionSolar)                  : sensor.inverter_total_yield
          # House Consumption Total (FusionSolar)         : sensor.house_consumption_energy_total
          # House Consumption Today (FusionSolar)         : sensor.house_consumption_energy_daily
          # House Consumption from PV Today (FusionSolar) :
          #
          ########## Energy Flow Card ##########
          # custom:system-energy-flow-card
          # https://github.com/Neuvidor/system-energy-flow-card
          #
          # solar                                         : sensor.solar_energy_riemann_daily
          # battery_consumption                           : sensor.battery_day_discharge_with_efficiency_loss
          # battery_production                            : sensor.battery_day_charge_with_efficiency_loss
          # battery_charge                                : sensor.battery_state_of_capacity
          # grid_consumption                              : sensor.power_meter_consumption_energy_daily
          # grid_production                               : sensor.power_meter_exported_energy_daily
          # house                                         : sensor.house_consumption_energy_daily
          # house_solar                                   : sensor.house_consumption_solar_energy_daily
          #

          - name: house_consumption_energy_total
            unique_id: house_consumption_energy_total
            #friendly_name: "Hausverbrauch Total"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_yield = states('sensor.inverter_total_yield')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported')|float(0) %}
              {% set grid_import = states('sensor.power_meter_consumption')|float(0) %}
              {{ (inv_yield - grid_export + grid_import)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_total_yield')|is_number)
                  and (states('sensor.power_meter_exported')|is_number)
                  and (states('sensor.power_meter_consumption')|is_number) }}

          - name: house_consumption_energy_daily
            unique_id: house_consumption_energy_daily
            #friendly_name: "Hausverbrauch daily"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_yield = states('sensor.inverter_daily_yield')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {% set grid_import = states('sensor.power_meter_consumption_energy_daily')|float(0) %}
              {{ (inv_yield - grid_export + grid_import)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number)
                  and (states('sensor.power_meter_consumption_energy_daily')|is_number) }}

          - name: house_consumption_solar_energy_total
            unique_id: house_consumption_solar_energy_total
            #friendly_name: "Hausverbrauch PV ohne Speicher und ohne Einspeisung"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set house_consumption = states('sensor.house_consumption_energy_total')|float(0) %}
              {% set bat_discharge = states('sensor.battery_total_discharge_with_efficiency_loss')|float(0) %}
              {% set grid_import = states('sensor.power_meter_consumption')|float(0) %}
              {{ (house_consumption - bat_discharge - grid_import)|float(0) }}
            availability: >-
              {{ (states('sensor.house_consumption_energy_total')|is_number)
                  and (states('sensor.battery_total_discharge_with_efficiency_loss')|is_number)
                  and (states('sensor.power_meter_consumption')|is_number) }}

          - name: house_consumption_solar_energy_daily
            unique_id: house_consumption_solar_energy_daily
            #friendly_name: "Hausverbrauch PV ohne Speicher und ohne Einspeisung"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_yield = states('sensor.inverter_daily_yield')|float(0) %}
              {% set bat_discharge = states('sensor.battery_day_discharge_with_efficiency_loss')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {% set house_consumption = (inv_yield - bat_discharge - grid_export)|float(0) %}
              {% if house_consumption > 0 %}
                {{ house_consumption }}
              {% else %}
                {{ 0.0 }}
              {% endif %}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.battery_day_discharge_with_efficiency_loss')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number) }}
          #
          # FusionSolar: PV Yield Today
          #
          # Log Errors: state class total_increasing, but its state is negative
          #
          # energy consumed by the inverter!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
          # PV yield = daily yield from inverter + battery day charge – battery day discharge – energy absorbed by inverter
          #
          # Includes also battery charge from the grid!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
          # energy left in the battery from yesterday !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
          #
          - name: inverter_daily_solar_yield
            unique_id: inverter_daily_solar_yield
            #friendly_name: "FusionSolar Tagesertrag Solar excl. Batterie"
            state_class: "total"
            device_class: "energy"
            unit_of_measurement: "kWh"
            icon: "mdi:solar-power"
            state: >-
              {% set inv_yield = states('sensor.inverter_daily_yield')|float(0) %}
              {% set bat_charge = states('sensor.battery_day_charge')|float(0) %}
              {% set bat_discharge = states('sensor.battery_day_discharge')|float(0) %}
              {% set solar_yield = (inv_yield - bat_discharge + bat_charge)|float(0) %}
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
          # For Battery Monitoring purpose only
          #
          - name: battery_remaining_energy
            unique_id: battery_remaining_energy
            #friendly_name: "Battery Remaining Energy"
            state_class: "total"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set bat_in = states('sensor.battery_total_charge')|float(0) %}
              {% set bat_out = states('sensor.battery_total_discharge')|float(0) %}
                {{ bat_in - bat_out }}
            availability: >-
              {{ (states('sensor.battery_total_charge')|is_number)
                  and (states('sensor.battery_total_discharge')|is_number) }}
          #
          # For Solar Yield - Self use
          # For Solar Yield - Self-Sufficiency
          #
          - name: inverter_yield_self_use_total
            unique_id: inverter_yield_self_use_total
            #friendly_name: "Eigenverbrauch - Total"
            state_class: "total_increasing"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield = states('sensor.inverter_total_yield')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported')|float(0) %}
              {{ (inv_yield - grid_export)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_total_yield')|is_number)
                  and (states('sensor.power_meter_exported')|is_number) }}

          - name: inverter_yield_self_use_daily
            unique_id: inverter_yield_self_use_daily
            #friendly_name: "Eigenverbrauch - Daily"
            state_class: "total_increasing"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield = states('sensor.inverter_daily_yield')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_daily')|float(0) %}
              {{ (inv_yield - grid_export)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_daily_yield')|is_number)
                  and (states('sensor.power_meter_exported_energy_daily')|is_number) }}

          - name: inverter_yield_self_use_weekly
            unique_id: inverter_yield_self_use_weekly
            #friendly_name: "Eigenverbrauch - Weekly"
            state_class: "total_increasing"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield = states('sensor.inverter_yield_weekly')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_weekly')|float(0) %}
              {{ (inv_yield - grid_export)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_weekly')|is_number)
                  and (states('sensor.power_meter_exported_energy_weekly')|is_number) }}

          - name: inverter_yield_self_use_monthly
            unique_id: inverter_yield_self_use_monthly
            #friendly_name: "Eigenverbrauch - Monthly"
            state_class: "total_increasing"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield = states('sensor.inverter_yield_monthly')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_monthly')|float(0) %}
              {{ (inv_yield - grid_export)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_monthly')|is_number)
                  and (states('sensor.power_meter_exported_energy_monthly')|is_number) }}

          - name: inverter_yield_self_use_yearly
            unique_id: inverter_yield_self_use_yearly
            #friendly_name: "Eigenverbrauch - Yearly"
            state_class: "total_increasing"
            device_class: energy
            unit_of_measurement: "kWh"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield = states('sensor.inverter_yield_yearly')|float(0) %}
              {% set grid_export = states('sensor.power_meter_exported_energy_yearly')|float(0) %}
              {{ (inv_yield - grid_export)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_yearly')|is_number)
                  and (states('sensor.power_meter_exported_energy_yearly')|is_number) }}
          #
          # For Solar Yield - Self-Sufficiency
          # For Gauge card
          #
          - name: house_autarkie_percentage_daily
            unique_id: house_autarkie_percentage_daily
            #friendly_name: "House Autarkie - Daily"
            state_class: "measurement"
            unit_of_measurement: "%"
            icon: mdi:solar-power
            state: >-
              {% set inv_yield_self_use = states('sensor.inverter_yield_self_use_daily')|float(0) %}
              {% set house_consumption = states('sensor.house_consumption_energy_daily')|float(0) %}
              {{ (inv_yield_self_use / house_consumption * 100)|float(0) }}
            availability: >-
              {{ (states('sensor.inverter_yield_self_use_daily')|is_number)
                  and (states('sensor.house_consumption_energy_daily')|is_number) }}
          #
          # ########## End: Energy Flows ##########
          #

    sensor:
      #
      # PV Panels Yield without Inverter Efficiency loss
      #
      - platform: integration
        name: inverter_input_energy_riemann
        unique_id: inverter_input_energy_riemann
        source: sensor.inverter_input_power
        unit_prefix: k
        round: 3
        method: left
      #
      # Solar Yield with Inverter Efficiency loss
      #
      - platform: integration
        name: solar_energy_riemann
        unique_id: solar_energy_riemann
        source: sensor.inverter_input_power_with_efficiency_loss
        unit_prefix: k
        round: 3
        method: left

    utility_meter:
      solar_energy_riemann_daily:
        unique_id: "solar_energy_riemann_daily"
        name: "solar_energy_riemann_daily"
        # friendly_name: 'solar_energy_riemann - Energy daily'
        source: sensor.solar_energy_riemann
        cycle: daily

      inverter_input_energy_total:
        unique_id: "inverter_input_energy_total"
        name: "inverter_input_energy_total"
        # friendly_name: 'inverter_input_energy - Energy Total'
        source: sensor.inverter_input_energy_riemann
      inverter_input_energy_daily:
        unique_id: "inverter_input_energy_daily"
        name: "inverter_input_energy_daily"
        # friendly_name: 'inverter_input_energy - Energy daily'
        source: sensor.inverter_input_energy_total
        cycle: daily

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

# Cards 

* card-mod 3
* custom:layout-card
* vertical-stack
* horizontal-stack
* custom:hourly-weather
* custom:power-flow-card-plus
* custom:system-energy-flow-card
* gauge
* custom:apexcharts-card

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

## Cards for Level Two

### First row

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:hourly-weather
        entity: weather.dwd_weather_raesfeld_ka_1h
        num_segments: '48'
        offset: '0'
        label_spacing: '2'
        icons: true
        show_wind: 'false'
        show_precipitation_amounts: false
        show_precipitation_probability: false
        name: ''
    layout:
      grid-template-columns: auto
      margin: 0px;
      padding: 0px;

### Second row

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:power-flow-card-plus
        title: Power Flow - Now
        min_flow_rate: 3
        max_flow_rate: 10
        watt_threshold: 7800
        kw_decimals: 3
        w_decimals: 0
        clickable_entities: true
        dashboard_link: /energy
        entities:
          home:
            entity: sensor.house_consumption_power
          solar:
            entity: sensor.inverter_input_power
          battery:
            entity: sensor.battery_charge_discharge_power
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
      - type: vertical-stack
        cards:
          - type: horizontal-stack
            cards:
              - type: gauge
                entity: sensor.inverter_internal_temperature
                name: Inverter Temp.
                min: 20
                max: 70
                needle: true
                segments:
                  - from: 20
                    color: green
                  - from: 55
                    color: yellow
                  - from: 60
                    color: orange
                  - from: 65
                    color: red
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 152px;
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
                  - from: 2800
                    color: green
                card_mod:
                  style:
                    .: |
                      ha-card {
                        width: 152px;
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
                        width: 152px;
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
                entity: sensor.house_autarkie_percentage_daily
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
                        width: 152px;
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
            card_mod:
              style: |
                ha-card {
                  width: 470px;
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
              show: true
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
                name: Batterie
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
                name: Load
                float_precision: 3
                type: line
                color: MediumAquaMarine
                opacity: 0.6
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
                name: Solar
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
                name: Forecast D1
                float_precision: 3
                extend_to: false
                color: grey
                opacity: 0.1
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
                name: Forecast D2
                float_precision: 3
                extend_to: false
                color: grey
                opacity: 0.1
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
                name: Forecast D3
                float_precision: 3
                extend_to: false
                color: grey
                opacity: 0.1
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
                name: Forecast D1
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_remaining_today
                yaxis_id: header_only
                name: Forecast D1 Remaining
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_tomorrow
                yaxis_id: header_only
                name: Forecast D2
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_forecast_d3
                yaxis_id: header_only
                name: Forecast D3
                color: grey
                show:
                  legend_value: true
                  in_header: true
                  in_chart: false
              - entity: sensor.solcast_api_last_polled
                yaxis_id: header_only
                name: Last update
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
                  width: auto;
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
        title: Energy Flow - Today
        entities:
          battery:
            consumption: sensor.battery_day_discharge_with_efficiency_loss
            production: sensor.battery_day_charge_with_efficiency_loss
          battery_charge: sensor.battery_state_of_capacity
          grid:
            consumption: sensor.power_meter_consumption_energy_daily
            production: sensor.power_meter_exported_energy_daily
          solar: sensor.solar_energy_riemann_daily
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
      grid-template-columns: 365px auto 365px
      margin: 0px;
      padding: 0px;

### Third row

    type: custom:layout-card
    layout_type: custom:grid-layout
    cards:
      - type: custom:apexcharts-card
        chart_type: radialBar
        header:
          show: true
          show_states: true
          colorize_states: true
          title: Solar Yield - Self use
        apex_config:
          chart:
            height: 260px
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
            name: Yearly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_yearly'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_yearly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_monthly
            name: Monthly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_monthly'].state;
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_monthly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_weekly
            name: Weekly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield = hass.states['sensor.inverter_yield_weekly'].state; let
              inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_weekly'].state;
              return(inv_yield_self_use / inv_yield * 100);
          - entity: sensor.inverter_yield_self_use_daily
            name: Daily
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
              height: 320px !important;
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
            height: 260px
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
            name: Yearly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_yearly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_yearly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_monthly
            name: Monthly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_monthly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_monthly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_weekly
            name: Weekly
            unit: '%'
            float_precision: 1
            transform: >
              let inv_yield_self_use =
              hass.states['sensor.inverter_yield_self_use_weekly'].state; let
              house_consumption =
              hass.states['sensor.house_consumption_energy_weekly'].state;
              return(inv_yield_self_use / house_consumption * 100);
          - entity: sensor.inverter_yield_self_use_daily
            name: Daily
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
              height: 320px !important;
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
          title: Solar Yield - Usage Today
        apex_config:
          chart:
            height: 240px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.solar_energy_riemann_daily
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
          - entity: sensor.battery_day_charge_with_efficiency_loss
            name: Battery-In
            color: '#f06292'
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 320px !important;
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
          title: House - Consumption Today
        apex_config:
          chart:
            height: 240px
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
          - entity: sensor.battery_day_discharge_with_efficiency_loss
            name: Battery-Out
            color: '#f06292'
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 320px !important;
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
          title: Inverter - Input/Output Daily
        apex_config:
          chart:
            height: 240px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.inverter_input_energy_daily
            name: Inv-In
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.battery_day_discharge
            name: Bat-Out
            color: MediumAquaMarine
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
          - entity: sensor.inverter_efficiency_loss_daily
            name: Inv-Loss
            color: red
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 295px !important;
              height: 320px !important;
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
          title: Inverter - Efficieny loss Daily
        apex_config:
          chart:
            height: 240px
          legend:
            show: false
          dataLabels:
            enabled: true
            formatter: |
              EVAL:function(value) {
                return value.toFixed(1) + "%";
              }
        series:
          - entity: sensor.inverter_efficiency_loss_daily
            name: Total
            color: '#ff9800'
            float_precision: 2
            show:
              in_chart: false
          - entity: sensor.inverter_battery_discharge_efficiency_loss_daily
            name: Bat-Out
            color: MediumAquaMarine
            float_precision: 2
          - entity: sensor.inverter_battery_charge_efficiency_loss_daily
            name: Bat-In
            color: '#f06292'
            float_precision: 2
          - entity: sensor.inverter_input_efficiency_loss_daily
            name: Inv-In
            color: '#ff9800'
            float_precision: 2
        card_mod:
          style: |
            ha-card {
              width: 265px !important;
              height: 320px !important;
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
