# Modbus Register Map

This document describes the Modbus register mapping exposed by the Victron to Solis Modbus TCP Proxy.

The proxy emulates selected registers of a Solis S6-EH1P or S6-EH3P inverter using live measurements from a Victron GX device.

## General information

| Property | Value |
|---|---|
| Protocol | Modbus TCP |
| TCP port | 1502 |
| Device | Virtual Solis S6-EH1P / S6-EH3P |
| Function code 03 | Holding registers |
| Function code 04 | Input registers |
| Register addressing | Decimal |
| 32-bit word order | High word first |
| Access | Read-only |

Function codes 03 and 04 expose the same measurements for compatibility.

## Register overview

| Register | Data type | Description | Source |
|---|---|---|---|
| 33000 | UINT16 | Product model code | Fixed value: 0 |
| 33004–33019 | ASCII | Device serial number | Synthetic serial |
| 33029–33030 | UINT32 | Lifetime PV energy | Combined available PV energy counters |
| 33035 | UINT32 | Daily PV energy | Unavailable; always 0 |
| 33057–33058 | UINT32 | Total PV power | Combined AC and DC PV power |
| 33067 | UINT32 | Rated apparent power | Fixed value: 0 |
| 33121 | UINT16 | Operating status | Fixed value: 0 |
| 33135 | UINT16 | Battery direction | 0 = charging, 1 = discharging |
| 33139 | UINT16 | Battery state of charge | Victron battery SOC |
| 33146–33147 | UINT32 | Home load power | Combined available consumption phases |
| 33149–33150 | INT32 | Battery power | Victron battery power, sign converted |
| 33263–33264 | INT32 | Grid power | Victron grid power, sign converted |
| 35000 | UINT16 | Inverter type | 2030 or 2050 |

## Power sign conventions

The proxy converts Victron power values to the Solis-compatible sign convention.

| Measurement | Positive value | Negative value |
|---|---|---|
| Grid power | Export | Import |
| Battery power | Charging | Discharging |

Battery direction register:

- `0` = Charging
- `1` = Discharging

## Inverter type selection

Register 35000 identifies the configured inverter type.

| Value | Inverter model | Description |
|---|---|---|
| 2030 | Solis S6-EH1P | Single-phase LV hybrid |
| 2050 | Solis S6-EH3P | Three-phase LV hybrid |

The default configuration is `2050`.

The selected inverter model is also used in the device identification responses.

## Data handling

### PV power

Total PV power is calculated by adding all available, fresh PV sources:

- AC PV inverter 1
- AC PV inverter 2
- DC solar charger 1
- DC solar charger 2

Missing or stale sources are ignored. A valid measurement of 0 W is accepted.

### Lifetime PV energy

Lifetime PV energy is the sum of the available AC and DC PV energy counters.

### Daily PV energy

Daily PV energy is not available from the configured Victron measurement sources.

The proxy deliberately returns 0 instead of estimating daily energy from lifetime counters.

### Home load

Home load is calculated by adding all valid and fresh Victron consumption measurements:

- L1
- L2
- L3

Missing or stale phases are ignored.

### Measurement freshness

Measurements are considered fresh for a maximum of 30 seconds.

Unavailable measurements are not treated as valid measurements.

## Data representation

- `UINT16`: Unsigned 16-bit integer.
- `UINT32`: Unsigned 32-bit integer.
- `INT32`: Signed 32-bit integer.
- `ASCII`: ASCII character data.

32-bit values are transmitted high word first.

**Important:** Register scaling and units must be verified against the intended Solis client implementation. This document describes the values exposed by this proxy, not a guarantee of full Solis protocol compliance.
