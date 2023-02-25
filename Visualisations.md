By using ApexCharts, you can create some fancy visualisations

# 24 hour overview

![image](https://user-images.githubusercontent.com/2150060/158994603-b0eea99c-7028-4417-ade7-137c5eecdf2b.png)

**Source:**
```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Power
  show_states: true
  colorize_states: true
all_series_config:
  type: area
  opacity: 0.1
  stroke_width: 1
  group_by:
    func: last
    duration: 5m
series:
  - entity: sensor.inverter_input_power
    color: lightgreen
  - entity: sensor.inverter_active_power
    color: blue
  - entity: sensor.battery_charge_discharge_power
    name: Battery Charge
    transform: return Math.max(0,x);
    color: orange
  - entity: sensor.battery_charge_discharge_power
    name: Battery Discharge
    color: '#800080'
    transform: return -Math.min(0,x);
  - entity: sensor.power_meter_active_power
    name: Grid Export
    transform: return Math.max(0,x);
    color: lime
  - entity: sensor.power_meter_active_power
    name: Grid Import
    color: red
    transform: return -Math.min(0,x);
```

# 24 hour battery charge/discharge

![image](https://user-images.githubusercontent.com/2150060/158994735-0a2e211a-ea23-4d35-9a97-f6ea138e3387.png)


**Source**:
```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Battery Status
  show_states: true
  colorize_states: true
all_series_config:
  type: area
  opacity: 0.1
  stroke_width: 1
  group_by:
    func: avg
    duration: 15m
  show:
    in_header: false
series:
  - entity: sensor.battery_state_of_capacity
    type: line
    yaxis_id: pct
    opacity: 1
    stroke_width: 3
    group_by:
      func: last
      duration: 15m
    show:
      in_header: true
  - entity: sensor.battery_charge_discharge_power
    name: Battery Charge
    transform: return Math.max(0,x);
    color: darkgreen
    yaxis_id: watts
  - entity: sensor.battery_charge_discharge_power
    name: Battery Discharge
    color: '#800080'
    transform: return -Math.min(0,x);
    yaxis_id: watts
yaxis:
  - id: pct
    show: true
    opposite: true
    decimals: 0
    max: 100
    min: 15
  - id: watts
    show: true
    decimals: 0
    align_to: 250
```
