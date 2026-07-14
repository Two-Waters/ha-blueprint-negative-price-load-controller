# Negative-Price Load Controller

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTwo-Waters%2Fha-blueprint-negative-price-load-controller%2Fblob%2Fmain%2Fnegative_price_load_controller.yaml)

A Home Assistant automation blueprint by Jay Birkett.

Turns selected switch loads on while a numeric electricity price is below the configured threshold and optional conditions are satisfied. Loads turn off when the price recovers, a gate condition fails, or the rate sensor is unavailable.
A five-minute watchdog and Home Assistant start synchronisation prevent stale load states when a price transition was missed. Use only loads this automation is allowed to turn off; it intentionally owns both directions.

## Requirements

- Home Assistant 2024.10.0 or newer

## Installation

Click the import badge above, or import manually:

**Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:

```
https://github.com/Two-Waters/ha-blueprint-negative-price-load-controller/blob/main/negative_price_load_controller.yaml
```

Alternatively, copy `negative_price_load_controller.yaml` into `config/blueprints/automation/two_waters/`.

## Inputs

| Input | Description | Default |
|---|---|---|
| Current electricity price sensor | Numeric current import price, such as an Octopus Agile current-rate sensor. | **required** |
| Activation price threshold | Loads run only while the current price is strictly below this value. | 0 |
| Controlled loads | Switch targets this automation is authorised to turn both on and off. | **required** |
| Additional enable conditions | Optional conditions that gate the ON state. Failed conditions force the loads off. | [] |

## License

MIT — see [LICENSE](LICENSE).
