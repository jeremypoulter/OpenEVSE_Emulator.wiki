# API Examples

Collection of practical examples for using the OpenEVSE Emulator API.

## EVSE Control Examples

### Get EVSE Status

```bash
curl http://localhost:8080/api/evse/status
```

### Enable/Disable Charging

```bash
# Enable charging
curl -X POST http://localhost:8080/api/evse/enable

# Disable charging (sleep mode)
curl -X POST http://localhost:8080/api/evse/disable
```

### Set Current Capacity

```bash
# Set to 16A
curl -X POST http://localhost:8080/api/evse/current \
  -H "Content-Type: application/json" \
  -d '{"amps": 16}'

# Set to 32A
curl -X POST http://localhost:8080/api/evse/current \
  -H "Content-Type: application/json" \
  -d '{"amps": 32}'
```

### Change Service Level

```bash
# Set to Level 2 (240V)
curl -X POST http://localhost:8080/api/evse/service_level \
  -H "Content-Type: application/json" \
  -d '{"level": "L2"}'

# Set to Level 1 (120V)
curl -X POST http://localhost:8080/api/evse/service_level \
  -H "Content-Type: application/json" \
  -d '{"level": "L1"}'
```

## EV Simulation Examples

### Connect and Disconnect EV

```bash
# Connect EV
curl -X POST http://localhost:8080/api/ev/connect

# Disconnect EV
curl -X POST http://localhost:8080/api/ev/disconnect
```

### Control Charging Request

```bash
# Start requesting charge
curl -X POST http://localhost:8080/api/ev/request_charge

# Stop requesting charge
curl -X POST http://localhost:8080/api/ev/stop_charge
```

### Set Battery State of Charge

```bash
# Set to 20%
curl -X POST http://localhost:8080/api/ev/soc \
  -H "Content-Type: application/json" \
  -d '{"soc": 20}'

# Set to 80%
curl -X POST http://localhost:8080/api/ev/soc \
  -H "Content-Type: application/json" \
  -d '{"soc": 80}'
```

### Set Maximum Charge Rate

```bash
# Set max rate to 32A
curl -X POST http://localhost:8080/api/ev/max_rate \
  -H "Content-Type: application/json" \
  -d '{"amps": 32}'
```

## Error Simulation Examples

### Trigger Different Errors

```bash
# GFCI trip
curl -X POST http://localhost:8080/api/errors/trigger \
  -H "Content-Type: application/json" \
  -d '{"error": "gfci"}'

# Stuck relay
curl -X POST http://localhost:8080/api/errors/trigger \
  -H "Content-Type: application/json" \
  -d '{"error": "stuck_relay"}'

# No ground
curl -X POST http://localhost:8080/api/errors/trigger \
  -H "Content-Type: application/json" \
  -d '{"error": "no_ground"}'

# Over temperature
curl -X POST http://localhost:8080/api/errors/trigger \
  -H "Content-Type: application/json" \
  -d '{"error": "over_temp"}'
```

### Clear All Errors

```bash
curl -X POST http://localhost:8080/api/errors/clear
```

### Get Error Status

```bash
curl http://localhost:8080/api/errors/status
```

## Python Examples

### Using requests library

```python
import requests

base_url = "http://localhost:8080"

# Get combined status
response = requests.get(f"{base_url}/api/status")
status = response.json()
print(f"EVSE State: {status['evse']['state_name']}")
print(f"Current Capacity: {status['evse']['current_capacity']}A")
print(f"EV Connected: {status['ev']['connected']}")
print(f"Battery SoC: {status['ev']['soc']}%")

# Connect EV and start charging
requests.post(f"{base_url}/api/ev/connect")
requests.post(f"{base_url}/api/ev/request_charge")
requests.post(f"{base_url}/api/evse/current",
              json={"amps": 16})

# Monitor charging
status = requests.get(f"{base_url}/api/status").json()
print(f"Charging at {status['evse']['actual_current']}A")
```

## JavaScript Examples

### Using fetch API

```javascript
const baseUrl = 'http://localhost:8080';

// Get status
async function getStatus() {
    const response = await fetch(`${baseUrl}/api/status`);
    const status = await response.json();
    console.log('EVSE State:', status.evse.state_name);
    console.log('Battery SoC:', status.ev.soc);
}

// Start charging session
async function startCharging() {
    await fetch(`${baseUrl}/api/ev/connect`, { method: 'POST' });
    await fetch(`${baseUrl}/api/ev/request_charge`, { method: 'POST' });
    await fetch(`${baseUrl}/api/evse/current`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ amps: 16 })
    });
}

// WebSocket for real-time updates
const ws = new WebSocket('ws://localhost:8080/ws');
ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === 'status_update') {
        console.log('Status update:', msg.data);
    } else if (msg.type === 'error') {
        console.error('Error:', msg.data);
    }
};
```

## Complete Charging Workflow

```bash
#!/bin/bash

BASE_URL="http://localhost:8080"

echo "1. Connecting EV..."
curl -X POST $BASE_URL/api/ev/connect

echo "2. Setting battery to 20%..."
curl -X POST $BASE_URL/api/ev/soc \
  -H "Content-Type: application/json" \
  -d '{"soc": 20}'

echo "3. Requesting charge..."
curl -X POST $BASE_URL/api/ev/request_charge

echo "4. Setting current to 16A..."
curl -X POST $BASE_URL/api/evse/current \
  -H "Content-Type: application/json" \
  -d '{"amps": 16}'

echo "5. Getting status..."
curl $BASE_URL/api/status | python -m json.tool

echo "Charging session started!"
```
