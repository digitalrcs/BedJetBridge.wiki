# Architecture

## Topology

The bridge is intentionally small:

- **ESP32 Bridge**: Matter device + HTTP client
- **BedJetWebSchedule**: HTTP server + BLE controller
- **BedJet**: BLE peripheral

```
Matter controller
    |
    v
ESP32 BedJet Matter Bridge  ----HTTP---->  BedJetWebSchedule  ----BLE----> BedJet
    ^
    |
  Poll /api/state
```

## Runtime loop

At a high level the main loop does 4 things:

1. Serve HTTP (setup portal or status endpoints)
2. Detect Matter attribute writes from controllers (by comparing cached vs current)
3. Execute at most one queued command via HTTP POST to BedJetWebSchedule
4. Poll `/api/state` and synchronize BedJet state back into Matter

### Polling strategy

Polling is **adaptive** to keep voice assistants responsive while minimizing network chatter:

- **Idle:** every **30s** (`POLL_IDLE_MS`)
- **After a command:** every **5s** for **60s** (`POLL_ACTIVE_MS` / `POLL_ACTIVE_FOR_MS`)

## Module layout

This project is a split Arduino sketch to keep diffs reviewable and debugging sane.

| File | Responsibility |
|---|---|
| `BedJetMatterBridge.ino` | Thin wrapper calling `App::setup()` / `App::loop()` |
| `App.{h,cpp}` | Boot flow, Wi-Fi event logging, orchestrates polling + command processing |
| `Globals.{h,cpp}` | Global state, constants, polling config |
| `ConfigPortal.{h,cpp}` | Preferences load/save, SoftAP setup portal, STA connect + fallback |
| `HttpUtil.{h,cpp}` | Minimal HTTP GET/POST helpers with timeouts and retries |
| `BedJetClient.{h,cpp}` | BedJetWebSchedule client, status parsing, command queue |
| `MatterIntegration.{h,cpp}` | Matter endpoints initialization and controller-write detection |
| `StatusWeb.{h,cpp}` | Minimal port-80 status page and `/button` helper endpoint |
| `Utils.{h,cpp}` | URL normalization, temperature conversion, fan %<->step mapping |

## Data ownership & synchronization

- **BedJet is the source of truth** for:
  - current mode
  - air temperature
  - target temperature
  - fan percent

- Matter attributes are updated from BedJet state during the `/api/state` poll.

- When a controller writes a Matter attribute, the bridge translates it into a **single pending command** (`PendingCmd`) to BedJetWebSchedule.

### Why "poll Matter getters" instead of callbacks

The Arduino Matter API used here exposes state via getters/setters but does not provide a consistent callback mechanism across controllers.

So the bridge uses a robust pattern:

- cache last observed Matter attribute values
- compare current values each loop
- on change, enqueue a command

This is resilient to controller behavior differences and keeps the logic straightforward.
