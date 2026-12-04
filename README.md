# jeedom_solaxcloud
Jeedom Plugin for Solax inverters via SolaX Cloud

This plugin allows Jeedom to read data from Solax inverters via SolaX Cloud.

No dependencies, 
No daemon

## Changelog

### 2026-12-04 (beta)
- New: data is now read with the Solax Cloud API v2 (`POST /api/v2/dataAccess/realtimeInfo/get`), which also returns the inverter status. If the v2 API does not answer with valid data, the plugin automatically falls back to the previous API (v1), so nothing changes for installations where v2 is not available.
- New inverter statuses: 114 (Fast Shutdown Standby), 130 (VPP), 131-133 (TOU).

### 2026-11-27
- Fix: inverters with a type unknown to the plugin (e.g. `inverterType` 29) no longer get all their values forced to 0. Unknown types/statuses are shown as `Type N` / `Status N`. Thanks to @RSConsulting06 for the report and the tested fix (#3).
- Fix: values are only reset when the Solax Cloud API actually reports a failure, and only instantaneous powers are reset (energy counters are kept so history is not corrupted).
- Fix: saving the equipment no longer disables the history or visibility set by the user on the commands.
- Fix: `curl_error()` is now read before `curl_close()`.
- Fix: unit of "Add.2 Meter AC Power" is W (was KWh).
- New: `Power DC4` command (MPPT 4).
