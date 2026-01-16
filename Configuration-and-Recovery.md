# Configuration & Recovery

## Configuration storage

Configuration is stored in **ESP32 NVS** using `Preferences` under the namespace:

- `bjbridge`

Keys:

- `ssid` - Wi‑Fi SSID
- `pass` - Wi‑Fi password
- `base` - BedJetWebSchedule base URL (normalized)
- `defmode` - default mode when BedJet is OFF and you set temp/fan > 0 (`HEAT` or `COOL`)

## When the setup portal starts

The device starts the setup portal if:

- SSID is missing
- Base URL is missing
- **BOOT** is held low at power-on

In this mode the ESP32 runs a SoftAP:

- SSID: `BedJetBridge-XXXX` (based on MAC)
- IP: `192.168.4.1`
- Portal URL: `http://192.168.4.1/`

## STA connect behavior

On normal boot:

1. SoftAP is stopped (if previously in AP mode)
2. `WiFi.mode(WIFI_STA)`
3. Attempt connect for ~30s
4. If it fails, fall back to SoftAP setup portal

### Wi‑Fi event logging

The firmware logs key STA events to Serial:

- STA_CONNECTED
- GOT_IP (prints IP)
- DISCONNECTED (prints disconnect reason)

These are helpful when you have a “connects sometimes” situation.

## Recovery controls

### Force setup portal (field-safe)

Hold **BOOT** while powering on.

Use this if:

- Wi‑Fi credentials changed
- base URL changed
- the device is in a bad commissioning state and you want to inspect settings

### Matter decommission (factory reset for Matter)

Hold **BOOT** for ~5 seconds while the device is running.

What happens:

1. The firmware calls `Matter.decommission()`
2. Waits briefly
3. Reboots

This clears commissioning state so you can re-pair.

## Notes for different ESP32 boards

Some boards use a different GPIO for the BOOT/PROG button.

You can override `BOOT_PIN`:

- via a build flag
- or by defining it before including `Globals.h`

Default is GPIO 0.
