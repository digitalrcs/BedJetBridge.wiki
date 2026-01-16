# Troubleshooting

## Wi‑Fi

### Device never joins Wi‑Fi

- Force setup portal:
  - hold **BOOT** while powering on
- Verify credentials and watch Serial for:
  - `DISCONNECTED reason=<code>`
  - `GOT_IP <ip>`

### Connects sometimes / weak signal

- The firmware retries for up to ~30s at boot.
- Check RSSI printed on successful connection.
- Consider moving the ESP32 or AP, or adding a closer AP.

## BedJetWebSchedule connectivity

### Can pair Matter but commands do nothing

Common causes:

- Base URL incorrect
- BedJetWebSchedule not reachable from the bridge

Checks:

1. From another device, load:
   - `http://<bedjetwebschedule-ip>/api/state`
2. From the bridge status page (`http://<bridge-ip>/`), confirm the base URL.

### `/api/state` is reachable but parsing fails

The bridge requires `status_summary` with tokens:

- `mode=`
- `fan=`
- `target=`
- `air=` (optional)

If BedJetWebSchedule changed that format, the bridge won’t sync correctly.

## BLE issues

### BLE not connected

The bridge will attempt:

- `POST /api/ble/connect`

If it still fails:

- BedJetWebSchedule may be out of BLE range
- BedJet may be paired to another controller
- BedJetWebSchedule may not be running or is crashed

## Matter issues

### Pairing fails / stuck

- Ensure your controller/hub is on the same network.
- Use the pairing code printed on Serial and shown on `http://<bridge-ip>/`.
- If previously paired and you want to start over:
  - hold **BOOT** for ~5 seconds while running (decommission + reboot)

### Thermostat tile behaves oddly (setpoints, deadband)

Some controllers enforce thermostat deadband constraints.

The bridge tries to keep setpoints consistent when syncing BedJet state back into Matter.
If your controller still complains, capture:

- the Serial log around the poll
- the exact `status_summary` string

## Logging tips

- Serial Monitor: **115200**
- Look for key prefixes:
  - `[WIFI]` events
  - `[POLL]` state sync
  - `[MATTER->]` controller writes
  - `[CMD]` command execution
  - `[HTTP]` POST details

## “Nuclear options”

- Force setup portal: BOOT held at power-on
- Decommission Matter: BOOT held ~5 seconds while running
