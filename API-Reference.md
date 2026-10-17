# API Reference

Complete reference for all API endpoints.

## Table of Contents

- [POST /api/errors/clear](#POST--api-errors-clear) - Clear errors
- [GET /api/errors/status](#GET--api-errors-status) - Get error status
- [POST /api/errors/trigger](#POST--api-errors-trigger) - Trigger error
- [POST /api/ev/charge_limit](#POST--api-ev-charge_limit) - Set the vehicle charge limit
- [POST /api/ev/connect](#POST--api-ev-connect) - Connect EV
- [POST /api/ev/disconnect](#POST--api-ev-disconnect) - Disconnect EV
- [POST /api/ev/max_rate](#POST--api-ev-max_rate) - Set maximum charge rate
- [POST /api/ev/range](#POST--api-ev-range) - Set the vehicle range at full charge
- [POST /api/ev/request_charge](#POST--api-ev-request_charge) - Request charge
- [POST /api/ev/soc](#POST--api-ev-soc) - Set battery SoC
- [GET /api/ev/status](#GET--api-ev-status) - Get EV status
- [POST /api/ev/stop_charge](#POST--api-ev-stop_charge) - Stop charge
- [POST /api/evse/current](#POST--api-evse-current) - Set current capacity
- [POST /api/evse/disable](#POST--api-evse-disable) - Disable charging
- [POST /api/evse/enable](#POST--api-evse-enable) - Enable charging
- [POST /api/evse/firmware](#POST--api-evse-firmware) - Select firmware profile
- [POST /api/evse/reset](#POST--api-evse-reset) - Reset EVSE
- [POST /api/evse/service_level](#POST--api-evse-service_level) - Set service level
- [GET /api/evse/status](#GET--api-evse-status) - Get EVSE status
- [GET /api/evse/version](#GET--api-evse-version) - Get firmware version
- [GET /api/reporting/config](#GET--api-reporting-config) - Get the vehicle telemetry reporting configuration
- [POST /api/reporting/config](#POST--api-reporting-config) - Configure vehicle telemetry reporting at runtime
- [POST /api/reporting/publish](#POST--api-reporting-publish) - Push vehicle telemetry now
- [GET /api/reporting/status](#GET--api-reporting-status) - Get vehicle telemetry reporting status
- [GET /api/status](#GET--api-status) - Get combined status
- [POST /api/test/reset](#POST--api-test-reset) - Reset to startup state
- [GET /api/test/time_scale](#GET--api-test-time_scale) - Get simulation time scale
- [POST /api/test/time_scale](#POST--api-test-time_scale) - Set simulation time scale

---

## POST /api/errors/clear

**Summary:** Clear errors

**Tags:** Errors

Clear all active error conditions

### Responses

#### 200 - Errors cleared successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## GET /api/errors/status

**Summary:** Get error status

**Tags:** Errors

Returns active error flags and error counters

### Responses

#### 200 - Error status retrieved successfully

**Content-Type:** `application/json`

**Properties:**

- `error_flags` (`integer`) - optional - Bitwise error flags
- `error_counts` (`object`) - optional

---

## POST /api/errors/trigger

**Summary:** Trigger error

**Tags:** Errors

Simulate a specific error condition

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `error` (`string`) - **required** - Type of error to trigger - Allowed values: `gfci`, `stuck_relay`, `no_ground`, `diode_check`, `over_temp`, `gfi_self_test` - Example: `gfci`

### Responses

#### 200 - Error triggered successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Unknown error type

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## POST /api/ev/charge_limit

**Summary:** Set the vehicle charge limit

**Tags:** EV

Set the SoC percentage at which the simulated vehicle stops charging. Reported to the OpenEVSE as vehicle_charge_limit.


### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `charge_limit_soc` (`number` (format: `float`)) - **required** - Example: `80.0`

### Responses

#### 200 - Charge limit set successfully

**Content-Type:** `application/json`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`
- `charge_limit_soc` (`number` (format: `float`)) - optional - Example: `80.0`

#### 400 - Invalid charge limit value

---

## POST /api/ev/connect

**Summary:** Connect EV

**Tags:** EV

Simulate EV connection to the charging station

### Responses

#### 200 - EV connected successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/ev/disconnect

**Summary:** Disconnect EV

**Tags:** EV

Simulate EV disconnection from the charging station

### Responses

#### 200 - EV disconnected successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/ev/max_rate

**Summary:** Set maximum charge rate

**Tags:** EV

Set the EV's maximum charging rate in amps

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `amps` (`number` (format: `float`)) - **required** - Example: `32.0`

### Responses

#### 200 - Max rate set successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Invalid max rate value

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## POST /api/ev/range

**Summary:** Set the vehicle range at full charge

**Tags:** EV

Set the driving range in km at 100% SoC. The reported battery_range is derived from this and the current SoC.


### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `range_km_at_full` (`number` (format: `float`)) - **required** - Example: `400.0`

### Responses

#### 200 - Range set successfully

**Content-Type:** `application/json`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`
- `range_km_at_full` (`number` (format: `float`)) - optional - Example: `400.0`

#### 400 - Invalid range value

---

## POST /api/ev/request_charge

**Summary:** Request charge

**Tags:** EV

Simulate EV requesting to charge

### Responses

#### 200 - Charge request sent successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/ev/soc

**Summary:** Set battery SoC

**Tags:** EV

Set the battery state of charge percentage (0-100%)

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `soc` (`number` (format: `float`)) - **required** - Example: `50.0`

### Responses

#### 200 - SoC set successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Invalid SoC value

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## GET /api/ev/status

**Summary:** Get EV status

**Tags:** EV

Returns EV simulator status including connection state, SoC, and charging rate

### Responses

#### 200 - EV status retrieved successfully

**Content-Type:** `application/json`

**Schema:** `EvStatus`

**Properties:**

- `connected` (`boolean`) - optional - Whether EV is connected
- `requesting_charge` (`boolean`) - optional - Whether EV is requesting to charge
- `soc` (`number` (format: `float`)) - optional - Battery state of charge percentage (0-100) - Example: `50.0`
- `battery_capacity_kwh` (`number` (format: `float`)) - optional - Total battery capacity in kWh - Example: `75`
- `max_charge_rate_kw` (`number` (format: `float`)) - optional - Maximum charge rate in kW - Example: `7.2`
- `actual_charge_rate_kw` (`number` (format: `float`)) - optional - Actual charging rate in kW
- `diode_check_failed` (`boolean`) - optional - Whether diode check has failed

---

## POST /api/ev/stop_charge

**Summary:** Stop charge

**Tags:** EV

Simulate EV stopping charge request

### Responses

#### 200 - Charge stopped successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/evse/current

**Summary:** Set current capacity

**Tags:** EVSE

Set the maximum current capacity in amps (6-80A)

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `amps` (`integer`) - **required** - Example: `32`

### Responses

#### 200 - Current capacity set successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Invalid current value

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## POST /api/evse/disable

**Summary:** Disable charging

**Tags:** EVSE

Enter sleep mode and stop charging

### Responses

#### 200 - EVSE disabled successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/evse/enable

**Summary:** Enable charging

**Tags:** EVSE

Exit sleep mode and enable charging (if no errors present)

### Responses

#### 200 - EVSE enabled successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Cannot enable (errors present)

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## POST /api/evse/firmware

**Summary:** Select firmware profile

**Tags:** EVSE

Select the supported OpenEVSE firmware profile and its feature set

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `version` (`string`) - **required** - Allowed values: `8.2.3`, `9.0.0`

### Responses

#### 200 - Firmware profile selected

#### 400 - Unsupported firmware version

---

## POST /api/evse/reset

**Summary:** Reset EVSE

**Tags:** EVSE

Reset the EVSE state machine

### Responses

#### 200 - EVSE reset successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## POST /api/evse/service_level

**Summary:** Set service level

**Tags:** EVSE

Set the service level (voltage)

### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `level` (`string`) - **required** - L1=120V, L2=240V, Auto=detect - Allowed values: `L1`, `L2`, `Auto` - Example: `L2`

### Responses

#### 200 - Service level set successfully

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

#### 400 - Invalid service level

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

## GET /api/evse/status

**Summary:** Get EVSE status

**Tags:** EVSE

Returns comprehensive EVSE status including state, current, voltage, temperature, and energy metrics

### Responses

#### 200 - EVSE status retrieved successfully

**Content-Type:** `application/json`

**Schema:** `EvseStatus`

**Properties:**

- `state` (`integer`) - optional - EVSE state code (1=Not Connected, 2=Connected, 3=Charging, 4=Vent Required, 5=Diode Check Failed, 6=GFCI Fault, 7=No Ground, 8=Stuck Relay, 9=GFCI Self-Test Failed, 10=Over Temperature, 254=Sleep, 255=Disabled) - Example: `1`
- `state_name` (`string`) - optional - Human-readable state name - Example: `STATE_A_NOT_CONNECTED`
- `current_capacity` (`integer`) - optional - Maximum current capacity in amps - Example: `32`
- `actual_current` (`number` (format: `float`)) - optional - Actual current being delivered in amps
- `voltage` (`integer`) - optional - Voltage in millivolts - Example: `240000`
- `temperature_ds` (`number` (format: `float`)) - optional - DS temperature sensor reading in °C - Example: `25.0`
- `temperature_mcp` (`number` (format: `float`)) - optional - MCP temperature sensor reading in °C - Example: `25.0`
- `session_energy_wh` (`integer`) - optional - Energy delivered in current session in Wh
- `total_energy_wh` (`integer`) - optional - Total energy delivered in Wh
- `session_time` (`integer`) - optional - Current session time in seconds
- `service_level` (`string`) - optional - Service level (L1, L2, or Auto) - Example: `L2`
- `error_flags` (`integer`) - optional - Bitwise error flags
- `gfci_count` (`integer`) - optional - GFCI trip counter
- `no_ground_count` (`integer`) - optional - No ground error counter
- `stuck_relay_count` (`integer`) - optional - Stuck relay counter
- `firmware_version` (`string`) - optional - Example: `8.2.1`
- `protocol_version` (`string`) - optional - Example: `5.0.1`

---

## GET /api/evse/version

**Summary:** Get firmware version

**Tags:** EVSE

Returns firmware and protocol version information

### Responses

#### 200 - Version information retrieved successfully

**Content-Type:** `application/json`

**Properties:**

- `firmware` (`string`) - optional - Example: `8.2.3`
- `protocol` (`string`) - optional - Example: `5.0.1`

---

## GET /api/reporting/config

**Summary:** Get the vehicle telemetry reporting configuration

**Tags:** Reporting

Returns the reporting configuration currently in effect. Passwords are masked.


### Responses

#### 200 - Current reporting configuration

**Content-Type:** `application/json`

**Schema:** `ReportingConfig`

**Properties:**

- `interval_sec` (`number`) - optional - Seconds between pushes - Example: `30`
- `http` (`object`) - optional - Push to the OpenEVSE's POST /status endpoint
- `mqtt` (`object`) - optional - Publish each field to a broker as a scalar payload

---

## POST /api/reporting/config

**Summary:** Configure vehicle telemetry reporting at runtime

**Tags:** Reporting

Merge a partial reporting configuration and rebuild the reporter. Intended for the usual case where the emulator is started before the OpenEVSE it reports to, so the HTTP URL and credentials are not known at launch. Only the keys supplied are changed. Enabling a transport requires an explicit "enabled": true. If the merged configuration is invalid the request fails and the existing reporter keeps running. This applies to the running emulator only; it does not write config.json.

Password fields accept the masked value "***" returned by GET as a no-op, so reading the config, changing one field, and posting the rest back does not overwrite a real password with the literal mask.


### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Schema:** `ReportingConfig`

**Properties:**

- `interval_sec` (`number`) - optional - Seconds between pushes - Example: `30`
- `http` (`object`) - optional - Push to the OpenEVSE's POST /status endpoint
- `mqtt` (`object`) - optional - Publish each field to a broker as a scalar payload

### Responses

#### 200 - Configuration applied

**Content-Type:** `application/json`

**Properties:**

- `success` (`boolean`) - optional
- `config` (`any`) - optional
- `status` (`object`) - optional

#### 400 - Invalid configuration; the previous reporter still runs

---

## POST /api/reporting/publish

**Summary:** Push vehicle telemetry now

**Tags:** Reporting

Send the current vehicle telemetry over every enabled transport immediately, instead of waiting for the next interval.


### Responses

#### 200 - Telemetry pushed

**Content-Type:** `application/json`

**Properties:**

- `telemetry` (`object`) - optional
- `results` (`object`) - optional

#### 409 - Telemetry reporting is not configured

---

## GET /api/reporting/status

**Summary:** Get vehicle telemetry reporting status

**Tags:** Reporting

Report which telemetry transports are configured, the last values pushed, and the last error from each transport. Use this to diagnose a push the OpenEVSE is ignoring because its vehicle_data_src does not match the transport in use.


### Responses

#### 200 - Current reporting status

**Content-Type:** `application/json`

**Properties:**

- `enabled` (`boolean`) - optional
- `running` (`boolean`) - optional
- `interval_sec` (`number`) - optional
- `last_telemetry` (`object`) - optional
- `http` (`object`) - optional
- `mqtt` (`object`) - optional

---

## GET /api/status

**Summary:** Get combined status

**Tags:** Status

Returns combined EVSE and EV status

### Responses

#### 200 - Combined status retrieved successfully

**Content-Type:** `application/json`

**Properties:**

- `evse` (`any`) - optional
- `ev` (`any`) - optional

---

## POST /api/test/reset

**Summary:** Reset to startup state

**Tags:** Test

Restores the EVSE and EV to their startup state (errors, counters, session energy, SoC, connection, configured current and service level) and resets the time scale to 1. Lets one emulator serve many independent test scenarios without a restart.

Unauthenticated, like every endpoint: anyone who can reach the emulator can call this. See the README's Security Considerations.


### Responses

#### 200 - State restored

**Content-Type:** `application/json`

**Schema:** `SuccessResponse`

**Properties:**

- `success` (`boolean`) - optional - Example: `True`

---

## GET /api/test/time_scale

**Summary:** Get simulation time scale

**Tags:** Test

### Responses

#### 200 - Current scale

**Content-Type:** `application/json`

**Properties:**

- `scale` (`number`) - optional - Example: `1.0`

---

## POST /api/test/time_scale

**Summary:** Set simulation time scale

**Tags:** Test

Runs the charging simulation faster than real time (simulated seconds per wall-clock second) so long sessions finish quickly. Reset to 1 by /api/test/reset.


### Request Body

**Required:** Yes

**Content-Type:** `application/json`

**Properties:**

- `scale` (`number`) - **required** - Example: `60`

### Responses

#### 200 - Scale applied

**Content-Type:** `application/json`

**Properties:**

- `success` (`boolean`) - optional
- `scale` (`number`) - optional

#### 400 - Missing or out-of-range scale

**Content-Type:** `application/json`

**Schema:** `ErrorResponse`

**Properties:**

- `success` (`boolean`) - optional
- `error` (`string`) - optional - Example: `Error message`

---

