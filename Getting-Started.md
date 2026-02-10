# Getting Started

This guide will help you get started with the OpenEVSE Emulator API.

## Prerequisites

- OpenEVSE Emulator running (see main [README](https://github.com/jeremypoulter/OpenEVSE_Emulator))
- HTTP client (curl, Postman, or your preferred tool)

## Base URL

All API requests should be made to:

```
http://localhost:8080
```

## Quick Example

Here's a simple example to get the current status:

```bash
curl http://localhost:8080/api/status
```

## Common Workflows

### Starting a Charging Session

1. **Connect the EV:**
   ```bash
   curl -X POST http://localhost:8080/api/ev/connect
   ```

2. **Request charging:**
   ```bash
   curl -X POST http://localhost:8080/api/ev/request_charge
   ```

3. **Set charging current:**
   ```bash
   curl -X POST http://localhost:8080/api/evse/current \
     -H "Content-Type: application/json" \
     -d '{"amps": 16}'
   ```

4. **Monitor status:**
   ```bash
   curl http://localhost:8080/api/status
   ```

### Simulating an Error

```bash
curl -X POST http://localhost:8080/api/errors/trigger \
  -H "Content-Type: application/json" \
  -d '{"error": "gfci"}'
```

### Clearing Errors

```bash
curl -X POST http://localhost:8080/api/errors/clear
```

## WebSocket for Real-time Updates

Connect to `ws://localhost:8080/ws` for real-time status updates.

### JavaScript Example

```javascript
const ws = new WebSocket('ws://localhost:8080/ws');

ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    console.log('Message type:', msg.type);
    console.log('Data:', msg.data);
};
```

## Next Steps

- Explore the [[API Reference]] for all available endpoints
- Check out more [[Examples]]
- View the [OpenAPI Specification](http://localhost:8080/api/openapi.yaml)
