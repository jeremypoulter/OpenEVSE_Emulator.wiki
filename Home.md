# OpenEVSE Emulator API

REST API for controlling and monitoring the OpenEVSE emulator.

This API allows you to:
- Control the EVSE (charging station) state and settings
- Simulate EV (electric vehicle) connection and charging behavior
- Trigger and clear error conditions
- Monitor real-time status via REST or WebSocket

## WebSocket

Real-time updates are available via WebSocket at `ws://localhost:8080/ws`

Message types:
- `state_change`: Emitted when EVSE state changes
- `status_update`: Periodic status updates
- `error`: Emitted when an error is triggered


**Version:** 1.0.0

## Quick Links

- [[API Reference]]
- [[Getting Started]]
- [[Authentication]]
- [[Examples]]

## Overview

This documentation describes the REST API for the OpenEVSE Emulator. The API
allows you to control and monitor the emulator programmatically.

## Base URL

```
http://localhost:8080
```

## API Endpoints

### EVSE

EVSE (charging station) control and status

### EV

EV (electric vehicle) simulation

### Errors

Error simulation and management

### Status

Combined status information

### Reporting

Vehicle telemetry reporting to a real OpenEVSE

### Test

Test-control endpoints for automated end-to-end suites

