# Modbus Register Map

This document describes the register mapping implemented by the V3.7 Node-RED flow. It emulates selected Solis S6-EH1P / S6-EH3P registers using Victron GX measurements. It is a virtual interface and does not communicate with a physical Solis inverter.

## General information

| Property | Implementation |
|---|---|
| Protocol | Modbus TCP |
| TCP port | 1502 |
| Register addressing | Decimal |
| Function codes | 1, 2, 3, 4, 5, 6, 8, 15, 16, 17, 22, 23, 43 |
| FC3 / FC4 | Same register values |
| 32-bit word order | High word first |
| Writes | Virtual register/coil storage only; never forwarded to Victron |
| Protected addresses | 33000–35999 and 43019 |

The server supports read/write function codes. Writes affect only virtual storage. Protected telemetry/identity registers and register 43019 cannot be overwritten. Writes are logged. Unsupported registers return zero unless stated otherwise.

## Telemetry and identification registers

| Register | Type | Description | Implementation |
|---|---|---|---|
| 33000 | UINT16 | Product model number | Fixed 0 |
| 33001 | UINT16 | DSP firmware major | Simulated 15 (0x0F) |
| 33002 | UINT16 | HMI firmware major | Simulated 79 (0x4F) |
| 33003 | UINT16 | Protocol version | Fixed 0 |
| 33004–33019 | ASCII | Serial number | eth0 MAC formatted as S2WLST + MAC without colons; fallback S2WLSTFAKE001 |
| 33021 | UINT16 | DSP firmware subversion | Simulated 162 (0xA2) |
| 33029–33030 | UINT32 | Lifetime PV energy | Not populated by the V3.6 register-map function; reads as 0 |
| 33057–33058 | UINT32 | Total PV power | Sum of available fresh AC/DC PV sources, smoothed with a 10-second time-based EMA; watts, high word first |
| 33067 | UINT16 | Rated apparent power | Raw Victron nominal inverter power in watts divided by 10; one register count represents 10 W |
| 33069 | UINT16 | HMI firmware subversion | Simulated 3 |
| 33070 | UINT16 | Warning/fault | Fixed 0 |
| 33121 | UINT16 | Battery operating status | 1 when fresh battery power and SOC are both available; else 0 |
| 33135 | UINT16 | Battery direction | 0 = non-negative/charging; 1 = discharging |
| 33139 | UINT16 | Battery SOC | Victron SOC, percent |
| 33140 | UINT16 | Battery SOH | Configured value; default 100% |
| 33141 | UINT16 | Battery voltage | Victron voltage × 100; 0.01 V/count |
| 33146–33147 | UINT32 | Home load | Sum of available fresh L1/L2/L3 measurements, smoothed with a 3-second time-based EMA; watts, high word first |
| 33149–33150 | INT32 | Battery power | Victron sign: positive charging, negative discharging |
| 33263–33264 | INT32 | Grid power | Victron sign inverted: positive export, negative import |
| 34502 | UINT16 | Remote Dispatch capability | Fixed 0xAA55 |
| 34503 | UINT16 | Remote Dispatch version | Fixed 1 |
| 34504 | UINT16 | Remote Dispatch status | 2 when virtual register 44100 = 1; else 0 |
| 35000 | UINT16 | Inverter type | 2030 = single-phase; 2050 = three-phase |
| 43010 | UINT16 | Maximum battery SOC | Fixed 100% |
| 43011 | UINT16 | Minimum battery SOC | Cached Victron BatteryLife minimum SOC; default 10% |
| 43019 | UINT16 | Battery rated capacity | Victron capacity in Ah; protected from writes |

Firmware and identity fields are simulated, not read from a physical Solis inverter.

## Device identification

FC17 Report Slave ID returns Solis S6-EH1P when phase type is 2030 and Solis S6-EH3P otherwise.

FC43 / MEI 14 returns vendor Ginlong, the configured virtual model, and revision 1.0.

## Power sign conventions

| Measurement | Positive | Negative |
|---|---|---|
| Grid power in Solis registers | Export | Import |
| Battery power | Charging | Discharging |

The flow inverts the Victron grid-power sign when creating registers 33263–33264. Battery power is passed through with the Victron sign.

## Phase and inverter type

The flow reads VE.Bus /Ac/NumberOfPhases. One phase maps to 2030 (Solis S6-EH1P); three phases maps to 2050 (Solis S6-EH3P). Missing or invalid phase data defaults to three-phase.

## Measurement sources and freshness

Measurements are cached with timestamps and are considered fresh for 30 seconds. Stale values are not used by the register-map builder.

| Measurement | Service and D-Bus path in supplied flow |
|---|---|
| Grid power | com.victronenergy.grid/30 (EM540 Grid) — /Ac/Power |
| AC PV 1 / 2 | com.victronenergy.pvinverter/20 and /21 — /Ac/Power |
| DC PV 1 / 2 | com.victronenergy.solarcharger/277 and /278 — /Yield/Power |
| AC PV lifetime energy | PV inverter services — /Ac/Energy/Forward |
| DC PV lifetime energy | Solar charger services — /Yield/System |
| Battery SOC | com.victronenergy.system — /Dc/Battery/Soc |
| Battery power | com.victronenergy.battery/512 — /Dc/0/Power |
| Home consumption | com.victronenergy.system — /Ac/Consumption/L1/Power, L2/Power, L3/Power |
| Battery voltage | com.victronenergy.system — /Dc/Battery/Voltage |
| Battery capacity | com.victronenergy.system — /Dc/Battery/Capacity |
| Battery SOH | com.victronenergy.battery/512 — /Soh |
| Minimum SOC | com.victronenergy.settings — /Settings/CGwacs/BatteryLife/MinimumSocLimit |
| Phase count | com.victronenergy.vebus/276 — /Ac/NumberOfPhases |
| RatedPower source | com.victronenergy.vebus/276 — /Ac/Out/NominalInverterPower |
| AC input current limit | com.victronenergy.settings — /Settings/CGwacs/AcInputLimit |
| AC export current limit | com.victronenergy.settings — /Settings/CGwacs/AcExportLimit |
| MultiPlus GridLimit fallback | com.victronenergy.vebus/276 — /Ac/In/1/CurrentLimit |

Service instance numbers are those in the exported flow and can differ between installations. Check actual Venus OS services and paths when adapting the flow.

The builder calculates PV power from whichever fresh AC/DC sources are available and sums whichever fresh L1/L2/L3 measurements are available for home load. PV power is written to registers 33057–33058 and home load to 33146–33147. PV uses a 10,000 ms time constant and home load uses a 3,000 ms time constant. The first valid sample initializes the filter directly; subsequent samples update it using the elapsed time since the previous filter update. If no fresh source is available for a value, its filter state is cleared and the register is written as 0 until valid data returns. The rounded filtered values are exposed as `solis_view.pv` and `solis_view.load`; raw values are retained as `solis_view.pvRaw` and `solis_view.loadRaw`. These filters only affect the telemetry register map. The Tibber ESS controller reads raw cached PV and household measurements directly, so its control calculations are not smoothed by these filters. Lifetime PV energy (`kwh`) remains available only in the internal `solis_view`; registers 33029–33030 are not populated and read as 0.

## Remote Dispatch registers (44100–44199)

The Remote Dispatch area is virtual storage. Modbus writes update Node-RED flow context and selected values are interpreted by the separate Tibber Battery Control function.

Initial defaults:
- Register 44101 = 5 (failsafe minutes).
- Register 44105 = 1 (control mode).
- Other unwritten virtual registers read as 0.

| Register | Description | Implementation |
|---|---|---|
| 44100 | Dispatch enable | 0 = disabled; 1 = enabled |
| 44101 | Failsafe timer | Minutes; starts at 5. While enabled, reads return remaining whole minutes. Writes to 44100/44101 start or refresh the timer. |
| 44102–44104 | Reserved parameters | Virtual storage only |
| 44105 | Control mode | Default 1; Tibber real-time control requires 2 |
| 44106–44107 | Power target | Signed INT32, high word first, in 10 W units |
| 44108 | Function bit field | 2-bit fields: PV bits 0–1, DO bits 2–3, Grid bits 4–5, Backup bits 6–7 |
| 44109–44116 | Reserved/additional control | Virtual storage only; not used as a Victron minimum-SOC output |
| 44117–44199 | Additional virtual registers | Virtual storage only; no TOU schedule execution |

The controller considers Remote Dispatch active only when 44100 = 1, 44105 = 2 and the failsafe has not expired. Register 34504 reflects 44100 only; it does not confirm that all controller-active conditions are met.

### Grid-charge field

The controller decodes bits 4–5 of 44108 while Tibber dispatch is active. Grid field value `1` stores `solis_disable_charge = 0` and is the only value that permits grid charging for a positive ASK. Value `2` stores `solis_disable_charge = 1`. Values `0` and `3` leave the previously stored `solis_disable_charge` state unchanged; the dashboard labels `0` as OFF and `3` as unknown.

For the actual positive-ASK control path, every value other than `1` is treated as PV-only: charging is limited to available PV surplus, grid charging is blocked and the battery is not allowed to discharge in response to that positive request. Negative ASK remains eligible for normal discharge control. These are the behaviours implemented by the flow; the project does not assert vendor enum meanings beyond them.

## ESS controller: delayed House-to-Tibber ASK matching

This behavior is part of the Node-RED ESS controller; it does not add or change a Solis Modbus register.

Tibber may publish its battery-power ASK approximately 10 seconds after the corresponding House telemetry. The controller stores a timestamped history value calculated as filtered `solis_view.load` minus the current raw PV total used by the controller. It compares the signed ASK with historical samples 8–12 seconds old, selects the candidate closest to 10 seconds, and accepts a match when the absolute signed difference is no more than 100 W:

```js
Math.abs(request + candidate.value) <= 100
```

The selected candidate is consumed once even when it fails the tolerance, so it cannot be reused. A successful match ramps the grid setpoint towards 0 W; it does not bypass the ramp or immediately force zero. A positive ASK when GridCharge is not ON is an exception: the PV-only rule takes precedence and the match cannot override it.

The controller's match information is used internally for status and diagnostics; these fields are not Modbus register addresses.

## Virtual write behavior

- FC5 / FC15 write virtual coils.
- FC6 / FC16 / FC22 / FC23 write virtual holding registers.
- Writes to 33000–35999 and 43019 are blocked.
- No Modbus write is forwarded to Victron, DESS, ESS or connected equipment.
- The separate Tibber controller interprets selected virtual Remote Dispatch values and can send its own Victron control outputs when central control is enabled.

## Data types

UINT16 = unsigned 16-bit; UINT32 = unsigned 32-bit; INT32 = signed 32-bit; ASCII = ASCII characters. 32-bit values use high word first.

## Limitations

This is a partial Solis-compatible emulation, not a physical inverter. Identification and firmware values are simulated, the serial number is synthetic, SOH defaults to 100% when not configured, daily PV energy is not mapped, and unsupported addresses return zero. Available measurements and service instances vary by installation. Verify scaling, sign conventions and behavior with the intended Modbus client before operational use.
