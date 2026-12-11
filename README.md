# Victron to Solis Modbus TCP Proxy

A Node-RED based, read-only virtual Solis S6-EH3P Modbus TCP server using telemetry from a Victron GX device.

The project translates live Victron system measurements into Solis-compatible Modbus registers. This allows external systems that expect a Solis inverter to read selected energy data from a Victron installation.

## Features

- Emulates a Solis S6-EH3P Modbus TCP device.
- Runs directly on a Victron GX device using Node-RED.
- Modbus TCP server on port `1502`.
- Read-only implementation: write requests are rejected.
- Supports single-phase and three-phase LV configurations.
- Selectable inverter type:
  - `2030` – Single-phase LV hybrid
  - `2050` – Three-phase LV hybrid
- Provides battery power, battery state of charge, grid power, PV power and home consumption.
- Supports multiple AC and DC PV sources.
- Combines available home-consumption phase measurements.
- Handles missing or stale telemetry without treating optional sources as zero.
- Uses a synthetic device serial number.
- Daily PV energy is explicitly reported as unavailable.

## Architecture

Victron GX telemetry is collected through Node-RED input nodes and stored in a time-limited cache.

The Modbus server exposes the cached measurements through a virtual Solis register map.

```text
Victron GX services
        |
        v
Node-RED telemetry inputs
        |
        v
Telemetry cache
        |
        v
Solis register mapping
        |
        v
Modbus TCP server :1502
        |
        v
External Modbus client
```

Requirements

- Victron GX device (Cerbo GX or compatible device)
- Venus OS with Node-RED support
- Node-RED enabled
- Node-RED Dashboard 2.0 (@flowfuse/node-red-dashboard)
- Modbus TCP client
- Network connectivity between the GX device and the Modbus client
- The dashboard interface requires Node-RED Dashboard 2.0. The flow uses Dashboard 2.0 nodes and is not compatible with the legacy Node-RED Dashboard 1.x.
 [Node-RED Dashboard 2.0 (FlowFuse)](https://dashboard.flowfuse.com/getting-started)

## Installation

1. Enable Node-RED on the Victron GX device.
2. Open the Node-RED editor.
3. Import the flow JSON from the `flows` directory.
4. Deploy the flow.
5. Configure the inverter type:
   - `2030` for single-phase LV
   - `2050` for three-phase LV
6. Allow the telemetry cache to populate.
7. Connect your Modbus TCP client to the GX device on port `1502`.

**Important:** Make sure port `1502` is available and reachable from the client network.

## Modbus configuration

| Setting | Value |
|---|---|
| Protocol | Modbus TCP |
| Port | 1502 |
| Device emulation | Solis S6-EH3P |
| Access | Read-only |
| Holding registers | Function code 03 |
| Input registers | Function code 04 |

Function codes 03 and 04 expose the same telemetry for compatibility.

## Register map

| Register | Description |
|---|---|
| 33000 | Product model code |
| 33004–33019 | Device serial number |
| 33029–33030 | Lifetime PV energy |
| 33035 | Daily PV energy (unavailable, returns 0) |
| 33057–33058 | Total PV power |
| 33067 | Rated apparent power |
| 33121 | Operating status |
| 33135 | Battery direction |
| 33139 | Battery state of charge |
| 33146–33147 | Home load power |
| 33149–33150 | Battery power |
| 33263–33264 | Grid power |
| 35000 | Inverter type selection |

32-bit values use high-word-first register order.

See `docs/register-map.md` for additional details and scaling information.

## Power conventions

The proxy translates Victron power signs to the expected Solis conventions:

- Grid: positive means export, negative means import.
- Battery: positive means charging, negative means discharging.
- Battery direction: `0` = charging, `1` = discharging.

## Data availability

Measurements are considered valid only while fresh.

- Missing or stale PV sources are ignored.
- Available PV sources are combined.
- Available home-consumption phases are combined.
- Missing or stale required measurements are marked unavailable internally.
- Daily PV energy is not calculated or estimated.

## Limitations

This is a compatibility proxy, not an actual Solis inverter.

Register scaling, client compatibility and device identification should be validated against the intended Modbus client and Solis documentation.

The implementation is provided as-is. Always test it in a non-critical environment before relying on its measurements.

## Project status

Experimental. Tested on a Victron GX / Venus OS environment. Compatibility with other Modbus clients may vary.

## License

MIT License (see `LICENSE`).
