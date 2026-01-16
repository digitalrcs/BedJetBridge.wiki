# Matter Behavior & Mappings

This page documents how the bridge maps Matter attributes to BedJetWebSchedule commands and how it synchronizes BedJet state back to Matter.

## Endpoints exposed

The bridge exposes **two Matter endpoints**:

- **Thermostat** (`MatterThermostat`)
- **Fan** (`MatterFan`)

`Matter.begin()` is called after both endpoints are initialized.

## Thermostat mapping

### Matter thermostat modes -> BedJet buttons

| Matter mode | BedJet button | Notes |
|---|---|---|
| OFF | `OFF` | turns BedJet off |
| HEAT | `HEAT` | target temp set via `temp=` |
| COOL | `COOL` | target temp set via `temp=` |
| EMERGENCY_HEAT | `EXT-HEAT` | mapped explicitly |
| Other (AUTO/FAN_ONLY/DRY/...) | `OFF` | conservative fallback |

### Setpoint writes

Controllers commonly write setpoints rather than mode. The bridge treats a setpoint write as intent to run the corresponding mode:

- **Heating setpoint write**
  - enqueues `HEAT`
  - enqueues `TempF=<value>`

- **Cooling setpoint write**
  - enqueues `COOL`
  - enqueues `TempF=<value>`

Temperature range is clamped to the BedJet limits: **62–110°F**.

### Deadband handling

When syncing BedJet state back into Matter, the bridge updates setpoints in a way that respects the thermostat deadband:

- If BedJet is cooling: ensures `heat <= cool - deadband`
- If BedJet is heating/ext-heat/turbo: ensures `cool >= heat + deadband`

This avoids controllers rejecting updates when they expect consistent setpoints.

## Fan mapping

### Percent -> BedJet fan step

BedJet uses **fan steps 0–19**. Matter uses **0–100%**.

The bridge maps with a rounded linear conversion:

```
step = round((pct / 100.0) * 19)
```

- 0% -> step 0
- 100% -> step 19

### Fan OFF behavior

If a controller sets the fan endpoint to OFF or sets speed to 0%:

- the bridge enqueues BedJet `OFF`
- the bridge also updates the fan endpoint locally to keep controllers consistent

### Fan ON with no speed

Some controllers toggle ON/OFF without immediately sending a percent.

- If the controller turns the fan endpoint ON, the bridge leaves the speed unchanged.
- If a percent write follows, it will be applied.

## Default mode when BedJet is OFF

If BedJet is currently OFF (or unknown) and the controller sets a **non-zero fan** or **a temperature**, BedJet needs a mode to apply that change.

The bridge uses a configured default:

- `HEAT` (default)
- or `COOL`

Configured via the setup portal as: **Default mode when OFF and you set temp/fan > 0**.

## State synchronization

The bridge polls `GET /api/state` and parses `status_summary`:

- mode (`heat`, `cool`, `ext-heat`, `turbo`, `dry`, `off`)
- fan percent
- target temp
- air temp

It then updates:

- thermostat mode
- local temperature (from `air=` when present)
- setpoints (from `target=`)
- fan percent + fan on/off

### Suppressing feedback loops

While updating Matter from BedJet poll results, the bridge sets a flag (`gSuppressMatterUpdate`) so it does **not** interpret those updates as controller writes.

This prevents an infinite “write-back” loop.

## Commissioning behavior

- If not commissioned, the manual pairing code is printed periodically on Serial.
- Commissioning state is shown on the status page (`/`).

