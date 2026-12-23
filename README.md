# SolarEdge peak shaving for Home Assistant

🇳🇱 [Nederlandstalige uitleg](README.nl.md)

Keep your grid import below a chosen limit by letting a **SolarEdge home battery** cover the peaks.
Built for the Belgian capacity tariff (monthly 15-minute peak), but it works for any "don't pull more
than X W from the grid" goal.

It is a single Home Assistant [package](https://www.home-assistant.io/docs/configuration/packages/)
plus an optional dashboard view.

## How it works

```
needed discharge = house consumption (1-min average) − max grid power − PV production
```

- Every 10 s an automation sets the SolarEdge **discharge limit** to that value (0 … battery max).
- A **deadband** (150 W) and a **minimum interval** (60 s) avoid flooding the inverter with Modbus writes.
- Below the **minimum SOC** the battery is not discharged.
- When peak shaving is switched **off**, the discharge limit goes back to the maximum (also after a restart),
  so the battery works normally again.

## Requirements

- [SolarEdge Modbus Multi](https://github.com/WillCodeForCats/solaredge-modbus-multi) with
  *Power Control Options → Storage Control* enabled (gives `number.solaredge_i1_storage_discharge_limit`)
- A house consumption sensor and a PV production sensor in W
- Optional for the dashboard: a P1 meter with the 15-minute average and monthly peak
  (e.g. HomeWizard P1 in Belgium)

## Installation

1. Enable packages once in `configuration.yaml` (under your **existing** `homeassistant:` key):

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copy [`packages/solaredge_peakshaving.yaml`](packages/solaredge_peakshaving.yaml) to `/config/packages/`.
3. Change the lines marked `ADJUST`:
   - `sensor.solar_house_consumption_w` → your house consumption sensor
   - `sensor.solar_panel_production_w` → your PV production sensor
   - `5000` → the maximum discharge power of your battery
4. *Developer tools → YAML → Check configuration*, then restart.
5. Optional: add [`dashboards/piekregeling_view.yaml`](dashboards/piekregeling_view.yaml) as a new view
   (*edit dashboard → + → ⋮ → Edit in YAML*) and adjust the P1 sensor names at the top.
6. Set **Max netvermogen** (e.g. a bit below the peak you want to stay under) and **Minimale SOC**,
   then switch **Piekregeling** on.

> Already have `input_number:`, `template:` or `automation:` in `configuration.yaml`? That is fine with a
> package – it merges. Pasting these blocks directly next to your own would silently override them.

## Entities

| Entity | |
|---|---|
| `input_boolean.wintermodus_batterij` | peak shaving on/off |
| `input_number.max_netvermogen` | grid limit (W) |
| `input_number.batterij_soc_min` | do not discharge below this SOC |
| `sensor.huisverbruik_gemiddeld_1m` | 1-minute average house consumption |
| `sensor.batterij_discharge_berekend` | requested discharge (W) |
| `sensor.batterij_debug` | all inputs as attributes, for the debug card |

## Tuning

In the automation (`variables:`): `drempel` (deadband, W), `min_interval` (s), `max_ontlading` (W).
A smaller deadband / interval reacts faster but writes more often to the inverter.

## Related

- [Solaredge-AC-night-charge](https://github.com/Hanzzzie85/Solaredge-AC-night-charge) – charge the battery
  from the grid at night or during a cheap hour, without exceeding a grid limit.

MIT license. Use at your own risk; not affiliated with SolarEdge.
