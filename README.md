# esphome-projects

A collection of ESPHome configurations for specific devices — usually hardware
with a proprietary protocol (BLE, UART, etc.) that needed reverse engineering
and/or isn't well supported by off-the-shelf Home Assistant integrations.

Each folder is an independent project, with its own README covering the
hardware, the problem it solves, and the architecture decisions behind it.

| Project | Description | Status |
|---|---|---|
| [medisana-bridge](medisana-bridge/) | Dedicated ESP32 acting as a BLE client for the Medisana BW360 Connect blood pressure monitor, publishing readings to Home Assistant | ✅ Working |
